## Routers

Cada router se encuentra connectado a uno o más routers y un número aleatorio de dispositivos IoT cercanos a el, esto es similar a los dispositivos que se encuentran en el hogar o en una oficina y requieren de un router para conectarse a internet. Un router puede ser vulnerable o seguro.

## Devices

Cada dispositivo en la simulación, esta conectado a un router. Un dispositivo puede ser vulnerable o seguro dependiendo de los parámetros de entrada.

## Servidores

### Report server.

Cuando una conexión maliciosa alcanza un router/dispositivo vulnerable, su id es reportada al servidor de reporte.

### Loader server.

Este servidor consulta por todas las id presentes en el servidor de reporte y envia el malware especifico para infectar al router/dispositivo.
