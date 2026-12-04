# Pràctica 5 — Connectivitat a Internet de la infraestructura

**Projecte Intermodular · CFGS ASIX · IES Enric Soler i Godes · Curs 2026-2027**
**Grup:** Bilbao
**Data de lliurament:** 04/12/2026
**Repositori:** _(enllaç al commit «Pràctica 5»)_

---

## Índice

1. [Objetivo](#objetivo)
2. [Tarea 1. Análisis de la red actual](#tarea-1-análisis-de-la-red-actual)
3. [Tarea 2. Routing hacia Internet](#tarea-2-routing-hacia-internet)
4. [Tarea 3. DHCP y DNS con los nuevos requisitos](#tarea-3-dhcp-y-dns-con-los-nuevos-requisitos)
5. [Tarea 4. Verificación de la conectividad](#tarea-4-verificación-de-la-conectividad)
6. [Diagnóstico y resolución de incidencias](#diagnóstico-y-resolución-de-incidencias)
7. [Conclusiones](#conclusiones)

---

## Objetivo

Conseguir que todos los equipos de la infraestructura del grupo Bilbao, desplegados en las prácticas 3 y 4, tengan salida a Internet. Para ello hay que:
- revisar el **routing** entre la VLAN del grupo, el switch de capa 3 y el router del aula;
- distribuir por **DHCP** la puerta de enlace y el DNS correctos;
- ofrecer **resolución de nombres** desde el propio Windows Server;
- **verificar** la conectividad desde cada equipo.

---

## Tarea 1. Análisis de la red actual

### 1.1 Segmento de red del grupo

| Parámetro | Valor |
|---|---|
| VLAN | **420 – TIC_BILBAO** |
| Red | **10.4.20.0/24** |
| Puerta de enlace | 10.4.20.1 (SVI `Vlan420` del switch) |
| Switch | `SW-BIL-3560` – Cisco Catalyst 3560 (capa 3), compartido con los demás grupos del aula |
| Router | `RouterInternet` – Cisco 2921 |

El switch es común a todo el aula. Cada grupo tiene su rango de VLANs: 110-130/199 el grupo 1, 210-230/299 el grupo 2, 310-330/399 el grupo 3 y 410-490 el grupo 4 (Bilbao).

### 1.2 Inventario de equipos

| Equipo | IP | Asignación | Rol |
|---|---|---|---|
| Switch (SVI VLAN 420) | 10.4.20.1 | Estática | Puerta de enlace de la VLAN |
| Host Proxmox «Bilbao» | 10.4.20.2 | Estática | Hipervisor |
| Cliente físico Linux Mint (`pc2-2nfpb`) | 10.4.20.3 | Estática | Administración del laboratorio |
| Windows Server 2025 (`WIN-UFLULHKTOHM`) | 10.4.20.10 | Estática | Servidor DHCP y DNS |
| Ubuntu-ServerVM (`bilbao-asix`) | 10.4.20.20 | Estática | Servidor de almacenamiento |
| LinuxMint (VM) | Rango .21–.39 | DHCP | Cliente virtual |

### 1.3 Esquema lógico de la red

```
                     "Internet" del aula (10.2.1.0/24, gw 10.2.1.254)
                                     │
                         Gi0/2 (DHCP: 10.2.1.150)  ip nat outside
                         ┌──────────────────────────┐
                         │  RouterInternet (2921)   │
                         └──────────────────────────┘
                         Gi0/0 172.16.2.1/30          ip nat inside
                                     │   enlace punto a punto /30
                         Gi0/47 172.16.2.2/30
                         ┌──────────────────────────┐
                         │  SW-BIL-3560 (capa 3)    │  ruta por defecto → 172.16.2.1
                         │  SVI Vlan420 10.4.20.1   │
                         └──────────────────────────┘
                      Gi0/38               Gi0/37          Gi0/33
                        │                    │                │
        ┌───────────────┴────────────┐  Cliente físico   Ubuntu rogue
        │ Proxmox «Bilbao» 10.4.20.2 │  10.4.20.3        (Práctica 4)
        │  ├ Windows Server   .10    │
        │  ├ Ubuntu-ServerVM  .20    │
        │  └ LinuxMint VM    (DHCP)  │
        └────────────────────────────┘
```

### 1.4 Estado inicial del switch

`show ip interface brief` y `show ip route` en `SW-BIL-3560`:

![Interfaces y tabla de rutas del switch](img/t1_switch_interfaces_rutas.jpg)

- **Gi0/47** tiene la IP **172.16.2.2** y está *up/up*. Es el enlace hacia el router.
- La red **10.4.20.0/24** aparece como *directly connected* en **Vlan420**.
- El switch ya tenía una **ruta por defecto** `S* 0.0.0.0/0 [1/0] via 172.16.2.1` (*Gateway of last resort is 172.16.2.1*). Por tanto, el tráfico de Bilbao hacia fuera ya salía hacia el router.

### 1.5 Estado inicial del cliente físico

`ip -br a`, `ip route`, `resolvectl status` y `/etc/resolv.conf`:

![Estado inicial de red del cliente físico](img/t1_cliente_fisico_estado_inicial.jpg)

Configuración de la conexión en NetworkManager:

![Configuración de NetworkManager del cliente físico](img/t1_cliente_fisico_nmcli_sin_gateway.jpg)

| Comprobación | Resultado | Interpretación |
|---|---|---|
| `ip -br a` | `eno1 UP 10.4.20.3/24` | IP y máscara correctas |
| `ip route` | Solo `10.4.20.0/24 dev eno1` | **No hay ruta por defecto** |
| `resolvectl status` | `Current Scopes: none` | **No tiene servidor DNS** |
| `nmcli … connection show` | `ipv4.method manual`, `ipv4.gateway --`, `ipv4.dns --` | Conexión estática sin puerta de enlace ni DNS |
| `GENERAL.IP4-CONNECTIVITY` | `3 (limited)` | NetworkManager detecta conectividad solo local |

El cliente se comunicaba con su propia subred, pero no podía salir de ella. Se corrige en la Tarea 2.

---

## Tarea 2. Routing hacia Internet

### 2.1 Camino de ida: switch → router

El switch ya enviaba al router todo el tráfico que no es local, gracias a su ruta por defecto:

```cisco
ip route 0.0.0.0 0.0.0.0 172.16.2.1
```

![Tabla de rutas del switch con la ruta por defecto](img/t2_switch_show_ip_route.jpg)

### 2.2 Camino de vuelta: router → red de Bilbao

Al revisar la tabla de rutas de `RouterInternet` (`show ip route`) se vio que el router conocía las redes de otros grupos (10.1.0.0/16, 10.2.10.0/24, 10.2.20.0/24, 10.2.30.0/24, 10.2.99.0/24, 192.168.1.0/24…), pero **no tenía ninguna ruta hacia 10.4.x.x**. Los paquetes de Bilbao salían, pero el router no sabía devolver las respuestas.

Se añadió una ruta estática que resume todas las redes del grupo 4 (10.4.0.0/16) a través del switch:

```cisco
enable
configure terminal
 ip route 10.4.0.0 255.255.0.0 172.16.2.2
end
write memory
```

Verificación:
```cisco
RouterInternet# show ip route | include 10.4
S     10.4.0.0/16 [1/0] via 172.16.2.2
```

**¿Por qué /16 y no /24?** Una ruta 10.4.0.0/16 cubre de una sola vez todas las VLANs del grupo 4 (10.4.10.0, 10.4.20.0, …, 10.4.90.0). Si en el futuro se añaden más VLANs al grupo, no hay que tocar el router.

### 2.3 NAT

El router ya tenía NAT configurado y **no fue necesario modificarlo**:

| Interfaz | IP | Rol NAT | Conecta con |
|---|---|---|---|
| `GigabitEthernet0/0` | 172.16.2.1/30 | `ip nat inside` | Switch del aula (Gi0/47) |
| `GigabitEthernet0/2` | 10.2.1.150/24 (DHCP) | `ip nat outside` | Red de salida del aula (gw 10.2.1.254) |

La ACL `ACL_NAT_INTERNET` que define qué tráfico se traduce contiene `permit 10.0.0.0 0.255.255.255`. Esa regla abarca todo 10.x.x.x, red de Bilbao incluida.

### 2.4 Puerta de enlace en el cliente físico

El cliente físico tiene IP fija gestionada por **NetworkManager**, así que la puerta de enlace se añade a su conexión con `nmcli`:

```bash
nmcli con show
sudo nmcli con mod "Wired connection 1" ipv4.gateway 10.4.20.1
sudo nmcli con up "Wired connection 1"
ip route        # → default via 10.4.20.1 dev eno1
```

El Windows Server (10.4.20.10) y el Ubuntu-ServerVM (10.4.20.20) ya tenían configurada la puerta de enlace 10.4.20.1 desde la Práctica 4 y la Práctica 3 (netplan). El cliente virtual la recibe por DHCP (opción 003).

---

## Tarea 3. DHCP y DNS con los nuevos requisitos

### 3.1 Cambio de enfoque

En la Práctica 4, el ámbito `DHCP_Bilbao` entregaba directamente el DNS público 8.8.8.8. Ahora el **propio Windows Server** hace de servidor DNS de la red:
- los clientes preguntan al servidor (10.4.20.10);
- el servidor resuelve los nombres internos de `bilbao.local`;
- todo lo demás lo reenvía a 8.8.8.8.

Así hay un único punto de resolución, se pueden crear nombres internos y se puede controlar o registrar el tráfico DNS.

### 3.2 Rol DNS y zona `bilbao.local`

*Administrador del servidor → Agregar roles y características → Servidor DNS.*

Se creó la **zona de búsqueda directa `bilbao.local`**, primaria estándar, en estado *En ejecución*:

![Zona de búsqueda directa bilbao.local](img/t3_dns_zona_bilbao_local.jpg)

Se añadió el registro **A** del servidor:

| Nombre | FQDN | IP |
|---|---|---|
| `Windows-Server-2025` | `Windows-Server-2025.bilbao.local` | 10.4.20.10 |

![Nuevo registro de host](img/t3_dns_host_windows.jpg)

### 3.3 Reenviadores

*DNS → Propiedades del servidor → Reenviadores:* **8.8.8.8 (dns.google)**. Si este reenviador no responde, el servidor usa las sugerencias de raíz.

![Reenviadores del servidor DNS](img/t3_dns_reenviadores.jpg)

### 3.4 Opciones del ámbito `DHCP_Bilbao`

La opción **006 Servidores DNS** pasa de 8.8.8.8 a **10.4.20.10**:

| Opción | Valor anterior (P4) | Valor actual (P5) |
|---|---|---|
| 003 Enrutador | 10.4.20.1 | 10.4.20.1 |
| 006 Servidores DNS | 8.8.8.8 | **10.4.20.10** |

![Opciones del ámbito DHCP_Bilbao](img/t3_dhcp_opciones_ambito.jpg)

El resto del ámbito no cambia:
- rango 10.4.20.20–10.4.20.40;
- exclusiones .20 y .40;
- reserva `Cliente Fisico` → 10.4.20.25 (MAC 78-24-AF-3D-CE-07).

### 3.5 DNS en los equipos con IP fija

Los equipos con IP estática no reciben las opciones DHCP, así que el DNS se les configura a mano:

**Cliente físico (NetworkManager):**
```bash
sudo nmcli con mod "Wired connection 1" ipv4.dns "10.4.20.10"
sudo nmcli con up "Wired connection 1"
resolvectl status     # → Current DNS Server: 10.4.20.10
```

---

## Tarea 4. Verificación de la conectividad

### 4.1 Cliente físico: DNS y resolución de nombres

Después de configurar la puerta de enlace y el DNS:

![DNS y resolución de nombres en el cliente físico](img/t4_cliente_fisico_dns_nslookup.jpg)

- `resolvectl status` → **Current DNS Server: 10.4.20.10**, con `+DefaultRoute`.
- `nslookup google.com` → **respuesta no autoritativa** (216.239.38.120). La consulta va del cliente al Windows Server, que la reenvía al exterior y devuelve la respuesta. La **resolución DNS hacia Internet funciona**.
- La respuesta llega como `forcesafesearch.google.com`. Esto indica que la red del centro aplica un filtrado DNS de SafeSearch obligatorio a las consultas que salen de ella.

### 4.2 Ubuntu-ServerVM: ruta hasta la salida del aula

![Pings desde Ubuntu-ServerVM](img/t4_ubuntu_server_pings.jpg)

| Destino | Resultado | TTL | Lectura |
|---|---|---|---|
| 172.16.2.1 (router) | ✔ 0 % pérdida | 254 | Un salto de routing: el switch de capa 3 |
| 10.2.1.254 (salida del aula) | ✔ 0 % pérdida | 62 | Dos saltos: switch → router. El paquete atraviesa el NAT y la respuesta vuelve gracias a la ruta 10.4.0.0/16 |

### 4.3 Resumen de conectividad

| Equipo | Gateway 10.4.20.1 | Router 172.16.2.1 | Salida del aula 10.2.1.254 | DNS (10.4.20.10) |
|---|---|---|---|---|
| Windows Server 2025 (10.4.20.10) | ✔ | ✔ | ✔ | Servidor DNS |
| Cliente físico Linux Mint (10.4.20.3) | ✔ | ✔ | ✔ | ✔ `nslookup` correcto |
| Ubuntu-ServerVM (10.4.20.20) | ✔ | ✔ | ✔ | — |
| Cliente virtual LinuxMint (DHCP) | ✔ | ✔ | ✔ | Recibido por DHCP |

### 4.4 Tráfico ICMP hacia Internet

`ping 8.8.8.8`, `ping 1.1.1.1` y `ping www.google.com` no reciben respuesta, ni desde los equipos de Bilbao ni desde el propio router. Sin embargo, el nombre `www.google.com` **sí se resuelve**, porque el DNS consigue salir y obtener respuesta.

Esto indica que la infraestructura del grupo está bien configurada hasta la salida del aula: la respuesta de 10.2.1.254 llega, el NAT traduce y el DNS resuelve. El ICMP hacia Internet se filtra en la red del centro, por encima del router del aula. No es un fallo de la configuración de Bilbao.

Comprobaciones complementarias para servicios de capa de aplicación:
```bash
curl -I http://deb.debian.org      # acceso HTTP
sudo apt update                    # acceso a repositorios
traceroute -n 8.8.8.8              # hasta dónde llegan los paquetes
```

---

## Diagnóstico y resolución de incidencias

Metodología: se comprueba por capas, de dentro hacia fuera. Primero el propio equipo, luego la puerta de enlace, el router, la salida del aula y, por último, la resolución de nombres. Así se distinguen los problemas de **conectividad** de los de **resolución DNS**.

| # | Síntoma | Diagnóstico | Solución |
|---|---|---|---|
| 1 | Desde Bilbao no había respuesta de nada que estuviera más allá del router | `show ip route` en `RouterInternet`: faltaba la ruta de vuelta a 10.4.x.x. La ida funcionaba, pero las respuestas no volvían. Fallaba también con IPs, así que no era un problema de DNS | `ip route 10.4.0.0 255.255.0.0 172.16.2.2` |
| 2 | La ruta añadida no tenía efecto | La primera vez se escribió con máscara `255.255.255.0`. Eso crea la ruta 10.4.0.0/24, que **no incluye** 10.4.20.0/24 | Se corrigió la máscara a `255.255.0.0` (/16) |
| 3 | El cliente físico daba `Network is unreachable` fuera de su subred | `ip route` sin `default via`; `nmcli` con `ipv4.gateway --`. Llegaba a su subred, así que el problema no estaba ni en la IP ni en el switch, sino en la puerta de enlace | `nmcli con mod … ipv4.gateway 10.4.20.1` |
| 4 | El cliente físico no resolvía nombres | `resolvectl status` con `Current Scopes: none` y `ipv4.dns --`. Al tener IP estática, no recibe la opción 006 del DHCP | `nmcli con mod … ipv4.dns 10.4.20.10` |
| 5 | `ping 8.8.8.8` sin respuesta, también desde el router | `nslookup` sí resuelve nombres externos y `ping 10.2.1.254` responde. El bloqueo es de ICMP por encima de la red del aula | Ninguna por nuestra parte: es una política de la red del centro |

---

## Conclusiones

- Para salir a Internet hacen falta **los dos sentidos del routing**. El switch ya enviaba el tráfico al router, pero faltaba la ruta de vuelta en el router. Una sola ruta resumida (10.4.0.0/16) cubre todas las VLANs del grupo.
- La máscara de una ruta estática decide qué redes abarca. Un /24 en lugar de un /16 deja fuera justo la red que se quería alcanzar.
- El **Windows Server** pasa a ser el servidor **DHCP y DNS** de la red: entrega a los clientes la puerta de enlace y su propia IP como DNS, resuelve la zona interna `bilbao.local` y reenvía el resto a 8.8.8.8.
- Los equipos con **IP estática** no reciben nada del DHCP. Su puerta de enlace y su DNS hay que configurarlos a mano y comprobarlos.
- Diagnosticar por capas permite separar los fallos de conectividad de los de resolución de nombres, y también separar los problemas propios de las políticas de la red del centro, como el filtrado de ICMP o el SafeSearch forzado en el DNS.
