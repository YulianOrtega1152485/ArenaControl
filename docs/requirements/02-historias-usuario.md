# Parte 2 de 8
# SRS — Historias de usuario

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-002  
**Versión:** 1.0  
**Documento relacionado:** SRS-AC-001 — Contexto y alcance  
**Estado:** Especificación funcional inicial

---

# 1. Organización del backlog

## 1.1. Distribución de historias de usuario

| Módulo | Identificador | Historias | Cantidad |
|---|---|---|---:|
| Autenticación y usuarios | MOD-01 | HU-01 a HU-08 | 8 |
| Sedes y canchas | MOD-02 | HU-09 a HU-12 | 4 |
| Disponibilidad y reservas | MOD-03 | HU-13 a HU-21 | 9 |
| Tarifas y descuentos | MOD-04 | HU-22 a HU-24 | 3 |
| Pagos y devoluciones | MOD-05 | HU-25 a HU-29 | 5 |
| Mantenimiento y bloqueos | MOD-06 | HU-30 a HU-32 | 3 |
| Notificaciones | MOD-07 | HU-33 a HU-34 | 2 |
| Reportes | MOD-08 | HU-35 a HU-38 | 4 |
| Auditoría y administración | MOD-09 | HU-39 a HU-40 | 2 |
| **Total** | | | **40** |

## 1.2. Clasificación de prioridades

| Prioridad | Interpretación |
|---|---|
| Alta | Funcionalidad indispensable para el funcionamiento, seguridad o integridad del negocio. |
| Media | Funcionalidad importante que no impide por sí sola la operación básica. |
| Baja | Funcionalidad complementaria que mejora la experiencia o productividad. |

## 1.3. Distribución preliminar de sprints

| Sprint | Enfoque |
|---|---|
| SP-01 | Autenticación, autorización y administración de usuarios. |
| SP-02 | Infraestructura deportiva, horarios, disponibilidad y precios. |
| SP-03 | Reservas, concurrencia, mantenimiento y consistencia operativa. |
| SP-04 | Pagos, devoluciones, notificaciones e integración de procesos. |
| SP-05 | Reportes, auditoría, pruebas integrales y estabilización. |

La distribución de sprints es una propuesta inicial de planificación técnica. Sus entregables definitivos se establecerán en la Parte 7.

## 1.4. Convenciones para criterios de aceptación

- **CA-XX.YY:** criterio de aceptación número YY de la historia XX.
- **CE-XX.YY:** caso de error número YY de la historia XX.
- Los criterios se expresan utilizando el formato Dado / Cuando / Entonces.
- Cada escenario deberá evaluarse de forma independiente, salvo indicación expresa.
- Las fechas, nombres y cantidades utilizadas son datos de referencia para las pruebas.
- Las fechas de enero de 2027 se evaluarán utilizando un contexto temporal de prueba controlado.
- Las políticas comerciales pendientes de aclaración no deberán darse por aprobadas.
- Los escenarios que dependan de dichas políticas deberán completarse una vez exista una decisión documentada del cliente.
- Los mecanismos técnicos necesarios para satisfacer los criterios serán responsabilidad del desarrollador.

---

# 2. MOD-01 — Autenticación y gestión de usuarios

---

## HU-01. Registro de clientes

| Atributo | Valor |
|---|---|
| Rol | ROL-00 — Visitante |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-01, OBJ-06, PR-05 |

**Como** visitante interesado en alquilar una cancha,  
**quiero** registrar una cuenta personal,  
**para** realizar reservas y consultar mis operaciones sin depender de un empleado.

### Criterios de aceptación

**CA-01.01 — Registro válido**

- **Dado:** que Felipe Hernández proporciona un nombre válido, el correo `felipe@example.com`, un teléfono válido y una contraseña que cumple la política de seguridad.
- **Cuando:** solicita registrar su cuenta.
- **Entonces:** el sistema registra un único cliente y establece su estado como pendiente de verificación de correo.

**CA-01.02 — Asignación de rol**

- **Dado:** que una persona realiza un registro mediante el mecanismo público.
- **Cuando:** finaliza el registro.
- **Entonces:** únicamente obtiene los privilegios correspondientes al rol Cliente.

**CA-01.03 — Identidad duplicada**

- **Dado:** que existe una cuenta asociada a `felipe@example.com`.
- **Cuando:** se recibe otra solicitud de registro utilizando el mismo correo.
- **Entonces:** no se crea una segunda cuenta ni se modifican las credenciales existentes.

**CA-01.04 — Verificación inicial**

- **Dado:** que el registro fue aceptado.
- **Cuando:** termina el proceso de registro.
- **Entonces:** el sistema genera una solicitud de verificación vinculada exclusivamente a la nueva cuenta.

**CA-01.05 — Registro simultáneo**

- **Dado:** que dos solicitudes utilizan el mismo correo electrónico y llegan simultáneamente.
- **Cuando:** ambas son procesadas.
- **Entonces:** existe como máximo una cuenta correspondiente a esa identidad.

### Casos de error

- **CE-01.01:** Se recibe un correo con formato inválido. El registro se rechaza sin crear una cuenta incompleta.
- **CE-01.02:** El visitante intenta asignarse el rol Administrador del sistema durante el registro. No obtiene privilegios administrativos.

---

## HU-02. Verificación del correo electrónico

| Atributo | Valor |
|---|---|
| Rol | ROL-01 — Cliente pendiente de verificación |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | MOD-01, OBJ-06 |

**Como** cliente recién registrado,  
**quiero** verificar mi correo electrónico,  
**para** demostrar que tengo acceso a la dirección asociada con mi cuenta.

### Criterios de aceptación

**CA-02.01 — Verificación válida**

- **Dado:** que Felipe posee una solicitud de verificación vigente.
- **Cuando:** presenta la credencial de verificación correspondiente.
- **Entonces:** su correo queda registrado como verificado.

**CA-02.02 — Reutilización**

- **Dado:** que una credencial de verificación ya fue utilizada exitosamente.
- **Cuando:** se presenta nuevamente.
- **Entonces:** no se produce una segunda activación ni se modifican otros datos de la cuenta.

**CA-02.03 — Credencial expirada**

- **Dado:** que la solicitud de verificación perdió su vigencia.
- **Cuando:** Felipe intenta utilizarla.
- **Entonces:** la cuenta permanece pendiente de verificación.

**CA-02.04 — Reenvío de verificación**

- **Dado:** que Felipe no recibió la comunicación inicial.
- **Cuando:** solicita una nueva verificación dentro de los límites autorizados.
- **Entonces:** el sistema genera una nueva solicitud válida.

**CA-02.05 — Asociación correcta**

- **Dado:** que Felipe y Laura poseen solicitudes de verificación diferentes.
- **Cuando:** se verifica correctamente la cuenta de Felipe.
- **Entonces:** el estado de verificación de Laura permanece sin cambios.

### Casos de error

- **CE-02.01:** Se presenta una credencial manipulada o inexistente. No se verifica ninguna cuenta.
- **CE-02.02:** Se realizan 100 solicitudes consecutivas de reenvío. El sistema aplica los controles de frecuencia configurados.

---

## HU-03. Inicio de sesión mediante JWT

| Atributo | Valor |
|---|---|
| Rol | Todos los usuarios registrados |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-02, RES-05, OBJ-06 |

**Como** usuario registrado,  
**quiero** iniciar sesión mediante mis credenciales,  
**para** acceder a las funcionalidades correspondientes a mis permisos.

### Criterios de aceptación

**CA-03.01 — Autenticación válida**

- **Dado:** que Felipe posee una cuenta activa, verificada y una contraseña correcta.
- **Cuando:** solicita iniciar sesión.
- **Entonces:** recibe un token de acceso y un token de renovación válidos.

**CA-03.02 — Identificación del usuario**

- **Dado:** que Felipe inició sesión correctamente.
- **Cuando:** consulta una funcionalidad protegida de su perfil.
- **Entonces:** el sistema identifica exclusivamente la cuenta asociada con su sesión.

**CA-03.03 — Cuenta suspendida**

- **Dado:** que una cuenta fue suspendida por un administrador autorizado.
- **Cuando:** su propietario presenta credenciales correctas.
- **Entonces:** no obtiene una nueva sesión autenticada.

**CA-03.04 — Cuenta no verificada**

- **Dado:** que un cliente todavía no ha verificado su correo electrónico.
- **Cuando:** solicita iniciar sesión.
- **Entonces:** no obtiene acceso a las funcionalidades protegidas.

**CA-03.05 — Información sensible**

- **Dado:** que el sistema autentica correctamente a un usuario.
- **Cuando:** entrega el resultado de la autenticación.
- **Entonces:** no expone contraseñas, hashes, secretos de firma ni datos sensibles innecesarios.

### Casos de error

- **CE-03.01:** Se introduce una contraseña incorrecta. No se emiten tokens válidos.
- **CE-03.02:** Se ejecutan intentos masivos de autenticación utilizando diferentes contraseñas. Se aplican los controles contra abuso sin revelar información innecesaria sobre las cuentas.

---

## HU-04. Renovación de sesiones

| Atributo | Valor |
|---|---|
| Rol | Todos los usuarios autenticados |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-04, RES-05 |

**Como** usuario autenticado,  
**quiero** renovar mi acceso cuando expire mi token,  
**para** continuar utilizando el sistema sin introducir nuevamente mis credenciales.

### Criterios de aceptación

**CA-04.01 — Renovación válida**

- **Dado:** que el token de acceso de Felipe expiró y su token de renovación continúa vigente.
- **Cuando:** solicita renovar su sesión.
- **Entonces:** obtiene un nuevo token de acceso válido.

**CA-04.02 — Expiración completa**

- **Dado:** que ambos tipos de token han expirado.
- **Cuando:** el usuario intenta renovar la sesión.
- **Entonces:** deberá autenticarse nuevamente.

**CA-04.03 — Usuario desactivado**

- **Dado:** que una cuenta fue desactivada después de iniciar sesión.
- **Cuando:** su propietario intenta renovar el acceso.
- **Entonces:** no se emiten nuevas credenciales válidas.

**CA-04.04 — Separación de credenciales**

- **Dado:** que el usuario posee únicamente un token de acceso.
- **Cuando:** intenta utilizarlo como credencial de renovación.
- **Entonces:** la operación es rechazada.

**CA-04.05 — Identidad conservada**

- **Dado:** que Felipe posee una credencial de renovación válida.
- **Cuando:** renueva su sesión.
- **Entonces:** la nueva sesión corresponde exclusivamente a Felipe y no incrementa sus privilegios autorizados.

### Casos de error

- **CE-04.01:** Se utiliza un token cuya integridad fue alterada. No se renueva la sesión.
- **CE-04.02:** Se utiliza un token de renovación previamente revocado. No se emiten nuevas credenciales.

---

## HU-05. Cierre y revocación de sesiones

| Atributo | Valor |
|---|---|
| Rol | Todos los usuarios autenticados |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-05, PER-56, RES-05 |

**Como** usuario autenticado,  
**quiero** cerrar y administrar mis sesiones,  
**para** impedir que credenciales antiguas permitan renovar accesos no deseados.

### Criterios de aceptación

**CA-05.01 — Cierre exitoso**

- **Dado:** que Felipe posee una sesión activa.
- **Cuando:** solicita cerrarla utilizando las credenciales correspondientes.
- **Entonces:** el token de renovación asociado queda invalidado.

**CA-05.02 — Renovación posterior al cierre**

- **Dado:** que Felipe cerró correctamente su sesión.
- **Cuando:** intenta renovar el acceso utilizando el token invalidado.
- **Entonces:** no obtiene una nueva sesión.

**CA-05.03 — Consulta de sesiones**

- **Dado:** que Felipe inició sesión desde su portátil y su teléfono.
- **Cuando:** consulta sus sesiones.
- **Entonces:** puede identificar ambas sin obtener los valores secretos de sus tokens.

**CA-05.04 — Revocación selectiva**

- **Dado:** que Felipe posee dos sesiones independientes.
- **Cuando:** solicita revocar específicamente la correspondiente al teléfono.
- **Entonces:** dicha sesión pierde su capacidad de renovación sin revocar involuntariamente la otra.

