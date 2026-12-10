# Requerimientos - CaliTickets (Caso de Estudio B)

## Requerimientos Funcionales
- **RF-01:** Validar login con usuario `Operario` y contraseña `Caliventas` para abrir la segunda ventana.
- **RF-02:** Mostrar un carrusel de imágenes con mínimo 3 conciertos próximos en la pestaña *Eventos*.
- **RF-03:** Registrar cédula, primer nombre, primer apellido, evento y cantidad en *Comprar Boletas*.
- **RF-04:** Habilitar los selectores de Tarjeta Débito y Tarjeta Crédito solo al completar el registro.
- **RF-05:** Pasar la información de la compra confirmada a un área de resumen.
- **RF-06:** Redireccionar al login al hacer clic en *Cerrar sesión*.

## Requerimientos No Funcionales
- **RNF-01:** Separar responsabilidades bajo arquitectura MVC (`modelo`, `vista`, `controlador`).
- **RNF-02:** Mantener paleta de colores, tipografía y logo de la empresa.

## Requerimientos de Dominio
- **RD-01:** Por política de la organización, cada cédula registrada puede comprar máximo 3 boletas.

## Requerimientos de Interfaz
- **RI-01:** La ventana principal debe tener exactamente 3 pestañas superiores (*Eventos*, *Comprar Boletas*, *Cerrar sesión*).
