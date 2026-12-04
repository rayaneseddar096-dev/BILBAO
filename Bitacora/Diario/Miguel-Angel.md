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
