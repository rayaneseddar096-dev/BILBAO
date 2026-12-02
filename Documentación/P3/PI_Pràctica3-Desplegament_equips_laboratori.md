# Pràctica 3 — Desplegament d'equips del laboratori

**Projecte Intermodular · CFGS ASIX · IES Enric Soler i Godes · Curs 2026-2027**
**Grup:** Bilbao
**Data de lliurament:** _(pendent)_
**Repositori:** _(enllaç al commit «Pràctica 3»)_

---

## Índice

1. [Introducción y justificación](#introducción-y-justificación)
2. [Tarea 1. Planificación y esquema de particionado](#tarea-1-planificación-y-esquema-de-particionado)
3. [Tarea 2. Instalación manual del servidor](#tarea-2-instalación-manual-del-servidor)
4. [Instalación del cliente Linux virtualizado](#instalación-del-cliente-linux-virtualizado)
5. [Cliente Linux físico](#cliente-linux-físico)
6. [Tarea 3. Verificación y auditoría post-instalación](#tarea-3-verificación-y-auditoría-post-instalación)
7. [Conclusiones](#conclusiones)

---

## Introducción y justificación

En esta práctica se despliegan los equipos del laboratorio del grupo Bilbao sobre el nodo Proxmox **Bilbao** (Proxmox VE 8.4.0, `https://10.4.20.2:8006`):

| Equipo | Tipo | Sistema | Función |
|---|---|---|---|
| **Ubuntu-ServerVM** (VM 100) | Virtual | Ubuntu Server | Servidor de almacenamiento con particiones en discos separados |
| **LinuxMint** (VM) | Virtual | Linux Mint 22.3 Cinnamon | Cliente virtual del laboratorio |
| **pc2-2nfpb** | Físico | Linux Mint | Cliente físico desde el que se administra el laboratorio (interfaz web de Proxmox) |

Siguiendo el objetivo 102.1 de LPIC-1, el servidor no se instala en un único disco ni en una única partición raíz. Separar el árbol de directorios en discos y particiones independientes aporta:

- **Aislamiento de fallos:** si `/home` se llena, el sistema base (`/`) sigue funcionando.
- **Rendimiento y flexibilidad:** cada disco puede estar en un almacenamiento o tecnología distinta.
- **Seguridad:** permite montar particiones de datos con opciones restrictivas (`noexec`, `nosuid`, `nodev`) en `/etc/fstab`.
- **Independencia de actualizaciones:** se puede reinstalar el sistema en `/` sin tocar los datos de los usuarios en `/home`.

---

## Tarea 1. Planificación y esquema de particionado

### 1.1 Hardware virtual del servidor

| Componente | Configuración aplicada |
|---|---|
| Sistema operativo | Ubuntu Server 26.04.1 LTS |
| CPU | 1 socket, 2 cores, `x86-64-v2-AES` |
| Memoria | 4096 MB |
| Controladora | VirtIO SCSI single |
| Disco 1 – arranque | `scsi0` – 1 GB |
| Disco 2 – sistema base | `scsi1` – 20 GB |
| Disco 3 – datos de usuarios | `scsi2` – 30 GB |
| Disco 4 – swap | `scsi3` – 10 GB |
| Red | `net0`: VirtIO, bridge `vmbr0`, VLAN 420 |

### 1.2 Diseño del particionado del servidor

| Disco | Partición | Tamaño | Sistema de archivos | Punto de montaje | Justificación |
|---|---|---|---|---|---|
| Disco 1 (1 GB) | 1 | 1 MB | — | — | *BIOS grub spacer*: espacio que necesita GRUB en un disco GPT arrancado en modo BIOS |
| Disco 1 (1 GB) | 2 | 1021 MB | ext4 | `/boot` | Núcleo Linux e initramfs, separados del sistema |
| Disco 2 (20 GB) | 1 | 19,99 GB | ext4 | `/` | Sistema base, aislado de los datos |
| Disco 3 (30 GB) | 1 | 29,99 GB | ext4 | `/home` | Datos de los usuarios, ocupa todo el disco |
| Disco 4 (10 GB) | 1 | 9,99 GB | swap | — | Memoria de intercambio en un disco propio |

```
 Disco 1 (1 GB)    [bios_grub 1M][          /boot  ext4  1021 MB          ]
 Disco 2 (20 GB)   [                     /   ext4  19,99 GB                ]
 Disco 3 (30 GB)   [                   /home  ext4  29,99 GB               ]
 Disco 4 (10 GB)   [                     swap  9,99 GB                     ]
```

**Elección de sistemas de archivos:**
- **ext4** en `/boot`, `/` y `/home`: es el sistema por defecto de Ubuntu, es estable y está soportado por GRUB sin módulos adicionales.
- **swap** en un disco dedicado, para que la paginación no compita con el sistema ni con los datos.

### 1.3 Particionado de los clientes

El enunciado pide un único disco con particionado estándar. En el cliente virtual se usó este esquema en un disco de 30 GB, arrancando en UEFI:

| Partición | Tamaño | Sistema de archivos | Punto de montaje |
|---|---|---|---|
| `/dev/sda1` | 510 MB | vfat (EFI) | `/boot/efi` |
| `/dev/sda2` | 1024 MB | ext4 | `/boot` |
| `/dev/sda3` | 30 675 MB | ext4 | `/` |

### 1.4 Esquema de red

| Equipo | IP | Observaciones |
|---|---|---|
| Switch / puerta de enlace | 10.4.20.1 | VLAN 420 TIC_BILBAO |
| Host Proxmox «Bilbao» | 10.4.20.2/24 | Interfaz web en el puerto 8006 |
| Cliente físico `pc2-2nfpb` | 10.4.20.3/24 | IP fija, interfaz `eno1` |
| Ubuntu-ServerVM (VM 100) | 10.4.20.20/24 | IP fija (netplan) |
| LinuxMint (VM) | Dinámica | Cliente virtual |

---

## Tarea 2. Instalación manual del servidor

### 2.1 Creación de la máquina virtual en Proxmox

*Create VM → OS:* se selecciona la ISO de Ubuntu Server (`ubuntu-26.04.1-live-server-amd64.iso`) y el tipo *Linux 6.x – 2.6 Kernel*.

![Selección de la ISO](img/t2_srv_vm_os_iso.jpg)

*Disks:* se añaden los cuatro discos en la controladora VirtIO SCSI (`scsi0` a `scsi3`):

![Discos de la VM](img/t2_srv_vm_discos.jpg)

*CPU:* 1 socket y 2 cores, tipo `x86-64-v2-AES`:

![CPU de la VM](img/t2_srv_vm_cpu.jpg)

Resumen final (*Confirm*), donde se ven los cuatro discos de 1, 20, 30 y 10 GB:

![Resumen de la VM](img/t2_srv_vm_resumen.jpg)

VM 100 creada y arrancada:

![Resumen de la VM 100 en Proxmox](img/t2_srv_vm_summary.jpg)

![Arranque del instalador](img/t2_srv_consola_arranque.jpg)

### 2.2 Particionado manual

En el instalador (Subiquity) se eligió **diseño de almacenamiento personalizado**, no el automático, y se creó cada partición en su disco según la Tarea 1:

![Particionado manual del servidor](img/t2_srv_particionado.jpg)

| Dispositivo | Tipo | Tamaño | Partición creada |
|---|---|---|---|
| `QEMU_HARDDISK_drive-scsi0` | Disco local | 1,000 G | BIOS grub spacer (1 M) + ext4 en `/boot` (1021 M) |
| `QEMU_HARDDISK_drive-scsi1` | Disco local | 20,000 G | ext4 en `/` (19,99 G) |
| `QEMU_HARDDISK_drive-scsi2` | Disco local | 30,000 G | ext4 en `/home` (29,99 G) |
| `QEMU_HARDDISK_drive-scsi3` | Disco local | 10,000 G | swap (9,99 G) |

No se usó LVM ni RAID: cada punto de montaje está en una partición directa de su disco.

### 2.3 Perfil y red

- **Nombre:** bilbao
- **Nombre del servidor:** `bilbao-asix`
- **Usuario:** `bilbao`

![Configuración del perfil](img/t2_srv_perfil.jpg)

Después de la instalación se configuró IP estática en `/etc/netplan/00-installer-config.yaml`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 10.4.20.20/24
      routes:
        - to: default
          via: 10.4.20.1
      nameservers:
        addresses:
          - 10.4.20.2
```

![Netplan del servidor](img/t2_srv_netplan.jpg)

Para aplicarla:
```bash
sudo netplan apply
```

### 2.4 Primer arranque

Se retiró la ISO de la unidad de CD virtual y se reinició. El servidor arranca solo desde el disco y permite iniciar sesión:

![Inicio de sesión en el servidor](img/t3_srv_login.jpg)

El mensaje de bienvenida confirma:
- **Ubuntu 26.04.1 LTS**, núcleo 7.0.0-30-generic, x86_64.
- **Usage of /home: 0.0% of 29.36GB**: `/home` está montado en su propio disco de 30 GB.
- **Swap usage: 0%**: la swap está activa.

---

## Instalación del cliente Linux virtualizado

VM **LinuxMint** en Proxmox, con **BIOS OVMF (UEFI)** y disco EFI:

| Parámetro | Valor |
|---|---|
| Firmware | `bios: ovmf` + `efidisk0` (pre-enrolled keys) |
| ISO | `linuxmint-22.3-cinnamon-64bit.iso` |
| CPU / memoria | 2 cores `x86-64-v2-AES` / 4096 MB |
| Disco | `scsi0` – 30 GB (VirtIO SCSI single) |
| Red | VirtIO, bridge `vmbr0` |

![Resumen de la VM LinuxMint](img/t3_mint_vm_resumen.jpg)

![Disco de la VM LinuxMint](img/t3_mint_vm_disco.jpg)

En el tipo de instalación se eligió **Más opciones**, para particionar a mano:

![Tipo de instalación](img/t3_mint_tipo_instalacion.jpg)

![Particionado del cliente virtual](img/t3_mint_particionado.jpg)

Se crearon `/dev/sda1` EFI (510 MB), `/dev/sda2` ext4 en `/boot` (1024 MB) y `/dev/sda3` ext4 en `/` (30 675 MB). El cargador de arranque se instala en `/dev/sda`.

---

## Cliente Linux físico

El equipo físico asignado al grupo (`pc2-2nfpb`) funciona con **Linux Mint** y es desde el que se administra el laboratorio (acceso a la interfaz web de Proxmox).

| Parámetro | Valor |
|---|---|
| Interfaz | `eno1` (altname `enp0s25`) |
| MAC | `78:24:af:3d:ce:07` |
| IP | 10.4.20.3/24 (fija) |

![Red del cliente físico](img/t4_cliente_fisico_ip.jpg)

---

## Tarea 3. Verificación y auditoría post-instalación

Comandos que pide el enunciado para auditar el servidor:

**1. Modo de arranque**
```bash
ls /sys/firmware/efi
```
- Si el directorio existe, el sistema ha arrancado en **UEFI**.
- Si da *No such file or directory*, ha arrancado en modo BIOS (legacy).

**2. Discos y puntos de montaje**
```bash
lsblk -f
df -h
```
Resultado esperado según la instalación:

| Disco | Partición | Montaje |
|---|---|---|
| `sda` (1 G) | `sda1` (1 M, bios_grub) / `sda2` (ext4) | — / `/boot` |
| `sdb` (20 G) | `sdb1` (ext4) | `/` |
| `sdc` (30 G) | `sdc1` (ext4) | `/home` |
| `sdd` (10 G) | `sdd1` (swap) | `[SWAP]` |

**3. Montaje automático por UUID**
```bash
cat /etc/fstab
```
El instalador de Ubuntu escribe cada punto de montaje (`/`, `/boot`, `/home` y swap) con su **UUID** (o `/dev/disk/by-uuid/...`). Así el montaje no depende del orden en que el núcleo detecta los discos.

Evidencias:
- **Particionado del instalador** (Tarea 2.2): cada punto de montaje está en su disco físico.
- **Mensaje de bienvenida del servidor** (Tarea 2.4): `/home` montado con 29,36 GB, lo que demuestra que está en el disco de 30 GB, y swap activa.

---

## Conclusiones

- El servidor tiene el sistema, el arranque, los datos de los usuarios y la swap en **cuatro discos independientes**, con particionado manual. Si `/home` se llena, el sistema base no se ve afectado, y se puede reinstalar `/` sin tocar los datos.
- El servidor arranca de forma autónoma desde el disco tras retirar la ISO.
- Los clientes (virtual y físico) quedan operativos en la red 10.4.20.0/24 y se usan para administrar el laboratorio.
