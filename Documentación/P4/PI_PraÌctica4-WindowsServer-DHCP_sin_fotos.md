# Pràctica 4 — Desplegament de serveis amb Windows Server 2025

**Projecte Intermodular · CFGS ASIX · IES Enric Soler i Godes · Curs 2026-2027**
**Grup:** Bilbao
**Data de lliurament:** _(pendent)_
**Repositori:** _(enllaç al commit «Pràctica 4»)_

---

## Índice

1. [Planificación de la infraestructura](#tarea-1-planificación-de-la-infraestructura)
2. [Instalación de Windows Server 2025](#tarea-2-instalación-de-windows-server-2025)
3. [Configuración del almacenamiento](#tarea-3-configuración-del-almacenamiento)
4. [Configuración TCP/IP del servidor](#tarea-4-configuración-tcpip-del-servidor)
5. [Servicio DHCP en Windows Server](#tarea-5-instalación-y-configuración-del-servicio-dhcp)
6. [DHCP fraudulento y protección con DHCP Snooping](#tarea-6-dhcp-fraudulento-rogue-y-protección-con-dhcp-snooping)
7. [Conclusiones](#conclusiones)

---

## Tarea 1. Planificación de la infraestructura

### 1.1 Recursos hardware de la máquina virtual

El servidor se despliega como la **VM 101** en el nodo Proxmox **Bilbao** (Proxmox VE 8.4.0, accesible por web en `https://10.4.20.2:8006`).

| Componente | Requisito del enunciado | Configuración aplicada | ✔ |
|---|---|---|---|
| Sistema operativo | Windows Server 2025 | Windows Server 2025 | ✔ |
| Firmware | UEFI | **OVMF (UEFI)** + disco EFI (pre-enrolled keys) + TPM v2.0 | ✔ |
| Máquina | — | `pc-q35-9.2+pve1` | — |
| Disco 0 | 60 GB (sistema) | `ide0` – 60 GB (`vm-101-disk-1`) | ✔ |
| Disco 1 | 50 GB (datos) | `ide1` – 50 GB (`vm-101-disk-2`) | ✔ |
| Disco 2 | 50 GB (datos) | `ide3` – 50 GB (`vm-101-disk-3`) | ✔ |
| Disco 3 | 20 GB (copias) | `sata0` – 20 GB (`vm-101-disk-4`) | ✔ |
| Memoria RAM | ≥ 8 GB | 8,00 GiB | ✔ |
| Procesadores | 2 vCPU | 2 (1 socket, 2 cores) `x86-64-v2-AES` | ✔ |
| Adaptador de red | Red interna o puente | e1000 (Intel PRO/1000 MT), bridge `vmbr0`, MAC actual `BC:24:11:61:C8:AA` | ✔ |
| Nombre del servidor | WS2025-ASIXXX | `WIN-UFLULHKTOHM` (asignado en la instalación) | — |

> 📷 *Captura: Hardware de la VM 101 en Proxmox* (ver PDF adjunto)

> Nota: después de esta captura se sustituyó la tarjeta de red de la VM. Por eso la MAC que se ve aquí (`BC:24:11:A0:3C:3A`) no coincide con la actual (`BC:24:11:61:C8:AA`, ver `ipconfig /all` en la Tarea 4). El modelo (e1000) y el bridge (`vmbr0`) no cambian.

**Justificación de las decisiones:**
- **UEFI (OVMF) + TPM 2.0:** Windows Server 2025 está pensado para arranque UEFI con tabla GPT, lo que permite Secure Boot y discos de más de 2 TB.
- **Controladora y buses IDE/SATA:** Windows no trae los drivers VirtIO de serie. Con IDE/SATA y una tarjeta e1000 el instalador detecta los discos y la red sin cargar controladores adicionales.
- **Disco de copias separado (20 GB):** las copias de seguridad no comparten disco con los datos que protegen.

### 1.2 Esquema de discos y volúmenes

| Disco en Windows | Disco en Proxmox | Tamaño | Volumen | Etiqueta | Finalidad |
|---|---|---|---|---|---|
| Disco 1 | `ide0` | 60 GB | **C:** | — | Sistema operativo (+ particiones EFI y de recuperación) |
| Disco 3 | `ide1` / `ide3` | 50 GB | **D:** | Recursos compartits corporatius | Carpetas compartidas de la empresa |
| Disco 2 | `ide1` / `ide3` | 50 GB | **E:** | Dades Departamentals | Datos de cada departamento |
| Disco 0 | `sata0` | 20 GB | **F:** | Copia de Seguridad | Copias de seguridad |

> Windows numera los discos según el orden en que los detecta, y no coincide con el de Proxmox. El disco SATA de 20 GB aparece como **Disco 0** y el de sistema como **Disco 1**.

```
 Disco 1 (60 GB, GPT)   [EFI 200 MB][MSR][      C:  Sistema 59 GB      ][Recup. 799 MB]
 Disco 3 (50 GB, GPT)   [              D:  Recursos compartits corporatius          ]
 Disco 2 (50 GB, GPT)   [              E:  Dades Departamentals                      ]
 Disco 0 (20 GB, GPT)   [              F:  Copia de Seguridad                        ]
```

### 1.3 Esquema de red

Red del grupo Bilbao: **10.4.20.0/24**, VLAN **420 (TIC_BILBAO)** en el switch Cisco del aula.

```mermaid
flowchart TB
    SW["Switch Cisco<br/>Gateway 10.4.20.1<br/>VLAN 420 TIC_BILBAO"]

    subgraph PVE["Host Proxmox 'Bilbao' – 10.4.20.2 (vmbr0 / enp1s0f0)"]
        WS["VM 101 – Windows Server 2025<br/>DHCP LEGÍTIMO<br/>10.4.20.10"]
        UBVM["VM 100 – Ubuntu-ServerVM<br/>10.4.20.20"]
        MINT["VM LinuxMint<br/>cliente virtual (DHCP)"]
    end

    ROGUE["Ubuntu Server físico 'bilbao-asix'<br/>DHCP FRAUDULENTO<br/>10.4.20.40 (enp0s7)"]
    CLI["Cliente físico Linux Mint<br/>(acceso web a Proxmox)"]

    SW ---|"Gi0/38 – TRUSTED"| PVE
    SW ---|"Gi0/33 – untrusted"| ROGUE
    SW ---|"Gi0/37 – untrusted"| CLI
```

> 📷 *Captura: Configuración de red del host Proxmox* (ver PDF adjunto)

**Plan de direccionamiento**

| Equipo | Tipo | IP | Puerto switch | Observaciones |
|---|---|---|---|---|
| Switch Cisco / gateway | Físico | 10.4.20.1 | — | Puerta de enlace de la red |
| Host Proxmox «Bilbao» | Físico | 10.4.20.2/24 | Gi0/38 | Bridge `vmbr0` sobre `enp1s0f0` |
| Cliente Linux Mint (`pc2-2nfpb`) | Físico | 10.4.20.3 (fija) / 10.4.20.25 (reserva DHCP) | Gi0/37 | MAC `78:24:af:3d:ce:07` |
| Ubuntu Server «bilbao-asix» | Físico | 10.4.20.40/24 | Gi0/33 | Servidor DHCP fraudulento |
| Ubuntu-ServerVM (VM 100) | Virtual | 10.4.20.20/24 | (vía Proxmox) | IP estática (netplan) |
| LinuxMint (VM) | Virtual | Dinámica (DHCP) | (vía Proxmox) | Cliente virtual de pruebas |
| **WIN-UFLULHKTOHM (VM 101)** | Virtual | **10.4.20.10/24** | (vía Proxmox) | Servidor DHCP legítimo, IP estática fuera del ámbito |
| Ámbito DHCP Windows | — | 10.4.20.20 – 10.4.20.40 | — | Exclusiones .20 y .40 |
| Ámbito DHCP fraudulento | — | 10.4.20.220 – 10.4.20.230 | — | Gateway/DNS falsos 10.4.20.99 |

> **Solapamiento de IPs:** el ámbito .20–.40 contiene dos IPs fijas (.20 Ubuntu VM y .40 Ubuntu rogue). Se resuelve **excluyéndolas del ámbito** (Tarea 5). El Windows Server usa la **10.4.20.10**, fuera del ámbito.

### 1.4 Nombre del servidor

**Nombre previsto:** `WS2025-BILBAO`

Sigue la nomenclatura del enunciado (`WS2025-ASIXXX`), adaptada a nuestro grupo, **asix_bilbao**:
- `WS2025` indica el sistema operativo (Windows Server 2025).
- `BILBAO` identifica a qué grupo y sede pertenece, para no confundirlo con los servidores de los otros grupos del aula.
- No se puede usar `WS2025-ASIX_BILBAO`: Windows limita el nombre del equipo a **15 caracteres** (límite NetBIOS) y no admite el guion bajo `_`.

El servidor trabaja en **grupo de trabajo** (sin dominio).

En esta fase el servidor mantiene el nombre que le asignó la instalación, **`WIN-UFLULHKTOHM`**, que es el que aparece en las capturas. `WS2025-BILBAO` es el nombre previsto para cuando se renombre.

---

## Tarea 2. Instalación de Windows Server 2025

### 2.1 Arranque UEFI
La VM se creó con **BIOS OVMF (UEFI)**, disco EFI con claves de Secure Boot precargadas (*pre-enrolled-keys*) y estado TPM v2.0 (ver la captura de hardware de la Tarea 1.1). Desde Windows se confirma en *Información del sistema* (apartado 2.4): **Modo de BIOS: UEFI** y **Estado de arranque seguro: Activada**.

### 2.2 Particiones creadas durante la instalación
Al instalar en modo UEFI sobre un disco vacío, el instalador inicializa el disco con **GPT** y crea automáticamente las particiones del sistema:

| Partición | Tamaño | Función |
|---|---|---|
| Partición de sistema EFI | 200 MB | Cargador de arranque UEFI (FAT32) |
| MSR (Microsoft Reserved) | 16 MB | Reservada por Windows. *Administración de discos* no la muestra |
| C: | 59,01 GB | Sistema operativo (NTFS): arranque, archivo de paginación y volcado |
| Partición de recuperación | 799 MB | Entorno de recuperación de Windows (WinRE) |

> 📷 *Captura: Administración de discos: particiones del sistema y volúmenes de datos* (ver PDF adjunto)

### 2.3 Configuración inicial
Durante la instalación se eligió la edición con **Experiencia de escritorio** y se definió la contraseña de la cuenta **Administrador**.

Pantalla de bloqueo y pantalla de inicio de sesión de la cuenta **Administrador** (se accede con el botón Ctrl+Alt+Supr de noVNC):

> 📷 *Captura: Pantalla de bloqueo* (ver PDF adjunto)

> 📷 *Captura: Inicio de sesión del Administrador* (ver PDF adjunto)

### 2.4 Información del sistema
*Información del sistema* (`msinfo32`):

| Elemento | Valor |
|---|---|
| Sistema operativo | Microsoft Windows Server 2025 Standard Evaluation |
| Versión | 10.0.26100 (compilación 26100) |
| Nombre del sistema | WIN-UFLULHKTOHM |
| Fabricante / modelo | QEMU · Standard PC (Q35 + ICH9, 2009) |
| Procesador | QEMU Virtual CPU 2.5+, 2400 MHz, 2 procesadores |
| BIOS | Proxmox distribution of EDK II 4.2025.02-3 |
| **Modo de BIOS** | **UEFI** |
| **Arranque seguro** | **Activado** |
| Usuario | WIN-UFLULHKTOHM\Administrador |

> 📷 *Captura: Información del sistema* (ver PDF adjunto)

---

## Tarea 3. Configuración del almacenamiento

Los tres discos secundarios se inicializaron con **GPT** desde *Administración de discos* (`diskmgmt.msc`). En cada uno se creó un **volumen simple NTFS** que ocupa todo el disco, con su letra y su etiqueta.

| Volumen | Disco (Windows) | Capacidad | Sistema de archivos | Etiqueta | Estado |
|---|---|---|---|---|---|
| C: | Disco 1 | 59,01 GB | NTFS | — | Correcto (Arranque, Archivo de paginación, Volcado) |
| D: | Disco 3 | 49,98 GB | NTFS | Recursos compartits corporatius | Correcto (Partición de datos básicos) |
| E: | Disco 2 | 49,98 GB | NTFS | Dades Departamentals | Correcto (Partición de datos básicos) |
| F: | Disco 0 | 19,98 GB | NTFS | Copia de Seguridad | Correcto (Partición de datos básicos) |

Los cuatro discos aparecen como **Básico** y **En línea**, y los volúmenes como **Simple** en estado **Correcto**. La captura de *Administración de discos* del apartado 2.2 sirve también como evidencia de esta tarea.

> 📷 *Captura: Volúmenes en el Explorador de Windows* (ver PDF adjunto)

**Criterios aplicados:**
- **Un volumen simple por disco:** si un disco falla, solo se pierde su volumen.
- **Letras D:, E: y F:** asignadas por función, siguiendo la tabla del enunciado, sin importar el número de disco que les da Windows.
- **Etiquetas descriptivas** que indican el uso de cada unidad.
- **Las copias de seguridad (F:) están en un disco físico distinto** del de los datos que protegen.

Equivalente en PowerShell, por si se quiere documentar el proceso por comandos:
```powershell
Get-Disk | Where-Object PartitionStyle -eq 'RAW' | Initialize-Disk -PartitionStyle GPT
New-Partition -DiskNumber 3 -UseMaximumSize -DriveLetter D | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Recursos compartits corporatius"
New-Partition -DiskNumber 2 -UseMaximumSize -DriveLetter E | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Dades Departamentals"
New-Partition -DiskNumber 0 -UseMaximumSize -DriveLetter F | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Copia de Seguridad"
```

---

## Tarea 4. Configuración TCP/IP del servidor

Al principio el servidor recibía su IP por DHCP. Se cambia a **IP estática**: un servidor DHCP tiene que estar siempre en la misma dirección, y no puede depender de otro servidor DHCP para obtener la suya.

*Panel de control → Centro de redes → Cambiar configuración del adaptador → Ethernet → Propiedades → Protocolo de Internet versión 4 (TCP/IPv4)*

| Parámetro | Valor | Motivo |
|---|---|---|
| Dirección IP | **10.4.20.10** | Libre y fuera del ámbito DHCP (.20–.40) |
| Máscara | 255.255.255.0 (/24) | Red 10.4.20.0/24 del grupo Bilbao |
| Puerta de enlace | 10.4.20.1 | Switch / router de la red |
| DNS preferido | 8.8.8.8 | DNS público; no hay rol DNS en el servidor |
| DNS alternativo | — | — |

> 📷 *Captura: Configuración IPv4 estática del servidor* (ver PDF adjunto)

Comprobación con `ipconfig /all`: el adaptador *Intel(R) PRO/1000 MT* (e1000) tiene la IP **10.4.20.10/24**, la puerta de enlace **10.4.20.1**, el DNS **8.8.8.8** y **DHCP habilitado: no**, así que la IP es estática.

> 📷 *Captura: ipconfig /all del servidor* (ver PDF adjunto)

**Prueba de conectividad:**

| Destino | Equipo | Resultado |
|---|---|---|
| 10.4.20.1 | Puerta de enlace (switch) | ✔ 3/3 respuestas, TTL=255 |
| 10.4.20.2 | Host Proxmox | ✔ 4/4 respuestas, TTL=64 |
| 8.8.8.8 | Internet | ✘ No se prueba: la red del aula (switch del grupo) **no tiene salida a Internet** |

> 📷 *Captura: Pings a la puerta de enlace y al Proxmox* (ver PDF adjunto)

El servidor llega a la red local sin pérdidas. Los TTL corresponden a un equipo Cisco (255) y a un Linux (64), lo que confirma que contestan el switch y el Proxmox.

> **Nota sobre el DNS 8.8.8.8:** queda configurado para cuando la red tenga salida a Internet. Mientras tanto no resuelve nombres, pero eso no afecta al servicio DHCP, que funciona solo dentro de la LAN.

Nota: Windows bloquea el ping entrante (ICMP) por defecto. Para que los clientes puedan hacerle ping:
```powershell
Enable-NetFirewallRule -DisplayName "*ICMPv4-In*"
```

---

## Tarea 5. Instalación y configuración del servicio DHCP

### 5.1 Instalación del rol
Desde *Administrador del servidor → Agregar roles y características* se seleccionó el rol **Servidor DHCP**. Las herramientas de administración se añadieron automáticamente.

> 📷 *Captura: Selección del rol Servidor DHCP* (ver PDF adjunto)

> 📷 *Captura: Confirmación de la instalación* (ver PDF adjunto)

### 5.2 Creación del ámbito
*Consola DHCP → IPv4 → Ámbito nuevo…*

> 📷 *Captura: Ámbito nuevo* (ver PDF adjunto)

| Parámetro | Valor |
|---|---|
| Nombre | `DHCP_Bilbao` |
| Rango | 10.4.20.20 – 10.4.20.40 |
| Máscara | 255.255.255.0 (longitud 24) |
| Exclusiones | 10.4.20.20 (Ubuntu-ServerVM) y 10.4.20.40 (Ubuntu rogue) |
| Duración de la concesión | 8 días (valor por defecto) |

> 📷 *Captura: Nombre del ámbito* (ver PDF adjunto)

> 📷 *Captura: Intervalo de direcciones* (ver PDF adjunto)

**Exclusiones.** En el rango hay dos IPs que ya están asignadas de forma estática a otros equipos. Se excluyen para que el servidor no las reparta y no se produzcan conflictos de IP duplicada:
- **10.4.20.20**: Ubuntu-ServerVM (VM 100).
- **10.4.20.40**: servidor Ubuntu físico (rogue).

*Ámbito → Conjunto de direcciones → Nuevo intervalo de exclusión*

> 📷 *Captura: Conjunto de direcciones con las exclusiones* (ver PDF adjunto)

### 5.3 Opciones del ámbito

| Opción | Código | Valor |
|---|---|---|
| Enrutador (puerta de enlace) | 003 | 10.4.20.1 |
| Servidores DNS | 006 | 8.8.8.8 |

> 📷 *Captura: Puerta de enlace del ámbito* (ver PDF adjunto)

Al revisar las opciones del ámbito se vio que solo estaba la 006 (DNS): la puerta de enlace no se había llegado a añadir en el asistente. Se añadió desde *Opciones de ámbito → Configurar opciones → 003 Enrutador*:

> 📷 *Captura: Opción 003 Enrutador = 10.4.20.1* (ver PDF adjunto)

Resultado final de las opciones del ámbito (003 Enrutador y 006 Servidores DNS):

> 📷 *Captura: Opciones de ámbito* (ver PDF adjunto)

### 5.4 Incidencia: el servicio DHCP no escuchaba en ninguna interfaz
Después de activar DHCP Snooping, el cliente virtual se quedaba **sin IP**: ya no recibía la oferta del rogue, pero tampoco la del Windows Server. Al revisar *Agregar o quitar enlaces* en la consola DHCP, la lista de conexiones estaba **vacía**. `Get-DhcpServerv4Binding` tampoco devolvía nada, y `Set-DhcpServerv4Binding` daba el error **WIN32 87** (parámetro incorrecto).

> 📷 *Captura: Enlaces del servidor DHCP vacíos* (ver PDF adjunto)

**Causa:** el rol DHCP se instaló cuando el servidor todavía tenía IP dinámica, y después se cambió la tarjeta de red de la VM. El servicio seguía asociado a la configuración anterior, no reconocía la interfaz actual y, por tanto, **no respondía a ningún cliente**. Por eso, antes de activar el Snooping, los clientes siempre recibían la configuración del servidor fraudulento.

**Solución:**
1. Se eliminó la IP de la interfaz y se volvió a asignar la 10.4.20.10 desde PowerShell (`Remove-NetIPAddress` / `New-NetIPAddress`).
2. Se reinició el servicio con `Restart-Service DHCPServer`.
3. `Get-DhcpServerv4Binding` ya muestra **Ethernet – 10.4.20.10 – True**.

> 📷 *Captura: Binding del servidor DHCP activo* (ver PDF adjunto)

4. Al reasignar la IP por comando quedó la máscara /32 (255.255.255.255), así que se corrigió a **255.255.255.0** desde las propiedades IPv4 del adaptador. Sin esta corrección, el servidor no consideraría que pertenece a la red del ámbito.

> 📷 *Captura: IP del servidor con la máscara corregida* (ver PDF adjunto)

### 5.5 Reserva: IP fija por DHCP para el equipo físico
Una **reserva** asocia la MAC de un equipo a una IP concreta. El equipo sigue configurado en modo DHCP, pero siempre recibe la misma dirección.
*Ámbito → Reservas → Reserva nueva…*

| Campo | Valor |
|---|---|
| Nombre | `Cliente Fisico` |
| Dirección IP | 10.4.20.25 |
| Dirección MAC | 78-24-AF-3D-CE-07 (interfaz `eno1` del cliente físico) |
| Tipo | DHCP |

**Exclusión frente a reserva:**
- **Exclusión:** el servidor nunca reparte esa IP. Se usa para las IPs estáticas que hay dentro del rango.
- **Reserva:** el servidor solo entrega esa IP a una MAC concreta.

La MAC se obtuvo con `ip a` en el cliente físico:

> 📷 *Captura: MAC del cliente físico* (ver PDF adjunto)

> 📷 *Captura: Reserva nueva* (ver PDF adjunto)

> 📷 *Captura: Reserva creada* (ver PDF adjunto)

### 5.6 Comprobación en los clientes
El cliente virtual LinuxMint (MAC `bc:24:11:d1:8b:54`) obtiene del Windows Server la IP **10.4.20.21/24**, la primera libre del ámbito, porque la .20 está excluida. La concesión es **dinámica**, con una validez de 691 128 s (unos 8 días, la duración por defecto de Windows Server):

> 📷 *Captura: Cliente virtual con IP del Windows Server* (ver PDF adjunto)

En la consola DHCP, *Concesiones de direcciones* muestra la concesión entregada: IP **10.4.20.21**, equipo `bilbao-asix` (nombre de host de la LinuxMint virtual), tipo **DHCP**, identificador `bc2411d18b54` (su MAC) y caducidad el 05/12/2026, a los 8 días:

> 📷 *Captura: Concesiones de direcciones* (ver PDF adjunto)

> El cliente físico mantiene su IP fija (10.4.20.3) para no perder el acceso a la interfaz web del Proxmox durante la práctica. La reserva queda configurada para cuando se pase a modo DHCP.

Comandos útiles en un cliente Linux:
```bash
sudo dhclient -r && sudo dhclient -v       # liberar y renovar
nmcli dev show | grep -E "IP4|DHCP"        # ver IP, gateway, DNS y servidor DHCP
```

---

## Tarea 6. DHCP fraudulento (rogue) y protección con DHCP Snooping

### 6.1 Topología de la prueba
Ver el esquema de la Tarea 1.3. Todos los equipos de Bilbao están en la **VLAN 420 – TIC_BILBAO** del switch Cisco:

| Puerto | VLAN | Equipo | Estado Snooping |
|---|---|---|---|
| **Gi0/38** | 420 | Host Proxmox (por aquí sale el DHCP legítimo de Windows, VM 101) | **trusted** |
| Gi0/37 | 420 | Cliente físico Linux Mint | untrusted |
| Gi0/33 | 420 | Ubuntu Server rogue (`bilbao-asix`) | untrusted |
| Gi0/32 | 420 | Sin uso en esta práctica | untrusted |

> 📷 *Captura: VLANs del switch (show vlan brief)* (ver PDF adjunto)

### 6.2 Instalación del Ubuntu Server fraudulento
Ubuntu Server 26.04 instalado en un equipo físico (host `bilbao-asix`, usuario `bilbao`, interfaz `enp0s7`, MAC `1c:6f:65:53:2f:fb`).

**IP estática** (`/etc/netplan/00-installer-config.yaml`):
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s7:
      dhcp4: no
      addresses:
        - 10.4.20.40/24
      routes:
        - to: default
          via: 10.4.20.1
      nameservers:
        addresses:
          - 8.8.8.8
```
> 📷 *Captura: Netplan del servidor rogue* (ver PDF adjunto)


**Instalación del servicio:**
```bash
sudo apt update && sudo apt install isc-dhcp-server -y
```

**Interfaz de escucha** (`/etc/default/isc-dhcp-server`):
```bash
INTERFACESv4="enp0s7"
INTERFACESv6=""
```
> 📷 *Captura: /etc/default/isc-dhcp-server* (ver PDF adjunto)

**Ámbito fraudulento** (bloque añadido al final de `/etc/dhcp/dhcpd.conf`):
```conf
subnet 10.4.20.0 netmask 255.255.255.0 {
        range 10.4.20.220 10.4.20.230;
        option routers 10.4.20.99;
        option domain-name-servers 10.4.20.99;
}
```
El rango .220–.230 no se solapa con el del servidor legítimo, así que se ve enseguida qué servidor ha contestado. La puerta de enlace y el DNS **10.4.20.99 no existen**. Un cliente que acepte esta oferta se queda sin salida a Internet. En un ataque real, esa IP sería la del atacante, y desde ahí podría hacer un *man-in-the-middle*.

> 📷 *Captura: dhcpd.conf con el ámbito fraudulento* (ver PDF adjunto)

**Comprobación de sintaxis y arranque:**
```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```
> 📷 *Captura: Servicio isc-dhcp-server activo* (ver PDF adjunto)

El servicio queda **active (running)** y escucha en `LPF/enp0s7/1c:6f:65:53:2f:fb/10.4.20.0/24`.


### 6.3 Prueba SIN protección
Sin DHCP Snooping, el cliente (LinuxMint VM, MAC `BC:24:11:D1:8B:54`) renueva la concesión y **acepta la oferta del servidor fraudulento**:

| Parámetro recibido | Valor | ¿Correcto? |
|---|---|---|
| Dirección IPv4 | **10.4.20.222** (rango del rogue) | ✘ |
| Ruta predeterminada | **10.4.20.99** | ✘ |
| DNS | 10.4.20.1, **10.4.20.99** | ✘ |

> 📷 *Captura: Cliente con configuración del DHCP fraudulento* (ver PDF adjunto)

El ataque funciona: el cliente queda configurado con una puerta de enlace falsa.


### 6.4 Configuración de DHCP Snooping en el switch Cisco
Switch **Cisco Catalyst 3560** (`SW-BIL-3560`). Configuración aplicada:

```cisco
configure terminal
 ip dhcp snooping
 ip dhcp snooping vlan 420
 no ip dhcp snooping information option
 !
 interface GigabitEthernet0/38        ! host Proxmox -> DHCP legítimo (Windows Server)
  ip dhcp snooping trust
 exit
 interface GigabitEthernet0/33        ! Ubuntu Server rogue
  no ip dhcp snooping trust
 exit
 interface GigabitEthernet0/37        ! cliente físico
  no ip dhcp snooping trust
 exit
end
write memory
```

> 📷 *Captura: Configuración de DHCP Snooping en el switch* (ver PDF adjunto)

**Explicación:**
- `ip dhcp snooping` activa la función de forma global, y `ip dhcp snooping vlan 420` la aplica a la VLAN del grupo Bilbao.
- **Gi0/38** (host Proxmox, por donde salen las respuestas del Windows Server) se configura como **trusted**.
- **Gi0/33** (rogue) y **Gi0/37** (cliente) quedan **untrusted**. Los puertos ya son untrusted por defecto, pero se indica explícitamente con `no ip dhcp snooping trust` para dejarlo documentado. En un puerto untrusted, el switch **descarta los mensajes de servidor DHCP** (DHCPOFFER/DHCPACK) y solo deja pasar las peticiones de los clientes.
- **Inserción de la opción 82 desactivada**, para que el servidor DHCP de Windows no rechace las peticiones reenviadas por el switch.
- `write memory` guarda la configuración en la NVRAM para que se mantenga tras un reinicio.

**Verificación con `show ip dhcp snooping`:**

> 📷 *Captura: show ip dhcp snooping* (ver PDF adjunto)

| Comprobación | Resultado |
|---|---|
| DHCP Snooping global | **enabled** |
| VLANs configuradas / operativas | 110, 210, **420** |
| Inserción opción 82 | **disabled** |
| Puertos trusted | Gi0/1, Gi0/11 (configuración previa del switch compartido) y **Gi0/38** (Bilbao) |
| Gi0/33 y Gi0/37 | No aparecen en la lista → **untrusted** |

> Las VLANs 110 y 210 y los puertos Gi0/1 y Gi0/11 corresponden a configuración previa del switch y no forman parte de esta práctica.

### 6.5 Prueba CON protección
Con DHCP Snooping activo y el servidor rogue **todavía en marcha**, el cliente renueva la concesión:

| Parámetro | Antes (sin Snooping) | Después (con Snooping) |
|---|---|---|
| IP | 10.4.20.222 (rogue) ✘ | **10.4.20.21** (Windows Server) ✔ |
| Puerta de enlace | 10.4.20.99 (falsa) ✘ | **10.4.20.1** ✔ |
| DNS | 10.4.20.99 ✘ | **8.8.8.8** ✔ |

> 📷 *Captura: Cliente con IP del Windows Server después del Snooping* (ver PDF adjunto)

Las ofertas del Ubuntu rogue entran al switch por **Gi0/33 (untrusted)** y el switch las descarta, así que el cliente solo recibe la oferta del servidor legítimo.

**Tabla de bindings:** `show ip dhcp snooping binding` muestra 0 entradas:

> 📷 *Captura: show ip dhcp snooping binding* (ver PDF adjunto)

Es el comportamiento esperado con el cliente virtual. La LinuxMint y el Windows Server están conectados al **mismo bridge `vmbr0` del Proxmox**, así que su intercambio DHCP (DISCOVER/OFFER/REQUEST/ACK) se resuelve dentro del host y **no atraviesa el switch**. El switch solo registra en la tabla de bindings las concesiones que ve pasar por sus puertos, como la de un cliente físico conectado a Gi0/37.

---

## Conclusiones
- **Despliegue del servidor:** Windows Server 2025 quedó instalado en modo UEFI/GPT con arranque seguro, con el almacenamiento organizado en cuatro volúmenes según su función (sistema, recursos compartidos, datos departamentales y copias de seguridad) y con IP estática fuera del ámbito DHCP.
- **Servicio DHCP:** el ámbito `DHCP_Bilbao` reparte direcciones de la red 10.4.20.0/24, con exclusiones para las IPs fijas, puerta de enlace, DNS y una reserva para el equipo físico. La incidencia de los enlaces vacíos mostró que un servidor DHCP necesita la IP estática configurada **antes** de instalar el rol: si después cambian la IP o la tarjeta, hay que revisar los enlaces del servicio.
- **Riesgo de un DHCP fraudulento:** montar un servidor DHCP no autorizado es muy sencillo. Sin protección, el cliente aceptó la primera oferta que le llegó (10.4.20.222 con puerta de enlace falsa 10.4.20.99), que es la base de un ataque *man-in-the-middle*.
- **DHCP Snooping:** con el puerto del servidor legítimo (Gi0/38) como *trusted* y el resto *untrusted*, el switch descarta las respuestas del servidor fraudulento sin tocar los clientes ni apagar el equipo atacante. Después de activarlo, el cliente recibe la configuración correcta del Windows Server (10.4.20.21, puerta de enlace 10.4.20.1).
- **Limitación detectada:** el Snooping solo protege el tráfico que pasa por el switch. Las VMs de un mismo host Proxmox se comunican por el bridge interno, así que un servidor fraudulento **dentro** del Proxmox no quedaría bloqueado. En un entorno real habría que aislarlo con VLANs o con el firewall de Proxmox.

---

## Anexo: checklist de evidencias

| Tarea | Evidencia | Estado |
|---|---|---|
| 1 | Tabla VM / esquema discos / esquema red / nombre | ✔ |
| 2 | UEFI | ✔ |
| 2 | Particiones de la instalación | ✔ |
| 2 | Pantalla de inicio de sesión | ✔ |
| 2 | Información del sistema | ✔ |
| 3 | Administración de discos | ✔ |
| 3 | Volúmenes creados | ✔ |
| 4 | Adaptador IPv4 / `ipconfig /all` / ping | ✔ ✔ ✔ |
| 5 | Rol instalado + enlaces | ✔ |
| 5 | Ámbito, rango, exclusiones, opciones, activo | ✔ |
| 5 | Reserva cliente físico | ✔ |
| 5 | Cliente con IP del Windows | ✔ (virtual) |
| 5 | Concesiones | ✔ |
| 6 | Topología con puertos | ✔ |
| 6 | Configuración del rogue | ✔ |
| 6 | Cliente ANTES del Snooping | ✔ |
| 6 | Configuración Snooping + `show` | ✔ |
| 6 | Cliente DESPUÉS del Snooping | ✔ |
