Miguel Ángel (Responsable técnico, titular)

## 04/12/2026

**Objetivo del día:** 
Resolver la Pràctica 5 (Connectivitat a Internet de la infraestructura): conseguir que la red de Bilbao (VLAN 420) tenga salida a Internet y verificarlo en todos los equipos.

**Tareas realizadas:**
- Análisis de la red actual: switch `SW-BIL-3560` (VLAN 420, 10.4.20.0/24, gateway 10.4.20.1) conectado por Gi0/47 al router (172.16.2.1).
- Comprobado que el switch ya tenía la ruta por defecto hacia el router (`0.0.0.0/0 via 172.16.2.1`).
- Detectada la incidencia principal: al router **le faltaba la ruta de vuelta** hacia la red de Bilbao (10.4.0.0/16).
  Se añadió `ip route 10.4.0.0 255.255.0.0 172.16.2.2`.
- Detectada una segunda incidencia: el **cliente físico Linux Mint** tenía IP fija pero sin puerta de enlace configurada
  (`ip route` no mostraba ninguna ruta `default`), por lo que no podía salir de su propia red. Se corrigió fijando el gateway     por NetworkManager (`nmcli con mod "Wired connection 1" ipv4.gateway 10.4.20.1`).
- Verificada la conectividad extremo a extremo (`ping 172.16.2.1` y `ping 10.2.1.254`) desde el cliente físico y desde el Windows Server
- Tarea 3: instalado el rol DNS en el Windows Server, configurado el reenviador a 8.8.8.8, y cambiada la opción 006 del ámbito `DHCP_Bilbao` de `8.8.8.8` a `10.4.20.10`.
  Fijado también el DNS del cliente físico a `10.4.20.10`.

**Objetivos conseguidos:**
- Routing ida y vuelta funcionando entre la VLAN 420 y el router del aula.
- Las dos incidencias de conectividad (ruta que faltaba en el router, gateway que faltaba en el cliente físico) identificadas, documentadas y resueltas.
- DNS propio del grupo en marcha, con el DHCP repartiéndolo a los clientes.


## 11/12/2026

**Objetivo del día:**
Resolver la Pràctica 6 (Desplegament del servei DNS i rèplica de zones): montar el DNS autoritativo de `bilbao.pi.com`, delegarlo desde `pi.com` y replicarlo al secundario común de Oviedo.

**Tareas realizadas:**
- Corregido el DNS del Ubuntu-ServerVM: apuntaba a `10.4.20.40` (antiguo servidor rogue de la P4) y daba `SERVFAIL`. Cambiado a `10.4.20.10` en netplan.
- Instalado BIND 9 en el Ubuntu-ServerVM (10.4.20.20) y creada la zona `bilbao.pi.com` (SOA, NS ns1/ns2, A de los equipos, CNAME `intranet`, MX `mail` → 10.4.10.99).
- Configurado como solo autoritativo (`recursion no`) y con transferencia permitida únicamente a Oviedo (192.168.1.100) con `allow-transfer` y `also-notify`.
- Resuelta la incidencia de `SERVFAIL` en ns1: la zona no cargaba porque el `file` de `named.conf.local` apuntaba a `/etc/bind/` en lugar de `/etc/bind/zones/` (`file not found`).
- Verificados los registros con `dig` y `nslookup` desde el cliente virtual (flag `aa`, servidor 10.4.20.20).
- Coordinada con Oviedo el alta de la zona como secundaria. Comprobado que el AXFR solo funciona desde Oviedo y falla desde el cliente.
- Prueba de réplica: `prueba` de 10.4.20.50 a 10.4.20.51 y serial de 2026121101 a 2026121102; Oviedo devuelve el valor y el serial nuevos con `aa`.
- Parado el primario: Oviedo sigue respondiendo con autoridad por `bilbao.pi.com`. Primario restablecido.
- Creada la zona padre `pi.com` en el Windows Server con la delegación de `bilbao` (NS ns1/ns2 + glue) y comprobada la resolución desde el cliente a través de la delegación.

**Objetivos conseguidos:**
- DNS autoritativo de la sede funcionando, delegado y replicado en Oviedo.
- Alta disponibilidad comprobada con el primario parado.
- Cuatro incidencias detectadas, documentadas y resueltas.

**Objetivos no conseguidos y motivos:**
- Tabla conjunta de las cuatro zonas pendiente de que los demás grupos tengan sus zonas replicadas en Oviedo.