**CA-05.05 — Solicitud repetida**

- **Dado:** que una sesión ya fue cerrada.
- **Cuando:** se repite la solicitud de cierre.
- **Entonces:** no se reactiva la sesión ni se genera una nueva credencial.

### Casos de error

- **CE-05.01:** Felipe intenta revocar una sesión perteneciente a otro cliente. La operación es rechazada.
- **CE-05.02:** Se presenta una credencial manipulada durante el cierre de sesión. No se afecta ninguna sesión ajena.

El tratamiento del token de acceso previamente emitido después del cierre de sesión se especificará en la Parte 4.

---

## HU-06. Cambio de contraseña

| Atributo | Valor |
|---|---|
| Rol | Todos los usuarios autenticados |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-07, OBJ-06 |

**Como** usuario autenticado,  
**quiero** cambiar mi contraseña,  
**para** proteger mi cuenta cuando considere que mis credenciales pueden estar comprometidas.

### Criterios de aceptación

**CA-06.01 — Cambio válido**

- **Dado:** que Felipe conoce su contraseña actual.
- **Cuando:** proporciona dicha contraseña y una nueva que cumple la política de seguridad.
- **Entonces:** la nueva contraseña sustituye a la anterior.

**CA-06.02 — Credencial anterior**

- **Dado:** que la contraseña fue modificada exitosamente.
- **Cuando:** Felipe intenta iniciar una nueva sesión con la contraseña anterior.
- **Entonces:** la autenticación es rechazada.

**CA-06.03 — Nueva autenticación**

- **Dado:** que Felipe cambió correctamente su contraseña.
- **Cuando:** inicia sesión con la nueva contraseña.
- **Entonces:** obtiene acceso conforme a los permisos de su cuenta.

**CA-06.04 — Protección de información**

- **Dado:** que se realiza un cambio de contraseña.
- **Cuando:** se registra la operación en el historial correspondiente.
- **Entonces:** no quedan expuestas las contraseñas anteriores ni las nuevas.

**CA-06.05 — Fallo durante el cambio**

- **Dado:** que ocurre un fallo antes de completar la modificación.
- **Cuando:** finaliza la solicitud fallida.
- **Entonces:** la cuenta conserva una credencial válida y un estado consistente.

### Casos de error

- **CE-06.01:** La contraseña actual proporcionada es incorrecta. No se modifica ninguna credencial.
- **CE-06.02:** La nueva contraseña no cumple la política de seguridad. Se rechaza el cambio.

---

## HU-07. Recuperación de contraseña

| Atributo | Valor |
|---|---|
| Rol | Usuario registrado sin acceso a su cuenta |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-03, MOD-01 |

**Como** usuario que olvidó su contraseña,  
**quiero** recuperar el acceso mediante mi correo electrónico,  
**para** continuar utilizando mi cuenta sin solicitar una contraseña a un empleado.

### Criterios de aceptación

**CA-07.01 — Solicitud válida**

- **Dado:** que Felipe posee una cuenta registrada.
- **Cuando:** solicita recuperar su contraseña.
- **Entonces:** se genera una solicitud de recuperación vinculada a su identidad.

**CA-07.02 — Correo inexistente**

- **Dado:** que `desconocido@example.com` no pertenece a ninguna cuenta.
- **Cuando:** se solicita una recuperación utilizando esa dirección.
- **Entonces:** la respuesta pública no permite determinar que el usuario no existe.

**CA-07.03 — Restablecimiento exitoso**

- **Dado:** que Felipe posee una credencial de recuperación vigente.
- **Cuando:** proporciona una nueva contraseña válida.
- **Entonces:** recupera la posibilidad de autenticarse con esa contraseña.

**CA-07.04 — Uso único**

- **Dado:** que una credencial de recuperación fue utilizada exitosamente.
- **Cuando:** alguien intenta utilizarla nuevamente.
- **Entonces:** no puede modificar por segunda vez la contraseña.

**CA-07.05 — Aislamiento de cuentas**

- **Dado:** que Felipe solicita recuperar su contraseña.
- **Cuando:** completa el procedimiento.
- **Entonces:** no se modifican las credenciales ni los datos personales de otros usuarios.

### Casos de error

- **CE-07.01:** La credencial de recuperación está expirada. Se rechaza el restablecimiento.
- **CE-07.02:** Una persona realiza solicitudes automatizadas de recuperación contra cientos de correos. El sistema aplica los controles contra abuso correspondientes.

---

## HU-08. Consulta y actualización del perfil

| Atributo | Valor |
|---|---|
| Rol | Todos los usuarios autenticados |
| Prioridad | Media |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-06, PER-08, PER-G04 |

**Como** usuario registrado,  
**quiero** consultar y actualizar mi información personal autorizada,  
**para** mantener mis datos de contacto correctos.

### Criterios de aceptación

**CA-08.01 — Consulta personal**

- **Dado:** que Felipe inició sesión.
- **Cuando:** consulta su perfil.
- **Entonces:** recibe únicamente su información personal autorizada.

**CA-08.02 — Actualización válida**

- **Dado:** que Felipe posee el teléfono ficticio `3000000001`.
- **Cuando:** lo cambia por `3000000002`.
- **Entonces:** las consultas posteriores muestran el nuevo número.

**CA-08.03 — Actualización parcial**

- **Dado:** que el usuario tiene registrados nombre, apellido y teléfono.
- **Cuando:** solicita modificar únicamente su teléfono.
- **Entonces:** los demás datos permanecen intactos.

**CA-08.04 — Protección de privilegios**

- **Dado:** que Felipe tiene el rol Cliente.
- **Cuando:** actualiza su información personal.
- **Entonces:** su rol y autorizaciones no cambian como consecuencia de esa operación.

**CA-08.05 — Conservación de relaciones históricas**

- **Dado:** que Felipe posee cinco reservas anteriores.
- **Cuando:** modifica su nombre de contacto.
- **Entonces:** las cinco reservas continúan asociadas a la misma cuenta.

### Casos de error

- **CE-08.01:** Felipe intenta modificar el perfil de otro cliente mediante su identificador. La operación es rechazada.
- **CE-08.02:** Se proporciona un teléfono inválido. No se guarda la modificación.

---

# 3. MOD-02 — Administración de sedes y canchas

---

## HU-09. Consulta del catálogo deportivo

| Atributo | Valor |
|---|---|
| Rol | ROL-00 — Visitante |
| Prioridad | Alta |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-13, PER-14, OBJ-02 |

**Como** visitante,  
**quiero** consultar las sedes y canchas disponibles comercialmente,  
**para** encontrar una instalación adecuada para practicar mi deporte.

### Criterios de aceptación

**CA-09.01 — Consulta general**

- **Dado:** que existen las tres sedes y las ocho canchas del inventario inicial, todas activas.
- **Cuando:** el visitante consulta el catálogo general.
- **Entonces:** puede recuperar la información pública de las tres sedes y sus ocho instalaciones.

**CA-09.02 — Filtro por deporte**

- **Dado:** que existen dos canchas de pádel.
- **Cuando:** se filtra el catálogo por dicho deporte.
- **Entonces:** aparecen CAN-04 y CAN-05, sin incluir instalaciones de fútbol o baloncesto.

**CA-09.03 — Filtro por sede**

- **Dado:** que Arena Caobos posee dos canchas.
- **Cuando:** se consulta únicamente SED-03.
- **Entonces:** aparecen CAN-07 y CAN-08.

**CA-09.04 — Instalaciones desactivadas**

- **Dado:** que CAN-05 fue desactivada comercialmente.
- **Cuando:** se consulta el catálogo público de pádel.
- **Entonces:** CAN-05 no se presenta como una instalación contratable.

**CA-09.05 — Protección de datos internos**

- **Dado:** que un visitante consulta una cancha.
- **Cuando:** recibe su información.
- **Entonces:** no obtiene datos de clientes, movimientos financieros ni observaciones internas de empleados.

### Casos de error

- **CE-09.01:** Se consulta una sede inexistente. El sistema informa que el recurso no está disponible.
- **CE-09.02:** Se proporciona un filtro con un formato inválido. El sistema informa el problema sin exponer detalles internos.

---

## HU-10. Registro y administración de infraestructura deportiva

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Alta |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-26, PER-27, PER-28, OBJ-08 |

**Como** administrador de operaciones,  
**quiero** registrar y actualizar sedes y canchas,  
**para** incorporar nuevas instalaciones al catálogo empresarial.

### Criterios de aceptación

**CA-10.01 — Nueva sede**

- **Dado:** que Laura posee autorización específica para crear sedes.
- **Cuando:** registra Arena Los Patios como un nuevo establecimiento.
- **Entonces:** la empresa dispone de cuatro sedes registradas.

**CA-10.02 — Nueva cancha**

- **Dado:** que Arena Los Patios fue creada correctamente.
- **Cuando:** Laura registra una cancha de fútbol 5 con capacidad para diez jugadores.
- **Entonces:** la nueva instalación queda asociada al establecimiento correspondiente.

**CA-10.03 — Modificación autorizada**

- **Dado:** que CAN-01 tiene el nombre La Bombonera.
- **Cuando:** Laura lo modifica por La Bombonera Norte.
- **Entonces:** las consultas posteriores muestran el nuevo nombre.

**CA-10.04 — Conservación histórica**

- **Dado:** que CAN-01 posee 120 reservas históricas.
- **Cuando:** se actualiza su información descriptiva.
- **Entonces:** las 120 reservas permanecen asociadas a la instalación original.

**CA-10.05 — Expansión operativa**

- **Dado:** que una nueva cancha cuenta con la configuración comercial y operativa requerida.
- **Cuando:** se incorpora al catálogo.
- **Entonces:** puede participar en las operaciones normales de disponibilidad y reservas sin modificaciones del software.

### Casos de error

- **CE-10.01:** Se intenta registrar una cancha con capacidad negativa. No se crea la instalación.
- **CE-10.02:** Un operador intenta crear una nueva sede. La operación es rechazada por falta de autorización.

---

## HU-11. Configuración de horarios de funcionamiento

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Alta |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-30, OBJ-02 |

**Como** administrador de operaciones,  
**quiero** establecer los horarios de funcionamiento de las instalaciones,  
**para** impedir que se comercialicen servicios fuera del horario autorizado.

### Criterios de aceptación

**CA-11.01 — Configuración habitual**

- **Dado:** que Arena Atalaya funciona de 06:00 a 23:00.
- **Cuando:** se configura dicho horario.
- **Entonces:** la disponibilidad comercial se encuentra limitada al intervalo autorizado.

**CA-11.02 — Horario diferenciado**

- **Dado:** que Arena Atalaya operará los domingos de 08:00 a 18:00.
- **Cuando:** se configura esa condición.
- **Entonces:** las consultas dominicales utilizan el horario diferenciado.

**CA-11.03 — Día no operativo**

- **Dado:** que una sede no prestará servicios durante una fecha determinada.
- **Cuando:** se configura dicha excepción.
- **Entonces:** no ofrece disponibilidad comercial para esa fecha.

**CA-11.04 — Cambio con reservas existentes**

- **Dado:** que existe una reserva confirmada entre 21:00 y 22:00.
- **Cuando:** Laura intenta reducir el horario de cierre a las 20:00 para esa fecha.
- **Entonces:** el sistema identifica el compromiso afectado y no lo elimina silenciosamente.

**CA-11.05 — Aislamiento entre sedes**

- **Dado:** que Arena Caobos y Arena Atalaya tienen horarios independientes.
- **Cuando:** se modifica el horario de Arena Caobos.
- **Entonces:** los horarios de Arena Atalaya permanecen sin cambios.

### Casos de error

- **CE-11.01:** Se intenta registrar un horario con una hora inexistente, como 28:00. El sistema rechaza la configuración.
- **CE-11.02:** Un administrador asignado únicamente a SED-01 intenta modificar los horarios de SED-02. Se rechaza la operación.

---

## HU-12. Desactivación y reactivación de instalaciones

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Media |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-29, CGA-06 |

