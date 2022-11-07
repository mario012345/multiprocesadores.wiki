# Configuración del servidor para las pruebas

## Generar servidor

En mi caso ejecuté todos los códigos en un VPS de una compañía llamada vultr. Los pasos para hacer un servidor con vultr son:
- Hacer una cuenta en su página oficial
- Seleccionar la ubicación del servidor
- Seleccionar sistema operativo
- Elegir tipo de servidor (tipo de procesador, memoria RAM, etc.)

Estas son todas los pasos necesarios para rentar el servidor. En mi caso elegí el plan "Regular cloud compute" que te da un equipo virtual con procesadores de generaciones pasadas de Intel (no se especifican los modelos), 1 CPU virtual y 1GB de RAM.

## Configurar servidor

Para ejecutar las pruebas en el servidor hice lo siguiente

- Cloné el repositorio dentro del servidor
- Descargue los paquetes necesarios para OpenMP
- Ejecuté cada programa

La configuración será similar para cualquier otro servidor con un sistema operativo distinto.