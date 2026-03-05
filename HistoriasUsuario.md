# Historias de Usuario
| Codigo | Nombre | PU | Prioridad | Responsable | 
|--------|--------|----|-----------|-------------|
| [HU001](https://github.com/DWuiza/Proyectoapp/wiki/HU001) |Crear evento | Alta | Alta | Jhon Michael Arias |
| [HU002](https://github.com/DWuiza/Proyectoapp/wiki/HU002) |Comprar boletas (reserva) | Media | Alta | Jhon Michael Arias |
| [HU003](https://github.com/DWuiza/Proyectoapp/wiki/HU003) |Reportar pago | Media | Alta | |
| [HU004](https://github.com/DWuiza/Proyectoapp/wiki/HU004) |Ver mis compras | Baja | Media | |
| [HU005](https://github.com/DWuiza/Proyectoapp/wiki/HU005) |Ver eventos disponibles | Baja | Alta | Jhon Michael Arias |




## HISTORIA DE USUARIO - 01 Crear evento
**Como** usuario  
**Quiero** crear un evento con hora, nombre evento, fecha, lugar y patrocinador del evento, número de boletas y número de boletas por cada una de las 3 ubicaciones  
**Para que** pueda ofrecer boletas a la venta  

**Criterios de aceptación:**
- Zona A: 200 mil COP
- Zona B: 100 mil COP
- Zona C: 50 mil COP
- Campos requeridos: nombre del evento, fecha, hora, lugar, patrocinador, número total de boletas, cantidades por zona

## HISTORIA DE USUARIO - 02 Comprar boletas (reserva)
**Como** usuario  
**Quiero** comprar boletas para un evento  
**Para que** pueda reservarlas y pagar después  

**Criterios de aceptación:**
- Datos requeridos: nombre del evento, identificación de la zona, número de boletas
- Permite seleccionar método de pago: tarjeta de crédito, débito o PSE
- Puedo comprar boletas de diferentes zonas, pero máximo 10 boletas en total
- Dentro del registro de la compra debo digitar nombre e identificación (cédula) del comprador
- Las boletas deben mantenerse reservadas para el usuario hasta 24 horas; si pasa ese tiempo deben quedar libres
- Para el tiempo de reserva se usará un archivo de propiedades

## HISTORIA DE USUARIO - 03 Reportar pago
**Como** usuario  
**Quiero** reportar el pago de las boletas reservadas  
**Para que** se registren como pagadas  

**Criterios de aceptación:**
- Solicitar número de identificación (cédula)
- Si existe en el sistema, permitir registrar el número de comprobante
- El valor pagado debe concordar exactamente con el valor de las boletas
- Las boletas se registran al comprador
- Se permitirá estrictamente un solo registro con el valor exacto

## HISTORIA DE USUARIO - 04 Ver mis compras
**Como** usuario  
**Quiero** ver listado de las compras de las boletas de los eventos que yo he realizado y ver su estado  
**Para que** sepa qué tengo reservado o pagado  

**Criterios de aceptación:**
- Mostrar: Nombre del evento, número de boletas compradas, ubicaciones (Ejemplo: K11), valor que se debe pagar, estado (reservada, pagada o cancelado por no pago), fecha del evento
- Ordenadas por fecha la más reciente primero

## HISTORIA DE USUARIO - 05 Ver eventos disponibles
**Como** usuario  
**Quiero** ver la lista de los eventos disponibles, con la fecha del evento, nombre del evento y boletas disponibles por zona (localidad)  
**Para que** pueda decidir y reservar boletas  

**Criterios de aceptación:**
- Desde la lista poder redirigir a la reserva de las boletas