**Como** administrador de operaciones,  
**quiero** retirar temporal o indefinidamente instalaciones del catálogo,  
**para** evitar nuevas contrataciones de servicios que ya no se ofrecen.

### Criterios de aceptación

**CA-12.01 — Desactivación**

- **Dado:** que CAN-08 está activa y no posee compromisos futuros pendientes.
- **Cuando:** Laura solicita desactivarla.
- **Entonces:** la cancha deja de ofrecerse comercialmente.

**CA-12.02 — Conservación histórica**

- **Dado:** que CAN-08 posee 200 reservas anteriores.
- **Cuando:** se desactiva.
- **Entonces:** las reservas y sus movimientos financieros permanecen consultables por usuarios autorizados.

**CA-12.03 — Reactivación**

- **Dado:** que CAN-08 fue desactivada.
- **Cuando:** se autoriza su regreso a la operación.
- **Entonces:** puede volver a comercializarse bajo su configuración vigente.

**CA-12.04 — Compromisos futuros**

- **Dado:** que una instalación posee tres reservas confirmadas para fechas posteriores.
- **Cuando:** se solicita su desactivación.
- **Entonces:** el sistema identifica las reservas afectadas antes de considerar completada la operación.

**CA-12.05 — Trazabilidad**

- **Dado:** que una cancha cambia de estado operativo.
- **Cuando:** se consulta su historial.
- **Entonces:** se identifica quién autorizó el cambio, cuándo ocurrió y cuál fue su motivo.

### Casos de error

- **CE-12.01:** Se intenta eliminar definitivamente una cancha con historial financiero. No se destruye la información histórica.
- **CE-12.02:** Un cliente intenta reactivar una instalación. La operación es rechazada.

---

# 4. MOD-03 — Disponibilidad y reservas

---

## HU-13. Consulta de disponibilidad

| Atributo | Valor |
|---|---|
| Rol | ROL-00 — Visitante |
| Prioridad | Alta |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-15, PR-01, OBJ-02 |

**Como** persona interesada en reservar,  
**quiero** conocer los intervalos disponibles de una cancha,  
**para** seleccionar un horario que pueda contratar.

### Criterios de aceptación

**CA-13.01 — Intervalo disponible**

- **Dado:** que CAN-01 opera de 06:00 a 23:00 y no posee compromisos ni bloqueos el 12 de enero de 2027 entre 15:00 y 16:00.
- **Cuando:** se consulta dicho intervalo.
- **Entonces:** se informa que está disponible.

**CA-13.02 — Intervalo ocupado**

- **Dado:** que existe una reserva confirmada de 18:00 a 19:00.
- **Cuando:** se consulta ese mismo intervalo para la misma cancha.
- **Entonces:** no se presenta como disponible.

**CA-13.03 — Ocupación parcial**

- **Dado:** que una cancha está reservada de 18:00 a 19:00.
- **Cuando:** se consulta un intervalo de 17:30 a 18:30.
- **Entonces:** no se ofrece el intervalo completo como disponible.

**CA-13.04 — Canchas independientes**

- **Dado:** que CAN-01 está ocupada de 18:00 a 19:00 y CAN-03 no posee restricciones para ese horario.
- **Cuando:** se consultan ambas instalaciones.
- **Entonces:** CAN-01 aparece ocupada y CAN-03 disponible.

**CA-13.05 — Bloqueo operativo**

- **Dado:** que CAN-01 posee un mantenimiento de 10:00 a 12:00.
- **Cuando:** se consulta la disponibilidad entre 11:00 y 12:00.
- **Entonces:** el intervalo no aparece como contratable.

### Casos de error

- **CE-13.01:** Se consulta un intervalo que finaliza antes de comenzar. Se rechaza la solicitud.
- **CE-13.02:** Se consulta una fecha inexistente, como el 30 de febrero de 2027. El sistema informa que la fecha es inválida.

**Dependencia:** PA-01 determina qué duraciones e intervalos deberán ofrecerse comercialmente.

---

## HU-14. Creación de una reserva en línea

| Atributo | Valor |
|---|---|
| Rol | ROL-01 — Cliente |
| Prioridad | Alta |
| Sprint sugerido | SP-03 |
| Trazabilidad | PER-16, PR-01, OBJ-01 |

**Como** cliente autenticado,  
**quiero** solicitar una reserva sobre una cancha disponible,  
**para** asegurar un horario de práctica deportiva.

### Criterios de aceptación

**CA-14.01 — Reserva válida**

- **Dado:** que Felipe está autenticado y CAN-01 se encuentra disponible el 12 de enero de 2027 entre 18:00 y 19:00.
- **Cuando:** solicita una reserva de ese intervalo bajo las condiciones comerciales vigentes.
- **Entonces:** se registra una reserva con referencia única, titular identificado, precio aplicable y estado inicial correspondiente.

**CA-14.02 — Solicitudes simultáneas**

- **Dado:** que Felipe y Camila intentan contratar exactamente la misma cancha y horario.
- **Cuando:** las solicitudes son procesadas concurrentemente.
- **Entonces:** no se generan dos compromisos incompatibles sobre la instalación.

**CA-14.03 — Solapamiento parcial**

- **Dado:** que CAN-01 posee un compromiso vigente entre 18:00 y 19:00.
- **Cuando:** otro cliente solicita reservar de 18:30 a 19:30.
- **Entonces:** la nueva solicitud no obtiene un compromiso incompatible con el existente.

**CA-14.04 — Repetición accidental**

- **Dado:** que Felipe envía una solicitud y pierde la conexión antes de recibir la respuesta.
- **Cuando:** reintenta la misma operación identificable.
- **Entonces:** no se generan reservas adicionales indebidas.

**CA-14.05 — Fallo durante el registro**

- **Dado:** que ocurre un fallo antes de completar la creación.
- **Cuando:** la operación termina sin éxito.
- **Entonces:** no queda una reserva parcial que bloquee indebidamente la disponibilidad o comprometa información financiera.

### Casos de error

- **CE-14.01:** Un visitante intenta crear una reserva sin autenticarse. No se registra ninguna contratación.
- **CE-14.02:** Un cliente intenta modificar el precio calculado de $65.000 a $1.000 mediante la solicitud. No obtiene una reserva con un importe no autorizado.

**Dependencias:** PA-01, PA-03, PA-06 y PA-08.

---

## HU-15. Registro de reservas presenciales

| Atributo | Valor |
|---|---|
| Rol | ROL-02 — Operador de sede |
| Prioridad | Alta |
| Sprint sugerido | SP-03 |
| Trazabilidad | PER-17, FL-02 |

**Como** operador de sede,  
**quiero** registrar reservas en representación de clientes,  
**para** atender las solicitudes realizadas presencialmente o por teléfono.

### Criterios de aceptación

**CA-15.01 — Registro autorizado**

- **Dado:** que Daniela está asignada a Arena Atalaya y CAN-02 está disponible.
- **Cuando:** registra una reserva para Felipe el 13 de enero de 2027 de 20:00 a 21:00.
- **Entonces:** la reserva queda vinculada al cliente y se identifica a Daniela como responsable del registro.

**CA-15.02 — Precio comercial**

- **Dado:** que la tarifa aplicable de CAN-02 es $90.000.
- **Cuando:** Daniela registra una reserva de una hora sin descuentos autorizados.
- **Entonces:** el importe contratado corresponde a $90.000.

**CA-15.03 — Concurrencia entre canales**

- **Dado:** que Daniela registra una reserva presencial mientras Felipe solicita en línea el mismo horario.
- **Cuando:** ambas operaciones se procesan simultáneamente.
- **Entonces:** no se producen compromisos incompatibles.

**CA-15.04 — Consulta posterior**

- **Dado:** que una reserva presencial fue registrada para Felipe.
- **Cuando:** Felipe consulta su historial autenticado.
- **Entonces:** puede identificar la reserva correspondiente a su cuenta.

**CA-15.05 — Identificación del canal**

- **Dado:** que una reserva fue registrada por un empleado.
- **Cuando:** un administrador consulta su historial.
- **Entonces:** puede distinguirla de una reserva realizada directamente por el cliente.

### Casos de error

- **CE-15.01:** Daniela intenta crear una reserva en Arena Guaimaral sin estar asignada a esa sede. La operación es rechazada.
- **CE-15.02:** Se intenta registrar una reserva utilizando la identidad de un cliente inexistente. No se crea una asociación inválida.

**Dependencia:** PA-02. El tratamiento de clientes sin cuenta permanece pendiente de definición.

---

## HU-16. Confirmación de reservas

| Atributo | Valor |
|---|---|
| Rol | ROL-02 y ROL-03 |
| Prioridad | Alta |
| Sprint sugerido | SP-04 |
| Trazabilidad | PER-19, CGA-04, CGA-05 |

**Como** empleado autorizado,  
**quiero** confirmar reservas que cumplan las condiciones comerciales,  
**para** asegurar que los compromisos con los clientes sean válidos.

### Criterios de aceptación

**CA-16.01 — Confirmación autorizada**

- **Dado:** que una reserva está pendiente y cumple todas las condiciones comerciales y financieras exigidas.
- **Cuando:** Daniela solicita confirmarla.
- **Entonces:** la reserva cambia correctamente a confirmada.

**CA-16.02 — Pago insuficiente**

- **Dado:** que una reserva no cumple el requisito económico vigente.
- **Cuando:** se intenta confirmar.
- **Entonces:** permanece sin confirmar.

**CA-16.03 — Confirmación simultánea**

- **Dado:** que dos empleados intentan confirmar la misma reserva al mismo tiempo.
- **Cuando:** se procesan ambas solicitudes.
- **Entonces:** existe una única transición efectiva y no se duplican sus consecuencias comerciales.

**CA-16.04 — Reserva expirada**

- **Dado:** que una reserva perdió su vigencia conforme a la política aplicable.
- **Cuando:** un operador intenta confirmarla mediante el procedimiento ordinario.
- **Entonces:** no se confirma un compromiso inválido.

**CA-16.05 — Disponibilidad consistente**

- **Dado:** que una reserva se confirma correctamente.
- **Cuando:** otro cliente consulta la disponibilidad de la cancha y el mismo intervalo.
- **Entonces:** el horario comprometido no aparece como libre.

### Casos de error

- **CE-16.01:** Un cliente intenta modificar directamente su reserva al estado confirmada. No obtiene una confirmación no autorizada.
- **CE-16.02:** Un operador intenta confirmar una reserva cancelada. Se rechaza la transición incompatible.

---

## HU-17. Expiración de reservas pendientes

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Alta |
| Sprint sugerido | SP-03 |
| Trazabilidad | GL-09, GL-13, PR-06 |

**Como** administrador de operaciones,  
**quiero** que las reservas pendientes pierdan su vigencia cuando incumplan sus condiciones temporales,  
**para** evitar que las canchas permanezcan bloqueadas indefinidamente.

### Criterios de aceptación

**CA-17.01 — Expiración correspondiente**

- **Dado:** que una reserva pendiente posee un vencimiento establecido para las 15:30.
- **Cuando:** transcurre ese momento sin satisfacer las condiciones exigidas.
- **Entonces:** pierde su vigencia conforme a la política comercial aplicable.

**CA-17.02 — Liberación comercial**

- **Dado:** que una reserva pendiente expiró y era la única restricción sobre un intervalo.
- **Cuando:** otro cliente consulta el horario.
- **Entonces:** el intervalo vuelve a estar disponible.

**CA-17.03 — Reserva previamente confirmada**

- **Dado:** que Felipe confirmó su reserva antes del vencimiento.
- **Cuando:** se alcanza la hora inicialmente establecida para expirar.
- **Entonces:** su reserva confirmada no pierde vigencia por ese vencimiento.

**CA-17.04 — Confirmación concurrente con expiración**

- **Dado:** que una confirmación y una expiración intentan afectar la misma reserva simultáneamente.
- **Cuando:** ambas operaciones son evaluadas.
- **Entonces:** se obtiene un único estado final válido conforme a las condiciones temporales aplicables.

**CA-17.05 — Conservación histórica**

- **Dado:** que una reserva pendiente expiró.
- **Cuando:** un administrador consulta su historial.
- **Entonces:** puede identificar la solicitud original y la causa de su pérdida de vigencia.

