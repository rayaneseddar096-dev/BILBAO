# Pràctica 6 — Desplegament del servei DNS i rèplica de zones

**Projecte Intermodular · CFGS ASIX · IES Enric Soler i Godes · Curs 2026-2027**
**Grup:** Bilbao
**Data de lliurament:** __/__/2026
**Repositori:** _(enllaç al commit «Pràctica 6. DESPLEGAMENT DEL SERVEI DNS I RÈPLICA DE ZONES»)_

> ⚠️ **Antes de entregar:** completar la tabla conjunta (3.3) con los datos de los otros grupos, poner la fecha y añadir las capturas en `img/`.

---

## Índice

1. [Objetivo](#objetivo)
2. [Direccionamiento y esquema DNS](#direccionamiento-y-esquema-dns)
3. [Tarea 1. Instalación del primario y delegación de la zona](#tarea-1-instalación-del-primario-y-delegación-de-la-zona)
4. [Tarea 2. Publicación de los registros de la sede](#tarea-2-publicación-de-los-registros-de-la-sede)
5. [Tarea 3. Transferencia al secundario común y verificación](#tarea-3-transferencia-al-secundario-común-y-verificación)
6. [Diagnóstico y resolución de incidencias](#diagnóstico-y-resolución-de-incidencias)
7. [Conclusiones](#conclusiones)

---

## Objetivo

Desplegar un DNS **autoritativo BIND 9** para la zona `bilbao.pi.com` en el Ubuntu Server de la sede, delegarla desde la zona padre `pi.com` y replicarla al **secundario común de Oviedo**, que mantiene copia de las cuatro zonas (`valencia`, `madrid`, `sevilla`, `bilbao`) y puede responder por ellas si cae el primario.

---

## Direccionamiento y esquema DNS

### Direccionamiento

| Rol | Equipo | Nombre DNS | IP |
|---|---|---|---|
| Primario autoritativo | Ubuntu-ServerVM (VM 100) | `ns1.bilbao.pi.com` | **10.4.20.20** |
| Secundario común | SRV-OVI (Seu Oviedo, 192.168.1.0/24) | `ns2.bilbao.pi.com` | **192.168.1.100** |
| Zona padre `pi.com` | Windows Server 2025 (VM 101) | `winserver.bilbao.pi.com` | **10.4.20.10** |
| Resolutor de pruebas | Windows Server 2025 (VM 101) | `winserver.bilbao.pi.com` | 10.4.20.10 |
| Cliente de pruebas 1 | Cliente físico Linux Mint | `cliente.bilbao.pi.com` | 10.4.20.3 |
| Cliente de pruebas 2 | LinuxMint VM (DHCP) | — | 10.4.20.2x |

El Windows Server sigue dando **DHCP** (opción 006 = 10.4.20.10) y actúa como resolutor recursivo de los clientes. El BIND de Bilbao es **solo autoritativo** (`recursion no`).

### Esquema

```mermaid
flowchart TB
    PADRE["Zona padre pi.com<br/>Windows Server 10.4.20.10<br/>delegación: bilbao NS ns1 / ns2 + glue A"]
    subgraph BIL["Sede Bilbao – VLAN 420 – 10.4.20.0/24"]
        NS1["ns1.bilbao.pi.com<br/>Ubuntu-ServerVM 10.4.20.20<br/>BIND 9 PRIMARIO (master)"]
        RES["Resolutor de pruebas<br/>Windows Server 10.4.20.10<br/>DNS recursivo + DHCP"]
        CLI["Clientes<br/>Linux Mint 10.4.20.3 / VM DHCP"]
    end
    NS2["ns2.bilbao.pi.com<br/>Secundario común Oviedo 192.168.1.100<br/>slave de valencia, madrid, sevilla, bilbao"]

    CLI -- "1. consulta" --> RES
    RES -- "2. ¿bilbao.pi.com?" --> PADRE
    PADRE -- "3. referral NS + glue" --> RES
    RES -- "4. consulta autoritativa" --> NS1
    RES -. "4b. si ns1 cae" .-> NS2
    NS1 == "NOTIFY + AXFR/IXFR (TCP 53)" ==> NS2
```

---

## Tarea 1. Instalación del primario y delegación de la zona

### 1.1 Instalación de BIND 9

En el Ubuntu-ServerVM (10.4.20.20):

```bash
sudo apt update
sudo apt install -y bind9 bind9utils bind9-doc dnsutils
named -v                          # versión de BIND
sudo mkdir -p /etc/bind/zones
# si ufw está activo
sudo ufw allow 53/udp && sudo ufw allow 53/tcp
```

### 1.2 Opciones del servidor — `/etc/bind/named.conf.options`

```conf
acl "secundario_oviedo" { 192.168.1.100; };

options {
    directory "/var/cache/bind";
    listen-on    { 127.0.0.1; 10.4.20.20; };
    listen-on-v6 { none; };
    recursion no;              // solo autoritativo
    allow-query { any; };
    allow-transfer { none; };  // nadie por defecto
    notify yes;
    dnssec-validation auto;
};
```

![named.conf.options en el Ubuntu-ServerVM](img/t1_named_conf_options.jpg)

### 1.3 Declaración de la zona — `/etc/bind/named.conf.local`

```conf
zone "bilbao.pi.com" {
    type master;
    file "/etc/bind/zones/db.bilbao.pi.com";
    allow-transfer { secundario_oviedo; };
    also-notify    { 192.168.1.100; };
};
```

> En la primera versión el `file` apuntaba a `/etc/bind/db.bilbao.pi.com`, ruta donde no estaba el fichero (ver incidencia 2). Se corrigió a `/etc/bind/zones/db.bilbao.pi.com`.

![named.conf.local con la ruta inicial errónea](img/t1_named_conf_local_ruta_erronea.jpg)

### 1.4 Fichero de zona — `/etc/bind/zones/db.bilbao.pi.com`

```dns
$TTL 3600
@   IN  SOA ns1.bilbao.pi.com. admin.bilbao.pi.com. (
        2026121101 ; serial
        3600       ; refresh
        600        ; retry
        604800     ; expire
        300 )      ; negative TTL

@           IN  NS      ns1.bilbao.pi.com.
@           IN  NS      ns2.bilbao.pi.com.
@           IN  MX  10  mail.bilbao.pi.com.

ns1         IN  A       10.4.20.20
ns2         IN  A       192.168.1.100
switch      IN  A       10.4.20.1
proxmox     IN  A       10.4.20.2
cliente     IN  A       10.4.20.3
winserver   IN  A       10.4.20.10
mail        IN  A       10.4.10.99
prueba      IN  A       10.4.20.50
intranet    IN  CNAME   ns1.bilbao.pi.com.
```

![Fichero de zona db.bilbao.pi.com](img/t1_fichero_zona.jpg)

| Campo SOA | Valor | Motivo |
|---|---|---|
| MNAME | `ns1.bilbao.pi.com.` | Primario de la zona |
| RNAME | `admin.bilbao.pi.com.` | Correo del responsable (`admin@bilbao.pi.com`) |
| Serial | `2026121101` | Formato AAAAMMDDnn; se sube en cada cambio |
| Refresh / Retry | 1 h / 10 min | Cada cuánto el secundario comprueba el serial |
| Expire | 7 días | Tiempo que el secundario sigue sirviendo sin contactar con el primario |

> El secundario se llama `ns2.bilbao.pi.com` (dentro de la propia zona) para que su registro A viaje como *glue* en la delegación y no dependa de otra zona.

### 1.5 Validación y arranque

```bash
sudo named-checkconf
sudo named-checkzone bilbao.pi.com /etc/bind/zones/db.bilbao.pi.com
sudo systemctl restart named && sudo systemctl enable named
systemctl status named --no-pager
sudo ss -tulpn | grep :53
dig @10.4.20.20 bilbao.pi.com SOA
```

Resultado esperado de `named-checkzone`: `zone bilbao.pi.com/IN: loaded serial 2026121101` → `OK`.

![Servicio named activo](img/t1_bind_status.jpg)

En el log de esta primera arrancada se ven los intentos fallidos de resolver los servidores raíz (`FORMERR`, `resolver priming query complete: failure`): la recursión aún estaba activa (incidencia 3).

![named-checkzone OK, pero SERVFAIL al consultar](img/t1_checkzone_servfail.jpg)

El fichero es correcto (`loaded serial 2026121101` / `OK`), pero la primera consulta devolvió `SERVFAIL`: BIND no cargaba la zona porque `named.conf.local` apuntaba a otra ruta (incidencia 2). Tras corregirla, `rndc zonestatus` muestra la zona cargada (serial 2026121101) y `nslookup winserver.bilbao.pi.com 10.4.20.20` devuelve 10.4.20.10:

![Corrección de la ruta y zona cargada](img/t1_correccion_ruta_zona.jpg)

### 1.6 Delegación desde la zona padre `pi.com`

En el servidor de `pi.com` se añaden los registros de delegación y de *glue*:

```dns
; dentro de la zona pi.com
bilbao          IN  NS  ns1.bilbao.pi.com.
bilbao          IN  NS  ns2.bilbao.pi.com.
ns1.bilbao      IN  A   10.4.20.20      ; glue
ns2.bilbao      IN  A   192.168.1.100       ; glue
```

La zona padre `pi.com` se creó en el **Windows Server** (10.4.20.10), que también es el resolutor de los clientes:

1. *Administrador DNS → Zonas de búsqueda directa → Zona nueva* → Principal → `pi.com` → sin actualizaciones dinámicas.
2. *Clic derecho en `pi.com` → Nueva delegación…* → dominio delegado `bilbao` → `ns1.bilbao.pi.com` (10.4.20.20) y `ns2.bilbao.pi.com` (192.168.1.100), introduciendo las IPs a mano.
3. `Clear-DnsServerCache -Force` en PowerShell.

Resultado: dentro de `pi.com` aparece la carpeta delegada `bilbao` con los dos NS y sus registros A (glue).

![Zona padre pi.com en Windows Server](img/t1_zona_padre_windows.jpg)

![Delegación de bilbao con ns1 y ns2](img/t1_delegacion_windows.jpg)

### 1.7 Comprobación de la delegación

**Consulta al padre** (sin recursión, para ver el *referral*):

```bash
dig @10.4.20.10 bilbao.pi.com NS +norec
```

Se espera: sin flag `aa` (el padre no es autoritativo para la zona hija), los dos NS de `bilbao.pi.com` y en **ADDITIONAL** los A de `ns1` y `ns2` (glue).

**Resolución final desde el cliente** (a través del resolutor 10.4.20.10):

```bash
resolvectl status | grep "Current DNS"     # → 10.4.20.10
nslookup intranet.bilbao.pi.com
dig intranet.bilbao.pi.com +trace          # opcional: camino raíz → pi.com → bilbao
```

| Prueba | Cliente | Servidor consultado | Esperado | Obtenido |
|---|---|---|---|---|
| NS de `bilbao.pi.com` en el padre | Cliente físico | 10.4.20.10 | Referral ns1/ns2 + glue | ✔ ns1 / ns2 + glue, sin `aa` |
| `intranet.bilbao.pi.com` | Cliente físico | 10.4.20.10 (resolutor) | CNAME ns1 → 10.4.20.20 | ✔ 10.4.20.20 |

![Consulta al padre y resolución desde el cliente](img/t1_consulta_padre_y_cliente.jpg)

El padre (10.4.20.10) devuelve los NS `ns1`/`ns2` con su glue (10.4.20.20 y 192.168.1.100) y sin flag `aa`. Desde el cliente físico, `nslookup intranet.bilbao.pi.com` (vía systemd-resolved → 10.4.20.10) resuelve a 10.4.20.20 con respuesta no autoritativa, es decir, a través de la delegación.

---

## Tarea 2. Publicación de los registros de la sede

Registros creados (ver fichero de zona en 1.4). Comprobación desde el **cliente físico** (`pc2-2nfpb`, 10.4.20.3), preguntando directamente al primario:

```bash
dig @10.4.20.20 winserver.bilbao.pi.com A
dig @10.4.20.20 proxmox.bilbao.pi.com A
dig @10.4.20.20 cliente.bilbao.pi.com A
dig @10.4.20.20 intranet.bilbao.pi.com CNAME
dig @10.4.20.20 bilbao.pi.com MX
nslookup winserver.bilbao.pi.com 10.4.20.20
nslookup -type=MX bilbao.pi.com 10.4.20.20
nslookup intranet.bilbao.pi.com 10.4.20.20
```

> En `dig` el servidor sale en la línea `;; SERVER: 10.4.20.20#53`; en `nslookup`, en `Server:` al principio.

| Nombre consultado | Tipo | Valor esperado | Valor obtenido | Herramienta | Servidor |
|---|---|---|---|---|---|
| `ns1.bilbao.pi.com` | A | 10.4.20.20 | ✔ 10.4.20.20 (`aa`) | dig | 10.4.20.20 |
| `winserver.bilbao.pi.com` | A | 10.4.20.10 | ✔ 10.4.20.10 (`aa`) | dig / nslookup | 10.4.20.20 |
| `proxmox.bilbao.pi.com` | A | 10.4.20.2 | ✔ 10.4.20.2 (`aa`) | dig | 10.4.20.20 |
| `cliente.bilbao.pi.com` | A | 10.4.20.3 | ✔ 10.4.20.3 (`aa`) | dig | 10.4.20.20 |
| `switch.bilbao.pi.com` | A | 10.4.20.1 | ✔ 10.4.20.1 (`aa`) | dig | 10.4.20.20 |
| `intranet.bilbao.pi.com` | CNAME | ns1.bilbao.pi.com. → 10.4.20.20 | ✔ ns1.bilbao.pi.com. → 10.4.20.20 (`aa`) | dig / nslookup | 10.4.20.20 |
| `bilbao.pi.com` | MX | 10 mail.bilbao.pi.com. | ✔ 10 mail.bilbao.pi.com. (`aa`) | dig / nslookup | 10.4.20.20 |
| `mail.bilbao.pi.com` | A | 10.4.10.99 | ✔ 10.4.10.99 (`aa`) | dig | 10.4.20.20 |

![nslookup de A, CNAME y MX contra ns1](img/t2_nslookup_registros.jpg)

![dig de todos los registros desde el cliente físico](img/t2_dig_registros.jpg)

Desde el cliente físico (`pc2-2nfpb`, 10.4.20.3) todas las consultas a 10.4.20.20 devuelven el valor esperado con flag `aa`.

---

## Tarea 3. Transferencia al secundario común y verificación

### 3.1 Preparación de la transferencia

**Restricción:** en el primario solo la ACL `secundario_oviedo` puede hacer AXFR (`allow-transfer`), y el resto está denegado por defecto en `options`.

**Alta en Oviedo:** se pasa al responsable de Oviedo nuestra zona y la IP del primario. Su `named.conf.local` queda con las cuatro zonas:

```conf
zone "valencia.pi.com" { type slave; masters { IP_NS1_VALENCIA; }; file "/var/cache/bind/db.valencia.pi.com"; };
zone "madrid.pi.com"   { type slave; masters { IP_NS1_MADRID;   }; file "/var/cache/bind/db.madrid.pi.com";   };
zone "sevilla.pi.com"  { type slave; masters { IP_NS1_SEVILLA;  }; file "/var/cache/bind/db.sevilla.pi.com";  };
zone "bilbao.pi.com"   { type slave; masters { 10.4.20.20;      }; file "/var/cache/bind/db.bilbao.pi.com";   };
```

**Routing hasta Oviedo.** Oviedo no cuelga del router de Internet sino del router de la seu (172.16.3.1 ↔ 192.168.1.1). Hacen falta las dos rutas:

```cisco
! SW-BIL-3560 (ida)
ip route 192.168.1.0 255.255.255.0 172.16.3.1
! Router de Oviedo (vuelta)
ip route 10.4.0.0 255.255.0.0 172.16.3.2
```

Comprobar antes con `show ip route | include 192.168` en el switch: puede que ya esté puesta por el profesor.

**Conectividad entre servidores y prueba de la restricción:**

```bash
# desde ns1 (10.4.20.20)
ping -c 3 192.168.1.100
nc -zv 192.168.1.100 53                     # TCP 53 abierto (AXFR va por TCP)

# desde Oviedo → debe funcionar
dig @10.4.20.20 bilbao.pi.com AXFR

# desde el cliente físico → debe fallar
dig @10.4.20.20 bilbao.pi.com AXFR      # → "; Transfer failed."
```

En el log del primario aparece la denegación:

```bash
sudo journalctl -u named | grep -i "transfer"
# ... client @... 10.4.20.3#xxxxx (bilbao.pi.com): zone transfer 'bilbao.pi.com/AXFR/IN' denied
```

| Prueba | Origen | Esperado | Obtenido |
|---|---|---|---|
| ping ns1 → Oviedo | 10.4.20.20 | 0 % pérdida | ✔ |
| TCP 53 ns1 → Oviedo | 10.4.20.20 | `succeeded` | ✔ |
| Transferencia a Oviedo | 192.168.1.100 | Zona copiada | ✔ Oviedo sirve la zona con `aa` (ver 3.2) |
| AXFR desde cliente | 10.4.20.3 | `Transfer failed` | ✔ |

![Zona esclava bilbao.pi.com en Oviedo](img/t3_oviedo_named_conf_local.jpg)

![Ping de ns1 a Oviedo](img/t3_ping_oviedo.jpg)

![TCP 53 abierto hacia Oviedo](img/t3_nc_tcp53.jpg)

![Oviedo consulta al primario](img/t3_oviedo_consulta_primario.jpg)

![AXFR denegado desde el cliente físico](img/t3_axfr_denegado.jpg)

![Log de BIND con la transferencia denegada a 10.4.20.3](img/t3_log_denied.jpg)

### 3.2 Copia y actualización

**Estado inicial** — SOA en los dos servidores:

```bash
dig @10.4.20.20 bilbao.pi.com SOA +short
dig @192.168.1.100  bilbao.pi.com SOA          # mirar flags: debe incluir "aa"
dig @192.168.1.100  prueba.bilbao.pi.com A +short
```

**Cambio en el primario:** `prueba` pasa de 10.4.20.50 a **10.4.20.51** y el serial de `2026121101` a **`2026121102`**:

```bash
sudo nano /etc/bind/zones/db.bilbao.pi.com
sudo named-checkzone bilbao.pi.com /etc/bind/zones/db.bilbao.pi.com
sudo rndc reload bilbao.pi.com
sudo journalctl -u named -n 20 | grep -i notify   # "sending notifies (serial 2026121102)"
```

En Oviedo: `journalctl -u named | grep bilbao` → `transfer of 'bilbao.pi.com/IN' from 10.4.20.20#53: Transfer completed`.

**Estado final:**

```bash
dig @10.4.20.20 bilbao.pi.com SOA +short
dig @192.168.1.100  bilbao.pi.com SOA +short
dig @192.168.1.100  prueba.bilbao.pi.com A     # → 10.4.20.51 con flag aa
```

| Momento | Servidor | Serial | `prueba.bilbao.pi.com` | Flag `aa` |
|---|---|---|---|---|
| Antes | Primario 10.4.20.20 | 2026121101 | 10.4.20.50 | ✔ |
| Antes | Secundario 192.168.1.100 | 2026121101 | 10.4.20.50 | ✔ |
| Después | Primario 10.4.20.20 | 2026121102 | 10.4.20.51 | ✔ |
| Después | Secundario 192.168.1.100 | 2026121102 | 10.4.20.51 | ✔ |

**Antes:**

![SOA en Oviedo antes del cambio (2026121101, aa)](img/t3_soa_secundario_antes.jpg)

![prueba = 10.4.20.50 en Oviedo](img/t3_prueba_antes.jpg)

**Cambio en el primario:**

![Zona con prueba 10.4.20.51 y serial 2026121102](img/t3_zona_modificada.jpg)

![named-checkzone con el serial nuevo](img/t3_checkzone_serial_nuevo.jpg)

![rndc reload](img/t3_rndc_reload.jpg)

**Después:**

![Oviedo con serial 2026121102 y prueba 10.4.20.51 (aa)](img/t3_secundario_despues.jpg)

![Mismo serial en primario y secundario](img/t3_soa_despues_ambos.jpg)

### 3.3 Disponibilidad de las cuatro zonas

**Tabla conjunta** — consultas directas al secundario:

```bash
for z in valencia madrid sevilla bilbao; do
  echo "== $z.pi.com"; dig @192.168.1.100 $z.pi.com SOA +short
  dig @192.168.1.100 ns1.$z.pi.com A +short
done
```

| Zona | Serie al primari | Serie al secundari | Registre comprovat i resultat |
|---|---|---|---|
| valencia.pi.com | ⬜ | ⬜ (sin respuesta el 11/12) | ⬜ |
| madrid.pi.com | ⬜ | ⬜ (sin respuesta el 11/12) | ⬜ |
| sevilla.pi.com | ⬜ | ⬜ (sin respuesta el 11/12) | ⬜ |
| bilbao.pi.com | 2026121102 | 2026121102 | `prueba` A → 10.4.20.51 (aa) ✔ |

![Consulta de las cuatro zonas al secundario](img/t3_tabla_conjunta.jpg)

El 11/12 Oviedo solo tenía dada de alta `bilbao.pi.com`; las otras tres zonas se completan cuando sus grupos las repliquen.

**Parada del primario de Bilbao** (en la ventana de pruebas acordada):

```bash
# en ns1
sudo systemctl stop named

# desde el cliente físico
dig @10.4.20.20 intranet.bilbao.pi.com      # → connection refused / timed out
dig @192.168.1.100  intranet.bilbao.pi.com      # → respuesta con flag aa
nslookup winserver.bilbao.pi.com            # vía resolutor: sigue resolviendo usando ns2

# restablecer
sudo systemctl start named
systemctl is-active named                   # → active
dig @10.4.20.20 bilbao.pi.com SOA +short    # → 2026121102
```

| Prueba | Servidor | Esperado | Obtenido |
|---|---|---|---|
| Primario parado | 10.4.20.20 | Sin respuesta | ✔ sin respuesta |
| Secundario con primario parado | 192.168.1.100 | Respuesta `aa` | ✔ `intranet` → CNAME ns1 → 10.4.20.20, `aa` |
| Resolución vía resolutor | 10.4.20.10 | Resuelve (por ns2) | ✔ |
| Primario restablecido | 10.4.20.20 | `active`, serial 2026121102 | ✔ |

![Primario parado: connection refused](img/t3_primario_parado.jpg)

![Oviedo responde con aa con el primario parado](img/t3_secundario_aa.jpg)

![Primario restablecido: active y serial 2026121102](img/t3_primario_restablecido.jpg)

---

## Diagnóstico y resolución de incidencias

| # | Síntoma | Diagnóstico | Solución |
|---|---|---|---|
| 1 | `apt update` y `dig google.com` con `SERVFAIL` en el Ubuntu-ServerVM, aunque había ping a los hosts | `resolvectl status` → DNS **10.4.20.40**, el antiguo servidor rogue de la P4. `dig @10.4.20.10 google.com` sí resolvía | DNS cambiado a **10.4.20.10** en netplan y `netplan apply` |
| 2 | `nslookup winserver.bilbao.pi.com 10.4.20.20` → `SERVFAIL` aunque `named-checkzone` daba OK | `rndc zonestatus` → *zone not loaded*; log: `loading from master file /etc/bind/db.bilbao.pi.com failed: file not found`. El `file` de `named.conf.local` no apuntaba a `/etc/bind/zones/` | Ruta corregida a `/etc/bind/zones/db.bilbao.pi.com` y `systemctl restart named` |
| 3 | El log de `named` mostraba errores al consultar los servidores raíz | La recursión seguía activa; el centro filtra esas consultas | `recursion no;` en `named.conf.options` (servidor solo autoritativo) |
| 4 | Al crear la delegación en Windows: *No se pueden encontrar las direcciones IP para este servidor* | Se pulsó *Resolver* sobre `ns1.bilbao.pi.com`, que aún no era resoluble porque la delegación no existía | Se ignoró el aviso y se introdujeron las IPs de los NS a mano |

- **ns1 no llega a 192.168.1.100:** falta la ruta 192.168.1.0/24 en el switch o la de vuelta 10.4.0.0/16 en el router de Oviedo (mismo fallo que en la P5).

Incidencias típicas a vigilar:

- **El secundario no actualiza:** se olvidó subir el serial. Sin serial nuevo, Oviedo no transfiere.
- **`Transfer failed` también en Oviedo:** la IP de la ACL no coincide con la IP real de origen, o el TCP 53 está filtrado.
- **`SERVFAIL` desde el cliente:** falta el *glue* en `pi.com` o el resolutor tiene la respuesta negativa en caché (`Clear-DnsServerCache` en Windows).
- **`named` no arranca:** falta un `;` o un punto final en un FQDN → `named-checkconf` / `named-checkzone`.

---

## Conclusiones

- `bilbao.pi.com` queda servida por un **primario BIND 9 autoritativo** y localizable desde cualquier cliente gracias a la **delegación con glue** en `pi.com`.
- El **serial del SOA** controla la réplica: solo cuando sube, el secundario pide la zona nueva (NOTIFY + transferencia).
- Limitar `allow-transfer` al secundario evita que cualquiera descargue el mapa completo de la red.
- Con el primario parado, Oviedo sigue respondiendo con autoridad: el servicio DNS de la sede queda en **alta disponibilidad**.
