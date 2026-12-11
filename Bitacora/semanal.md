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


## Semana del 7 al 11 de diciembre de 2026

**Objetivos de la semana:**
- Cerrar la Pràctica 5 (memoria técnica y verificación en el resto de equipos).
- Realizar la Pràctica 6 (Desplegament del servei DNS i rèplica de zones).

**Avances:**
- Pràctica 5 cerrada: memoria técnica redactada con las capturas de evidencia y conectividad verificada también en el Ubuntu-ServerVM y el cliente virtual.
- Pràctica 6 (11/12):
  - DNS autoritativo BIND 9 desplegado en el Ubuntu-ServerVM (10.4.20.20) con la zona `bilbao.pi.com`: SOA, NS (ns1 y ns2), registros A de los equipos, CNAME `intranet` y MX `mail`.
  - Zona padre `pi.com` creada en el Windows Server con la delegación de `bilbao` (NS + glue). Resolución desde el cliente a través de la delegación verificada.
  - Transferencia de zona limitada al secundario común de Oviedo (192.168.1.100). AXFR denegado desde el cliente.
  - Réplica comprobada: tras cambiar `prueba` y subir el serial (2026121101 → 2026121102), Oviedo devuelve el valor y el serial nuevos con respuesta autoritativa.
  - Con el primario parado, Oviedo sigue respondiendo con autoridad por `bilbao.pi.com`. Servicio restablecido después.

**Dificultades encontradas:**
- El Ubuntu-ServerVM tenía como DNS la 10.4.20.40 (antiguo servidor rogue de la P4) y no resolvía nombres. Se cambió a 10.4.20.10 en netplan.
- La zona no cargaba (`SERVFAIL`) porque la ruta del fichero en `named.conf.local` no coincidía con su ubicación real. Corregida la ruta.
- La recursión activa en BIND generaba errores al consultar los servidores raíz. Se desactivó (`recursion no`).
- Al crear la delegación en Windows, el botón *Resolver* daba error porque la delegación aún no existía. Se introdujeron las IPs de los NS a mano.

**Pendiente para la semana que viene:**
- Completar la tabla conjunta con las zonas de Valencia, Madrid y Sevilla cuando estén replicadas en Oviedo.
- Subir las capturas de la P6 y hacer el commit «Pràctica 6. DESPLEGAMENT DEL SERVEI DNS I RÈPLICA DE ZONES».
- Actualizar el documento general del proyecto con el esquema DNS y el direccionamiento.
-