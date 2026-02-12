Requerimientos: 
1. Como usuario quiero crear un evento con hora, nombre evento, fecha lugar y 
patrocinador del evento, numero de boletas y numero de boletas por cada una de las 3 
ubicaciones. 
Zona A :200 mil
Zona B: 100 mil
Zona C: 50 mil
2. Como usuario quiero comprar boletas para un evento, los datos requeridos son:
nombre del evento, identificación de la zona, y numero de boletas y también deberá
permitirme seleccionar el método de pago (tarjeta de crédito, débito o pse).
• Como usuario puedo comprar boletas de diferentes zonas, pero máximo puedo 
comprar 10.
• Dentro del registro de la compra debe digitar nombre e identificación 
comprador(cedula).
• Las boletas deben mantenerse reservadas para el usuario hasta 24 horas, si pasa 
ese tiempo deben quedar libres. (Para eso se usará un archivo de propiedades)
3. Como usuario quiero reportar el pago de las boletas reservadas para lo cual debe 
solicitarme mi número de identificación y si existe en el sistema permitirme registrar
el número de comprobante si el valor pagado concuerda con el valor de las boletas, las 
boletas se le registraran al comprador. Se permitirá estrictamente un solo registro con 
el valor exacto. 
4. Como usuario quisiera ver listado de las compras de las boletas de los eventos que 
yo he realizado y ver su estado: Nombre del evento, numero de boletas compradas, 
ubicaciones (Ejemplo: K11), valor que se debe pagar, el estado (reservada, pagada o
cancelado por no pago), fecha del evento.
• Ordenadas por fecha la más reciente. 
5. Como usuario quisiera ver la lista de los eventos disponibles, con la fecha del 
evento, nombre del evento y boletas disponibles por zona(localidad) y desde ahí poder 
redirigir a la reserva de las boletas.