# Segmentación de Red con VLANs, Router-on-a-Stick y ACLs Extendidas:

Laboratorio práctico de arquitectura y seguridad de redes desarrollado en **Cisco Packet Tracer**. Simula la segmentación lógica de una red corporativa en cuatro zonas diferenciadas, el enrutamiento inter-VLAN mediante subinterfaces `802.1Q` y la aplicación de políticas de control de acceso con listas de control de acceso (ACLs) extendidas.

---

## Objetivo del Laboratorio:

Aplicar principios de **mínimo privilegio** y **segmentación de red** para reducir el movimiento lateral entre segmentos de distinto nivel de confianza:

- Aislar tráfico de invitados y dispositivos IoT (`VLAN 40`) respecto a redes internas críticas.
- Restringir el acceso de usuarios generales (`VLAN 20`) hacia segmentos sensibles como administración (`VLAN 10`) o zonas restringidas (`VLAN 40`), permitiendo el acceso autorizado a recursos compartidos (`VLAN 30`).
- Validar el comportamiento del tráfico mediante pruebas de conectividad y revisión de contadores en las ACLs.

---

## Arquitectura y Topología:

- **Router:** Cisco 2911 con topología *Router-on-a-Stick* sobre `GigabitEthernet0/0` y subinterfaces encapsuladas con **IEEE 802.1Q**.
- **Switch:** Cisco Catalyst 2960 (`2960-24TT`) con puertos de acceso asignados por VLAN y enlace troncal hacia el router.
- **Hosts de prueba:** Equipos terminales distribuidos en cada VLAN para validar enrutamiento y filtrado.

> Coloca tus capturas en una carpeta `screenshots/` dentro del repositorio y ajusta las rutas si cambias los nombres de archivo.

```text
[Router 2911 - Gi0/0.10, .20, .30, .40 (802.1Q + ACLs)]
                     |
                 (Trunk)
                     |
         [Switch 2960-24TT - VLANs 10, 20, 30, 40]
         /           |            |            \
   [VLAN 10]     [VLAN 20]    [VLAN 30]     [VLAN 40]
   Admin_TI      Usuarios     Servidores    Invitados_IoT
