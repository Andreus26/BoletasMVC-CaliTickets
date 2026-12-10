# Especificación de Requerimientos — CaliTickets (`BoletasMVC`)

## 1. Requerimientos Funcionales (RF)
- **RF-01 (Inicio de sesión):** El sistema debe validar el usuario `Operario` y la contraseña `Caliventas`; si son correctos, desplegará automáticamente la ventana principal.
- **RF-02 (Carrusel de eventos):** La pestaña *Eventos* debe mostrar un carrusel interactivo con mínimo 3 conciertos próximos, incluyendo imagen, fecha y valor.
- **RF-03 (Formulario de compra):** La pestaña *Comprar Boletas* debe permitir registrar cédula, primer nombre, primer apellido, evento y cantidad de boletas.
- **RF-04 (Selección de método de pago):** Al completar válidamente el registro del cliente, se habilitarán 2 seleccionadores para elegir entre **Tarjeta Débito** o **Tarjeta Crédito**.
- **RF-05 (Área de compras):** Al confirmar la compra, la información completa debe pasar automáticamente al área de compras registradas.
- **RF-06 (Acerca de):** El sistema debe contar con una opción *Acerca de* que abra una ventana informativa con los datos de CaliTickets S.A.S., objetivo, misión, versión y fecha de actualización.
- **RF-07 (Cerrar sesión):** La pestaña *Cerrar sesión* debe cerrar la ventana principal, limpiar los campos y direccionar de nuevo al login.

## 2. Requerimientos No Funcionales (RNF)
- **RNF-01 (Arquitectura):** El desarrollo debe separar responsabilidades bajo el patrón **MVC** (`modelo`, `vista`, `controlador`) en Java Swing (Apache NetBeans).
- **RNF-02 (Identidad visual):** La GUI debe mantener paleta corporativa (`#1E1B4B`, `#7C3AED`, `#EC4899`), tipografía uniforme (`SansSerif` / `Monospaced`) y encabezado de la empresa.
- **RNF-03 (Validación en tiempo real):** El sistema debe bloquear mediante eventos de teclado (`KeyAdapter`) la entrada de caracteres no permitidos antes de procesar el registro.

## 3. Requerimientos de Dominio (RD)
- **RD-01 (Límite de boletas por cédula):** Por criterio interno de la organización, cada cédula registrada solo puede comprar máximo **3 boletas** en total.
- **RD-02 (Formato de cédula colombiana):** La cédula debe tener un mínimo de **6 dígitos** y un máximo de **10 dígitos** numéricos, sin letras ni espacios.
- **RD-03 (Formato de nombres):** El primer nombre y el primer apellido deben aceptar únicamente letras, sin números (ejemplo `5Andres`) ni espacios.

## 4. Requerimientos de Interfaz (RI)
- **RI-01 (Ventana de login):** Debe presentar campos de usuario, contraseña y botón de ingreso con mensajes claros de error ante credenciales inválidas.
- **RI-02 (Navegación superior):** La ventana principal debe contar exactamente con 3 pestañas en la parte superior (*Eventos*, *Comprar Boletas*, *Cerrar sesión*) y el botón *Acerca de* en la barra superior.
- **RI-03 (Bloqueo visual de pago):** Los seleccionadores *Tarjeta Débito* y *Tarjeta Crédito* y el botón *Confirmar Compra* deben mostrarse deshabilitados hasta completar el registro válido.