### Casos de error

- **CE-17.01:** Una solicitud intenta expirar una reserva antes de su vencimiento sin autorización. No se ejecuta una expiración indebida.
- **CE-17.02:** El procesamiento de expiraciones falla temporalmente. No deben aceptarse confirmaciones inválidas únicamente porque el estado registrado todavía no fue actualizado.

---

## HU-18. Consulta del historial de reservas

| Atributo | Valor |
|---|---|
| Rol | ROL-01 — Cliente |
| Prioridad | Media |
| Sprint sugerido | SP-03 |
| Trazabilidad | PER-18, PER-46, OBJ-05 |

**Como** cliente autenticado,  
**quiero** consultar mis reservas actuales e históricas,  
**para** conocer mis próximos compromisos y operaciones anteriores.

### Criterios de aceptación

**CA-18.01 — Historial propio**

- **Dado:** que Felipe posee ocho reservas y Camila posee cuatro.
- **Cuando:** Felipe consulta su historial.
- **Entonces:** únicamente obtiene sus ocho reservas, considerando la paginación aplicable.

**CA-18.02 — Filtro por estado**

- **Dado:** que Felipe posee cinco reservas confirmadas y tres canceladas.
- **Cuando:** filtra por reservas canceladas.
- **Entonces:** obtiene las tres reservas correspondientes.

**CA-18.03 — Filtro por fechas**

- **Dado:** que Felipe tiene reservas en diciembre de 2026 y enero de 2027.
- **Cuando:** solicita aquellas cuyo servicio corresponde a enero de 2027.
- **Entonces:** no aparecen reservas correspondientes a diciembre.

**CA-18.04 — Detalle individual**

- **Dado:** que Felipe posee una reserva para CAN-02.
- **Cuando:** consulta su detalle.
- **Entonces:** puede identificar sede, cancha, intervalo contratado, importe, estado y condiciones comerciales pertinentes.

**CA-18.05 — Historial vacío**

- **Dado:** que un cliente recién registrado no posee reservas.
- **Cuando:** consulta su historial.
- **Entonces:** obtiene un resultado vacío válido.

### Casos de error

- **CE-18.01:** Felipe intenta consultar una reserva de Camila utilizando directamente su referencia. No obtiene información ajena.
- **CE-18.02:** Se solicita una cantidad de resultados superior al límite autorizado de paginación. El sistema aplica la política establecida para ese límite.

---

## HU-19. Cancelación de reservas

| Atributo | Valor |
|---|---|
| Rol | ROL-01, ROL-02 y ROL-03 |
| Prioridad | Alta |
| Sprint sugerido | SP-03 |
| Trazabilidad | PER-20, PER-21, PR-04 |

**Como** cliente que no puede asistir,  
**quiero** solicitar la cancelación de mi reserva,  
**para** liberar el horario y conocer las consecuencias comerciales correspondientes.

### Criterios de aceptación

**CA-19.01 — Cancelación admisible**

- **Dado:** que Felipe posee una reserva futura que cumple las condiciones de cancelación ordinaria.
- **Cuando:** solicita cancelarla.
- **Entonces:** se cancela la reserva y se registra el motivo correspondiente.

**CA-19.02 — Liberación del intervalo**

- **Dado:** que una reserva fue cancelada exitosamente y no existe otro bloqueo sobre el intervalo.
- **Cuando:** otro cliente consulta la disponibilidad.
- **Entonces:** puede contratar ese horario.

**CA-19.03 — Cancelación con pagos**

- **Dado:** que Felipe pagó $40.000 por una reserva de $90.000.
- **Cuando:** la cancela.
- **Entonces:** el pago histórico permanece registrado y se determina su tratamiento conforme a la política de devoluciones.

**CA-19.04 — Solicitud repetida**

- **Dado:** que una reserva ya fue cancelada.
- **Cuando:** se repite la misma solicitud de cancelación.
- **Entonces:** no se generan devoluciones, penalizaciones ni cambios duplicados.

**CA-19.05 — Cancelación simultánea con otra operación**

- **Dado:** que Daniela intenta confirmar una reserva mientras Felipe solicita cancelarla.
- **Cuando:** se procesan las solicitudes concurrentemente.
- **Entonces:** la reserva termina en un estado coherente y sus consecuencias comerciales no resultan contradictorias.

### Casos de error

- **CE-19.01:** Un cliente intenta cancelar una reserva perteneciente a otra persona. La operación es rechazada.
- **CE-19.02:** Se intenta aplicar una cancelación ordinaria a una reserva finalizada. No se altera su estado histórico.

**Dependencias:** PA-04, PA-06 y PA-07.

---

## HU-20. Reprogramación de reservas

| Atributo | Valor |
|---|---|
| Rol | ROL-01, ROL-02 y ROL-03 |
| Prioridad | Alta |
| Sprint sugerido | SP-03 |
| Trazabilidad | PER-22, PER-23, CGA-07 |

**Como** cliente con una reserva vigente,  
**quiero** solicitar un cambio de horario o instalación,  
**para** adaptar mi contratación a nuevas circunstancias.

### Criterios de aceptación

**CA-20.01 — Cambio válido**

- **Dado:** que Felipe posee una reserva para CAN-01 el 12 de enero de 2027 de 18:00 a 19:00 y el horario de 20:00 a 21:00 está disponible.
- **Cuando:** solicita una reprogramación que cumple las condiciones comerciales.
- **Entonces:** la contratación queda asociada al nuevo horario y se conserva el historial del cambio.

**CA-20.02 — Horario solicitado ocupado**

- **Dado:** que Felipe posee una reserva válida.
- **Cuando:** intenta trasladarla a un horario ocupado.
- **Entonces:** no obtiene el nuevo horario y conserva su contratación original.

**CA-20.03 — Diferencia económica**

- **Dado:** que la contratación original tiene un importe de $65.000 y el horario solicitado tiene un precio de referencia de $90.000.
- **Cuando:** Felipe solicita la reprogramación.
- **Entonces:** puede conocer las consecuencias económicas aplicables antes de asumir el nuevo compromiso.

**CA-20.04 — Fallo intermedio**

- **Dado:** que ocurre un fallo durante la reprogramación.
- **Cuando:** la operación termina sin éxito.
- **Entonces:** no se pierde la reserva original ni se compromete indebidamente el nuevo intervalo.

**CA-20.05 — Concurrencia**

- **Dado:** que Felipe y Camila solicitan trasladar sus reservas al mismo horario.
- **Cuando:** las solicitudes se procesan simultáneamente.
- **Entonces:** no se generan dos compromisos incompatibles y las operaciones rechazadas conservan sus reservas originales.

### Casos de error

- **CE-20.01:** Se intenta reprogramar una reserva cancelada utilizando el procedimiento ordinario. Se rechaza el cambio.
- **CE-20.02:** El nuevo horario se encuentra fuera del funcionamiento autorizado. La reserva original permanece intacta.

**Dependencias:** PA-01, PA-04 y PA-07.

---

## HU-21. Registro de asistencia e inasistencia

| Atributo | Valor |
|---|---|
| Rol | ROL-02 y ROL-03 |
| Prioridad | Alta |
| Sprint sugerido | SP-03 |
| Trazabilidad | PER-24, PER-25, PR-07 |

**Como** operador de sede,  
**quiero** registrar si los clientes utilizaron las instalaciones contratadas,  
**para** mantener un historial confiable del cumplimiento de las reservas.

### Criterios de aceptación

**CA-21.01 — Asistencia registrada**

- **Dado:** que Felipe posee una reserva confirmada para CAN-01.
- **Cuando:** Daniela registra su llegada dentro de las condiciones autorizadas.
- **Entonces:** queda evidencia de la asistencia, su fecha y el empleado responsable.

**CA-21.02 — Finalización del servicio**

- **Dado:** que el servicio correspondiente a la reserva concluyó.
- **Cuando:** se registra su finalización conforme al procedimiento autorizado.
- **Entonces:** la reserva queda identificada como un servicio finalizado.

**CA-21.03 — Inasistencia**

- **Dado:** que un cliente no se presenta y se cumplen las condiciones para declarar una inasistencia.
- **Cuando:** Daniela registra ese resultado.
- **Entonces:** la reserva queda identificada como inasistencia.

**CA-21.04 — Solicitudes duplicadas**

- **Dado:** que la asistencia ya fue registrada.
- **Cuando:** Daniela repite accidentalmente la operación.
- **Entonces:** no se contabilizan dos asistencias para el mismo servicio.

**CA-21.05 — Información para reportes**

- **Dado:** que una sede tiene diez servicios finalizados y dos inasistencias en una fecha.
- **Cuando:** se consulta su historial operativo.
- **Entonces:** ambos resultados pueden distinguirse y contabilizarse correctamente.

### Casos de error

- **CE-21.01:** Un operador intenta registrar una inasistencia antes de que se cumplan las condiciones temporales exigidas. Se rechaza la operación.
- **CE-21.02:** Un cliente intenta registrar directamente su propia asistencia. No modifica el resultado operativo.

**Dependencias:** PA-01, PA-05 y PA-06.

---

# 5. MOD-04 — Tarifas y descuentos

---

## HU-22. Administración de tarifas

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Alta |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-33, CGA-06 |

**Como** administrador de operaciones,  
**quiero** configurar tarifas según cancha, horario y vigencia,  
**para** adaptar los precios a las condiciones comerciales de la empresa.

### Criterios de aceptación

**CA-22.01 — Tarifa base**

- **Dado:** que CAN-01 posee una tarifa base de $65.000 por hora.
- **Cuando:** se consulta un horario sin condiciones especiales.
- **Entonces:** se obtiene la tarifa base aplicable.

**CA-22.02 — Tarifa diferenciada**

- **Dado:** que se configuró una tarifa de $85.000 para los viernes de 18:00 a 22:00.
- **Cuando:** se consulta una hora incluida en esa franja.
- **Entonces:** se identifica la tarifa especial correspondiente.

**CA-22.03 — Vigencia futura**

- **Dado:** que una modificación tarifaria comienza el 1 de febrero de 2027.
- **Cuando:** se cotiza un servicio correspondiente al 25 de enero de 2027.
- **Entonces:** no se aplica anticipadamente la nueva tarifa.

**CA-22.04 — Conservación del precio contratado**

- **Dado:** que Felipe posee una reserva confirmada por $65.000.
- **Cuando:** la tarifa de referencia se incrementa a $80.000.
- **Entonces:** su reserva no cambia automáticamente a $80.000.

**CA-22.05 — Tarifas incompatibles**

- **Dado:** que existen dos tarifas potencialmente aplicables al mismo horario y no hay una precedencia comercial definida.
- **Cuando:** se intenta establecer el precio definitivo.
- **Entonces:** el sistema no selecciona arbitrariamente un importe contradictorio.

### Casos de error

- **CE-22.01:** Se intenta registrar una tarifa de -$20.000. La configuración es rechazada.
- **CE-22.02:** Un operador de sede intenta cambiar una tarifa. No obtiene autorización.

---

## HU-23. Administración de promociones y descuentos

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Media |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-34, MOD-04 |

**Como** administrador de operaciones,  
**quiero** configurar promociones con condiciones de elegibilidad,  
**para** incentivar la contratación de instalaciones deportivas.

### Criterios de aceptación

**CA-23.01 — Descuento porcentual**

- **Dado:** que existe una promoción autorizada del 10% aplicable a una reserva de $80.000.
- **Cuando:** un cliente elegible consulta el precio.
- **Entonces:** obtiene un descuento de $8.000 y un importe de $72.000.

**CA-23.02 — Vigencia**

- **Dado:** que una promoción finaliza el 31 de enero de 2027.
- **Cuando:** se intenta utilizar para una operación fuera de sus condiciones temporales.
- **Entonces:** el descuento no se aplica.

**CA-23.03 — Restricción por instalación**

- **Dado:** que una promoción únicamente aplica a CAN-04.
- **Cuando:** un cliente consulta una reserva en CAN-06.
- **Entonces:** no obtiene el descuento restringido a CAN-04.

**CA-23.04 — Límite de utilización**

