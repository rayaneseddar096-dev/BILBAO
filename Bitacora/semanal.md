# Bitácora semanal — Equipo Bilbao

> Entradas en orden cronológico inverso (la más reciente arriba).

## Semana del 1 al 4 de diciembre de 2026

**Objetivos de la semana:**
- Cerrar la Pràctica 4 (Windows Server 2025, DHCP y DHCP Snooping).
- Empezar y avanzar la Pràctica 5 (Connectivitat a Internet de la infraestructura).

**Avances:**
- Pràctica 4 finalizada: Windows Server 2025 desplegado, almacenamiento en 4 volúmenes, DHCP (`DHCP_Bilbao`) configurado con reserva para el cliente físico, y protección DHCP Snooping probada (servidor rogue bloqueado tras activarla en el switch).
- Pràctica 5 (04/12): analizada la red actual, corregida la ruta de vuelta que faltaba en el router del aula hacia 10.4.0.0/16, corregido el gateway que faltaba en el cliente físico, y configurado el DNS propio del grupo en el Windows Server (con el DHCP repartiéndolo ya a los clientes). Conectividad a Internet (simulada del aula) verificada en el Windows Server y en el cliente físico.

**Dificultades encontradas:**
- En la P4: los enlaces del servicio DHCP quedaron vacíos tras cambiar la tarjeta de red de la VM; se solucionó reasignando la IP y reiniciando el servicio.
- En la P5: dos incidencias de conectividad — ruta de vuelta ausente en el router, y puerta de enlace sin configurar en el cliente físico. Ambas diagnosticadas y resueltas.

**Pendiente para la semana que viene:**
- Verificar la conectividad en el Ubuntu-ServerVM y el cliente virtual LinuxMint.
- Redactar la memoria técnica completa de la Pràctica 5 con las capturas de evidencia.
- Actualizar el documento general del proyecto.
