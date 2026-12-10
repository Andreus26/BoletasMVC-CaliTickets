# CaliTickets — Sistema de Gestión de Venta de Boletas (`BoletasMVC`)

Aplicación de escritorio desarrollada en **Java Swing** con **Apache NetBeans** bajo el patrón arquitectónico **MVC (Modelo - Vista - Controlador)** para gestionar la venta de boletas de conciertos en Cali.

## Credenciales de acceso
- **Usuario:** `Operario`
- **Contraseña:** `Caliventas`

## Funcionalidades principales
- **Login:** Validación de operario para desplegar automáticamente la ventana principal.
- **Eventos:** Carrusel interactivo con 3 conciertos próximos, imagen, fecha y precio.
- **Comprar Boletas:** Formulario con validaciones en tiempo real (cédula colombiana de 6 a 10 dígitos sin letras ni espacios, nombres y apellidos solo con letras sin espacios, y límite máximo de **3 boletas por cédula**). Los selectores de **Tarjeta Débito** y **Tarjeta Crédito** se habilitan únicamente al completar un registro válido, pasando el comprobante al área de compras registradas.
- **Acerca de:** Ventana corporativa independiente con información de CaliTickets S.A.S., versión y fecha de actualización.
- **Cerrar sesión:** Cierra la ventana principal y regresa al login.

## Arquitectura del proyecto (`MVC`)
- `modelo/`: `Evento.java`, `Compra.java`, `GestionBoletas.java`
- `vista/`: `LoginView.java`, `PrincipalView.java`, `AcercaDeView.java`
- `controlador/`: `LoginController.java`, `VentaController.java`
- `imagenes/`: Recursos visuales del carrusel de conciertos

## Documentación
- Consulta los requerimientos funcionales, no funcionales, de dominio y de interfaz en [`REQUERIMIENTOS.md`](REQUERIMIENTOS.md) y en la pestaña **Issues** del repositorio.