- **Dado:** que una promoción autorizada permite exactamente 20 utilizaciones y existen 19 consumos efectivos.
- **Cuando:** dos clientes intentan consumir simultáneamente la última utilización disponible.
- **Entonces:** el límite de 20 no es superado.

**CA-23.05 — Conservación histórica**

- **Dado:** que Felipe contrató una reserva con un descuento autorizado.
- **Cuando:** la promoción es desactivada posteriormente.
- **Entonces:** se conserva el descuento efectivamente contratado.

### Casos de error

- **CE-23.01:** Se intenta configurar un descuento porcentual superior al 100%. La configuración se rechaza.
- **CE-23.02:** Se proporciona una promoción inexistente o no aplicable. No se concede un descuento indebido.

---

## HU-24. Cotización de una reserva

| Atributo | Valor |
|---|---|
| Rol | ROL-00 y ROL-01 |
| Prioridad | Alta |
| Sprint sugerido | SP-02 |
| Trazabilidad | MOD-04, FL-01 |

**Como** persona interesada en reservar,  
**quiero** conocer el precio detallado antes de contratar,  
**para** tomar una decisión informada.

### Criterios de aceptación

**CA-24.01 — Cotización ordinaria**

- **Dado:** que CAN-01 tiene una tarifa aplicable de $65.000 por hora.
- **Cuando:** se cotiza una hora sin promociones.
- **Entonces:** el importe informado es de $65.000.

**CA-24.02 — Cotización con descuento**

- **Dado:** que una reserva cuesta $90.000 y posee un descuento autorizado del 20%.
- **Cuando:** se solicita su cotización.
- **Entonces:** se informa un descuento de $18.000 y un total de $72.000.

**CA-24.03 — Desglose comercial**

- **Dado:** que una cotización incluye una tarifa especial y un descuento.
- **Cuando:** el cliente consulta su resultado.
- **Entonces:** puede distinguir el precio aplicable, la reducción y el importe final.

**CA-24.04 — Cambio posterior de precio**

- **Dado:** que Felipe recibió una cotización de $65.000 y la tarifa cambia a $70.000 antes de contratar.
- **Cuando:** intenta formalizar la reserva.
- **Entonces:** el sistema identifica la diferencia y aplica la política vigente sobre validez de cotizaciones.

**CA-24.05 — Consulta sin contratación**

- **Dado:** que un visitante cotiza cinco horarios diferentes.
- **Cuando:** finalizan las consultas.
- **Entonces:** no se generan reservas ni compromisos financieros por el solo hecho de cotizar.

### Casos de error

- **CE-24.01:** Se solicita cotizar una cancha inexistente. El sistema no devuelve un precio ficticio.
- **CE-24.02:** Se intenta cotizar un intervalo temporal inválido. La solicitud es rechazada.

---

# 6. MOD-05 — Pagos, saldos y devoluciones

---

## HU-25. Registro de pagos presenciales

| Atributo | Valor |
|---|---|
| Rol | ROL-02 y ROL-03 |
| Prioridad | Alta |
| Sprint sugerido | SP-04 |
| Trazabilidad | PER-37, PR-02, OBJ-04 |

**Como** operador de sede,  
**quiero** registrar el dinero recibido por una reserva,  
**para** mantener actualizado el historial financiero del cliente.

### Criterios de aceptación

**CA-25.01 — Registro de abono**

- **Dado:** que una reserva cuesta $90.000 y no posee pagos registrados.
- **Cuando:** Daniela registra un abono autorizado de $40.000.
- **Entonces:** el movimiento queda asociado a la reserva y se reconoce conforme a su estado financiero correspondiente.

**CA-25.02 — Pago complementario**

- **Dado:** que la reserva tiene un pago efectivo de $40.000 y un saldo pendiente de $50.000.
- **Cuando:** se registra otro pago efectivo de $50.000.
- **Entonces:** se reconoce un total pagado de $90.000.

**CA-25.03 — Identificación del movimiento**

- **Dado:** que Daniela registra un pago presencial.
- **Cuando:** se consulta su detalle.
- **Entonces:** se identifica importe, medio de pago, fecha, reserva y empleado responsable.

**CA-25.04 — Reintento accidental**

- **Dado:** que un pago de $40.000 fue registrado correctamente, pero Daniela no recibió la respuesta.
- **Cuando:** reintenta la misma operación identificable.
- **Entonces:** el movimiento económico no se contabiliza dos veces.

**CA-25.05 — Fallo parcial**

- **Dado:** que ocurre un fallo durante el registro del pago.
- **Cuando:** la operación termina.
- **Entonces:** no queda una diferencia injustificada entre el movimiento financiero reconocido y la situación económica de la reserva.

### Casos de error

- **CE-25.01:** Se intenta registrar un pago de -$40.000. Se rechaza el importe.
- **CE-25.02:** Daniela intenta registrar un pago correspondiente a una reserva de una sede no asignada. Se rechaza la operación.

---

## HU-26. Presentación de comprobantes de pago

| Atributo | Valor |
|---|---|
| Rol | ROL-01 — Cliente |
| Prioridad | Alta |
| Sprint sugerido | SP-04 |
| Trazabilidad | PER-36, MOD-05 |

**Como** cliente que realizó un pago por un medio externo,  
**quiero** presentar una referencia o comprobante,  
**para** solicitar su reconocimiento por parte de la empresa.

### Criterios de aceptación

**CA-26.01 — Presentación válida**

- **Dado:** que Felipe posee una reserva de $90.000.
- **Cuando:** presenta un comprobante correspondiente a $40.000.
- **Entonces:** se registra la evidencia vinculada a su reserva.

**CA-26.02 — Estado financiero**

- **Dado:** que el medio de pago requiere verificación.
- **Cuando:** Felipe presenta su comprobante.
- **Entonces:** su importe no se reconoce automáticamente como un pago efectivo antes de la aprobación requerida.

**CA-26.03 — Consulta del comprobante**

- **Dado:** que Felipe presentó una evidencia de pago.
- **Cuando:** consulta su reserva.
- **Entonces:** puede identificar el importe informado y el estado de revisión.

**CA-26.04 — Detección de duplicidad**

- **Dado:** que ya existe un comprobante con la referencia financiera correspondiente a una transacción.
- **Cuando:** se presenta nuevamente esa misma transacción.
- **Entonces:** no se reconoce dos veces el mismo dinero.

**CA-26.05 — Protección de evidencias**

- **Dado:** que Felipe y Camila presentaron comprobantes diferentes.
- **Cuando:** Felipe consulta sus documentos.
- **Entonces:** no puede acceder a las evidencias privadas de Camila.

### Casos de error

- **CE-26.01:** Se presenta una evidencia que incumple las condiciones de formato o tamaño autorizadas. Se rechaza su almacenamiento.
- **CE-26.02:** Felipe intenta asociar un comprobante a una reserva ajena. La operación es rechazada.

---

## HU-27. Verificación y aprobación de pagos

| Atributo | Valor |
|---|---|
| Rol | ROL-04 — Analista financiero |
| Prioridad | Alta |
| Sprint sugerido | SP-04 |
| Trazabilidad | PER-38, PER-39, PER-44 |

**Como** analista financiero,  
**quiero** aprobar o rechazar comprobantes pendientes,  
**para** reconocer únicamente los pagos respaldados por evidencias válidas.

### Criterios de aceptación

**CA-27.01 — Aprobación válida**

- **Dado:** que Miguel verifica correctamente un comprobante de $40.000.
- **Cuando:** registra su aprobación.
- **Entonces:** el importe se reconoce como pago efectivo de la reserva correspondiente.

**CA-27.02 — Rechazo**

- **Dado:** que un comprobante presenta inconsistencias.
- **Cuando:** Miguel lo rechaza indicando una causa.
- **Entonces:** no se reconoce el importe como dinero recibido.

**CA-27.03 — Aprobación simultánea**

- **Dado:** que dos analistas intentan aprobar el mismo comprobante simultáneamente.
- **Cuando:** ambas solicitudes son procesadas.
- **Entonces:** el valor económico se reconoce una sola vez.

**CA-27.04 — Decisiones contradictorias**

- **Dado:** que dos analistas intentan aprobar y rechazar el mismo comprobante simultáneamente.
- **Cuando:** se procesan ambas operaciones.
- **Entonces:** el comprobante no termina con decisiones finales contradictorias.

**CA-27.05 — Evidencia de aprobación**

- **Dado:** que un comprobante fue aprobado o rechazado.
- **Cuando:** se consulta su historial.
- **Entonces:** se identifica el responsable, la decisión, el momento y el motivo cuando corresponda.

### Casos de error

- **CE-27.01:** Un cliente intenta aprobar su propio comprobante. La operación es rechazada.
- **CE-27.02:** Se intenta aprobar un comprobante previamente resuelto mediante una transición no autorizada. No se modifica indebidamente el resultado.

---

## HU-28. Consulta de saldos y movimientos financieros

| Atributo | Valor |
|---|---|
| Rol | ROL-01 y personal autorizado |
| Prioridad | Alta |
| Sprint sugerido | SP-04 |
| Trazabilidad | PER-35, PER-43, PR-02 |

**Como** cliente,  
**quiero** consultar los importes pagados y pendientes de mis reservas,  
**para** conocer cuánto dinero he entregado y qué obligaciones económicas mantengo.

### Criterios de aceptación

**CA-28.01 — Saldo sin pagos**

- **Dado:** que una reserva cuesta $90.000 y no posee pagos, descuentos adicionales ni devoluciones.
- **Cuando:** Felipe consulta su saldo.
- **Entonces:** el importe pendiente corresponde a $90.000.

**CA-28.02 — Pago parcial**

- **Dado:** que una reserva cuesta $90.000 y posee pagos efectivos por $40.000.
- **Cuando:** se consulta su situación financiera.
- **Entonces:** el saldo pendiente corresponde a $50.000.

**CA-28.03 — Pago completo**

- **Dado:** que se reconocieron tres pagos efectivos de $20.000, $30.000 y $40.000 para una reserva de $90.000.
- **Cuando:** se consulta su saldo.
- **Entonces:** el total pagado es de $90.000 y el saldo pendiente es de $0.

**CA-28.04 — Pagos pendientes de verificación**

- **Dado:** que existe un comprobante de $40.000 pendiente de aprobación.
- **Cuando:** se consulta el estado financiero.
- **Entonces:** el importe pendiente de verificación se distingue de los pagos efectivos.

**CA-28.05 — Historial completo**

- **Dado:** que una reserva posee varios abonos, un comprobante rechazado y una devolución.
- **Cuando:** un usuario autorizado consulta sus movimientos.
- **Entonces:** puede distinguir cada operación sin confundir importes rechazados con dinero efectivamente recibido.

### Casos de error

- **CE-28.01:** Un cliente intenta consultar movimientos financieros de otra persona. Se rechaza la solicitud.
- **CE-28.02:** Se intenta establecer manualmente un saldo de $0 sin una operación comercial o financiera autorizada que lo justifique. No se acepta la modificación.

---

## HU-29. Gestión de devoluciones

| Atributo | Valor |
|---|---|
| Rol | ROL-01, ROL-02, ROL-03 y ROL-04 |
| Prioridad | Alta |
| Sprint sugerido | SP-04 |
| Trazabilidad | PER-40, PER-41, PER-42, FL-03 |

**Como** analista financiero,  
**quiero** gestionar solicitudes de devolución autorizadas,  
**para** devolver los importes correspondientes sin perder el control financiero.

### Criterios de aceptación

**CA-29.01 — Solicitud válida**

- **Dado:** que una reserva posee pagos efectivos por $60.000 y cumple las condiciones comerciales para solicitar una devolución.
- **Cuando:** Felipe o un empleado autorizado inicia la solicitud.
- **Entonces:** queda registrada para su revisión financiera.

**CA-29.02 — Aprobación**

- **Dado:** que la política comercial autoriza devolver $40.000 de los $60.000 recibidos.
- **Cuando:** Miguel aprueba la solicitud.
- **Entonces:** queda registrada la autorización por $40.000, diferenciada de la ejecución efectiva.

