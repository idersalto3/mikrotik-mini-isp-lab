# MTCNA · Apuntes y prácticas en RouterOS v7

**En preparación.** Uso el [laboratorio Mini ISP](../README.md) para relacionar la teoría con lo que veo en WinBox. Ya hice un repaso inicial de los nueve módulos. En esta carpeta distingo los ejercicios razonados de las pruebas que hice en el laboratorio.

## Recorrido

| Módulo | Qué trabajé hasta ahora | Próxima comprobación |
| --- | --- | --- |
| 1 · Gestión | Acceso por IP y MAC, diferencias entre backup y export | Identificar el CORE en Neighbors y explicar qué acceso usaría |
| 2 · DHCP y DNS | Cliente, servidor, pool y lease | Seguir una concesión desde el CPE hasta un cliente |
| 3 · Bridge | Relación entre el bridge y sus puertos | Asociar una MAC aprendida con su puerto |
| 4 · Routing | Leí la tabla del CORE y resolví ejercicios de selección de rutas | Comparar una ruta estática con una conectada en el CHR |
| 5 · Wi-Fi | AP, estación y bandas de frecuencia | Comparar cobertura en un equipo con radio |
| 6 · Firewall y NAT | Cadenas, orden de reglas y traducción de direcciones | Identificar qué regla procesa un paquete de prueba |
| 7 · QoS | Identifiqué el límite del plan en el perfil PPP | Comparar el perfil con la cola dinámica de una sesión |
| 8 · Túneles | Identifiqué los roles PPPoE del CORE y el CPE | Revisar la sesión activa y completar la teoría de VPN |
| 9 · Diagnóstico | Elección entre Torch y captura de paquetes | Identificar un flujo conocido en la LAN |

## Caso documentado · Cómo leí la tabla de rutas del CORE

**Pregunta.** ¿Por qué interfaz intentaría responder el CORE a mi PC de gestión?

En la ventana **IP → Routes** identifiqué estas dos entradas relevantes de la captura del laboratorio.

| Flags | Dst. Address | Gateway | Distance |
| --- | --- | --- | --- |
| DAd | 0.0.0.0/0 | 192.168.1.1 | 1 |
| DAc | 192.168.56.0/24 | ether3 | 0 |

Mi PC de gestión tiene la IP `192.168.56.1`. El CORE tiene `192.168.56.10/24` en `ether3`.

Al principio buscaba la IP de destino en la columna **Gateway**. Corregí el procedimiento buscando primero la red que contiene esa IP en **Dst. Address**. Las dos rutas activas coinciden, pero el prefijo `/24` es más específico que `/0`. Por eso el CORE elegiría `ether3` para responderle a la PC. La distancia permite comparar alternativas al mismo prefijo.

**Qué comprobé.** En **IP → ARP** vi la dirección de la PC asociada a una MAC en `ether3`. La tabla de rutas y la entrada ARP son observaciones del laboratorio. La selección de salida es una deducción a partir de esas tablas. Queda verificar el tráfico con una captura.

## Del vocabulario a la pantalla

| Término | Significado en este caso |
| --- | --- |
| Destination address | Dirección a la que va el paquete. La comparo con los prefijos de la tabla. |
| Gateway | Siguiente salto o interfaz por la que se alcanza la red. |
| Connected route · DAc | RouterOS creó la ruta activa al tener esa red directamente conectada. |
| DHCP route · DAd | El cliente DHCP instaló la ruta predeterminada activa. |
| Longest prefix match | Entre las rutas activas que coinciden, se usa el prefijo más largo. |
