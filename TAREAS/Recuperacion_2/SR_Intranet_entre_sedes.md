# Una intranet para tres sedes

La empresa ha abierto dos delegaciones. Ahora tiene tres sedes y quiere que cualquier empleado pueda consultar la misma web interna y descargar el documento de bienvenida, trabaje donde trabaje.

**En grupos de tres, interconectad las sedes mediante routers virtuales. Cada integrante se responsabilizará de una sede en su propio ordenador.**

## Una red por sede

Cada sede tendrá una red interna de VirtualBox con una subred distinta, un servidor **DHCP** local, un cliente y una máquina virtual que actuará como **router**. El cliente recibirá automáticamente su dirección IP, su puerta de enlace y el DNS de la empresa.

Repartid los servicios comunes entre las tres sedes.

| Sede | Servicio para toda la empresa |
| --- | --- |
| A | **DNS** que resuelva los nombres de la web y del servidor FTP sin modificar `hosts`. |
| B | **Web** que anuncie el documento de bienvenida e indique en qué servidor FTP se encuentra. |
| C | **FTP** que permita descargar el documento con una cuenta de usuario de la empresa. |

## Interconexión

Acordad el direccionamiento y configurad las rutas de ida y vuelta entre las tres subredes. El tráfico entre sedes debe conservar las direcciones IP originales, sin NAT.

**Solo la interfaz externa de cada router podrá conectarse en modo puente a la red del aula**, con la autorización del profesor. La otra interfaz se conectará a la red interna de la sede. Mantened el DHCP dentro de cada sede, sin unir las interfaces en puente ni activar la retransmisión DHCP.

## Demostración y entrega

Desde **cada sede**, demostrad que el cliente recibe la configuración de su DHCP local, resuelve los nombres de ambos servicios, abre la web y descarga por FTP el documento anunciado.

Entregad un esquema común con las subredes, los routers y sus direcciones, junto con las evidencias de las tres pruebas. Cada integrante explicará el recorrido de una petición desde su cliente hasta un servicio de otra sede y cómo vuelve la respuesta.