**CA-29.03 — Ejecución simulada**

- **Dado:** que existe una devolución aprobada por $40.000.
- **Cuando:** Miguel registra su ejecución conforme al procedimiento autorizado.
- **Entonces:** se reconoce una devolución efectiva de $40.000.

**CA-29.04 — Límite acumulado**

- **Dado:** que se recibieron $60.000 y ya fueron devueltos $40.000.
- **Cuando:** se solicita una devolución adicional de $30.000.
- **Entonces:** no se permite devolver un acumulado superior al dinero efectivamente recibido.

**CA-29.05 — Devoluciones concurrentes**

- **Dado:** que el máximo importe restante susceptible de devolución es de $20.000.
- **Cuando:** dos empleados intentan registrar simultáneamente devoluciones de $20.000.
- **Entonces:** las devoluciones efectivas acumuladas no superan el límite autorizado.

### Casos de error

- **CE-29.01:** Un operador intenta aprobar una devolución sin permisos financieros. La operación es rechazada.
- **CE-29.02:** Una solicitud intenta registrar como ejecutada una devolución rechazada. No se reconoce el movimiento.

**Dependencias:** PA-04 y PA-07.

---

# 7. MOD-06 — Mantenimiento y bloqueos

---

## HU-30. Programación de mantenimiento preventivo

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Alta |
| Sprint sugerido | SP-02 |
| Trazabilidad | PER-31, PER-32, MOD-06 |

**Como** administrador de operaciones,  
**quiero** programar mantenimientos preventivos,  
**para** impedir la contratación de instalaciones durante las intervenciones técnicas.

### Criterios de aceptación

**CA-30.01 — Programación válida**

- **Dado:** que CAN-01 no posee compromisos el 15 de enero de 2027 entre 08:00 y 12:00.
- **Cuando:** Laura programa un mantenimiento durante ese intervalo.
- **Entonces:** las cuatro horas quedan bloqueadas comercialmente.

**CA-30.02 — Disponibilidad posterior**

- **Dado:** que el mantenimiento fue programado correctamente.
- **Cuando:** un cliente consulta CAN-01 de 09:00 a 10:00.
- **Entonces:** dicho intervalo no aparece como contratable.

**CA-30.03 — Aislamiento de instalaciones**

- **Dado:** que el mantenimiento afecta exclusivamente a CAN-01.
- **Cuando:** se consulta CAN-02 en el mismo horario.
- **Entonces:** su disponibilidad no se modifica por ese mantenimiento.

**CA-30.04 — Reservas existentes**

- **Dado:** que una cancha posee una reserva confirmada de 10:00 a 11:00.
- **Cuando:** se intenta programar un mantenimiento de 09:00 a 12:00.
- **Entonces:** se identifica expresamente la reserva afectada.

**CA-30.05 — Concurrencia**

- **Dado:** que un cliente intenta reservar mientras Laura programa un mantenimiento sobre el mismo intervalo.
- **Cuando:** ambas operaciones se procesan simultáneamente.
- **Entonces:** no se produce un compromiso comercial incompatible con un mantenimiento aceptado sin identificar y gestionar el conflicto correspondiente.

### Casos de error

- **CE-30.01:** Se registra una fecha de finalización anterior al inicio. El mantenimiento es rechazado.
- **CE-30.02:** Un administrador intenta programar un mantenimiento en una sede no asignada. Se rechaza la operación.

---

## HU-31. Gestión de cierres y mantenimientos correctivos

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Alta |
| Sprint sugerido | SP-03 |
| Trazabilidad | PER-32, FL-04, PR-01 |

**Como** administrador de operaciones,  
**quiero** registrar cierres inesperados e identificar reservas afectadas,  
**para** gestionar situaciones en las que no es posible prestar el servicio contratado.

### Criterios de aceptación

**CA-31.01 — Cierre por avería**

- **Dado:** que CAN-06 presenta una falla en su iluminación.
- **Cuando:** Laura registra un cierre de 18:00 a 23:00.
- **Entonces:** no se permiten nuevas contrataciones incompatibles durante ese intervalo.

**CA-31.02 — Identificación de afectados**

- **Dado:** que CAN-06 posee tres reservas confirmadas entre 18:00 y 23:00.
- **Cuando:** se registra el cierre.
- **Entonces:** el sistema identifica las tres reservas afectadas.

**CA-31.03 — Preservación financiera**

- **Dado:** que las reservas afectadas poseen pagos efectivos por $150.000 en conjunto.
- **Cuando:** se registra el cierre.
- **Entonces:** el historial de los $150.000 permanece disponible para resolver las obligaciones financieras correspondientes.

**CA-31.04 — Gestión individual**

- **Dado:** que existen tres clientes afectados y uno acepta una reprogramación.
- **Cuando:** se gestiona su nueva contratación.
- **Entonces:** no se modifica automáticamente la situación de los otros dos clientes.

**CA-31.05 — Trazabilidad del incidente**

- **Dado:** que se registra una avería.
- **Cuando:** un administrador consulta la incidencia.
- **Entonces:** puede identificar instalación, causa, intervalo afectado y responsable del cierre.

### Casos de error

- **CE-31.01:** Se intenta registrar un cierre sobre una cancha inexistente. No se genera un bloqueo huérfano.
- **CE-31.02:** Se intenta eliminar las reservas afectadas para liberar artificialmente el horario. No se destruyen los registros históricos.

**Dependencia:** PA-04 para cierres relacionados con condiciones climáticas.

---

## HU-32. Finalización de mantenimiento y reapertura

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Media |
| Sprint sugerido | SP-03 |
| Trazabilidad | MOD-06, FL-04 |

**Como** administrador de operaciones,  
**quiero** finalizar mantenimientos y restablecer la disponibilidad,  
**para** reincorporar instalaciones al funcionamiento comercial.

### Criterios de aceptación

**CA-32.01 — Finalización anticipada**

- **Dado:** que existe un mantenimiento de 08:00 a 14:00 y la intervención termina a las 12:00.
- **Cuando:** Laura autoriza la reapertura anticipada.
- **Entonces:** se registra la finalización efectiva y se evalúa la disponibilidad posterior.

**CA-32.02 — Conservación de otros bloqueos**

- **Dado:** que una cancha tiene dos restricciones operativas independientes.
- **Cuando:** finaliza una de ellas.
- **Entonces:** la otra restricción continúa vigente.

**CA-32.03 — Disponibilidad posterior**

- **Dado:** que concluyeron todos los bloqueos y la cancha está dentro del horario autorizado.
- **Cuando:** se consulta un intervalo futuro sin reservas.
- **Entonces:** vuelve a aparecer disponible.

**CA-32.04 — Instalación desactivada**

- **Dado:** que una cancha permanece desactivada comercialmente.
- **Cuando:** concluye su mantenimiento.
- **Entonces:** no se reactiva automáticamente por el solo hecho de finalizar la intervención.

**CA-32.05 — Conservación del historial**

- **Dado:** que se finaliza un mantenimiento preventivo.
- **Cuando:** se consulta su historial.
- **Entonces:** permanecen identificables el intervalo inicialmente programado, el intervalo efectivo y el responsable de la finalización.

### Casos de error

- **CE-32.01:** Se intenta finalizar un mantenimiento inexistente. No se modifica ninguna instalación.
- **CE-32.02:** Se intenta finalizar un mantenimiento sin autorización sobre la sede correspondiente. La operación es rechazada.

---

# 8. MOD-07 — Notificaciones

---

## HU-33. Notificaciones de operaciones comerciales

| Atributo | Valor |
|---|---|
| Rol | ROL-01 — Cliente |
| Prioridad | Media |
| Sprint sugerido | SP-04 |
| Trazabilidad | MOD-07, OBJ-09 |

**Como** cliente,  
**quiero** recibir comunicaciones sobre cambios relevantes de mis reservas,  
**para** conocer oportunamente el estado de mis contrataciones.

### Criterios de aceptación

**CA-33.01 — Confirmación**

- **Dado:** que Felipe confirma una reserva para el 12 de enero de 2027 a las 18:00.
- **Cuando:** se completa la confirmación.
- **Entonces:** se genera una comunicación con su referencia, cancha, fecha y horario.

**CA-33.02 — Reprogramación**

- **Dado:** que Felipe traslada una reserva de las 18:00 a las 20:00.
- **Cuando:** se completa la modificación.
- **Entonces:** se genera una comunicación que identifica el nuevo horario.

**CA-33.03 — Cancelación**

- **Dado:** que una reserva es cancelada válidamente.
- **Cuando:** finaliza la operación.
- **Entonces:** el cliente recibe información sobre la cancelación y las consecuencias comerciales determinadas hasta ese momento.

**CA-33.04 — Recordatorio**

- **Dado:** que existe una reserva futura confirmada.
- **Cuando:** se cumple la condición temporal configurada para su recordatorio.
- **Entonces:** se genera la comunicación correspondiente.

**CA-33.05 — Notificación repetida**

- **Dado:** que un evento de confirmación ya generó su notificación comercial.
- **Cuando:** el evento es procesado nuevamente.
- **Entonces:** no se generan comunicaciones duplicadas indebidas.

### Casos de error

- **CE-33.01:** Una confirmación de reserva es rechazada. No se genera una comunicación que la presente falsamente como exitosa.
- **CE-33.02:** Una reserva cancelada alcanza el momento de un recordatorio previamente previsto. No se envía un mensaje que indique erróneamente que el servicio sigue confirmado.

---

## HU-34. Consulta del historial y seguimiento de notificaciones

| Atributo | Valor |
|---|---|
| Rol | ROL-01 y ROL-05 |
| Prioridad | Media |
| Sprint sugerido | SP-04 |
| Trazabilidad | PER-47, PER-53, MOD-07 |

**Como** administrador del sistema,  
**quiero** identificar el resultado del procesamiento de las notificaciones,  
**para** diagnosticar fallos sin comprometer las operaciones comerciales.

### Criterios de aceptación

**CA-34.01 — Procesamiento exitoso**

- **Dado:** que una comunicación fue procesada correctamente.
- **Cuando:** se consulta su seguimiento técnico autorizado.
- **Entonces:** puede identificarse el resultado registrado.

**CA-34.02 — Fallo de comunicación**

- **Dado:** que una reserva fue confirmada correctamente y posteriormente falla el envío de su notificación.
- **Cuando:** se consulta la reserva.
- **Entonces:** permanece confirmada y el fallo de comunicación puede identificarse independientemente.

**CA-34.03 — Consulta personal**

- **Dado:** que Felipe tiene cinco notificaciones.
- **Cuando:** consulta su historial autenticado.
- **Entonces:** únicamente obtiene las notificaciones asociadas a su cuenta.

**CA-34.04 — Reprocesamiento autorizado**

- **Dado:** que una notificación presenta un fallo recuperable y todavía corresponde a un evento comercial vigente.
- **Cuando:** se ejecuta un nuevo procesamiento autorizado por la política operativa.
- **Entonces:** no se duplican reservas, pagos ni otras operaciones comerciales.

**CA-34.05 — Diagnóstico seguro**

- **Dado:** que falló una comunicación de recuperación de contraseña.
- **Cuando:** el administrador consulta información técnica del incidente.
- **Entonces:** puede diagnosticar el fallo sin obtener contraseñas ni credenciales secretas de recuperación.

### Casos de error

- **CE-34.01:** Un cliente intenta consultar una notificación perteneciente a otra cuenta. La operación es rechazada.
- **CE-34.02:** Un fallo del servicio de comunicaciones interrumpe temporalmente el procesamiento. No se registra falsamente la notificación como exitosa.

---

# 9. MOD-08 — Reportes e inteligencia operativa

---

## HU-35. Reporte de ocupación de instalaciones

| Atributo | Valor |
|---|---|
| Rol | ROL-02, ROL-03 y ROL-04 |
| Prioridad | Media |
| Sprint sugerido | SP-05 |
| Trazabilidad | PER-48, PR-06, OBJ-07 |

**Como** administrador de operaciones,  
**quiero** consultar indicadores de ocupación por cancha, sede y periodo,  
**para** identificar instalaciones y franjas horarias poco aprovechadas.

