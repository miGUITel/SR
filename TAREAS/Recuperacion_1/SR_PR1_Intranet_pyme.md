# PR1 · Puesta en marcha de la intranet de una pyme

Hoy se incorpora una persona a la empresa. Al encender su equipo, debe poder abrir la web interna, averiguar qué documento de bienvenida necesita y descargarlo por FTP. Nadie le ha dado una dirección IP.

**Tu reto es poner en marcha esa intranet en VirtualBox y demostrar que funciona desde un equipo cliente.**

## Condiciones

- El cliente recibirá por **DHCP** su configuración de red, incluida la dirección del servidor DNS.
- El **DNS** resolverá los nombres de la web y del servidor FTP. No se permite modificar el archivo `hosts`.
- La **web** indicará el nombre del documento de bienvenida y el nombre del servidor FTP donde encontrarlo.
- El servicio **FTP** permitirá descargar el documento con una cuenta de usuario de la empresa.

Puedes reutilizar las máquinas y los materiales de las prácticas anteriores. Tú decides el direccionamiento, el dominio, los sistemas operativos y cómo repartir los servicios.

## Entorno de trabajo

Trabaja en tu ordenador con las máquinas virtuales conectadas a una **red interna de VirtualBox**. Si el profesor facilita un **switch físico aislado**, podréis repartiros las máquinas entre varios puestos y montar una única intranet con un solo DHCP por grupo.

**Antes de activar el DHCP, comprueba que la intranet no tiene conexión con la red del aula.** El switch de prácticas debe permanecer desconectado de la red del centro.

## Demostración y entrega

Renueva la configuración del cliente y muestra qué dirección IP y qué DNS recibe. Comprueba que resuelve ambos nombres, abre la web y descarga con un cliente FTP el documento anunciado. Ábrelo para confirmar que es el correcto.

Entrega una breve selección de capturas que demuestre el recorrido. Describe una incidencia que hayas resuelto, qué prueba te ayudó a localizar la causa y cómo comprobaste la solución.
