|ID|Rol|Objetivo|Beneficio|
|-|-|-|-|
|01|Usuario Nuevo| Registrarme de forma segura en la plataforma |Acceder a los servicios en línea de la organización.|
|02|Usuario registrado| Actualizar mis datos personales (dirección, teléfono, correo)| Mantener mi información al día y recibir comunicaciones relevantes.|
|03|Usuario | Ver un resumen de mi cuenta (saldo, últimos movimientos)| Conocer el estado actual de mi cuenta al iniciar sesión.|
|04|Usuario| Consultar el historial detallado de mis transacciones| Llevar un control financiero de mis movimientos.|
|05|Usuario| Pagar servicios básicos (luz, agua, teléfono) a través de la plataforma| Evitar desplazamientos y gestionar mis pagos de forma digital.|
|06|Usuario| Realizar transferencias de dinero a otras cuentas| Evitar desplazamientos y gestionar mis pagos de forma digital.|
|07|Usuario| Recibir notificaciones claras (correo, SMS) después de cada operación importante| Confirmar que mis transacciones se realizaron correctamente y tener tranquilidad.|
|08|Usuario| Enviar una solicitud de soporte en línea (mensaje, chat)| Resolver mis dudas o reportar un problema de manera ágil.|
|09|Usuario| Ver el estado de mis solicitudes o incidentes reportados| Conocer el progreso de mi caso y cuándo será resuelto.|
|10|Administrador| Revisar y buscar usuarios registrados| Gestionar la base de datos de usuarios de manera eficiente.|
|11|Administrador| Bloquear o desbloquear temporalmente las cuentas de usuarios| Gestionar incidentes de seguridad y proteger las cuentas.|
|12|Administrador| Cambiar mi contraseña de manera segura| Proteger mi cuenta contra accesos no autorizados.|


## Criterios de Aceptación Detallados
Aquí se encuentran los criterios de aceptación para cada historia de usuario, los cuales especifican qué condiciones deben cumplirse para considerar una funcionalidad como "terminada".

### HU1: Registro Seguro
Como usuario nuevo, quiero registrarme de forma segura en la plataforma para acceder a mis servicios en línea.
Criterios de Aceptación:
* El sistema debe permitir el registro usando un correo electrónico y una contraseña segura.
* El sistema debe validar que el formato del correo electrónico sea correcto.
* El sistema debe solicitar la confirmación de la contraseña.
* El sistema debe enviar un correo de verificación al usuario para activar su cuenta.
* El usuario no podrá iniciar sesión hasta que su correo haya sido verificado.
* El sistema debe mostrar un mensaje claro de éxito o error al completar el registro.

### HU2: Actualización de Datos
Como usuario registrado, quiero actualizar mis datos personales (dirección, teléfono, correo) para mantener mi información al día y recibir comunicaciones relevantes.
Criterios de Aceptación:
* El usuario debe poder editar sus datos personales desde la sección de su perfil.
* Los campos a editar deben incluir: nombre, dirección, teléfono y correo electrónico.
* El sistema debe validar que los datos ingresados sean correctos (ej. formato de teléfono, correo).
* Se debe requerir una confirmación (ej. contraseña actual) para guardar los cambios.
* Al guardar, el sistema debe mostrar un mensaje de confirmación de los cambios.

### HU3: Resumen de Cuenta
Como usuario, quiero ver un resumen de mi cuenta (saldo, últimos movimientos) al iniciar sesión para conocer el estado actual de mi cuenta.
Criterios de Aceptación:
* El resumen debe ser la primera pantalla que el usuario vea después de iniciar sesión.
* Se debe mostrar el saldo actual de la cuenta de manera prominente.
* Se debe mostrar una lista de los 5 a 10 últimos movimientos o transacciones realizadas.
* Cada movimiento debe incluir fecha, concepto y monto.

### HU4: Historial de Transacciones
Como usuario, quiero consultar el historial detallado de mis transacciones para llevar un control financiero de mis movimientos.
Criterios de Aceptación:
* El usuario debe poder filtrar las transacciones por un rango de fechas (ej. último mes, últimos 6 meses, personalizado).
* La lista de transacciones debe ser paginada para facilitar la navegación.
* Cada transacción en la lista debe incluir la fecha, el tipo de operación (pago, transferencia), la descripción y el monto.
* Debe haber una opción para exportar el historial a un formato como PDF o CSV.