### Criterios de aceptación

**CA-35.01 — Horas comprometidas**

- **Dado:** que CAN-01 posee cuatro reservas confirmadas de una hora dentro del periodo consultado.
- **Cuando:** se genera el reporte de horas reservadas.
- **Entonces:** se contabilizan cuatro horas comprometidas.

**CA-35.02 — Horas comercializables**

- **Dado:** que CAN-01 tiene 17 horas de funcionamiento y dos horas de mantenimiento dentro de un día.
- **Cuando:** se consulta la capacidad temporal de esa fecha.
- **Entonces:** se distinguen 17 horas de funcionamiento, dos horas bloqueadas y 15 horas comercializables.

**CA-35.03 — Cancelaciones**

- **Dado:** que una reserva de dos horas fue cancelada y no conserva un compromiso sobre la cancha.
- **Cuando:** se consulta la ocupación comprometida vigente.
- **Entonces:** no se incluyen esas dos horas como ocupación vigente.

**CA-35.04 — Horarios de mayor demanda**

- **Dado:** que una cancha posee tres horas reservadas en una franja diurna y siete en una franja nocturna comparable.
- **Cuando:** se consulta la demanda por franjas.
- **Entonces:** ambas cantidades aparecen correctamente diferenciadas.

**CA-35.05 — Agrupación por sede**

- **Dado:** que las tres canchas de Arena Atalaya acumulan 10, 8 y 6 horas reservadas durante el periodo.
- **Cuando:** se consulta el consolidado de SED-01.
- **Entonces:** se informa un total de 24 horas reservadas.

### Casos de error

- **CE-35.01:** Un operador de Arena Atalaya solicita un reporte interno de Arena Caobos. Se rechaza el acceso.
- **CE-35.02:** El periodo solicitado tiene la fecha final anterior a la inicial. El sistema rechaza el filtro.

---

## HU-36. Reportes de ingresos por sede y cancha

| Atributo | Valor |
|---|---|
| Rol | ROL-03 y ROL-04 |
| Prioridad | Alta |
| Sprint sugerido | SP-05 |
| Trazabilidad | PER-49, PR-06, OBJ-07 |

**Como** analista financiero,  
**quiero** consultar los ingresos y devoluciones agrupados por instalación,  
**para** evaluar el comportamiento económico del negocio.

### Criterios de aceptación

**CA-36.01 — Ingresos recibidos**

- **Dado:** que una cancha registra pagos efectivos de $65.000, $90.000 y $45.000 dentro del periodo.
- **Cuando:** se consulta el total recibido.
- **Entonces:** el resultado es de $200.000.

**CA-36.02 — Devoluciones**

- **Dado:** que una sede registra $500.000 recibidos y $80.000 en devoluciones efectivas.
- **Cuando:** se consulta el movimiento neto de dinero.
- **Entonces:** se distinguen los $500.000 recibidos, los $80.000 devueltos y un movimiento neto de $420.000.

**CA-36.03 — Movimientos no efectivos**

- **Dado:** que existe un comprobante rechazado por $50.000 y otro pendiente por $30.000.
- **Cuando:** se consulta el dinero efectivamente recibido.
- **Entonces:** esos $80.000 no se incluyen como ingresos recibidos.

**CA-36.04 — Agrupación empresarial**

- **Dado:** que Arena Atalaya registra $1.200.000 recibidos y Arena Guaimaral $800.000.
- **Cuando:** Miguel consulta el consolidado de ambas sedes.
- **Entonces:** el importe recibido es de $2.000.000, con el desglose correspondiente.

**CA-36.05 — Comparación entre periodos**

- **Dado:** que un periodo registra $2.000.000 y otro comparable registra $2.500.000.
- **Cuando:** se solicita la comparación.
- **Entonces:** se identifica una diferencia de $500.000 y una variación positiva del 25%.

### Casos de error

- **CE-36.01:** Un cliente solicita el reporte financiero empresarial. Se rechaza el acceso.
- **CE-36.02:** El periodo anterior tiene ingresos de $0 y se solicita una variación porcentual. El sistema informa que la variación no puede calcularse de manera ordinaria, sin producir un fallo aritmético.

---

## HU-37. Reportes de clientes, cancelaciones e inasistencias

| Atributo | Valor |
|---|---|
| Rol | ROL-03 — Administrador de operaciones |
| Prioridad | Media |
| Sprint sugerido | SP-05 |
| Trazabilidad | PER-50, PER-51, OBJ-09 |

**Como** administrador de operaciones,  
**quiero** analizar la frecuencia de uso y cancelación de los clientes,  
**para** identificar patrones de comportamiento que afecten al negocio.

### Criterios de aceptación

**CA-37.01 — Frecuencia de reservas**

- **Dado:** que Felipe posee diez reservas y Camila posee seis dentro del periodo.
- **Cuando:** se consulta el ranking por cantidad total de reservas registradas.
- **Entonces:** Felipe aparece antes que Camila.

**CA-37.02 — Cancelaciones**

- **Dado:** que Felipe posee diez reservas registradas, de las cuales tres fueron canceladas.
- **Cuando:** se consulta la proporción de cancelaciones sobre sus reservas registradas.
- **Entonces:** el indicador corresponde al 30%.

**CA-37.03 — Inasistencias**

- **Dado:** que una sede posee 80 servicios finalizados y 20 inasistencias en un conjunto de servicios con resultado operativo definitivo.
- **Cuando:** se consulta la proporción de inasistencias de ese conjunto.
- **Entonces:** el indicador corresponde al 20%.

**CA-37.04 — Segmentación por sede**

- **Dado:** que Felipe posee cinco reservas en Arena Atalaya y siete en Arena Guaimaral.
- **Cuando:** Laura consulta exclusivamente Arena Atalaya.
- **Entonces:** se contabilizan cinco reservas para ese establecimiento.

**CA-37.05 — Clientes sin actividad**

- **Dado:** que existe un cliente registrado sin reservas dentro del periodo.
- **Cuando:** se consulta su actividad.
- **Entonces:** se informa que no posee actividad y no se le asigna una tasa de cancelación ficticia.

### Casos de error

- **CE-37.01:** Se solicita un ranking interno sin los permisos correspondientes. El acceso es rechazado.
- **CE-37.02:** Se solicita un indicador con filtros incompatibles o inválidos. No se generan resultados engañosos ni errores internos expuestos.

**Dependencia:** PA-06. Estos indicadores no implican automáticamente sanciones comerciales.

---

## HU-38. Reportes consolidados y exportación

| Atributo | Valor |
|---|---|
| Rol | ROL-03 y ROL-04 |
| Prioridad | Media |
| Sprint sugerido | SP-05 |
| Trazabilidad | PER-52, PER-43, OBJ-07 |

**Como** analista financiero,  
**quiero** consultar y exportar reportes consolidados,  
**para** realizar el cierre mensual y entregar información verificable a la gerencia.

### Criterios de aceptación

**CA-38.01 — Saldos pendientes**

- **Dado:** que tres reservas con obligaciones vigentes presentan saldos de $20.000, $40.000 y $70.000.
- **Cuando:** se genera el reporte de cuentas pendientes.
- **Entonces:** el saldo acumulado es de $130.000.

**CA-38.02 — Prevención de conteos duplicados**

- **Dado:** que una reserva posee tres pagos efectivos y dos notificaciones.
- **Cuando:** aparece en un reporte consolidado que relaciona dichas operaciones.
- **Entonces:** los tres pagos no se multiplican por la existencia de dos notificaciones.

**CA-38.03 — Exportación autorizada**

- **Dado:** que Miguel consulta un reporte financiero correspondiente a enero de 2027.
- **Cuando:** solicita exportarlo.
- **Entonces:** obtiene información exportable correspondiente al periodo y filtros seleccionados.

**CA-38.04 — Coherencia de resultados**

- **Dado:** que el reporte consultado contiene $450.000 en saldos pendientes.
- **Cuando:** se exporta el mismo conjunto de información sin cambios intermedios en los datos.
- **Entonces:** la exportación conserva el importe de $450.000.

**CA-38.05 — Periodo sin operaciones**

- **Dado:** que una sede no registra movimientos durante el periodo solicitado.
- **Cuando:** se genera su reporte.
- **Entonces:** se informa la ausencia de movimientos sin inventar ingresos ni reservas.

### Casos de error

- **CE-38.01:** Un usuario solicita una exportación que excede su alcance de acceso. No obtiene información de sedes no autorizadas.
- **CE-38.02:** Se produce un fallo durante la generación del reporte. No se presenta un resultado incompleto como si fuera un reporte exitoso.

---

# 10. MOD-09 — Auditoría y administración

---

## HU-39. Consulta de auditoría y eventos de seguridad

| Atributo | Valor |
|---|---|
| Rol | ROL-03, ROL-04 y ROL-05 |
| Prioridad | Alta |
| Sprint sugerido | SP-05 |
| Trazabilidad | PER-53, PER-54, PER-55, OBJ-05 |

**Como** administrador autorizado,  
**quiero** consultar el historial de operaciones críticas,  
**para** investigar reclamaciones, errores operativos y posibles irregularidades.

### Criterios de aceptación

**CA-39.01 — Cambio de tarifa**

- **Dado:** que Laura modifica una tarifa de $65.000 a $80.000.
- **Cuando:** se consulta la auditoría de la operación.
- **Entonces:** se identifica el valor anterior, el nuevo valor, la responsable y la fecha del cambio.

**CA-39.02 — Movimiento financiero**

- **Dado:** que Miguel aprueba una devolución de $40.000.
- **Cuando:** un usuario autorizado consulta su historial.
- **Entonces:** puede identificar la reserva afectada, el importe, el responsable y la decisión registrada.

**CA-39.03 — Evento de seguridad**

- **Dado:** que se detectan intentos reiterados de autenticación fallida.
- **Cuando:** Sebastián consulta los eventos de seguridad autorizados.
- **Entonces:** dispone de información suficiente para investigar el comportamiento sin acceder a las contraseñas intentadas.

**CA-39.04 — Inmutabilidad administrativa**

- **Dado:** que existe un evento de auditoría correspondiente a una operación crítica.
- **Cuando:** un usuario administrativo intenta modificarlo utilizando las funcionalidades ordinarias.
- **Entonces:** no puede alterar ni eliminar dicho registro.

**CA-39.05 — Filtros de investigación**

- **Dado:** que existen 100 eventos registrados durante una semana, de los cuales 12 corresponden a Daniela.
- **Cuando:** se consulta la auditoría de esa semana filtrando por Daniela dentro del alcance autorizado.
- **Entonces:** se identifican los 12 eventos correspondientes.

### Casos de error

- **CE-39.01:** Un administrador de operaciones intenta consultar eventos de seguridad reservados al administrador del sistema. Se rechaza el acceso.
- **CE-39.02:** Un fallo impide registrar correctamente la auditoría de una operación crítica. No se considera satisfecha la trazabilidad exigida por el negocio.

**Observación de planificación:** la generación de evidencia de auditoría deberá incorporarse desde los primeros sprints. SP-05 corresponde principalmente a su consulta, consolidación y evaluación integral.

---

## HU-40. Administración de empleados, roles y autorizaciones

| Atributo | Valor |
|---|---|
| Rol | ROL-05 — Administrador del sistema |
| Prioridad | Alta |
| Sprint sugerido | SP-01 |
| Trazabilidad | PER-09, PER-10, PER-11, PER-12, PER-57 |

**Como** administrador del sistema,  
**quiero** administrar las cuentas de empleados y sus autorizaciones,  
**para** garantizar que cada trabajador acceda únicamente a las funcionalidades necesarias para su cargo.

### Criterios de aceptación

**CA-40.01 — Creación de empleado**

- **Dado:** que Sebastián posee autorización para administrar empleados.
- **Cuando:** registra a Daniela como operadora.
- **Entonces:** la cuenta obtiene únicamente las autorizaciones correspondientes a su rol y asignaciones.

**CA-40.02 — Asignación de sede**

- **Dado:** que Daniela está asignada exclusivamente a Arena Atalaya.
- **Cuando:** intenta administrar reservas de Arena Guaimaral.
- **Entonces:** no obtiene acceso a los recursos internos de esa sede.

