# Requerimientos

| Codigo | Descripción |Rol |Usuario Funcional |
|--------|-------------|----|------------------|
| RQ001 | Permite crear un evento registrando hora, nombre del evento, fecha, lugar, patrocinador, número de boletas y número de boletas por cada una de las 3 ubicaciones: Zona A ($200.000), Zona B ($100.000) y Zona C ($50.000).|Usuario |Vinni |
| RQ002 | Permite comprar boletas para un evento ingresando nombre del evento, identificación de la zona y número de boletas. El usuario puede seleccionar el método de pago (tarjeta de crédito, débito o PSE). Puede comprar boletas de diferentes zonas pero máximo 10. Debe registrar nombre e identificación del comprador (cedula). |Usuario |Vinni |
| RQ003 | Las boletas compradas se mantendrán reservadas para el usuario durante 24 horas. Si pasa ese tiempo sin reportar el pago, las boletas quedarán nuevamente disponibles. El tiempo se gestionará mediante un archivo de propiedades. |Usuario |Vinni |
| RQ004 | Permite reportar el pago de boletas reservadas solicitando el número de identificación del comprador. Si existe en el sistema, se podrá registrar el número de comprobante de pago. Solo se permitirá un registro si el valor pagado coincide exactamente con el valor de las boletas. |Usuario |Vinni |
| RQ005 | Permite ver el listado de compras realizadas mostrando: nombre del evento, número de boletas compradas, ubicaciones (ej: K11), valor a pagar, estado (reservada, pagada o cancelada por no pago) y fecha del evento. Las compras se ordenarán por fecha, mostrando primero la más reciente. |Usuario |Vinni |
| RQ006 | Permite visualizar la lista de eventos disponibles mostrando nombre del evento, fecha del evento y boletas disponibles por zona (A, B y C). Desde esta vista el usuario podrá redirigirse a la reserva de boletas. | Usuario| Vinni|