### HU5: Pago de Servicios
Como usuario, quiero poder pagar servicios básicos (luz, agua, teléfono) a través de la plataforma para evitar desplazamientos y gestionar mis pagos de forma digital.
Criterios de Aceptación:
* El usuario debe poder seleccionar el tipo de servicio y el proveedor.
* El sistema debe solicitar el número de referencia de la factura o servicio a pagar.
* Se debe mostrar un resumen del pago antes de la confirmación (monto, proveedor, etc.).
* El sistema debe validar que el pago se haya procesado con éxito y descontarlo del saldo de la cuenta.

### HU6: Transferencia Simple
Como usuario, quiero realizar transferencias de dinero a otras cuentas de forma sencilla y segura para mover fondos de forma digital.
Criterios de Aceptación:
* El usuario debe poder transferir dinero a cuentas propias o de terceros.
* El sistema debe solicitar el número de cuenta de destino y el monto a transferir.
* Se debe mostrar un resumen de la transferencia para que el usuario la confirme (cuenta, monto, etc.).
* Se debe aplicar un mecanismo de seguridad (ej. código SMS) para autorizar la transferencia.
* El sistema debe mostrar un mensaje de éxito o error al completar la operación.

### HU7: Notificaciones de Operaciones
Como usuario, quiero recibir notificaciones claras después de cada operación importante para confirmar que mis transacciones se realizaron correctamente y tener tranquilidad.
Criterios de Aceptación:
* El sistema debe enviar una notificación por correo electrónico o SMS después de cada pago, transferencia o cambio de datos importante.
* La notificación debe incluir los detalles de la operación (tipo, monto, fecha, estado).
* El contenido de la notificación debe ser claro y fácil de entender.

### HU8: Solicitud de Soporte
Como usuario, quiero enviar una solicitud de soporte en línea para resolver mis dudas o reportar un problema de manera ágil.
Criterios de Aceptación:
* Debe haber una sección visible en la plataforma para "Soporte" o "Ayuda".
* El usuario debe poder enviar un mensaje a través de un formulario con campos para su nombre, correo, asunto y descripción del problema.
* El sistema debe enviar una confirmación de recepción al usuario con un número de ticket o folio de seguimiento.

### HU9: Seguimiento de Incidentes
Como usuario, quiero ver el estado de mis solicitudes o incidentes reportados para conocer el progreso de mi caso y cuándo será resuelto.
Criterios de Aceptación:
* Debe haber una sección donde el usuario pueda ver una lista de sus solicitudes de soporte enviadas.
* Cada solicitud en la lista debe mostrar su estado actual (ej. "En proceso", "Resuelto", "Cerrado").
* El usuario debe poder ver el historial de las comunicaciones relacionadas con su ticket.

### HU10: Revisión de Usuarios (Admin)
Como administrador, quiero revisar y buscar usuarios registrados para gestionar la base de datos de usuarios de manera eficiente.
Criterios de Aceptación:
* El módulo de administración debe tener una sección para la gestión de usuarios.
* El administrador debe poder buscar usuarios por nombre, correo electrónico o número de cuenta.
* La lista de usuarios debe mostrar información básica (nombre, fecha de registro, estado de la cuenta).

### HU11: Bloqueo/Desbloqueo de Cuentas (Admin)
Como administrador, quiero bloquear o desbloquear temporalmente las cuentas de usuarios para gestionar incidentes de seguridad.
Criterios de Aceptación:
* En la vista de cada usuario, el administrador debe ver un botón o una opción para "Bloquear" o "Desbloquear" la cuenta.
* Al bloquear una cuenta, se debe solicitar al administrador que ingrese un motivo.
* El sistema debe impedir que el usuario bloqueado inicie sesión.
* Se debe registrar la acción (quién bloqueó la cuenta, cuándo y por qué) para auditoría.

### HU12: Cambio de Contraseña
Como usuario, quiero poder cambiar mi contraseña de manera segura para proteger mi cuenta contra accesos no autorizados.
Criterios de Aceptación:
* El usuario debe poder acceder a la opción de cambio de contraseña desde la configuración de su perfil.
* El sistema debe requerir la contraseña actual para verificar la identidad del usuario.
* Se debe solicitar la nueva contraseña y su confirmación.
* El sistema debe validar que la nueva contraseña cumpla con los requisitos de seguridad (longitud, caracteres especiales, etc.).
* Al cambiar la contraseña, el sistema debe cerrar la sesión del usuario en todos los dispositivos para una mayor seguridad.