**CA-40.03 — Cambio de responsabilidades**

- **Dado:** que un empleado cambia de funciones dentro de la empresa.
- **Cuando:** Sebastián modifica sus autorizaciones mediante un procedimiento válido.
- **Entonces:** las solicitudes posteriores respetan los nuevos permisos, incluso si el empleado posee credenciales emitidas anteriormente.

**CA-40.04 — Suspensión de cuenta**

- **Dado:** que Daniela deja de trabajar temporalmente en la empresa.
- **Cuando:** Sebastián suspende su cuenta.
- **Entonces:** la suspensión se aplica al acceso protegido y a la posibilidad de establecer o renovar sesiones.

**CA-40.05 — Conservación histórica**

- **Dado:** que Daniela registró 80 reservas y 35 pagos durante su vinculación laboral.
- **Cuando:** su cuenta es desactivada.
- **Entonces:** los 115 registros operativos conservan la identificación de su responsable.

### Casos de error

- **CE-40.01:** Un operador intenta asignarse el rol Administrador del sistema. No obtiene privilegios adicionales.
- **CE-40.02:** Un administrador intenta asignar permisos fuera de su autorización efectiva. El sistema rechaza la modificación.

---

# 11. Dependencias funcionales del backlog

Las siguientes dependencias identifican las historias que requieren otras funcionalidades para poder aprobarse integralmente.

No representan una arquitectura técnica ni un orden obligatorio de implementación interna.

| ID | Historia | Dependencias principales | Justificación |
|---|---|---|---|
| DEP-HU-01 | HU-02 | HU-01 | Se requiere una cuenta registrada para verificar su correo. |
| DEP-HU-02 | HU-03 | HU-01, HU-02 | La autenticación requiere una identidad válida. |
| DEP-HU-03 | HU-04 | HU-03 | La renovación requiere una sesión previamente establecida. |
| DEP-HU-04 | HU-05 | HU-03, HU-04 | El cierre y la revocación afectan credenciales existentes. |
| DEP-HU-05 | HU-06 | HU-03 | El cambio ordinario exige identificar al usuario. |
| DEP-HU-06 | HU-07 | HU-01 | Se requiere una identidad registrada para recuperar el acceso. |
| DEP-HU-07 | HU-10 | HU-40 | La administración de infraestructura requiere autorizaciones. |
| DEP-HU-08 | HU-11 | HU-10 | Los horarios corresponden a instalaciones existentes. |
| DEP-HU-09 | HU-13 | HU-10, HU-11, HU-12, HU-30 | La disponibilidad depende de condiciones operativas. |
| DEP-HU-10 | HU-24 | HU-22, HU-23 | La cotización utiliza condiciones comerciales vigentes. |
| DEP-HU-11 | HU-14 | HU-03, HU-13, HU-24 | La reserva requiere identidad, disponibilidad y precio. |
| DEP-HU-12 | HU-15 | HU-14, HU-40 | La contratación presencial requiere acceso operativo. |
| DEP-HU-13 | HU-16 | HU-14, HU-17, HU-25, HU-27, HU-28 | La confirmación requiere comprobar las condiciones aplicables. |
| DEP-HU-14 | HU-17 | HU-14 | La expiración afecta reservas previamente registradas. |
| DEP-HU-15 | HU-18 | HU-03, HU-14 | La consulta requiere reservas y control de propiedad. |
| DEP-HU-16 | HU-19 | HU-14 | La cancelación afecta una contratación existente. |
| DEP-HU-17 | HU-20 | HU-14, HU-24 | La reprogramación requiere evaluar un nuevo compromiso. |
| DEP-HU-18 | HU-21 | HU-16 | La asistencia se registra sobre servicios válidamente contratados. |
| DEP-HU-19 | HU-25 | HU-14 | El pago debe corresponder a una reserva identificable. |
| DEP-HU-20 | HU-26 | HU-14 | La evidencia financiera requiere una contratación. |
| DEP-HU-21 | HU-27 | HU-26 | La verificación requiere comprobantes registrados. |
| DEP-HU-22 | HU-28 | HU-25, HU-27 | Los saldos dependen de movimientos reconocidos. |
| DEP-HU-23 | HU-29 | HU-25, HU-27, HU-28 | Las devoluciones requieren establecer importes efectivamente recibidos. |
| DEP-HU-24 | HU-31 | HU-14, HU-30 | Los cierres afectan disponibilidad y compromisos existentes. |
| DEP-HU-25 | HU-32 | HU-30, HU-31 | La reapertura requiere restricciones previamente registradas. |
| DEP-HU-26 | HU-33 | HU-16, HU-19, HU-20 | Las comunicaciones dependen de los eventos comerciales. |
| DEP-HU-27 | HU-34 | HU-33 | El seguimiento requiere notificaciones identificables. |
| DEP-HU-28 | HU-35 | HU-11, HU-16, HU-19, HU-30, HU-32 | El reporte requiere información operativa y temporal. |
| DEP-HU-29 | HU-36 | HU-25, HU-27, HU-29 | Los reportes financieros requieren movimientos efectivos. |
| DEP-HU-30 | HU-37 | HU-14, HU-19, HU-21 | Los indicadores requieren historial y resultados operativos. |
| DEP-HU-31 | HU-38 | HU-28, HU-35, HU-36, HU-37 | Los reportes consolidados requieren indicadores verificables. |
| DEP-HU-32 | HU-39 | Operaciones críticas de MOD-01 a MOD-08 | La investigación requiere evidencia generada durante la ejecución de los procesos. |

**Consideración:** HU-13 y HU-30 podrán aprobarse parcialmente en SP-02 respecto de horarios y bloqueos. Sus criterios que involucren reservas se verificarán integralmente cuando esté disponible MOD-03.

---

# 12. Clasificación de escenarios técnicos críticos

El cliente considera especialmente importantes los siguientes grupos de aceptación. El desarrollador deberá demostrar que no se satisfacen únicamente mediante pruebas secuenciales de operaciones exitosas.

## 12.1. Concurrencia

| ID | Escenario | Criterios relacionados |
|---|---|---|
| CRIT-01 | Registro simultáneo de una misma identidad. | CA-01.05 |
| CRIT-02 | Dos clientes solicitan la misma cancha y horario. | CA-14.02 |
| CRIT-03 | Reserva presencial y reserva en línea simultáneas. | CA-15.03 |
| CRIT-04 | Confirmaciones concurrentes de una reserva. | CA-16.03 |
| CRIT-05 | Confirmación simultánea con expiración. | CA-17.04 |
| CRIT-06 | Cancelación simultánea con confirmación. | CA-19.05 |
| CRIT-07 | Reprogramaciones simultáneas al mismo horario. | CA-20.05 |
| CRIT-08 | Consumo simultáneo de una promoción limitada. | CA-23.04 |
| CRIT-09 | Aprobaciones y rechazos financieros concurrentes. | CA-27.03, CA-27.04 |
| CRIT-10 | Devoluciones simultáneas. | CA-29.05 |
| CRIT-11 | Reserva simultánea con bloqueo por mantenimiento. | CA-30.05 |

## 12.2. Consistencia ante fallos y solicitudes repetidas

| ID | Escenario | Criterios relacionados |
|---|---|---|
| CRIT-12 | Fallo durante un cambio de contraseña. | CA-06.05 |
| CRIT-13 | Reintento de creación de reserva. | CA-14.04 |
| CRIT-14 | Fallo durante la creación de una reserva. | CA-14.05 |
| CRIT-15 | Cancelación repetida. | CA-19.04 |
| CRIT-16 | Fallo durante una reprogramación. | CA-20.04 |
| CRIT-17 | Reintento de registro de pago. | CA-25.04 |
| CRIT-18 | Fallo durante un movimiento financiero. | CA-25.05 |
| CRIT-19 | Duplicación de eventos de notificación. | CA-33.05 |
| CRIT-20 | Fallo de comunicación posterior a una operación exitosa. | CA-34.02 |
| CRIT-21 | Fallo de generación de un reporte. | CE-38.02 |

## 12.3. Seguridad y aislamiento de recursos

| ID | Escenario | Criterios relacionados |
|---|---|---|
| CRIT-22 | Asignación de privilegios durante el registro público. | CE-01.02 |
| CRIT-23 | Ataques contra mecanismos de autenticación. | CE-03.02 |
| CRIT-24 | Reutilización de tokens revocados. | CE-04.02 |
| CRIT-25 | Revocación de sesiones pertenecientes a otros usuarios. | CE-05.01 |
| CRIT-26 | Enumeración de usuarios durante la recuperación. | CA-07.02 |
| CRIT-27 | Escalamiento de privilegios mediante actualización de perfil. | CA-08.04 |
| CRIT-28 | Acceso directo a reservas ajenas. | CE-18.01 |
| CRIT-29 | Manipulación del precio de una reserva. | CE-14.02 |
| CRIT-30 | Aprobación de un comprobante por su propietario. | CE-27.01 |
| CRIT-31 | Alteración de registros de auditoría. | CA-39.04 |
| CRIT-32 | Utilización de credenciales antiguas tras cambios de permisos. | CA-40.03 |

## 12.4. Exactitud financiera y analítica

| ID | Escenario | Criterios relacionados |
|---|---|---|
| CRIT-33 | Conservación de precios históricos. | CA-22.04 |
| CRIT-34 | Reconocimiento de pagos pendientes frente a efectivos. | CA-26.02, CA-28.04 |
| CRIT-35 | Devoluciones superiores al dinero recibido. | CA-29.04 |
| CRIT-36 | Conservación financiera durante cierres inesperados. | CA-31.03 |
| CRIT-37 | Exclusión de mantenimientos de la capacidad comercializable. | CA-35.02 |
| CRIT-38 | Cálculos comparativos con denominador igual a cero. | CE-36.02 |
| CRIT-39 | Multiplicación incorrecta de importes al relacionar información. | CA-38.02 |
| CRIT-40 | Diferencias entre resultados consultados y exportados. | CA-38.04 |

---

# 13. Condiciones de aprobación de una historia

| ID | Condición |
|---|---|
| APR-HU-01 | Los cinco criterios de aceptación correspondientes deben ser verificables. |
| APR-HU-02 | Los dos casos de error deben producir el comportamiento esperado. |
| APR-HU-03 | La historia debe respetar la matriz de permisos de SRS-AC-001. |
| APR-HU-04 | Las operaciones inválidas no deben producir modificaciones persistentes indebidas. |
| APR-HU-05 | Las operaciones críticas deben generar la evidencia de auditoría correspondiente. |
| APR-HU-06 | Los escenarios de concurrencia deben evaluarse con operaciones realmente concurrentes. |
| APR-HU-07 | Los escenarios dependientes de decisiones comerciales pendientes no podrán declararse completamente aprobados hasta resolver dichas dependencias. |
| APR-HU-08 | Los resultados deberán ser reproducibles utilizando datos de prueba controlados. |
| APR-HU-09 | Una historia no se considera aprobada únicamente porque su operación principal funciona correctamente. |
| APR-HU-10 | Las decisiones adoptadas por el desarrollador no deberán contradecir requerimientos previamente aprobados sin un cambio formal de la especificación. |

---

# 14. Resumen de cobertura documental

| Elemento | Cantidad |
|---|---:|
| Módulos funcionales | 9 |
| Historias de usuario | 40 |
| Criterios de aceptación | 200 |
| Casos de error explícitos | 80 |
| Dependencias funcionales identificadas | 32 |
| Escenarios técnicos críticos clasificados | 40 |
| Condiciones generales de aprobación | 10 |
| Sprints propuestos | 5 |

**Total de criterios funcionales y escenarios de error individuales: 280.**

Los criterios clasificados como críticos son referencias a escenarios previamente definidos; no se contabilizan como criterios adicionales.

Las reglas numéricas definitivas relativas a anticipos, vencimientos, cancelaciones, penalizaciones, reprogramaciones y restricciones comerciales serán establecidas en la Parte 3, respetando los puntos que continúen pendientes de aclaración con el cliente.

---

**FIN DE LA PARTE 2 DE 8**