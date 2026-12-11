# Parte 4 de 8
# SRS — Autenticación, seguridad y requisitos no funcionales

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-004  
**Versión:** 1.0  
**Documentos relacionados:** SRS-AC-001, SRS-AC-002 y SRS-AC-003  
**Estado:** Especificación de seguridad y calidad del sistema  
**Clasificación:** Uso interno del equipo de desarrollo

---

# 1. Política general de seguridad

## 1.1. Objetivos de seguridad

| ID | Objetivo | Condición verificable |
|---|---|---|
| OS-01 | Garantizar la autenticidad de las identidades. | Ninguna credencial inválida permite establecer una sesión autenticada. |
| OS-02 | Proteger la confidencialidad de la información. | Ningún usuario obtiene datos privados fuera de su alcance autorizado. |
| OS-03 | Garantizar la integridad de las operaciones. | Una solicitud manipulada no produce modificaciones comerciales indebidas. |
| OS-04 | Controlar el ciclo de vida de las sesiones. | Las credenciales expiradas, revocadas o reutilizadas indebidamente reciben el tratamiento definido. |
| OS-05 | Limitar el abuso de recursos. | Las solicitudes que exceden las políticas de frecuencia son controladas. |
| OS-06 | Garantizar la trazabilidad. | Los eventos críticos pueden investigarse sin exponer secretos de autenticación. |
| OS-07 | Limitar el impacto de credenciales comprometidas. | Una sesión puede revocarse sin afectar necesariamente las demás sesiones legítimas. |
| OS-08 | Proteger la continuidad operativa. | El sistema puede recuperar su funcionamiento después de fallos contemplados en las pruebas. |

## 1.2. Modelo de amenazas

El cliente considera que los consumidores de la API no serán necesariamente aplicaciones legítimas.

Una persona podrá utilizar directamente herramientas de solicitudes HTTP, automatizar peticiones o modificar cualquier dato enviado al servidor.

| ID | Amenaza | Activo afectado |
|---|---|---|
| AM-01 | Robo de credenciales mediante intentos repetidos. | Cuentas de usuario. |
| AM-02 | Robo de tokens de acceso. | Sesiones autenticadas. |
| AM-03 | Reutilización de tokens de renovación. | Continuidad de sesiones. |
| AM-04 | Manipulación de información contenida en JWT. | Identidad y autorizaciones. |
| AM-05 | Acceso directo a identificadores de reservas ajenas. | Privacidad de clientes. |
| AM-06 | Modificación de campos administrativos mediante solicitudes ordinarias. | Roles y permisos. |
| AM-07 | Abuso automatizado de disponibilidad y reservas. | Capacidad operativa. |
| AM-08 | Duplicación de operaciones financieras. | Ingresos y obligaciones económicas. |
| AM-09 | Enumeración de cuentas registradas. | Identidades de usuarios. |
| AM-10 | Filtración de credenciales mediante registros técnicos. | Secretos de autenticación. |
| AM-11 | Archivos maliciosos presentados como comprobantes. | Infraestructura y usuarios internos. |
| AM-12 | Manipulación de filtros y consultas. | Base de datos. |
| AM-13 | Alteración de registros de auditoría. | Evidencia histórica. |
| AM-14 | Uso de permisos previamente retirados. | Recursos administrativos. |
| AM-15 | Solicitudes excesivamente costosas. | Rendimiento del servidor y base de datos. |
| AM-16 | Exposición accidental de secretos en el repositorio. | Infraestructura completa. |
| AM-17 | Acceso no autorizado a copias de seguridad. | Información histórica y personal. |
| AM-18 | Abuso de privilegios por parte de empleados. | Información comercial y financiera. |
| AM-19 | Interceptación de comunicaciones. | Credenciales y datos transmitidos. |
| AM-20 | Indisponibilidad de servicios secundarios. | Notificaciones y recuperación operativa. |

## 1.3. Límites de confianza

### SEG-01. Desconfianza de información proporcionada por el cliente

El servidor no deberá considerar confiable, por el solo hecho de recibirla, ninguna información relacionada con:

- Identidad del usuario autenticado.
- Rol.
- Permisos.
- Sedes asignadas.
- Propietario de una reserva.
- Estado de una reserva.
- Precio contratado.
- Importe aprobado.
- Estado financiero.
- Fecha actual del negocio.
- Vencimiento de una retención.
- Identidad del responsable de una modificación.

**Ejemplo:** si Felipe se autentica como cliente y proporciona el identificador de Daniela como responsable de una operación, la API no deberá atribuirle automáticamente dicha identidad.

### SEG-02. Independencia de la interfaz

Todas las restricciones de seguridad deberán cumplirse independientemente de que las solicitudes provengan de:

1. Una aplicación web.
2. Una aplicación móvil.
3. Una herramienta de pruebas HTTP.
4. Un programa automatizado.
5. Un cliente desarrollado por terceros.

Ocultar una opción en una interfaz gráfica no constituirá un mecanismo suficiente de autorización.

### SEG-03. Denegación predeterminada

Toda funcionalidad que no haya sido declarada explícitamente pública o autorizada para un usuario deberá permanecer inaccesible.

La incorporación de nuevas funcionalidades no deberá conceder automáticamente acceso a todos los usuarios autenticados.

---

# 2. Política de credenciales y sesiones JWT

## 2.1. Tipos de credenciales

| ID | Credencial | Propósito | Vigencia |
|---|---|---|---|
| CRED-01 | Access token | Acceder a recursos protegidos. | 5 minutos. |
| CRED-02 | Refresh token | Renovar una sesión autenticada. | Hasta 7 días desde su emisión, sujeto al límite absoluto de sesión. |
| CRED-03 | Credencial de verificación | Verificar la propiedad del correo electrónico. | 24 horas. |
| CRED-04 | Credencial de recuperación | Autorizar el restablecimiento de contraseña. | 20 minutos. |
| CRED-05 | Sesión autenticada | Representar la continuidad de un inicio de sesión independiente. | Máximo absoluto de 30 días. |

Las credenciales de verificación y recuperación no deberán utilizarse como tokens de acceso ni de renovación.

No se exige que todas las credenciales temporales utilicen el mismo formato.

## 2.2. Parámetros de sesiones

| ID | Parámetro | Valor establecido |
|---|---|---|
| JWT-P01 | Duración del access token | 300 segundos |
| JWT-P02 | Duración ordinaria del refresh token | 7 días |
| JWT-P03 | Duración absoluta de una sesión | 30 días |
| JWT-P04 | Rotación del refresh token | Obligatoria en cada renovación exitosa |
| JWT-P05 | Invalidación del refresh anterior | Obligatoria |
| JWT-P06 | Reutilización de refresh ya consumido | Revocación de la sesión comprometida |
| JWT-P07 | Logout | Revocación de la sesión seleccionada |
| JWT-P08 | Cambio de contraseña | Revocación de todas las sesiones existentes |
| JWT-P09 | Recuperación de contraseña | Revocación de todas las sesiones existentes |
| JWT-P10 | Suspensión de cuenta | Revocación de todas las sesiones existentes |
| JWT-P11 | Cambio de rol o alcance | Aplicación inmediata de las autorizaciones vigentes |
| JWT-P12 | Transporte de access token | Encabezado Authorization mediante esquema Bearer |
| JWT-P13 | Transporte de refresh token | Cuerpo de solicitudes de renovación autorizadas |
| JWT-P14 | Exposición de credenciales en URLs de la API | Prohibida |
| JWT-P15 | Tolerancia posterior a la expiración | 0 segundos |

## 2.3. Contenido semántico de los JWT

### SEG-04. Información mínima de identificación

Los JWT deberán contener o permitir comprobar inequívocamente la siguiente información:

| ID | Información | Finalidad |
|---|---|---|
| JWT-C01 | Identidad del emisor | Determinar qué sistema emitió la credencial. |
| JWT-C02 | Identidad del destinatario autorizado | Impedir el uso de tokens destinados a otro servicio. |
| JWT-C03 | Identidad del usuario | Identificar al titular de la credencial. |
| JWT-C04 | Identificador único del token | Diferenciar credenciales emitidas. |
| JWT-C05 | Momento de emisión | Determinar cuándo se generó. |
| JWT-C06 | Momento de expiración | Determinar cuándo pierde vigencia. |
| JWT-C07 | Tipo de token | Distinguir acceso de renovación. |
| JWT-C08 | Identidad de la sesión | Relacionar las credenciales con una sesión independiente. |

Los nombres concretos de las declaraciones personalizadas y los detalles de almacenamiento serán decisiones del desarrollador, respetando los estándares aplicables a JWT.

### SEG-05. Información prohibida en JWT

No deberán incluirse en los tokens:

- Contraseñas.
- Hashes de contraseñas.
- Credenciales de recuperación.
- Secretos de firma.
- Comprobantes bancarios.
- Números completos de documentos de identidad.
- Historial de pagos.
- Datos financieros.
- Información personal innecesaria.

El contenido de un JWT firmado no deberá considerarse confidencial únicamente porque esté codificado.

### SEG-06. Autoridad de los permisos

La posesión de un token válido no deberá garantizar que el usuario conserva todos los permisos que tenía al momento de iniciar sesión.

Si se incluye información de roles en un JWT, esta no podrá prevalecer sobre las autorizaciones vigentes.

**Ejemplo:**

Daniela inicia sesión a las 10:00 con autorización sobre Arena Atalaya y Arena Guaimaral.

A las 10:01 pierde su autorización sobre Guaimaral.

A las 10:02 utiliza un token que todavía no ha expirado.

**Resultado obligatorio:** no puede acceder a las operaciones administrativas de Guaimaral.

## 2.4. Validación de credenciales

### SEG-07. Condiciones obligatorias de aceptación

Antes de aceptar una credencial JWT deberán comprobarse, según corresponda:

1. Que su estructura sea válida.
2. Que su firma sea auténtica.
3. Que utilice un algoritmo de firma expresamente autorizado.
4. Que corresponda al emisor esperado.
5. Que corresponda al destinatario esperado.
6. Que no haya expirado.
7. Que su tipo sea adecuado para la operación solicitada.
8. Que el usuario asociado exista.
9. Que el usuario se encuentre habilitado.
10. Que la sesión correspondiente continúe activa.
11. Que la credencial no se encuentre revocada ni consumida indebidamente.
12. Que sus referencias temporales sean coherentes.
13. Que las autorizaciones actuales permitan la operación solicitada.

Decodificar el contenido de un JWT no será equivalente a autenticarlo.

### SEG-08. Protección de la firma

El sistema deberá rechazar:

- Tokens sin firma cuando se requiera autenticidad.
- Tokens firmados mediante algoritmos no autorizados.
- Tokens con firmas incorrectas.
- Tokens emitidos para otros ambientes o servicios.
- Tokens cuyo contenido haya sido alterado después de su emisión.
- Tokens asociados con claves de firma retiradas.

La selección del algoritmo, la administración de claves y la estrategia de rotación deberán documentarse como decisiones técnicas justificadas.

### SEG-09. Separación entre ambientes

Los JWT emitidos en desarrollo, pruebas y producción deberán pertenecer a contextos de confianza independientes.

**Ejemplo:**

Felipe inicia sesión en el ambiente de desarrollo y obtiene un access token válido durante cinco minutos.

Ese token no deberá autenticarlo contra el ambiente de producción.

## 2.5. Independencia entre sesiones

### SEG-10. Sesiones por inicio de sesión

Cada inicio de sesión exitoso deberá poder distinguirse como una sesión independiente.

**Ejemplo:**

Felipe inicia sesión desde:

- Su teléfono.
- Su portátil personal.
- Un computador de la universidad.

El sistema deberá poder identificar tres sesiones diferentes.

Cerrar la sesión del computador universitario no deberá cerrar automáticamente las otras dos.

### SEG-11. Duración absoluta

La renovación periódica no deberá permitir que una sesión permanezca activa indefinidamente.

**Ejemplo:**

- Inicio de sesión: 10 de enero de 2027, 09:00.
- Límite absoluto: 9 de febrero de 2027, 09:00.

Si Felipe renueva su sesión el 8 de febrero, las credenciales resultantes no deberán permitir mantenerla después del límite absoluto.

Al alcanzar dicho límite será necesario iniciar sesión nuevamente.

---

# 3. Flujos detallados de autenticación

## 3.1. FL-AUT-01 — Registro de cliente

**Historias relacionadas:** HU-01 y HU-02.

**Actor principal:** visitante.

**Precondición:** la persona no necesita disponer de una sesión autenticada.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-01.01 | El visitante proporciona nombre, apellido, correo electrónico, teléfono y contraseña. |
| 2 | AUT-01.02 | El sistema verifica que la solicitud cumple el formato requerido. |
| 3 | AUT-01.03 | Se determina la identidad de correo normalizada conforme a RN-01. |
| 4 | AUT-01.04 | Se validan los datos personales y la política de contraseña. |
| 5 | AUT-01.05 | Se comprueba que la operación no creará una identidad duplicada. |
| 6 | AUT-01.06 | Se protege la contraseña mediante un mecanismo de almacenamiento autorizado. |
| 7 | AUT-01.07 | Se registra una cuenta con privilegios exclusivos de Cliente. |
| 8 | AUT-01.08 | Se establece la condición pendiente de verificación. |
| 9 | AUT-01.09 | Se genera una credencial temporal de verificación. |
| 10 | AUT-01.10 | Se registra la solicitud de comunicación correspondiente. |
| 11 | AUT-01.11 | Se devuelve una respuesta pública que no confirma innecesariamente la existencia previa del correo. |
| 12 | AUT-01.12 | La cuenta permanece sin acceso a operaciones protegidas hasta completar su verificación. |

### Flujos alternativos y fallos

| ID | Condición | Comportamiento obligatorio |
|---|---|---|
| FA-01.01 | Falta un campo obligatorio. | Rechazar la solicitud e identificar los campos inválidos. |
| FA-01.02 | El correo posee formato inválido. | No registrar la cuenta. |
| FA-01.03 | La contraseña incumple la política. | Informar los requisitos incumplidos. |
| FA-01.04 | El correo ya está registrado. | No crear otra cuenta ni modificar las credenciales existentes. |
| FA-01.05 | El visitante proporciona un rol administrativo. | Rechazar la asignación y no conceder privilegios. |
| FA-01.06 | Dos registros del mismo correo llegan simultáneamente. | Garantizar la unicidad establecida en RN-01. |
| FA-01.07 | Falla la persistencia de la cuenta. | No presentar el registro como completado. |
| FA-01.08 | La cuenta se registra, pero falla el envío de correo. | Conservar el estado pendiente de verificación y permitir el procedimiento autorizado de reenvío. |
| FA-01.09 | Se supera el límite de solicitudes. | Aplicar la política de frecuencia. |
| FA-01.10 | El correo pertenece a una cuenta suspendida. | No crear una identidad alternativa ni reactivar la cuenta mediante el registro público. |

### Respuesta pública esperada

Para registros estructuralmente válidos, tanto si el correo es nuevo como si ya existe, deberá utilizarse una respuesta genérica equivalente a:

> Si la solicitud es procedente, recibirás instrucciones en el correo proporcionado.

La respuesta no deberá indicar públicamente si existe una cuenta activa, pendiente o suspendida.

**Postcondición exitosa:** existe una única cuenta asociada al correo, pendiente de verificación.

**Postcondición fallida:** no existe una cuenta parcialmente creada ni una modificación no autorizada de una cuenta anterior.

---

## 3.2. FL-AUT-02 — Verificación del correo electrónico

**Historia relacionada:** HU-02.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-02.01 | El usuario recibe una credencial de verificación. |
| 2 | AUT-02.02 | Presenta la credencial mediante la operación correspondiente. |
| 3 | AUT-02.03 | El sistema verifica que la credencial corresponde al propósito de verificación de correo. |
| 4 | AUT-02.04 | Se comprueba su autenticidad, vigencia y asociación con la cuenta. |
| 5 | AUT-02.05 | Se verifica que no haya sido utilizada o reemplazada. |
| 6 | AUT-02.06 | Se registra el correo como verificado. |
| 7 | AUT-02.07 | La credencial pierde su capacidad de producir nuevas verificaciones. |
| 8 | AUT-02.08 | Se registra el evento correspondiente. |
| 9 | AUT-02.09 | El usuario puede intentar iniciar sesión mediante sus credenciales ordinarias. |

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-02.01 | Credencial inexistente o manipulada. | No verificar ninguna cuenta. |
| FA-02.02 | Credencial expirada. | Solicitar un nuevo procedimiento de verificación. |
| FA-02.03 | Credencial previamente utilizada. | No modificar nuevamente la cuenta. |
| FA-02.04 | Credencial reemplazada por un reenvío. | No aceptar la credencial anterior. |
| FA-02.05 | Se presentan dos solicitudes concurrentes con la misma credencial. | Como máximo una produce la transición efectiva de verificación. |
| FA-02.06 | La cuenta se encuentra suspendida. | La verificación no elimina la suspensión administrativa. |
| FA-02.07 | Se intenta utilizar una credencial de recuperación. | Rechazarla por propósito incorrecto. |

### SEG-12. Reenvío de credenciales

Solicitar una nueva credencial de verificación invalidará las credenciales anteriores todavía pendientes de uso.

**Ejemplo:**

- Credencial A: emitida a las 10:00.
- Credencial B: emitida a las 11:00 como consecuencia de un reenvío.

Después de emitirse B, la credencial A no deberá verificar la cuenta.

La generación y entrega de estas credenciales estará sujeta a límites de frecuencia.

---

## 3.3. FL-AUT-03 — Inicio de sesión mediante JWT

**Historia relacionada:** HU-03.

**Actores:** todos los usuarios registrados.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-03.01 | El usuario proporciona su correo electrónico y contraseña. |
| 2 | AUT-03.02 | Se comprueban los límites de intentos de autenticación. |
| 3 | AUT-03.03 | Se normaliza el identificador de correo. |
| 4 | AUT-03.04 | Se comprueba la correspondencia entre identidad y contraseña. |
| 5 | AUT-03.05 | Se verifica que la cuenta esté habilitada. |
| 6 | AUT-03.06 | Se verifica la condición de correo electrónico cuando corresponda. |
| 7 | AUT-03.07 | Se establece una sesión independiente. |
| 8 | AUT-03.08 | Se emite un access token asociado a esa sesión. |
| 9 | AUT-03.09 | Se emite un refresh token asociado a la misma sesión. |
| 10 | AUT-03.10 | Se registran los datos de seguimiento de la sesión. |
| 11 | AUT-03.11 | Se registra el evento de autenticación exitosa. |
| 12 | AUT-03.12 | Se entregan las credenciales al usuario sin incluir información sensible innecesaria. |

### Ejemplo temporal

Felipe inicia sesión el 10 de enero de 2027 a las 10:00:00.

| Elemento | Momento |
|---|---|
| Emisión del access token | 10 de enero, 10:00:00 |
| Expiración del access token | 10 de enero, 10:05:00 |
| Emisión del refresh token | 10 de enero, 10:00:00 |
| Expiración ordinaria del refresh token | 17 de enero, 10:00:00 |
| Expiración absoluta de la sesión | 9 de febrero, 10:00:00 |

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-03.01 | Correo inexistente. | Autenticación rechazada. |
| FA-03.02 | Contraseña incorrecta. | Autenticación rechazada. |
| FA-03.03 | Cuenta suspendida. | No se establece una sesión. |
| FA-03.04 | Cuenta desactivada. | No se establece una sesión. |
| FA-03.05 | Correo pendiente de verificación. | No se entregan credenciales de acceso protegido. |
| FA-03.06 | Límite de intentos alcanzado. | Se restringen temporalmente nuevas solicitudes. |
| FA-03.07 | Falla la emisión de credenciales. | No se devuelve una autenticación exitosa incompleta. |
| FA-03.08 | Falla el establecimiento de la sesión. | No se entregan tokens que aparenten corresponder a una sesión válida. |
| FA-03.09 | La cuenta es suspendida mientras se procesa el inicio de sesión. | No deberá quedar utilizable una sesión incompatible con la suspensión. |

### SEG-13. Errores de autenticación uniformes

Los fallos relacionados con:

- Usuario inexistente.
- Contraseña incorrecta.
- Cuenta suspendida.
- Cuenta desactivada.
- Cuenta no verificada.

Deberán producir una respuesta pública genérica de autenticación no exitosa, sin revelar cuál de esas circunstancias se presenta.

Los detalles necesarios para investigar el incidente podrán registrarse internamente mediante mecanismos autorizados.

---

## 3.4. FL-AUT-04 — Acceso a un recurso protegido

**Historias relacionadas:** HU-08, HU-14, HU-18 y HU-40.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-04.01 | El cliente solicita un recurso protegido. |
| 2 | AUT-04.02 | Presenta su access token mediante el mecanismo de autenticación establecido. |
| 3 | AUT-04.03 | El sistema comprueba la autenticidad y vigencia de la credencial. |
| 4 | AUT-04.04 | Se identifica al usuario y su sesión. |
| 5 | AUT-04.05 | Se comprueba que ambos continúan habilitados. |
| 6 | AUT-04.06 | Se determina si el usuario puede ejecutar la acción solicitada. |
| 7 | AUT-04.07 | Se comprueba su autorización sobre el recurso concreto. |
| 8 | AUT-04.08 | Se validan los datos y las reglas comerciales aplicables. |
| 9 | AUT-04.09 | Se ejecuta la operación únicamente si cumple las condiciones anteriores. |
| 10 | AUT-04.10 | Se devuelve exclusivamente información autorizada. |

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-04.01 | No se proporciona una credencial. | HTTP 401. |
| FA-04.02 | Se proporciona un token expirado. | HTTP 401. |
| FA-04.03 | Se presenta un refresh token como access token. | HTTP 401. |
| FA-04.04 | Se presenta un JWT manipulado. | HTTP 401. |
| FA-04.05 | La sesión fue revocada. | HTTP 401. |
| FA-04.06 | El usuario no tiene permiso para ejecutar la acción. | HTTP 403. |
| FA-04.07 | Se intenta acceder a un recurso privado fuera del alcance autorizado. | HTTP 404, sin revelar la existencia del recurso. |
| FA-04.08 | Se supera un límite de frecuencia aplicable. | HTTP 429. |
| FA-04.09 | Se incumple una regla comercial. | Respuesta de validación o conflicto según la naturaleza del incumplimiento. |
| FA-04.10 | No puede comprobarse con seguridad la validez de la sesión por un fallo interno. | No autorizar la operación protegida. |

### SEG-14. Diferencia entre autenticación y autorización

Un cliente con un JWT auténtico, vigente y asociado a una sesión activa deberá seguir siendo rechazado cuando intente ejecutar operaciones que no estén autorizadas para su identidad.

**Ejemplo:**

Felipe puede consultar su propia reserva, pero su token válido no le permite aprobar un pago ni consultar la auditoría empresarial.

---

## 3.5. FL-AUT-05 — Expiración del access token

**Historia relacionada:** HU-04.

### Flujo principal

1. El usuario posee una sesión activa.
2. Se alcanza el instante de expiración de su access token.
3. El usuario intenta acceder a un recurso protegido con la credencial anterior.
4. El sistema rechaza la solicitud.
5. La sesión podrá continuar vigente si el refresh token todavía cumple sus condiciones.
6. El usuario podrá solicitar una renovación.
7. Si la renovación es exitosa, podrá repetir la operación protegida mediante la nueva credencial.

### Escenarios temporales

Un access token expira a las 10:05:00.

| ID | Momento de comprobación | Resultado temporal |
|---|---|---|
| AUT-05.01 | 10:04:58 | Vigente |
| AUT-05.02 | 10:04:59 | Vigente |
| AUT-05.03 | 10:05:00 | Expirado |
| AUT-05.04 | 10:05:01 | Expirado |

Los resultados anteriores presuponen que la credencial cumple todas las demás condiciones de autenticación.

### SEG-15. Prohibición de renovación implícita

El acceso a un recurso protegido utilizando un access token expirado no deberá generar automáticamente nuevas credenciales.

La renovación deberá realizarse mediante la operación prevista para ese propósito.

---

## 3.6. FL-AUT-06 — Renovación y rotación de refresh tokens

**Historia relacionada:** HU-04.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-06.01 | El usuario presenta su refresh token. |
| 2 | AUT-06.02 | Se verifica la estructura y autenticidad de la credencial. |
| 3 | AUT-06.03 | Se comprueba que corresponde al tipo de renovación. |
| 4 | AUT-06.04 | Se verifica su vigencia temporal. |
| 5 | AUT-06.05 | Se identifica la sesión asociada. |
| 6 | AUT-06.06 | Se comprueba que la sesión y el usuario continúan habilitados. |
| 7 | AUT-06.07 | Se comprueba que el refresh token no fue consumido ni revocado. |
| 8 | AUT-06.08 | Se verifica que la sesión no alcanzó su duración absoluta. |
| 9 | AUT-06.09 | Se emite un nuevo access token. |
| 10 | AUT-06.10 | Se emite un nuevo refresh token asociado a la misma sesión. |
| 11 | AUT-06.11 | El refresh token anterior pierde su capacidad de renovación y queda incluido en el control de credenciales invalidadas. |
| 12 | AUT-06.12 | Se conserva evidencia de la rotación. |
| 13 | AUT-06.13 | Se entregan ambas credenciales nuevas. |

### Ejemplo de evolución de credenciales

| Momento | Access token | Refresh token | Sesión |
|---|---|---|---|
| 10:00 | ACCESS-A | REFRESH-A | SES-001 |
| 10:06 | ACCESS-B | REFRESH-B | SES-001 |
| 10:12 | ACCESS-C | REFRESH-C | SES-001 |

Después de la renovación de las 10:12:

- REFRESH-A: consumido.
- REFRESH-B: consumido.
- REFRESH-C: única credencial de renovación vigente de esa sesión.

La sesión continúa siendo SES-001.

### SEG-16. Efecto de la rotación sobre access tokens

La renovación no deberá invalidar necesariamente todos los access tokens anteriores de la misma sesión.

Un access token previamente emitido podrá continuar siendo válido hasta su expiración, siempre que:

- La sesión permanezca activa.
- El usuario continúe habilitado.
- La credencial no haya sido invalidada mediante una medida de seguridad aplicable.
- Los permisos vigentes autoricen la operación.

La revocación completa de una sesión sí impedirá utilizar sus access tokens restantes.

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-06.01 | Refresh token expirado. | Rechazar la renovación. |
| FA-06.02 | Refresh token manipulado. | Rechazar la renovación. |
| FA-06.03 | Access token presentado como refresh. | Rechazar por tipo de credencial incorrecto. |
| FA-06.04 | Usuario suspendido. | No emitir nuevas credenciales. |
| FA-06.05 | Sesión revocada. | No emitir nuevas credenciales. |
| FA-06.06 | Duración absoluta alcanzada. | Exigir un nuevo inicio de sesión. |
| FA-06.07 | Refresh token auténtico, no expirado y previamente consumido. | Aplicar la política de detección de reutilización. |
| FA-06.08 | Falla el proceso antes de completar la rotación. | No dejar una rotación parcialmente efectiva con credenciales contradictorias. |
| FA-06.09 | Falla la entrega de la respuesta después de completar la rotación. | La rotación conserva sus efectos; la reutilización posterior se somete a la política de seguridad. |

---

## 3.7. FL-AUT-07 — Detección de reutilización de refresh tokens

### SEG-17. Reutilización sospechosa

Presentar nuevamente un refresh token auténtico, no expirado y previamente consumido deberá considerarse un posible incidente de seguridad.

El sistema no puede determinar únicamente mediante la posesión del token si quien lo presenta es el usuario legítimo o un tercero que obtuvo la credencial.

Por este motivo, Arena Norte establece una política estricta de revocación de la sesión comprometida.

### Escenario de referencia

| Hora | Evento |
|---|---|
| 10:00 | Felipe inicia sesión y obtiene REFRESH-A. |
| 10:04 | Felipe renueva y obtiene REFRESH-B. |
| 10:05 | Una persona vuelve a presentar REFRESH-A. |
| 10:05 | Se detecta la reutilización de una credencial consumida. |
| 10:05 | Se revoca la sesión SES-001. |
| 10:06 | Felipe intenta utilizar REFRESH-B. |

### Resultado obligatorio

1. REFRESH-A no produce nuevas credenciales.
2. SES-001 queda revocada.
3. REFRESH-B pierde su capacidad de renovación.
4. Los access tokens de SES-001 dejan de autorizar nuevas solicitudes.
5. Las sesiones independientes de Felipe permanecen activas.
6. Se registra el evento de seguridad.
7. Felipe deberá iniciar sesión nuevamente para sustituir la sesión afectada.

### SEG-18. Renovaciones concurrentes

Un mismo refresh token no podrá producir dos sucesiones independientes de credenciales válidas.

**Escenario:**

Una aplicación envía diez solicitudes concurrentes utilizando REFRESH-A.

**Resultado obligatorio:**

- Como máximo una solicitud completa la rotación.
- Las demás no producen nuevas credenciales mediante REFRESH-A.
- Si se detecta la reutilización de REFRESH-A después de consumirse, se aplica la revocación definida en SEG-17.
- No podrán existir diez refresh tokens sucesores utilizables para la misma sesión.

Esta política puede provocar que renovaciones legítimas simultáneas obliguen al usuario a autenticarse nuevamente. Se acepta inicialmente ese costo de experiencia de usuario a cambio de una política estricta de seguridad.

La coordinación de solicitudes concurrentes de renovación por parte de futuras aplicaciones consumidoras será responsabilidad de dichas aplicaciones.

### SEG-19. Aislamiento de incidentes

Presentar un token con firma inválida no deberá permitir revocar sesiones de otros usuarios mediante información manipulada dentro de la credencial.

La detección de reutilización solo podrá producir consecuencias sobre una sesión cuando exista evidencia confiable de la asociación entre la credencial auténtica y dicha sesión.

---

## 3.8. FL-AUT-08 — Logout y blacklist

**Historia relacionada:** HU-05.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-08.01 | El usuario solicita cerrar una sesión. |
| 2 | AUT-08.02 | Presenta una credencial válida que permita autorizar el cierre. |
| 3 | AUT-08.03 | Se identifica la sesión correspondiente. |
| 4 | AUT-08.04 | Se comprueba la titularidad de la sesión. |
| 5 | AUT-08.05 | Se revoca la sesión seleccionada. |
| 6 | AUT-08.06 | Se invalida mediante blacklist o el control de revocación correspondiente cualquier refresh token todavía utilizable de esa sesión. |
| 7 | AUT-08.07 | Los access tokens asociados dejan de permitir nuevas operaciones protegidas. |
| 8 | AUT-08.08 | Se registra el evento de cierre. |
| 9 | AUT-08.09 | Se informa que la operación fue completada. |

### SEG-20. Revocación inmediata

Una vez completado exitosamente el cierre de sesión, ningún token asociado a la sesión cerrada podrá autorizar nuevas solicitudes protegidas.

No será suficiente impedir solamente la renovación si un access token de la sesión revocada todavía puede utilizarse durante su vigencia original.

**Ejemplo:**

- Access token emitido: 10:00.
- Expiración prevista: 10:05.
- Logout exitoso: 10:02.
- Nueva solicitud protegida: 10:03.

**Resultado:** HTTP 401.

Este requisito establece deliberadamente una política más estricta que permitir que el access token continúe funcionando hasta su expiración.

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-08.01 | El access token expiró, pero el refresh continúa válido. | Se podrá autorizar el cierre mediante la credencial de renovación correspondiente, sin emitir tokens nuevos. |
| FA-08.02 | El usuario intenta cerrar una sesión ajena. | Se rechaza la operación. |
| FA-08.03 | El cierre se solicita nuevamente sobre la misma sesión. | No se producen nuevos efectos comerciales ni se reactiva la sesión. |
| FA-08.04 | La credencial presentada es manipulada. | No se revocan sesiones basándose en información no confiable. |
| FA-08.05 | Ocurre un fallo antes de completar la revocación. | No se informa falsamente que la sesión fue cerrada. |
| FA-08.06 | Una renovación ocurre simultáneamente con el logout. | Después de completarse la revocación, ninguna credencial resultante de esa sesión permanece utilizable. |

### SEG-21. Independencia de reservas

El cierre de sesión no deberá cancelar, modificar ni liberar las reservas del usuario, conforme a RN-19.

---

## 3.9. FL-AUT-09 — Consulta y administración de sesiones

**Historia relacionada:** HU-05.

Un usuario deberá poder consultar y administrar sus sesiones autenticadas.

### Información autorizada

| ID | Información | Obligatoria |
|---|---|---|
| SES-C01 | Identificador público de sesión | Sí |
| SES-C02 | Fecha y hora de creación | Sí |
| SES-C03 | Última renovación exitosa | Sí |
| SES-C04 | Fecha de expiración absoluta | Sí |
| SES-C05 | Estado de la sesión | Sí |
| SES-C06 | Indicación de sesión actual | Sí |
| SES-C07 | Identificación aproximada del dispositivo o cliente HTTP | Cuando esté disponible |
| SES-C08 | Motivo de revocación | Cuando corresponda |

La identificación proporcionada por un dispositivo o navegador tendrá carácter informativo. No constituirá una prueba confiable de identidad.

### Estados semánticos de sesión

| ID | Estado | Significado |
|---|---|---|
| EST-S01 | Activa | Puede continuar autenticando o renovando conforme a sus condiciones. |
| EST-S02 | Revocada | Fue invalidada mediante una operación autorizada. |
| EST-S03 | Expirada | Alcanzó su vencimiento y no puede continuar. |

### SEG-22. Acciones disponibles

Un usuario autenticado podrá:

1. Consultar sus propias sesiones.
2. Identificar la sesión utilizada en la solicitud actual.
3. Revocar una sesión propia distinta.
4. Revocar todas sus sesiones mediante una acción explícita.
5. Consultar información histórica limitada sobre sesiones cerradas.

No deberá obtener los valores completos de los access tokens ni refresh tokens previamente emitidos.

### SEG-23. Revocación administrativa

El administrador del sistema podrá revocar sesiones de otros usuarios cuando exista una justificación autorizada.

La operación deberá registrar:

- Administrador responsable.
- Usuario afectado.
- Sesiones afectadas.
- Motivo.
- Fecha y hora.
- Resultado.

Revocar una sesión no autoriza al administrador a actuar posteriormente en nombre del usuario afectado.

---

## 3.10. FL-AUT-10 — Cambio de contraseña

**Historia relacionada:** HU-06.

### Precondiciones

- Usuario autenticado.
- Cuenta habilitada.
- Conocimiento de la contraseña actual.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-10.01 | El usuario proporciona su contraseña actual y una nueva contraseña. |
| 2 | AUT-10.02 | Se comprueba la autenticidad de la sesión. |
| 3 | AUT-10.03 | Se valida la contraseña actual. |
| 4 | AUT-10.04 | Se comprueba que la nueva contraseña cumple la política de seguridad. |
| 5 | AUT-10.05 | Se verifica que la nueva contraseña sea distinta de la actual. |
| 6 | AUT-10.06 | Se sustituye la credencial protegida anterior. |
| 7 | AUT-10.07 | Se invalidan las solicitudes de recuperación anteriores todavía vigentes. |
| 8 | AUT-10.08 | Se revocan todas las sesiones existentes del usuario. |
| 9 | AUT-10.09 | Se registra el cambio de contraseña sin almacenar su valor. |
| 10 | AUT-10.10 | Se genera una notificación informativa de seguridad. |
| 11 | AUT-10.11 | El usuario deberá iniciar sesión nuevamente. |

### Ejemplo

Felipe tiene tres sesiones activas y modifica su contraseña desde el portátil.

| Sesión | Estado posterior |
|---|---|
| Teléfono | Revocada |
| Portátil | Revocada |
| Computador universitario | Revocada |

Todos los refresh tokens de las tres sesiones deberán dejar de funcionar.

La contraseña anterior tampoco deberá permitir iniciar nuevas sesiones.

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-10.01 | Contraseña actual incorrecta. | Rechazar sin modificar credenciales. |
| FA-10.02 | Nueva contraseña inválida. | Rechazar sin modificar sesiones. |
| FA-10.03 | Nueva contraseña igual a la actual. | Rechazar la modificación. |
| FA-10.04 | Falla la operación antes de completarse. | No dejar credenciales y sesiones en un estado parcialmente actualizado. |
| FA-10.05 | Falla la notificación posterior. | El cambio exitoso conserva sus efectos. |
| FA-10.06 | Una renovación ocurre simultáneamente con el cambio. | No queda una sesión anterior utilizable después de completarse el cambio. |
| FA-10.07 | Dos cambios simultáneos utilizan la misma contraseña anterior. | El segundo no podrá sobrescribir válidamente el primero basándose en una credencial que dejó de ser actual. |

---

## 3.11. FL-AUT-11 — Solicitud de recuperación de contraseña

**Historia relacionada:** HU-07.

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-11.01 | La persona proporciona un correo electrónico. |
| 2 | AUT-11.02 | Se valida su formato. |
| 3 | AUT-11.03 | Se comprueban los límites de solicitudes. |
| 4 | AUT-11.04 | Se determina internamente si existe una cuenta elegible para recuperación. |
| 5 | AUT-11.05 | Si procede, se genera una credencial temporal de recuperación. |
| 6 | AUT-11.06 | Se invalidan las solicitudes de recuperación anteriores no consumidas. |
| 7 | AUT-11.07 | Se prepara la comunicación correspondiente. |
| 8 | AUT-11.08 | Se devuelve una respuesta pública genérica. |

### Respuesta pública esperada

> Si existe una cuenta elegible asociada al correo proporcionado, recibirás instrucciones para recuperar tu contraseña.

### SEG-24. Prevención de enumeración

Las solicitudes estructuralmente válidas para cuentas existentes e inexistentes deberán presentar respuestas públicas equivalentes.

No deberán diferenciarse mediante:

- Código de estado.
- Mensaje.
- Campos de respuesta.
- Cabeceras que revelen la existencia del usuario.
- Diferencias de tiempo fácilmente explotables.

La entrega del correo se realizará de manera que el solicitante no pueda conocer, mediante la respuesta inmediata de la API, si la comunicación fue generada para una cuenta real.

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-11.01 | Correo inexistente. | Respuesta pública genérica, sin crear una cuenta. |
| FA-11.02 | Cuenta suspendida. | Respuesta pública genérica, sin permitir eliminar la suspensión. |
| FA-11.03 | Correo inválido. | Error de validación de formato. |
| FA-11.04 | Exceso de solicitudes. | Aplicación de límites de frecuencia. |
| FA-11.05 | Falla el envío de correo. | Registrar el fallo sin revelar públicamente la existencia de la cuenta. |

---

## 3.12. FL-AUT-12 — Restablecimiento de contraseña

### Flujo principal

| Paso | ID | Acción y resultado requerido |
|---|---|---|
| 1 | AUT-12.01 | El usuario recibe la credencial temporal de recuperación. |
| 2 | AUT-12.02 | Presenta dicha credencial y su nueva contraseña. |
| 3 | AUT-12.03 | Se comprueba la autenticidad y propósito de la credencial. |
| 4 | AUT-12.04 | Se verifica su vigencia temporal. |
| 5 | AUT-12.05 | Se comprueba que no haya sido utilizada ni reemplazada. |
| 6 | AUT-12.06 | Se identifica inequívocamente la cuenta correspondiente. |
| 7 | AUT-12.07 | Se valida la nueva contraseña. |
| 8 | AUT-12.08 | Se sustituye la contraseña anterior mediante el procedimiento protegido. |
| 9 | AUT-12.09 | Se consume la credencial de recuperación. |
| 10 | AUT-12.10 | Se invalidan otras solicitudes de recuperación vigentes de esa cuenta. |
| 11 | AUT-12.11 | Se revocan todas las sesiones anteriores. |
| 12 | AUT-12.12 | Se registra el evento de seguridad. |
| 13 | AUT-12.13 | Se genera una notificación informativa. |
| 14 | AUT-12.14 | Se solicita al usuario iniciar sesión mediante su nueva contraseña. |

### Ejemplo temporal

La credencial se emite a las 14:00:00.

| ID | Momento de utilización | Resultado |
|---|---|---|
| REC-01 | 14:10:00 | Temporalmente válida |
| REC-02 | 14:19:59 | Temporalmente válida |
| REC-03 | 14:20:00 | Expirada |
| REC-04 | 14:25:00 | Expirada |

### Flujos alternativos

| ID | Condición | Resultado |
|---|---|---|
| FA-12.01 | Credencial expirada. | No cambiar la contraseña. |
| FA-12.02 | Credencial manipulada. | No modificar ninguna cuenta. |
| FA-12.03 | Credencial ya utilizada. | Rechazar su reutilización. |
| FA-12.04 | Credencial reemplazada. | No aceptar la solicitud anterior. |
| FA-12.05 | Nueva contraseña inválida. | Rechazar el cambio sin consumir exitosamente la credencial. |
| FA-12.06 | Se intenta elegir otra identidad mediante la solicitud. | No modificar una cuenta diferente de la asociada a la credencial. |
| FA-12.07 | Dos solicitudes utilizan simultáneamente la misma credencial. | Como máximo una modifica la contraseña. |
| FA-12.08 | La cuenta se suspendió después de solicitar recuperación. | La operación no permite recuperar acceso protegido ni eliminar la suspensión. |
| FA-12.09 | Falla el procedimiento antes de completarse. | No dejar la credencial consumida sin un resultado de cambio coherente. |
| FA-12.10 | Falla la notificación posterior. | La contraseña modificada conserva su validez. |

### SEG-25. Prohibición de autenticación automática

Completar la recuperación de contraseña no deberá generar automáticamente una sesión JWT.

El usuario deberá autenticarse nuevamente mediante el flujo ordinario de inicio de sesión.

---

# 4. Contraseñas y protección de credenciales

## 4.1. Política de contraseñas

| ID | Requisito | Condición |
|---|---|---|
| SEG-26 | Longitud mínima | 12 caracteres. |
| SEG-27 | Longitud máxima admitida | 128 caracteres. |
| SEG-28 | Espacios y caracteres permitidos | Se admitirán espacios y caracteres Unicode válidos. |
| SEG-29 | Contraseñas comunes | Se rechazarán contraseñas reconocidas como demasiado comunes o comprometidas según el mecanismo disponible. |
| SEG-30 | Información personal | Se rechazarán contraseñas excesivamente similares a datos identificativos del usuario. |
| SEG-31 | Cambio de contraseña | La nueva contraseña deberá ser distinta de la actual. |
| SEG-32 | Truncamiento silencioso | Prohibido. |
| SEG-33 | Transformaciones silenciosas | No se modificarán mayúsculas, minúsculas ni espacios de la contraseña para facilitar su validación. |
| SEG-34 | Composición obligatoria | No será necesario exigir combinaciones arbitrarias de símbolos, números y mayúsculas si se cumplen las demás condiciones. |
| SEG-35 | Cambio periódico obligatorio | No se exigirá únicamente por el transcurso del tiempo. |

### Escenarios de validación

| ID | Contraseña de ejemplo | Resultado esperado |
|---|---|---|
| VAL-P01 | `123456` | Rechazada por longitud y debilidad. |
| VAL-P02 | `123456789012` | Rechazada por ser predecible. |
| VAL-P03 | `felipehernandez` | Rechazada si coincide excesivamente con los datos del usuario. |
| VAL-P04 | `Q7!m` | Rechazada por longitud insuficiente. |
| VAL-P05 | `Nube cobre jardín 73` | Potencialmente válida si supera las demás comprobaciones. |
| VAL-P06 | Una contraseña de 129 caracteres | Rechazada sin truncarla. |
| VAL-P07 | Contraseña idéntica a la actual durante un cambio | Rechazada. |

Los ejemplos son exclusivamente datos de prueba. No deberán utilizarse como contraseñas reales de producción.

## 4.2. Almacenamiento de contraseñas

### SEG-36. Hash adaptativo

Las contraseñas deberán almacenarse mediante un mecanismo criptográfico de derivación y verificación diseñado específicamente para contraseñas.

El desarrollador deberá justificar:

1. El algoritmo seleccionado.
2. El costo computacional utilizado.
3. La protección mediante sal individual.
4. La capacidad de actualizar los parámetros criptográficos.
5. El efecto del mecanismo sobre el rendimiento de autenticación.

Se aceptarán mecanismos reconocidos como Argon2id o PBKDF2, siempre que sus parámetros y su utilización estén adecuadamente justificados.

No se aceptará almacenar contraseñas utilizando únicamente funciones rápidas de hash de propósito general.

### SEG-37. Prohibición de almacenamiento reversible

No deberá existir una funcionalidad que permita recuperar la contraseña original del usuario a partir de los datos almacenados.

Ni siquiera el administrador del sistema podrá consultar contraseñas originales.

### SEG-38. Sal independiente

Dos usuarios que utilicen exactamente la misma contraseña no deberán producir necesariamente la misma representación almacenada.

La evaluación comprobará que el mecanismo utiliza una sal individual adecuada.

### SEG-39. Compatibilidad con gestores de contraseñas

La API no deberá imponer restricciones que impidan utilizar contraseñas largas generadas por gestores de contraseñas, siempre que respeten la longitud máxima y las demás políticas.

### SEG-40. Ausencia de contraseñas en comunicaciones

No deberán enviarse contraseñas originales mediante:

- Correos electrónicos.
- Notificaciones.
- Registros técnicos.
- Respuestas de recuperación.
- Mensajes administrativos.

La creación de empleados deberá utilizar un procedimiento seguro de establecimiento inicial de credenciales, sin asignar una contraseña compartida entre trabajadores.

## 4.3. Credenciales temporales

### SEG-41. Impredecibilidad

Las credenciales de verificación y recuperación deberán ser impredecibles y resistentes a intentos razonables de adivinación.

El desarrollador deberá justificar su mecanismo de generación y protección.

### SEG-42. Uso único

Una credencial temporal consumida no podrá producir nuevamente el efecto para el que fue emitida.

### SEG-43. Vinculación de propósito

Una credencial de recuperación de contraseña no podrá utilizarse para verificar correos, iniciar sesión, renovar JWT o autorizar operaciones financieras.

### SEG-44. Protección en almacenamiento

El almacenamiento de credenciales temporales y metadatos de sesión deberá limitar el impacto de una exposición de la base de datos.

No deberán conservarse innecesariamente secretos reutilizables en texto plano.

### SEG-45. Protección durante la entrega

Las credenciales de verificación y recuperación deberán poder presentarse mediante solicitudes protegidas contra su exposición accidental.

No deberán aparecer en los parámetros de consulta de los endpoints de la API ni en los registros técnicos de solicitudes.

Para el entorno de evaluación se permitirá utilizar un servicio de correo de pruebas o un mecanismo equivalente de inspección controlada de mensajes, sin exponer dichas credenciales mediante endpoints públicos.

---

# 5. Autorización por rol, recurso y campo

## 5.1. Niveles de autorización

| ID | Nivel | Pregunta que debe resolver |
|---|---|---|
| AZ-01 | Autenticación | ¿Quién realiza la solicitud? |
| AZ-02 | Estado de cuenta | ¿Su cuenta puede operar actualmente? |
| AZ-03 | Estado de sesión | ¿La sesión presentada continúa habilitada? |
| AZ-04 | Rol | ¿Puede ejecutar esta clase de acción? |
| AZ-05 | Alcance | ¿Puede operar sobre esta sede o conjunto de recursos? |
| AZ-06 | Propiedad | ¿Puede acceder a este objeto particular? |
| AZ-07 | Campo | ¿Puede consultar o modificar esta información específica? |
| AZ-08 | Condición comercial | ¿La operación es válida en el estado actual del negocio? |

El cumplimiento de un nivel no implicará automáticamente el cumplimiento de los restantes.

## 5.2. Matriz de acceso por recurso

La siguiente tabla complementa la matriz de permisos de la Parte 1. Define el alcance de recursos privados, no vuelve a enumerar todas las acciones.

| Recurso | Cliente | Operador | Adm. operaciones | Financiero | Adm. sistema |
|---|---|---|---|---|---|
| Perfil personal | Propio | Propio | Propio | Propio | Propio |
| Sesiones | Propias | Propias | Propias | Propias | Propias y administración autorizada |
| Reservas | Propias | Sedes asignadas | Sedes asignadas | Información financiera necesaria | Diagnóstico limitado |
| Pagos | Propios | Sedes asignadas | Sedes asignadas | Alcance empresarial | Diagnóstico limitado |
| Comprobantes | Propios | Sedes asignadas según necesidad | Sedes asignadas según necesidad | Alcance empresarial | Acceso excepcional justificado |
| Devoluciones | Propias | Consulta y solicitud dentro de sus sedes | Sedes asignadas | Alcance empresarial | Diagnóstico limitado |
| Tarifas internas | Sin administración | Sin administración | Sedes asignadas | Consulta necesaria | Sin administración comercial |
| Mantenimientos | Disponibilidad pública | Información de sus sedes | Sedes asignadas | Información necesaria para reportes | Diagnóstico limitado |
| Auditoría | Sin acceso general | Sin acceso general | Eventos operativos de sus sedes | Eventos financieros pertinentes | Alcance técnico autorizado |
| Eventos de seguridad | Sin acceso general | Sin acceso general | Sin acceso general | Sin acceso general | Acceso autorizado |
| Cuentas de empleados | Sin acceso | Sin administración | Sin administración | Sin administración | Administración autorizada |

## 5.3. Escenarios obligatorios de autorización

### SEG-46. Aislamiento entre clientes

Felipe posee las reservas RES-001 y RES-002.

Camila posee RES-003 y RES-004.

Felipe no podrá consultar, modificar, cancelar, reprogramar ni presentar pagos sobre RES-003 o RES-004.

La restricción deberá mantenerse aunque conozca sus referencias.

### SEG-47. Protección de recursos relacionados

Si Felipe no puede acceder a RES-003, tampoco podrá acceder indirectamente a:

- Sus pagos.
- Sus comprobantes.
- Sus devoluciones.
- Sus notificaciones privadas.
- Sus observaciones administrativas.

No deberá existir una ruta alternativa que permita eludir la autorización aplicada sobre el recurso principal.

### SEG-48. Filtrado de colecciones

Las operaciones de listado deberán restringir los resultados al alcance autorizado antes de presentar:

- Registros.
- Totales.
- Paginación.
- Cantidades por estado.
- Agregaciones.
- Exportaciones.

**Ejemplo:**

La empresa tiene 2.000 reservas.

Felipe posee 12.

Al consultar su historial no deberá obtener un total empresarial de 2.000 acompañado únicamente de sus 12 registros.

El total visible deberá corresponder exclusivamente al conjunto autorizado.

### SEG-49. Protección de modificaciones masivas

Cuando una operación reciba varios identificadores, deberá comprobar la autorización sobre cada recurso afectado.

**Ejemplo:**

Un operador solicita una acción sobre diez reservas.

Nueve pertenecen a su sede y una pertenece a una sede no autorizada.

No podrá obtener autorización sobre la décima reserva por el hecho de incluirla dentro de una operación aparentemente válida.

No se requieren endpoints administrativos masivos en el alcance inicial. Esta condición se aplicará si el desarrollador incorpora operaciones de ese tipo.

### SEG-50. Protección de campos administrativos

Un cliente no deberá modificar directamente campos relacionados con:

- Rol.
- Permisos.
- Estado de cuenta.
- Verificación de correo.
- Propietario de una reserva.
- Precio definitivo.
- Anticipo requerido.
- Estado de confirmación.
- Estado financiero.
- Devolución aprobada.
- Responsable administrativo.
- Fecha de auditoría.
- Identificador de otra sede.

La presentación de campos administrativos en una operación que no permite modificarlos deberá rechazarse, sin producir una actualización parcial indebida.

### SEG-51. Protección de campos de respuesta

Una respuesta de API deberá exponer únicamente la información necesaria para el actor y la operación solicitada.

**Ejemplo:**

La consulta pública de disponibilidad de CAN-01 podrá indicar que el horario de 18:00 a 19:00 está ocupado.

No deberá mostrar:

- Nombre del cliente que reservó.
- Correo electrónico.
- Teléfono.
- Importe pagado.
- Referencia bancaria.
- Motivo privado de la contratación.

### SEG-52. Cambio inmediato de privilegios

La retirada de un permiso deberá afectar las solicitudes autorizadas posteriormente, incluso si se utilizan access tokens emitidos antes de la modificación.

Para operaciones críticas que se encuentren en curso, el sistema deberá evitar completar modificaciones incompatibles con una revocación que ya hubiera adquirido vigencia antes del punto efectivo de autorización de la operación.

### SEG-53. Privilegios técnicos

El administrador del sistema no deberá obtener automáticamente todos los permisos financieros y comerciales.

Su capacidad de administrar cuentas o investigar errores no autoriza:

- Aprobar pagos.
- Aprobar devoluciones.
- Modificar precios.
- Crear reservas en representación de clientes.
- Actuar como cualquier usuario sin su consentimiento.

La acumulación de roles permanecerá pendiente de PA-16.

### SEG-54. Identidad de auditoría

La identidad del responsable de una operación deberá corresponder al actor autenticado y autorizado que efectivamente ejecutó la acción.

En las operaciones automatizadas deberá identificarse el proceso del sistema responsable, sin atribuirlas falsamente a un cliente o empleado.

### SEG-55. Diferenciación entre recursos inexistentes y prohibidos

En recursos privados, la respuesta a una solicitud de un objeto inexistente deberá ser públicamente equivalente a la de un objeto existente fuera del alcance autorizado.

Para funcionalidades completas a las que un rol no tiene acceso podrá utilizarse una respuesta de autorización insuficiente.

**Ejemplo:**

- Felipe solicita una reserva ajena: HTTP 404.
- Felipe solicita un reporte financiero empresarial: HTTP 403.
- Felipe solicita su propia reserva con un token expirado: HTTP 401.

---

# 6. Rate limiting y protección contra abuso

## 6.1. Política de límites

Los límites establecidos constituyen condiciones mínimas de protección para la primera versión del proyecto.

Los límites por identidad o dirección IP deberán aplicarse de manera coherente cuando existan varios procesos atendiendo solicitudes.

No será aceptable que reiniciar un proceso permita eludir sistemáticamente las restricciones.

| ID | Operación | Alcance del límite | Máximo | Ventana |
|---|---|---|---:|---|
| RL-01 | Inicio de sesión | Dirección IP | 20 solicitudes | 1 minuto |
| RL-02 | Intentos fallidos de login | Combinación de correo e IP | 5 fallos | 15 minutos |
| RL-03 | Registro público | Dirección IP | 5 solicitudes | 1 hora |
| RL-04 | Reenvío de verificación | Correo normalizado | 3 solicitudes | 1 hora |
| RL-05 | Reenvío de verificación | Dirección IP | 10 solicitudes | 1 hora |
| RL-06 | Solicitud de recuperación | Correo normalizado | 3 solicitudes | 1 hora |
| RL-07 | Solicitud de recuperación | Dirección IP | 10 solicitudes | 1 hora |
| RL-08 | Confirmación de recuperación o verificación | Dirección IP | 10 solicitudes | 15 minutos |
| RL-09 | Renovación de JWT | Sesión identificada | 10 solicitudes | 1 minuto |
| RL-10 | Renovación de JWT | Dirección IP | 120 solicitudes | 1 minuto |
| RL-11 | Disponibilidad pública | Dirección IP | 60 solicitudes | 1 minuto |
| RL-12 | Catálogo público | Dirección IP | 120 solicitudes | 1 minuto |
| RL-13 | Disponibilidad autenticada | Usuario | 120 solicitudes | 1 minuto |
| RL-14 | Cotizaciones | Usuario autenticado o IP para visitantes | 30 solicitudes | 1 minuto |
| RL-15 | Creación de reservas | Usuario | 10 solicitudes | 1 minuto |
| RL-16 | Cancelaciones y reprogramaciones | Usuario | 10 solicitudes | 1 minuto |
| RL-17 | Presentación de comprobantes | Cliente | 5 solicitudes | 5 minutos |
| RL-18 | Consultas de reportes | Empleado autorizado | 10 solicitudes | 1 minuto |
| RL-19 | Exportación de reportes | Empleado autorizado | 3 solicitudes | 10 minutos |
| RL-20 | API autenticada ordinaria | Usuario | 300 solicitudes | 1 minuto |
| RL-21 | API pública ordinaria | Dirección IP | 180 solicitudes | 1 minuto |
| RL-22 | Cambio de contraseña | Usuario | 5 solicitudes | 15 minutos |

## 6.2. Interpretación de los límites

### SEG-56. Aplicación combinada

Cuando una operación esté sometida a varios límites, deberán respetarse todos los que resulten aplicables.

**Ejemplo:**

Un visitante realiza:

- 60 consultas de disponibilidad.
- 120 consultas al catálogo.

En el mismo minuto alcanza el límite general de 180 solicitudes públicas.

No podrá realizar solicitudes públicas adicionales dentro de esa ventana únicamente porque cambie de endpoint.

### SEG-57. Respuesta al exceso de frecuencia

Una solicitud limitada deberá recibir:

- HTTP 429.
- Mensaje comprensible.
- Información sobre cuándo podrá reintentarse, mediante el mecanismo HTTP correspondiente.
- Identificador de seguimiento cuando proceda.

No deberán revelarse valores internos que permitan identificar la actividad privada de otros usuarios.

### SEG-58. Identificación confiable de origen

Una persona no deberá poder eludir los límites simplemente proporcionando encabezados HTTP que declaren una dirección IP diferente.

Cuando exista un intermediario autorizado, la identificación del origen deberá considerar únicamente información cuya procedencia pueda considerarse confiable.

### SEG-59. Prevención de bloqueo deliberado de cuentas

Los límites de autenticación no deberán convertir una cuenta en permanentemente inaccesible únicamente porque un tercero realiza intentos fallidos utilizando su correo.

El desarrollador deberá considerar los riesgos de:

- Bloqueos maliciosos dirigidos.
- Ataques distribuidos desde múltiples direcciones.
- Direcciones compartidas por varios usuarios legítimos.
- Solicitudes automatizadas contra numerosos correos.

La política inicial limita intentos fallidos por combinación de correo e IP. Los patrones distribuidos deberán poder identificarse mediante eventos de seguridad adicionales.

### SEG-60. Distinción entre abuso técnico y comercial

Un límite HTTP no sustituirá las restricciones comerciales de reservas.

**Ejemplo:**

Felipe crea una reserva cada dos minutos durante una hora.

No supera necesariamente RL-15, pero puede acumular 30 solicitudes de contratación.

Las restricciones relacionadas con la cantidad de reservas pendientes, confirmadas o cancelaciones continuarán sujetas a PA-06.

### SEG-61. Resistencia frente a concurrencia

Cuando se envíen numerosas solicitudes simultáneas, el control de frecuencia no deberá permitir un exceso ilimitado por condiciones de carrera.

Si la estrategia seleccionada presenta tolerancias de concurrencia, deberán documentarse y medirse.

Los límites de seguridad cuya precisión sea crítica deberán cumplirse estrictamente.

### SEG-62. Fallo del mecanismo de limitación

Si el sistema no puede comprobar los límites de operaciones sensibles, no deberá permitir una cantidad ilimitada de solicitudes de:

- Login.
- Recuperación.
- Verificación.
- Renovación de sesiones.
- Cambios de contraseña.

El comportamiento ante fallos deberá documentarse y evaluarse de acuerdo con la criticidad de cada operación.

## 6.3. Escenarios de abuso que deberán probarse

| ID | Escenario | Resultado obligatorio |
|---|---|---|
| AB-01 | 100 intentos fallidos de login contra una cuenta desde la misma IP. | Aplicación de RL-01 y RL-02. |
| AB-02 | 1.000 intentos de recuperación contra correos diferentes desde una IP. | Control mediante RL-07 y registros de seguridad. |
| AB-03 | 100 solicitudes de renovación para una sesión. | Aplicación de RL-09 y de la política de reutilización cuando corresponda. |
| AB-04 | 1.000 consultas públicas distribuidas entre catálogo y disponibilidad. | Aplicación de límites específicos y generales. |
| AB-05 | Solicitudes con encabezados de origen manipulados. | No se eluden los controles mediante esos encabezados. |
| AB-06 | 100 solicitudes de exportación financiera. | Aplicación de RL-19. |
| AB-07 | Consultas con parámetros que solicitan cantidades desproporcionadas de resultados. | Se aplican los límites de paginación y complejidad. |
| AB-08 | Reintentos automáticos de creación de una misma reserva. | Se mantienen RN-20 y RL-15. |
| AB-09 | Peticiones simultáneas atendidas por procesos distintos. | Los límites no se reinician independientemente para cada proceso. |
| AB-10 | Un usuario intenta consumir recursos mediante archivos demasiado grandes. | Rechazo antes de producir almacenamiento o procesamiento desproporcionado. |

Los controles de esta especificación no deberán presentarse como una garantía absoluta frente a ataques distribuidos de denegación de servicio de cualquier magnitud.

---

# 7. Seguridad de entradas, archivos y respuestas

## 7.1. Límites de entrada

| ID | Campo o recurso | Límite inicial |
|---|---|---|
| VAL-01 | Nombre | Entre 2 y 80 caracteres |
| VAL-02 | Apellido | Entre 2 y 80 caracteres |
| VAL-03 | Correo electrónico | Máximo 254 caracteres |
| VAL-04 | Teléfono | Entre 7 y 15 dígitos, considerando el formato internacional admitido |
| VAL-05 | Nombre de sede | Entre 3 y 100 caracteres |
| VAL-06 | Nombre de cancha | Entre 2 y 100 caracteres |
| VAL-07 | Motivo de cancelación | Máximo 500 caracteres |
| VAL-08 | Observación administrativa | Máximo 1.000 caracteres |
| VAL-09 | Referencia financiera | Máximo 100 caracteres |
| VAL-10 | Cuerpo JSON ordinario | Máximo 256 KiB |
| VAL-11 | Archivo individual de comprobante | Máximo 5 MiB |
| VAL-12 | Cantidad de archivos por comprobante | Máximo 1 |
| VAL-13 | Parámetro de búsqueda textual | Máximo 100 caracteres |
| VAL-14 | Tamaño máximo de un JWT presentado | 8 KiB |

Las restricciones específicas de cada endpoint podrán ser más estrictas.

Los nombres deberán admitir caracteres propios del español, espacios, apóstrofos y guiones cuando sean válidos.

No deberán rechazarse nombres legítimos únicamente por incluir tildes o caracteres como ñ.

## 7.2. Validación de datos estructurados

### SEG-63. Tipos de datos

La API deberá distinguir y validar adecuadamente:

- Números enteros.
- Importes monetarios.
- Valores booleanos.
- Fechas.
- Instantes temporales.
- Identificadores.
- Cadenas de texto.
- Colecciones.

No deberá aceptar conversiones silenciosas que alteren el significado comercial de los datos.

**Ejemplo:** una cantidad monetaria inválida no podrá convertirse automáticamente en cero para permitir que la solicitud continúe.

### SEG-64. Campos desconocidos

Las operaciones de escritura deberán rechazar los campos no reconocidos cuando puedan indicar manipulación de datos o una solicitud incompatible con el contrato de la API.

### SEG-65. Protección contra inyección

Los valores proporcionados por consumidores de la API deberán tratarse como datos.

No deberán poder modificar arbitrariamente el significado de las consultas, instrucciones del sistema ni operaciones ejecutadas sobre la base de datos.

Esta condición deberá mantenerse tanto en las consultas ordinarias como en:

- Filtros dinámicos.
- Ordenamientos.
- Búsquedas.
- Reportes complejos.
- Exportaciones.
- Operaciones administrativas.

### SEG-66. Restricción de campos de ordenamiento

Los consumidores únicamente podrán solicitar ordenamientos mediante campos expresamente autorizados.

No deberán poder introducir instrucciones arbitrarias ni acceder a propiedades internas mediante parámetros de ordenamiento.

## 7.3. Comprobantes financieros

### SEG-67. Formatos admitidos

Se admitirán comprobantes de los siguientes formatos:

| ID | Formato |
|---|---|
| ARCH-01 | PDF |
| ARCH-02 | JPEG |
| ARCH-03 | PNG |

No se admitirán ejecutables, archivos comprimidos, documentos con macros ni formatos distintos de los establecidos.

### SEG-68. Validación del contenido

La extensión y el nombre proporcionados por el usuario no serán suficientes para considerar válido un archivo.

Deberá comprobarse que su contenido corresponda razonablemente al formato permitido.

### SEG-69. Nombres de archivos

El nombre proporcionado por el consumidor no deberá determinar arbitrariamente una ubicación de almacenamiento ni permitir sobrescribir archivos existentes.

### SEG-70. Acceso privado

Los comprobantes financieros no deberán almacenarse o exponerse de forma que cualquier persona pueda descargarlos mediante una dirección pública predecible.

Toda operación de recuperación deberá respetar el alcance de acceso correspondiente.

### SEG-71. Eliminación de archivos rechazados

Un archivo rechazado durante su validación no deberá permanecer disponible como comprobante válido.

Si existieran residuos temporales, deberá existir una política verificable de limpieza.

### SEG-72. Separación de contenido y ejecución

Los archivos aportados por clientes no deberán ejecutarse como programas ni interpretarse como instrucciones administrativas.

La eventual visualización o descarga deberá evitar comportamientos inseguros.

La evaluación no exigirá contratar un servicio comercial de análisis de malware, pero el desarrollador deberá documentar las limitaciones de su estrategia.

---

# 8. Seguridad HTTP, CORS y comunicación

## 8.1. Transporte

### SEG-73. Comunicación cifrada

El ambiente de producción deberá utilizar HTTPS para las comunicaciones que involucren:

- Credenciales.
- JWT.
- Datos personales.
- Reservas.
- Pagos.
- Comprobantes.
- Operaciones administrativas.

No deberá aceptarse el envío de credenciales en texto plano a través de HTTP en producción.

El ambiente de desarrollo local podrá utilizar HTTP exclusivamente bajo condiciones controladas.

### SEG-74. Transporte de tokens

Los access tokens deberán transmitirse mediante el encabezado de autorización establecido.

Los refresh tokens deberán utilizarse exclusivamente en operaciones de renovación, cierre o gestión de sesiones que expresamente los admitan.

No deberán incluirse JWT en:

- Parámetros de búsqueda.
- Rutas de recursos.
- Mensajes de error.
- URLs públicas.
- Identificadores de auditoría.

## 8.2. CORS

### SEG-75. Orígenes autorizados

La API deberá permitir solicitudes desde navegadores únicamente conforme a la política de orígenes configurada.

Los siguientes orígenes son valores de referencia para el proyecto ficticio:

| Ambiente | Origen de prueba autorizado |
|---|---|
| Desarrollo | `http://localhost:5173` |
| Pruebas | `https://qa.arenacontrol.example.com` |
| Producción | `https://app.arenacontrol.example.com` |

El dominio de producción deberá sustituirse por el dominio real autorizado si se despliega el proyecto.

No deberán permitirse indiscriminadamente todos los orígenes en producción.

### SEG-76. Métodos y encabezados

La política CORS deberá admitir únicamente los métodos y encabezados necesarios para consumir la API.

Las solicitudes de comprobación previa del navegador deberán recibir respuestas coherentes con dicha política.

### SEG-77. Independencia de la autenticación

CORS no deberá utilizarse como sustituto de la autenticación, autorización ni protección contra abuso.

**Ejemplo:**

Aunque una página externa no esté autorizada para leer respuestas de la API desde un navegador, una herramienta HTTP independiente podrá intentar comunicarse con el servicio.

Las restricciones de seguridad deberán seguir cumpliéndose.

## 8.3. CSRF y mecanismos basados en cookies

### SEG-78. Alcance de autenticación inicial

La API inicial utilizará credenciales JWT presentadas explícitamente por sus consumidores.

No se exigirá utilizar cookies como mecanismo de transporte de los JWT.

Si se habilitan funcionalidades que utilicen cookies de autenticación, incluida una posible interfaz administrativa de Django, deberán conservarse las protecciones contra solicitudes falsificadas entre sitios que resulten aplicables.

El desarrollador deberá explicar por qué una estrategia de autenticación concreta modifica o no los riesgos asociados a CSRF.

### SEG-79. Protección en futuras aplicaciones consumidoras

Si posteriormente se implementa un frontend, deberá definirse una política específica de almacenamiento y transmisión de credenciales.

La elección no deberá realizarse suponiendo que un lugar de almacenamiento es automáticamente seguro frente a todos los ataques.

El frontend queda fuera del alcance obligatorio establecido en EX-02.

## 8.4. Caché de información sensible

### SEG-80. Respuestas privadas

Las respuestas que incluyan credenciales, información de perfil, sesiones o datos financieros no deberán almacenarse indiscriminadamente en sistemas de caché compartidos.

### SEG-81. Aislamiento de caché

Si se utilizan mecanismos de caché, deberá impedirse que una respuesta privada generada para Felipe sea entregada posteriormente a Camila.

La información de disponibilidad almacenada temporalmente tampoco deberá sustituir las comprobaciones obligatorias al crear una reserva.

---

# 9. Manejo seguro de errores

## 9.1. Semántica general de respuestas HTTP

| ID | Código | Utilización |
|---|---:|---|
| HTTP-01 | 200 | Consulta u operación completada con contenido de respuesta. |
| HTTP-02 | 201 | Creación exitosa de un recurso. |
| HTTP-03 | 202 | Solicitud aceptada sin confirmar necesariamente su procesamiento completo. |
| HTTP-04 | 204 | Operación completada sin cuerpo de respuesta. |
| HTTP-05 | 400 | Solicitud inválida o incumplimiento de validaciones de entrada. |
| HTTP-06 | 401 | Ausencia de autenticación válida. |
| HTTP-07 | 403 | Acción prohibida para un usuario autenticado. |
| HTTP-08 | 404 | Recurso inexistente o privado fuera del alcance autorizado. |
| HTTP-09 | 405 | Método HTTP no permitido. |
| HTTP-10 | 409 | Conflicto con el estado actual del negocio. |
| HTTP-11 | 413 | Solicitud o archivo que supera el tamaño autorizado. |
| HTTP-12 | 415 | Tipo de contenido no admitido. |
| HTTP-13 | 429 | Límite de frecuencia excedido. |
| HTTP-14 | 500 | Fallo interno inesperado. |
| HTTP-15 | 503 | Dependencia crítica o servicio temporalmente no disponible. |

Los códigos específicos de cada endpoint se concretarán en la Parte 5.

## 9.2. Identificadores de error de negocio

Los códigos internos de error deberán ser estables y permitir que una aplicación consumidora interprete el problema sin depender del texto del mensaje.

| ID | Identificador funcional | Condición | HTTP previsto |
|---|---|---|---:|
| ERR-01 | AUTH_REQUIRED | Falta autenticación. | 401 |
| ERR-02 | AUTH_INVALID | Autenticación no válida. | 401 |
| ERR-03 | TOKEN_EXPIRED | Access token expirado. | 401 |
| ERR-04 | TOKEN_INVALID | Credencial inválida. | 401 |
| ERR-05 | SESSION_REVOKED | Sesión revocada. | 401 |
| ERR-06 | PERMISSION_DENIED | Acción no autorizada. | 403 |
| ERR-07 | RESOURCE_NOT_FOUND | Recurso no disponible para el solicitante. | 404 |
| ERR-08 | VALIDATION_ERROR | Datos de entrada inválidos. | 400 |
| ERR-09 | RESERVATION_CONFLICT | Incompatibilidad de disponibilidad. | 409 |
| ERR-10 | RESERVATION_EXPIRED | Retención comercial vencida. | 409 |
| ERR-11 | INVALID_STATE_TRANSITION | Transición comercial incompatible. | 409 |
| ERR-12 | PRICE_CHANGED | Condiciones económicas modificadas. | 409 |
| ERR-13 | PROMOTION_UNAVAILABLE | Promoción no disponible. | 409 |
| ERR-14 | INSUFFICIENT_PAYMENT | Condición financiera insuficiente. | 409 |
| ERR-15 | PAYMENT_DUPLICATE | Transacción financiera duplicada. | 409 |
| ERR-16 | REFUND_LIMIT_EXCEEDED | Límite de devolución superado. | 409 |
| ERR-17 | IDEMPOTENCY_CONFLICT | Reutilización incompatible de una operación identificable. | 409 |
| ERR-18 | RATE_LIMIT_EXCEEDED | Frecuencia excedida. | 429 |
| ERR-19 | FILE_TOO_LARGE | Archivo superior al tamaño autorizado. | 413 |
| ERR-20 | UNSUPPORTED_MEDIA_TYPE | Formato de contenido no admitido. | 415 |
| ERR-21 | INTERNAL_ERROR | Fallo interno inesperado. | 500 |
| ERR-22 | SERVICE_UNAVAILABLE | Servicio temporalmente indisponible. | 503 |

Los errores de autenticación detallados solo podrán utilizarse cuando no contradigan la política contra enumeración de usuarios.

Por ejemplo, TOKEN_EXPIRED podrá identificar una credencial presentada que fue reconocida como expirada, pero un fallo de login no deberá revelar que el correo corresponde a una cuenta suspendida.

## 9.3. Estructura semántica de errores

### SEG-82. Información obligatoria

Una respuesta de error deberá permitir identificar:

- Código de estado HTTP.
- Identificador funcional del error.
- Mensaje público.
- Campos inválidos, cuando corresponda.
- Identificador de seguimiento de la solicitud.

No se establece todavía su representación JSON definitiva.

### SEG-83. Información prohibida

Las respuestas públicas no deberán revelar:

- Trazas completas de excepciones.
- Consultas SQL internas.
- Rutas del sistema de archivos.
- Credenciales de conexión.
- Variables de entorno.
- Configuraciones privadas.
- Código fuente.
- Versiones internas innecesarias.
- Contraseñas.
- Secretos de firma.
- JWT completos.
- Detalles de recursos ajenos.

### SEG-84. Fallos inesperados

Si se produce una excepción interna:

1. El consumidor recibe una respuesta genérica.
2. El sistema conserva información técnica suficiente para investigar.
3. El identificador de seguimiento permite relacionar ambos eventos.
4. No se presentan operaciones incompletas como exitosas.
5. Se mantienen las restricciones de consistencia comercial.

### SEG-85. Desactivación de depuración pública

El ambiente de producción no deberá exponer páginas de diagnóstico que revelen información interna de Django, la base de datos o la infraestructura.

---

# 10. Protección de datos sensibles

## 10.1. Clasificación de información

| ID | Información | Clasificación |
|---|---|---|
| DAT-01 | Nombre público de sede | Pública |
| DAT-02 | Características deportivas | Pública |
| DAT-03 | Tarifas comerciales públicas | Pública |
| DAT-04 | Disponibilidad sin información personal | Pública |
| DAT-05 | Nombre de cliente | Personal |
| DAT-06 | Correo electrónico | Personal |
| DAT-07 | Teléfono | Personal |
| DAT-08 | Historial de reservas | Privada comercial |
| DAT-09 | Pagos y devoluciones | Financiera restringida |
| DAT-10 | Comprobantes bancarios | Financiera restringida |
| DAT-11 | Registros administrativos | Interna restringida |
| DAT-12 | Historial de sesiones | Seguridad restringida |
| DAT-13 | Contraseñas y credenciales temporales | Secreta |
| DAT-14 | Secretos de firma JWT | Secreta |
| DAT-15 | Credenciales de base de datos | Secreta |
| DAT-16 | Copias de seguridad | Restringida según su contenido |
| DAT-17 | Eventos de seguridad | Seguridad restringida |
| DAT-18 | Direcciones IP y datos técnicos de sesiones | Personal o restringida según su uso |

## 10.2. Requisitos de tratamiento

### SEG-86. Minimización de información

El sistema no deberá solicitar datos personales que no sean necesarios para el proceso de reserva y administración.

No se requerirá inicialmente recopilar:

- Información biométrica.
- Documentos de identidad escaneados.
- Información médica.
- Datos de tarjetas bancarias.
- Información de familiares.
- Ubicación precisa del dispositivo.

### SEG-87. Datos de prueba

Los ambientes de desarrollo y evaluación deberán utilizar datos ficticios.

No se utilizarán comprobantes bancarios reales ni bases de datos de clientes reales como material de portafolio.

### SEG-88. Protección de secretos

No deberán incluirse secretos operativos en:

- Repositorios Git.
- Archivos públicos de documentación.
- Ejemplos compartidos.
- Respuestas de API.
- Imágenes de despliegue distribuidas públicamente.
- Registros de ejecución.

Si se proporciona un archivo de configuración de ejemplo, sus valores secretos deberán ser ficticios o marcadores de configuración.

### SEG-89. Exposición accidental de credenciales

Si una clave de firma, contraseña de infraestructura u otro secreto resulta expuesto, el procedimiento de recuperación deberá contemplar su sustitución e invalidación cuando corresponda.

Eliminar el secreto de la versión actual del repositorio no será suficiente para considerar resuelto el incidente si continúa siendo válido.

### SEG-90. Cambio de correo electrónico

La actualización ordinaria del perfil no permitirá sustituir directamente el identificador de correo verificado.

El cambio de correo requeriría un procedimiento independiente que compruebe la nueva dirección y proteja la identidad existente.

Dicho procedimiento no será obligatorio en la primera versión.

---

# 11. Requisitos no funcionales de rendimiento

## 11.1. Volumen de datos de evaluación

La infraestructura inicial del cliente posee tres sedes y ocho canchas. Sin embargo, las pruebas deberán considerar un crecimiento considerable.

| ID | Recurso | Volumen mínimo del escenario ampliado |
|---|---|---:|
| VOL-01 | Sedes | 10 |
| VOL-02 | Canchas | 50 |
| VOL-03 | Clientes | 50.000 |
| VOL-04 | Empleados | 150 |
| VOL-05 | Reservas históricas | 200.000 |
| VOL-06 | Movimientos financieros | 400.000 |
| VOL-07 | Solicitudes de devolución | 30.000 |
| VOL-08 | Tarifas históricas | 10.000 |
| VOL-09 | Mantenimientos y bloqueos | 15.000 |
| VOL-10 | Notificaciones | 600.000 |
| VOL-11 | Eventos de auditoría | 1.000.000 |
| VOL-12 | Metadatos históricos de sesiones | 100.000 |

Estos volúmenes corresponden a pruebas sintéticas de crecimiento. No representan las operaciones mensuales actuales de Arena Norte.

## 11.2. Ambiente de referencia

| ID | Recurso | Configuración de referencia |
|---|---|---|
| INF-01 | CPU disponible | 4 vCPU |
| INF-02 | Memoria disponible | 8 GB |
| INF-03 | Almacenamiento | SSD |
| INF-04 | Base de datos | PostgreSQL |
| INF-05 | Aplicación | Backend Django y DRF |
| INF-06 | Datos | Conjunto sintético de evaluación |
| INF-07 | Red | Prueba controlada, sin latencias externas impredecibles |
| INF-08 | Servicios externos | Simulados cuando corresponda |

La aplicación y la base de datos podrán compartir los recursos de este ambiente de evaluación.

El desarrollador deberá registrar las características reales del equipo utilizado. Si son diferentes, no deberá presentar los resultados como directamente equivalentes sin indicarlo.

## 11.3. Objetivos de latencia

El percentil 95, identificado como p95, representa un tiempo de respuesta que al menos el 95% de las solicitudes medidas deberá cumplir o mejorar.

| ID | Operación | p95 máximo |
|---|---|---:|
| RNF-01 | Consulta de catálogo | 200 ms |
| RNF-02 | Consulta de perfil | 200 ms |
| RNF-03 | Inicio de sesión | 900 ms |
| RNF-04 | Renovación de JWT | 350 ms |
| RNF-05 | Consulta de una reserva | 250 ms |
| RNF-06 | Listado paginado de reservas | 350 ms |
| RNF-07 | Consulta de disponibilidad para una fecha | 400 ms |
| RNF-08 | Cotización de una reserva | 350 ms |
| RNF-09 | Creación de reserva | 800 ms |
| RNF-10 | Cancelación de reserva | 800 ms |
| RNF-11 | Registro ordinario de pago | 800 ms |
| RNF-12 | Consulta de historial financiero | 400 ms |
| RNF-13 | Reporte mensual por sede | 2 segundos |
| RNF-14 | Reporte empresarial de 12 meses | 5 segundos |
| RNF-15 | Exportación de hasta 50.000 registros | 30 segundos |

Los tiempos correspondientes a archivos, servicios externos o respuestas limitadas deberán medirse separadamente cuando su naturaleza impida una comparación adecuada.

La seguridad de almacenamiento de contraseñas no deberá debilitarse injustificadamente para alcanzar RNF-03.

## 11.4. Prueba de carga ordinaria

### RNF-16. Capacidad sostenida

El sistema deberá soportar una carga objetivo de 50 solicitudes por segundo durante 10 minutos, con consumidores distribuidos de manera que las solicitudes ordinarias no incumplan artificialmente los límites individuales de frecuencia.

El escenario total corresponderá aproximadamente a 30.000 solicitudes.

### Distribución de operaciones

| Operación | Proporción | Solicitudes esperadas |
|---|---:|---:|
| Catálogo y disponibilidad | 50% | 15.000 |
| Consultas de reservas y perfiles | 20% | 6.000 |
| Autenticación y renovación | 10% | 3.000 |
| Creación, cancelación y reprogramación | 10% | 3.000 |
| Operaciones financieras | 8% | 2.400 |
| Reportes | 2% | 600 |
| **Total** | **100%** | **30.000** |

### Condiciones de aceptación

1. Las operaciones deberán respetar los objetivos de latencia aplicables.
2. Menos del 0,5% de las solicitudes ordinarias elegibles podrán fallar por errores internos inesperados.
3. No deberán producirse violaciones de invariantes.
4. No deberán existir fugas de conexiones que provoquen una degradación progresiva durante la prueba.
5. Los conflictos comerciales esperados deberán distinguirse de fallos internos.
6. Los resultados deberán incluir p50, p95 y p99.
7. Los errores de las pruebas no deberán excluirse arbitrariamente de las estadísticas.

## 11.5. Prueba de concurrencia crítica

### RNF-17. Competencia por disponibilidad

Se deberán ejecutar 100 solicitudes concurrentes de creación sobre el mismo intervalo, utilizando clientes independientes habilitados.

Todas deberán comenzar con las condiciones comerciales satisfechas y una cancha inicialmente disponible.

Resultado esperado en ausencia de fallos de infraestructura:

| Indicador | Resultado |
|---|---:|
| Retenciones efectivas exitosas | 1 |
| Solicitudes incompatibles rechazadas | 99 |
| Compromisos comerciales solapados | 0 |
| Errores internos inesperados | 0 |
| Tiempo máximo objetivo de resolución del lote | 10 segundos |

La prueba deberá ejecutarse al menos diez veces.

En ningún intento se aceptará una doble reserva.

### RNF-18. Concurrencia financiera

Se deberán realizar al menos 50 repeticiones independientes de cada escenario:

- Aprobación simultánea de un comprobante.
- Pagos que compiten por el saldo restante.
- Devoluciones que compiten por un límite económico.
- Confirmación simultánea con expiración.
- Cancelación simultánea con confirmación.

No se aceptará ninguna violación de los límites financieros o comerciales.

## 11.6. Degradación controlada

### RNF-19. Protección durante sobrecarga

Cuando la capacidad operativa sea insuficiente para atender una carga:

- Se deberán conservar las restricciones de seguridad.
- No se deberán omitir validaciones comerciales.
- No se deberán reconocer pagos duplicados.
- No se deberán crear reservas incompatibles.
- Deberá ser posible identificar las solicitudes rechazadas o fallidas.
- No se deberá presentar una respuesta exitosa para operaciones incompletas.

Mantener la consistencia tendrá prioridad sobre aceptar una cantidad mayor de solicitudes.

---

# 12. Paginación, filtros y consultas eficientes

## 12.1. Política de paginación

| ID | Parámetro | Valor |
|---|---|---:|
| PAG-01 | Tamaño predeterminado | 20 registros |
| PAG-02 | Tamaño máximo solicitado | 100 registros |
| PAG-03 | Tamaño mínimo | 1 registro |
| PAG-04 | Ordenamiento predeterminado | Definido de forma estable para cada colección |

### RNF-20. Paginación obligatoria

Deberán paginarse, como mínimo, los listados de:

1. Clientes.
2. Empleados.
3. Reservas.
4. Pagos.
5. Comprobantes.
6. Devoluciones.
7. Mantenimientos.
8. Tarifas históricas.
9. Notificaciones.
10. Sesiones históricas.
11. Eventos de auditoría.
12. Eventos de seguridad.

### RNF-21. Límites de paginación

Si el consumidor solicita más de 100 registros en una operación ordinaria, deberá rechazarse el parámetro o limitarse según la política que quede documentada en el contrato de la API.

La Parte 5 adoptará una respuesta uniforme para este escenario.

Una solicitud de 100.000 registros no deberá producir una respuesta ordinaria con esa cantidad de elementos.

### RNF-22. Ordenamiento determinista

Los listados deberán poseer un orden estable que permita resolver empates entre registros con el mismo valor de ordenamiento principal.

**Ejemplo:**

Existen 30 reservas con la misma fecha de creación.

Consultar sucesivamente distintas páginas sobre un conjunto sin modificaciones no deberá provocar duplicaciones u omisiones por un ordenamiento indeterminado.

### RNF-23. Cambios concurrentes entre páginas

El desarrollador deberá documentar el comportamiento de la paginación cuando se creen o modifiquen registros entre solicitudes.

No se exige que todas las consultas ordinarias representen una fotografía inmutable de la base de datos durante toda la navegación.

Sin embargo, los reportes y exportaciones que requieran coherencia de conjunto deberán cumplir sus propias condiciones de consistencia.

## 12.2. Límites de consultas analíticas

| ID | Tipo de consulta | Límite |
|---|---|---|
| QRY-01 | Consulta pública de disponibilidad | Máximo 7 días calendario por solicitud. |
| QRY-02 | Consulta de cotización | Un intervalo comercial por solicitud. |
| QRY-03 | Consulta ordinaria de historial por fechas | Máximo 366 días por solicitud filtrada. |
| QRY-04 | Reporte financiero o de ocupación | Máximo 366 días por consulta ordinaria. |
| QRY-05 | Exportación | Máximo 50.000 registros por operación. |
| QRY-06 | Búsqueda textual | Máximo 100 caracteres. |
| QRY-07 | Ordenamiento | Solo campos autorizados. |
| QRY-08 | Cantidad de criterios de ordenamiento | Máximo 3 criterios solicitados. |

El acceso a información histórica superior a un año podrá realizarse mediante consultas separadas.

## 12.3. Prevención de consultas repetitivas

### RNF-24. Problema de consultas por registro

El número de consultas necesarias para construir un listado no deberá aumentar innecesariamente mediante consultas individuales repetidas para cada elemento relacionado.

El desarrollador deberá presentar evidencia comparativa para listados de:

- 10 reservas.
- 50 reservas.
- 100 reservas.

Deberá demostrar que consultar los datos relacionados no produce un crecimiento injustificado del número de operaciones contra PostgreSQL.

### RNF-25. Ausencia de procesamiento innecesario

Los reportes no deberán exigir cargar indiscriminadamente todas las filas históricas en la memoria del proceso cuando sea posible obtener resultados utilizando operaciones de consulta y agregación adecuadas.

La estrategia deberá justificarse mediante mediciones y análisis de consultas.

---

# 13. Requisitos conceptuales de indexación y acceso a datos

El presente apartado no define índices concretos, instrucciones SQL, modelos de Django ni mecanismos de implementación de concurrencia.

El desarrollador deberá identificar qué estructuras de acceso necesita según los patrones de consulta del negocio.

## 13.1. Patrones de acceso prioritarios

| ID | Patrón de consulta | Justificación |
|---|---|---|
| IDX-01 | Localización de cuentas por correo normalizado. | Registro y autenticación frecuentes. |
| IDX-02 | Localización de una reserva por referencia comercial. | Consultas operativas y atención al cliente. |
| IDX-03 | Búsqueda de reservas por cancha e intervalo. | Detección de incompatibilidades temporales. |
| IDX-04 | Búsqueda de reservas por cliente y fecha. | Historial personal. |
| IDX-05 | Búsqueda de reservas según estado y vencimiento. | Procesamiento de expiraciones. |
| IDX-06 | Búsqueda de instalaciones por sede y condición comercial. | Catálogo y disponibilidad. |
| IDX-07 | Búsqueda de tarifas vigentes por cancha y condiciones temporales. | Cotizaciones. |
| IDX-08 | Búsqueda de bloqueos por instalación e intervalo. | Disponibilidad y mantenimiento. |
| IDX-09 | Localización de transacciones financieras externas. | Detección de duplicidad. |
| IDX-10 | Consulta de movimientos financieros por reserva. | Saldos e historial. |
| IDX-11 | Consulta de pagos efectivos por periodo. | Reportes financieros. |
| IDX-12 | Consulta de devoluciones por estado y fecha. | Seguimiento de obligaciones. |
| IDX-13 | Consulta de sesiones por usuario y vigencia. | Administración de sesiones. |
| IDX-14 | Localización de credenciales revocadas o consumidas. | Validación de renovaciones. |
| IDX-15 | Consulta de auditoría por actor y fecha. | Investigación de operaciones. |
| IDX-16 | Consulta de auditoría por recurso afectado. | Reconstrucción histórica. |
| IDX-17 | Consulta de notificaciones pendientes de procesamiento. | Recuperación de comunicaciones. |
| IDX-18 | Agrupación de reservas por sede, cancha y periodo. | Reportes operativos. |

## 13.2. Evidencia exigida

### RNF-26. Análisis de planes de ejecución

El desarrollador deberá analizar al menos ocho consultas representativas utilizando las herramientas de análisis disponibles en PostgreSQL.

Las consultas deberán incluir:

1. Disponibilidad de una cancha.
2. Historial de reservas de un cliente.
3. Identificación de reservas vencidas.
4. Consulta de pagos por periodo.
5. Reporte de ocupación por sede.
6. Reporte de ingresos y devoluciones.
7. Búsqueda de transacciones duplicadas.
8. Consulta de auditoría por responsable.

### RNF-27. Comparación de rendimiento

La documentación deberá presentar, cuando corresponda:

| Campo | Evidencia |
|---|---|
| Consulta analizada | Descripción funcional. |
| Volumen de datos | Cantidad de registros involucrados. |
| Estado inicial | Medición antes de la optimización. |
| Decisión adoptada | Estrategia seleccionada. |
| Estado posterior | Medición después de la modificación. |
| Efecto observado | Tiempo, recursos o comportamiento del plan. |
| Costo de la decisión | Almacenamiento, mantenimiento o impacto en escrituras. |

No se calificará positivamente la creación indiscriminada de índices sin una justificación asociada a patrones de acceso.

---

# 14. Consistencia, recuperación y procesamiento diferido

## 14.1. Consistencia de operaciones críticas

### RNF-28. Integridad ante fallos

Las operaciones críticas deberán respetar las condiciones de atomicidad comercial establecidas en las historias y reglas de negocio.

Deberán probarse interrupciones durante:

- Creación de reservas.
- Consumo de promociones.
- Confirmación.
- Reprogramación.
- Registro de pagos.
- Aprobación de devoluciones.
- Cambio de contraseña.
- Rotación de refresh tokens.
- Revocación de sesiones.

El mecanismo técnico utilizado para garantizar dichas condiciones será responsabilidad del desarrollador.

### RNF-29. Persistencia después de reinicios

Una vez que el sistema confirme exitosamente una operación crítica, su resultado deberá conservarse después de un reinicio ordinario del proceso de aplicación o de la base de datos.

### RNF-30. Independencia de efectos secundarios

Los fallos de comunicación o de generación de notificaciones no deberán comprometer operaciones comerciales válidas, conforme a RN-55.

### RNF-31. Recuperación de operaciones pendientes

Los procesos que puedan interrumpirse deberán conservar información suficiente para identificar:

- Operaciones completadas.
- Operaciones pendientes.
- Operaciones fallidas.
- Operaciones que requieren revisión.
- Operaciones que pueden reintentarse.

Un reinicio no deberá producir efectos financieros duplicados.

## 14.2. Objetivos de procesamiento diferido

| ID | Operación | Objetivo |
|---|---|---|
| RNF-32 | Actualización persistente del estado de reservas vencidas | Dentro de 60 segundos desde su vencimiento, en condiciones normales. |
| RNF-33 | Generación inicial de notificaciones comerciales | Dentro de 60 segundos desde el evento. |
| RNF-34 | Procesamiento inicial de correos de verificación y recuperación | Dentro de 60 segundos. |
| RNF-35 | Generación de recordatorio comercial | 2 horas antes del servicio, con una tolerancia de 5 minutos. |
| RNF-36 | Reintentos de notificaciones fallidas | Hasta 3 reintentos, separados inicialmente por 1, 5 y 15 minutos. |
| RNF-37 | Detección de devoluciones vencidas | Al menos una revisión por día operativo. |

### Consideraciones

- RNF-32 no autoriza conservar como válida una retención después de su vencimiento.
- RNF-34 establece un objetivo de procesamiento interno, no una garantía de recepción en la bandeja del destinatario.
- RNF-35 solo se aplicará a reservas que hayan sido confirmadas antes del momento programado del recordatorio.
- Antes de reenviar una comunicación deberá comprobarse que su contenido continúa siendo aplicable.
- No se exige una tecnología particular para ejecutar tareas diferidas.
- La utilización de servicios adicionales será una decisión técnica, no una obligación de emplear una herramienta específica.

---

# 15. Auditoría y registros técnicos

## 15.1. Diferencia entre auditoría y logs

El sistema deberá distinguir dos propósitos:

**Auditoría:** evidencia de operaciones con consecuencias comerciales, administrativas o de seguridad.

**Logs técnicos:** información destinada al diagnóstico de funcionamiento, rendimiento y errores.

La conservación de un mensaje técnico no será suficiente cuando el negocio requiera reconstruir formalmente una operación auditada.

## 15.2. Eventos de auditoría obligatorios

| ID | Evento | Información adicional requerida |
|---|---|---|
| AUD-01 | Creación de cuenta | Identidad y canal de registro. |
| AUD-02 | Verificación de correo | Identidad y resultado. |
| AUD-03 | Inicio de sesión exitoso | Usuario y sesión. |
| AUD-04 | Intento de autenticación fallido | Contexto autorizado del intento. |
| AUD-05 | Renovación de sesión | Identidad de sesión y resultado de rotación. |
| AUD-06 | Reutilización de refresh token | Sesión comprometida y medida aplicada. |
| AUD-07 | Logout | Sesión revocada. |
| AUD-08 | Cambio de contraseña | Usuario y alcance de revocación. |
| AUD-09 | Recuperación de contraseña completada | Usuario y momento de recuperación. |
| AUD-10 | Revocación administrativa | Administrador, usuario afectado y motivo. |
| AUD-11 | Suspensión o activación de cuenta | Estado anterior y posterior. |
| AUD-12 | Cambio de rol | Autorizaciones anteriores y posteriores. |
| AUD-13 | Modificación de alcance por sede | Asignaciones afectadas. |
| AUD-14 | Creación de reserva | Referencia, actor y condiciones comerciales. |
| AUD-15 | Confirmación de reserva | Estado anterior y posterior. |
| AUD-16 | Expiración de reserva | Momento de vencimiento y procesamiento. |
| AUD-17 | Cancelación | Motivo y consecuencias económicas. |
| AUD-18 | Reprogramación | Intervalos e importes anteriores y nuevos. |
| AUD-19 | Registro de asistencia | Responsable y momento. |
| AUD-20 | Registro de inasistencia | Responsable y condiciones operativas. |
| AUD-21 | Cambio de tarifa | Valor anterior, nuevo y vigencia. |
| AUD-22 | Modificación de promoción | Condiciones afectadas. |
| AUD-23 | Registro de pago | Importe, medio y responsable. |
| AUD-24 | Aprobación o rechazo de comprobante | Decisión y responsable. |
| AUD-25 | Solicitud de devolución | Importe y motivo. |
| AUD-26 | Aprobación o rechazo de devolución | Decisión financiera. |
| AUD-27 | Ejecución de devolución | Importe y referencia. |
| AUD-28 | Programación de mantenimiento | Instalación e intervalo. |
| AUD-29 | Cierre de emergencia | Causa y reservas afectadas. |
| AUD-30 | Reapertura | Responsable y resultado. |
| AUD-31 | Exportación financiera | Actor, filtros y alcance. |
| AUD-32 | Cambio de configuración de seguridad | Parámetro afectado, sin exponer secretos. |
| AUD-33 | Acceso administrativo excepcional a datos privados | Motivo y alcance. |

## 15.3. Información mínima de un evento

| ID | Dato | Condición |
|---|---|---|
| AUD-C01 | Identificador del evento | Obligatorio. |
| AUD-C02 | Fecha y hora | Obligatoria. |
| AUD-C03 | Actor | Usuario o proceso identificable cuando corresponda. |
| AUD-C04 | Tipo de evento | Obligatorio. |
| AUD-C05 | Tipo de recurso | Cuando corresponda. |
| AUD-C06 | Identificador del recurso | Cuando corresponda. |
| AUD-C07 | Resultado | Obligatorio. |
| AUD-C08 | Valores anteriores | Cuando sean relevantes. |
| AUD-C09 | Valores posteriores | Cuando sean relevantes. |
| AUD-C10 | Motivo | Cuando sea requerido. |
| AUD-C11 | Identificador de seguimiento | Obligatorio en solicitudes de API. |
| AUD-C12 | Contexto técnico de origen | Cuando sea pertinente y autorizado. |

### RNF-38. Inmutabilidad administrativa

Los usuarios ordinarios y administradores funcionales no podrán modificar ni eliminar arbitrariamente los eventos de auditoría.

El desarrollador deberá documentar qué garantías proporciona su solución frente a usuarios de aplicación y cuáles son sus limitaciones frente a operadores con privilegios directos sobre la infraestructura.

### RNF-39. Consistencia de auditoría

Una operación que requiera obligatoriamente evidencia de auditoría no deberá declararse completada cuando el fallo del mecanismo de registro impida conservar dicha evidencia.

La política deberá respetar CB-43.

## 15.4. Logs técnicos

### RNF-40. Información mínima

Los registros técnicos deberán permitir identificar, cuando corresponda:

- Fecha y hora.
- Nivel de severidad.
- Identificador de seguimiento.
- Componente responsable.
- Operación realizada.
- Duración.
- Resultado.
- Código HTTP.
- Información diagnóstica pertinente.

### Niveles de severidad

| ID | Nivel | Utilización |
|---|---|---|
| LOG-01 | DEBUG | Diagnóstico detallado en ambientes controlados. |
| LOG-02 | INFO | Operaciones y eventos ordinarios relevantes. |
| LOG-03 | WARNING | Situaciones anómalas recuperables. |
| LOG-04 | ERROR | Fallos que impiden completar operaciones. |
| LOG-05 | CRITICAL | Fallos que comprometen funciones esenciales. |

### RNF-41. Correlación de solicitudes

Cada solicitud deberá disponer de un identificador que permita relacionar su procesamiento con:

- Registros técnicos.
- Eventos de auditoría.
- Errores.
- Operaciones comerciales derivadas.
- Procesamientos secundarios relacionados, cuando corresponda.

Un identificador proporcionado externamente deberá validarse antes de utilizarse como dato confiable de seguimiento.

### RNF-42. Exclusión de secretos

No deberán registrarse:

- Encabezados de autorización completos.
- Contraseñas.
- Refresh tokens.
- Access tokens.
- Credenciales de recuperación.
- Credenciales de verificación.
- Secretos criptográficos.
- Contenido completo de comprobantes.
- Cuerpos de solicitudes sensibles sin tratamiento previo.

### RNF-43. Protección frente a manipulación de registros

Los datos suministrados por usuarios no deberán poder generar entradas falsas que aparenten ser eventos independientes del sistema.

La información registrada deberá conservar una estructura que permita distinguir datos suministrados de metadatos confiables.

## 15.5. Retención inicial

| ID | Información | Retención propuesta |
|---|---|---|
| RET-01 | Logs técnicos ordinarios | 30 días |
| RET-02 | Eventos de seguridad | 12 meses |
| RET-03 | Auditoría comercial | 24 meses como mínimo |
| RET-04 | Registros financieros del escenario | 5 años |
| RET-05 | Notificaciones procesadas | 6 meses |
| RET-06 | Metadatos históricos de sesiones | 90 días después de su cierre o expiración |
| RET-07 | Evidencia necesaria para invalidar credenciales | Hasta que pierdan toda posibilidad de utilización, como mínimo |

Estos plazos son políticas propuestas para el escenario ficticio. No constituyen una certificación de cumplimiento de obligaciones legales colombianas.

La limpieza de metadatos no deberá permitir reutilizar credenciales que todavía podrían ser aceptadas.

---

# 16. Disponibilidad y observabilidad

## 16.1. Disponibilidad objetivo

### RNF-44. Disponibilidad del servicio

La disponibilidad objetivo será del 99,5% mensual.

En un periodo de 30 días, esto representa un presupuesto máximo aproximado de 3 horas y 36 minutos de indisponibilidad.

La medición deberá considerar la capacidad real de atender las funcionalidades esenciales, no únicamente la existencia de un proceso en ejecución.

Este objetivo constituye una meta de diseño. No podrá declararse demostrado sin datos de operación representativos del periodo medido.

## 16.2. Comprobación del estado del servicio

### RNF-45. Estado básico de aplicación

Deberá existir un mecanismo para comprobar que el proceso de aplicación se encuentra disponible.

No deberá exponer detalles privados de configuración.

### RNF-46. Preparación operativa

Deberá existir un mecanismo para comprobar que las dependencias críticas permiten atender operaciones de negocio.

**Ejemplo:** si Django continúa ejecutándose, pero PostgreSQL no está disponible, no deberá considerarse que el sistema está completamente preparado para recibir reservas.

### RNF-47. Protección de información diagnóstica

Las comprobaciones públicas no deberán revelar:

- Direcciones internas.
- Credenciales.
- Configuración de conexiones.
- Detalles de esquemas.
- Consultas SQL.
- Capacidad interna innecesaria.

## 16.3. Métricas operativas

El sistema deberá proporcionar evidencia suficiente para obtener las siguientes métricas:

| ID | Métrica |
|---|---|
| MET-01 | Solicitudes recibidas por periodo. |
| MET-02 | Tiempo de respuesta por operación. |
| MET-03 | Solicitudes con errores internos. |
| MET-04 | Solicitudes limitadas mediante HTTP 429. |
| MET-05 | Intentos de autenticación fallidos. |
| MET-06 | Sesiones revocadas. |
| MET-07 | Reutilizaciones sospechosas de refresh tokens. |
| MET-08 | Conflictos de disponibilidad. |
| MET-09 | Reservas pendientes vencidas sin procesar administrativamente. |
| MET-10 | Comprobantes pendientes de revisión. |
| MET-11 | Devoluciones aprobadas vencidas. |
| MET-12 | Notificaciones fallidas o pendientes. |
| MET-13 | Tiempo de ejecución de reportes. |
| MET-14 | Cantidad de exportaciones solicitadas. |
| MET-15 | Última copia de seguridad exitosa. |

## 16.4. Umbrales de incidentes

| ID | Condición | Severidad inicial |
|---|---|---|
| INC-01 | Una doble reserva confirmada. | Crítica |
| INC-02 | Una devolución que supera el importe autorizado. | Crítica |
| INC-03 | Una sesión revocada que continúa autorizando solicitudes. | Crítica |
| INC-04 | Exposición de secretos de firma. | Crítica |
| INC-05 | Más del 5% de errores internos durante 5 minutos. | Alta |
| INC-06 | PostgreSQL indisponible durante más de 60 segundos. | Alta |
| INC-07 | Notificaciones pendientes durante más de 15 minutos. | Media |
| INC-08 | Más de 100 intentos fallidos contra diferentes cuentas desde un mismo origen durante 10 minutos. | Alta |
| INC-09 | Incumplimiento de la frecuencia prevista de copias de seguridad. | Alta |
| INC-10 | Devolución aprobada fuera del plazo de RN-42. | Alta comercial |

La automatización de alertas externas no será obligatoria. Sí deberá poder demostrarse que los incidentes pueden detectarse y clasificarse.

---

# 17. Copias de seguridad y recuperación

## 17.1. Objetivos

| ID | Indicador | Objetivo |
|---|---|---|
| RNF-48 | RPO — pérdida máxima de información aceptable ante un desastre | 15 minutos |
| RNF-49 | RTO — tiempo máximo objetivo de recuperación | 4 horas |
| RNF-50 | Retención de copias diarias | 7 días |
| RNF-51 | Retención de copias semanales | 4 semanas |
| RNF-52 | Retención de copias mensuales | 6 meses |

Los objetivos RPO y RTO deberán justificarse mediante una estrategia documentada y pruebas de recuperación.

No será suficiente generar una copia de seguridad sin verificar que puede restaurarse.

## 17.2. Información protegida

| ID | Componente |
|---|---|
| BK-01 | Datos de usuarios. |
| BK-02 | Reservas históricas y futuras. |
| BK-03 | Configuraciones de sedes y canchas. |
| BK-04 | Tarifas y promociones. |
| BK-05 | Pagos y devoluciones. |
| BK-06 | Comprobantes almacenados. |
| BK-07 | Mantenimientos y bloqueos. |
| BK-08 | Eventos de auditoría. |
| BK-09 | Configuraciones necesarias para la recuperación. |
| BK-10 | Información de revocación y seguridad necesaria para restablecer el servicio de forma segura. |

### RNF-53. Protección de copias

Las copias de seguridad deberán protegerse contra accesos no autorizados, modificaciones indebidas y pérdida accidental.

No deberán publicarse en el repositorio del proyecto.

### RNF-54. Independencia del almacenamiento principal

La pérdida del almacenamiento primario de PostgreSQL no deberá implicar necesariamente la pérdida de todas las copias disponibles.

### RNF-55. Coherencia entre datos y archivos

La recuperación deberá considerar la relación entre los registros financieros y los comprobantes almacenados fuera de la base de datos, si se adopta dicha separación.

No deberá presentarse como íntegra una restauración que haya perdido evidencias financieras necesarias.

## 17.3. Procedimiento de recuperación exigido

El desarrollador deberá documentar y ejecutar al menos una prueba de recuperación que incluya:

| Paso | ID | Resultado requerido |
|---|---|---|
| 1 | BKR-01 | Identificar el punto de recuperación disponible. |
| 2 | BKR-02 | Restaurar la información en un ambiente controlado. |
| 3 | BKR-03 | Comprobar la integridad de la información restaurada. |
| 4 | BKR-04 | Verificar las relaciones entre reservas y movimientos financieros. |
| 5 | BKR-05 | Verificar que no existen compromisos comerciales incompatibles. |
| 6 | BKR-06 | Revisar la vigencia y revocación de sesiones. |
| 7 | BKR-07 | Identificar movimientos posteriores al punto recuperado que requieran conciliación. |
| 8 | BKR-08 | Ejecutar operaciones de prueba sobre el ambiente restaurado. |
| 9 | BKR-09 | Medir el tiempo de recuperación y la posible pérdida de información. |
| 10 | BKR-10 | Documentar el resultado y las limitaciones encontradas. |

### RNF-56. Seguridad después de restaurar

Una restauración no deberá reactivar inadvertidamente sesiones previamente revocadas o credenciales consumidas cuya evidencia haya quedado fuera del punto recuperado.

El procedimiento de recuperación deberá contemplar expresamente cómo restablecer la confianza en las sesiones y credenciales anteriores.

### RNF-57. Conciliación posterior a un desastre

Si se recupera una copia anterior a determinados movimientos comerciales, deberán identificarse las operaciones que requieran investigación.

No se podrán recrear automáticamente pagos, devoluciones o reservas basándose únicamente en suposiciones.

---

# 18. Mantenibilidad y calidad técnica

## 18.1. Organización del software

| ID | Requisito |
|---|---|
| RNF-58 | Las responsabilidades de autenticación, reservas, pagos, infraestructura y reportes deberán distinguirse claramente. |
| RNF-59 | Las reglas críticas no deberán quedar duplicadas de forma incoherente en diferentes puntos del sistema. |
| RNF-60 | Los cambios de configuración comercial deberán poder realizarse sin modificar el código cuando formen parte de las políticas configurables. |
| RNF-61 | Los componentes deberán presentar responsabilidades comprensibles y dependencias justificadas. |
| RNF-62 | Las decisiones técnicas importantes deberán documentarse. |
| RNF-63 | Las modificaciones de la estructura persistente deberán poder reproducirse de forma controlada. |
| RNF-64 | Los errores deberán manejarse de manera consistente. |
| RNF-65 | Las dependencias externas deberán identificarse y gestionarse explícitamente. |
| RNF-66 | La nomenclatura deberá ser coherente dentro del proyecto. |
| RNF-67 | Las operaciones comerciales críticas deberán poder evaluarse mediante pruebas automatizadas. |

No se establece una cantidad obligatoria de aplicaciones Django, una estructura de servicios, un patrón arquitectónico específico ni una jerarquía de clases.

El desarrollador deberá tomar esas decisiones y defenderlas durante la revisión técnica.

## 18.2. Control de versiones

### RNF-68. Historial de cambios

El repositorio Git deberá permitir identificar la evolución del proyecto por funcionalidades y correcciones.

No será aceptable presentar únicamente un commit final que incorpore todo el sistema.

### RNF-69. Convenciones de commits

Los mensajes de commit deberán seguir una convención consistente y comprensible.

Se recomienda Conventional Commits como convención inicial, sin imponer una distribución particular de ramas.

### RNF-70. Trazabilidad documental

Los cambios que implementen decisiones comerciales relevantes deberán poder relacionarse con identificadores del SRS.

**Ejemplo:** una modificación de la política de cancelaciones deberá poder asociarse con RN-37 y sus criterios de aceptación afectados.

---

# 19. Pruebas automatizadas y cobertura

## 19.1. Tipos de pruebas obligatorias

| ID | Tipo | Propósito |
|---|---|---|
| TST-01 | Pruebas unitarias | Verificar reglas y comportamientos aislados. |
| TST-02 | Pruebas de integración | Verificar interacciones entre componentes y persistencia. |
| TST-03 | Pruebas de API | Verificar contratos HTTP y comportamiento observable. |
| TST-04 | Pruebas de autorización | Verificar permisos por rol, alcance y propiedad. |
| TST-05 | Pruebas de concurrencia | Verificar restricciones ante operaciones simultáneas. |
| TST-06 | Pruebas financieras | Verificar saldos, duplicidades y devoluciones. |
| TST-07 | Pruebas temporales | Verificar expiraciones y límites exactos. |
| TST-08 | Pruebas de tolerancia a fallos | Verificar recuperación y consistencia. |
| TST-09 | Pruebas de rendimiento | Medir latencias y utilización de recursos. |
| TST-10 | Pruebas de recuperación | Verificar restauración de información. |
| TST-11 | Pruebas de seguridad | Evaluar autenticación, autorización y entradas manipuladas. |
| TST-12 | Pruebas de regresión | Detectar reaparición de errores corregidos. |

## 19.2. Cobertura mínima

### RNF-71. Cobertura global

El código propio de aplicación deberá alcanzar una cobertura de líneas de al menos el 80%.

Las exclusiones de cobertura deberán justificarse.

### RNF-72. Cobertura de componentes críticos

Los componentes relacionados con:

- Autenticación.
- Autorización.
- Reservas.
- Pagos.
- Devoluciones.

Deberán alcanzar al menos el 90% de cobertura de líneas y el 85% de cobertura de ramas cuando sea aplicable.

### RNF-73. Cobertura de invariantes

El 100% de los invariantes definidos en la Parte 3 deberá contar con al menos una prueba verificable.

La cobertura de líneas no sustituirá las pruebas de condiciones de carrera ni demostrará por sí sola la seguridad del sistema.

### RNF-74. Base de datos de pruebas

Las pruebas relacionadas con restricciones persistentes, consultas complejas y concurrencia deberán ejecutarse utilizando PostgreSQL.

No será suficiente utilizar exclusivamente una base de datos alternativa con características de concurrencia o integridad diferentes.

### RNF-75. Independencia de pruebas

Las pruebas deberán poder ejecutarse:

- De manera individual.
- Como conjunto completo.
- Repetidamente.
- Sin depender de datos personales reales.
- Sin depender de servicios externos de pago.
- Sin modificar un ambiente de producción.

### RNF-76. Control temporal

Las pruebas de expiración deberán poder reproducir instantes específicos sin depender de esperar físicamente cinco minutos, quince minutos o varios días.

El desarrollador deberá justificar cómo controla las referencias temporales durante las pruebas sin debilitar la seguridad del ambiente productivo.

---

# 20. Matriz de validación de seguridad

Los siguientes escenarios establecen las comprobaciones mínimas que deberán utilizarse durante la revisión de la implementación.

No contienen procedimientos de explotación ni soluciones técnicas.

| ID | Prueba | Resultado esperado |
|---|---|---|
| PS-01 | Registro utilizando un campo de rol administrativo. | No se conceden privilegios. |
| PS-02 | Dos registros simultáneos con el mismo correo. | Una sola identidad. |
| PS-03 | Comparación de respuestas de recuperación para correos existentes e inexistentes. | Respuestas públicamente equivalentes. |
| PS-04 | Login con contraseña incorrecta. | No se emiten tokens. |
| PS-05 | Login con cuenta suspendida. | No se establece sesión. |
| PS-06 | Uso de access token expirado. | HTTP 401. |
| PS-07 | Uso de refresh token en una operación protegida ordinaria. | HTTP 401. |
| PS-08 | Alteración del contenido de un JWT. | Credencial rechazada. |
| PS-09 | JWT emitido para otro ambiente. | Credencial rechazada. |
| PS-10 | JWT con algoritmo de firma no autorizado. | Credencial rechazada. |
| PS-11 | Renovación válida. | Nuevas credenciales y refresh anterior invalidado. |
| PS-12 | Reutilización de refresh consumido. | Revocación de la sesión correspondiente. |
| PS-13 | Diez renovaciones concurrentes. | Como máximo una rotación exitosa; aplicación de la política de reutilización. |
| PS-14 | Logout antes de expirar el access token. | El access token deja de ser utilizable. |
| PS-15 | Logout de una sesión con otras sesiones activas. | Las sesiones independientes permanecen vigentes. |
| PS-16 | Revocación de una sesión ajena. | Operación rechazada. |
| PS-17 | Cambio de contraseña con tres sesiones existentes. | Las tres sesiones quedan revocadas. |
| PS-18 | Recuperación simultánea con una misma credencial. | Una sola modificación efectiva de contraseña. |
| PS-19 | Utilización de una credencial de recuperación expirada. | Contraseña sin modificaciones. |
| PS-20 | Consulta de reservas ajenas por identificador. | No se revela información privada. |
| PS-21 | Consulta de pagos de una reserva ajena. | Acceso rechazado. |
| PS-22 | Operador que intenta administrar otra sede. | Acceso rechazado. |
| PS-23 | Retirada de permisos con JWT todavía vigente. | Se aplican inmediatamente las nuevas autorizaciones. |
| PS-24 | Modificación directa del precio por un cliente. | No se reconoce un precio no autorizado. |
| PS-25 | Solicitud de reportes financieros realizada por un cliente. | HTTP 403. |
| PS-26 | Archivo ejecutable presentado como comprobante. | Archivo rechazado. |
| PS-27 | Archivo que supera 5 MiB. | HTTP 413. |
| PS-28 | Solicitud desde un origen web no autorizado. | No se concede acceso CORS al origen. |
| PS-29 | Exceso de solicitudes de login. | Aplicación de rate limiting. |
| PS-30 | Parámetros de ordenamiento no autorizados. | Solicitud rechazada. |
| PS-31 | Fallo interno durante una operación. | Error público sin información técnica sensible. |
| PS-32 | Inspección de logs después de un inicio de sesión. | No aparecen contraseñas ni JWT completos. |
| PS-33 | Inspección de respuestas de perfil. | No aparecen hashes ni secretos. |
| PS-34 | Consulta paginada de historial propio. | El total incluye únicamente recursos autorizados. |
| PS-35 | Intento administrativo de eliminar auditoría. | Operación no permitida. |
| PS-36 | Restauración de una copia anterior a una revocación. | No se recuperan inadvertidamente accesos comprometidos. |
| PS-37 | Solicitud con campos desconocidos de escritura. | No se produce una modificación indebida. |
| PS-38 | Credencial de verificación utilizada para recuperar contraseña. | Credencial rechazada por propósito incorrecto. |
| PS-39 | Fallo simultáneo del mecanismo de sesiones. | No se permite acceso protegido sin comprobar autenticación. |
| PS-40 | Reutilización de una operación de reserva con datos diferentes. | Conflicto sin modificar la contratación original. |

---

# 21. Decisiones técnicas que deberá justificar el desarrollador

Las siguientes preguntas constituyen entregables de análisis. No se exige adoptar una respuesta particular siempre que la alternativa seleccionada cumpla los requerimientos.

## 21.1. JWT y autenticación

| ID | Decisión o pregunta |
|---|---|
| DT-01 | ¿Qué información necesita contener un access token y qué información no debería contener? |
| DT-02 | ¿Cómo se identifica una sesión independientemente de cada JWT emitido? |
| DT-03 | ¿Qué diferencia existe entre invalidar un refresh token y revocar una sesión completa? |
| DT-04 | ¿Cómo se garantiza SEG-20 si un access token revocado todavía posee una firma válida? |
| DT-05 | ¿Qué consecuencias tiene verificar el estado de sesión en cada solicitud? |
| DT-06 | ¿Cómo se detecta la reutilización de un refresh token sin almacenar innecesariamente su valor secreto? |
| DT-07 | ¿Qué ocurre si dos procesos intentan rotar simultáneamente una misma credencial? |
| DT-08 | ¿Cómo se evita que un atacante provoque revocaciones utilizando JWT manipulados? |
| DT-09 | ¿Por qué un cambio de contraseña debe afectar las sesiones existentes? |
| DT-10 | ¿Qué información necesita conservarse para impedir reutilizar credenciales consumidas? |
| DT-11 | ¿Qué ocurre si se pierde la respuesta de una renovación exitosa? |
| DT-12 | ¿Cómo se gestionará la sustitución de una clave de firma comprometida? |

## 21.2. Autorización

| ID | Decisión o pregunta |
|---|---|
| DT-13 | ¿Cómo se distingue el permiso sobre una funcionalidad del permiso sobre un recurso individual? |
| DT-14 | ¿Cómo se garantiza que las consultas de colecciones no incluyen recursos ajenos? |
| DT-15 | ¿Qué diferencias existen entre controlar campos de lectura y campos de escritura? |
| DT-16 | ¿Cómo se representan las asignaciones de empleados a diferentes sedes? |
| DT-17 | ¿Cómo se aplican los cambios de roles a tokens previamente emitidos? |
| DT-18 | ¿Cómo se controla el acceso indirecto a pagos y comprobantes? |
| DT-19 | ¿Qué operaciones requieren una autorización adicional a la pertenencia a un rol? |
| DT-20 | ¿Qué riesgos introduce permitir que una persona posea múltiples roles? |

## 21.3. Rendimiento y seguridad

| ID | Decisión o pregunta |
|---|---|
| DT-21 | ¿Cómo se comparten los límites de frecuencia entre procesos independientes? |
| DT-22 | ¿Cómo se controla una solicitud costosa aunque el usuario no exceda el número de solicitudes permitido? |
| DT-23 | ¿Cómo se detecta un problema de consultas repetitivas por registro? |
| DT-24 | ¿Qué evidencia justifica cada índice seleccionado? |
| DT-25 | ¿Cómo se garantizan resultados consistentes en reportes con numerosas relaciones? |
| DT-26 | ¿Qué información puede almacenarse temporalmente sin vulnerar la autorización? |
| DT-27 | ¿Qué operaciones deben conservar consistencia conjunta cuando ocurre un fallo? |
| DT-28 | ¿Cómo se garantiza que un fallo de notificación no duplica una operación comercial? |
| DT-29 | ¿Qué impacto tiene el costo de verificación de contraseñas sobre la capacidad de autenticación? |
| DT-30 | ¿Qué diferencias existen entre pruebas de carga, concurrencia y seguridad? |

---

# 22. Ambigüedades adicionales de seguridad

## PA-17. Autenticación multifactor para empleados

**Declaración del cliente:**

> Me preocupa que alguien robe la contraseña del contador y apruebe devoluciones. No quiero complicar demasiado el acceso de los recepcionistas.

**Punto a aclarar con el cliente:**

- ¿La autenticación multifactor será obligatoria para todos los empleados?
- ¿Se exigirá únicamente para administradores y financieros?
- ¿Se aplicará al iniciar sesión o también al ejecutar operaciones financieras críticas?
- ¿Cómo se recuperará el acceso cuando un empleado pierda su segundo factor?
- ¿Quién podrá autorizar una excepción?

**Escenario pendiente:**

Miguel intenta aprobar una devolución de $500.000 utilizando una sesión JWT válida.

El cliente todavía no ha definido si deberá superar una comprobación adicional de identidad.

La autenticación multifactor no es obligatoria en el alcance inicial hasta que se resuelva este punto.

---

## PA-18. Cantidad máxima de sesiones por usuario

**Declaración del cliente:**

> Los clientes entran desde varios equipos, pero no queremos que una cuenta sea compartida entre muchas personas.

**Punto a aclarar con el cliente:**

- ¿Cuántas sesiones simultáneas podrá mantener un cliente?
- ¿El límite será diferente para empleados?
- ¿Qué ocurrirá al alcanzar el límite?
- ¿Se rechazará el nuevo inicio de sesión o se cerrará una sesión anterior?
- ¿Se notificará al titular cuando se detecte un dispositivo nuevo?

**Escenario pendiente:**

Felipe mantiene diez sesiones activas e intenta establecer una undécima.

No se ha aprobado una cantidad máxima de sesiones para la primera versión.

---

## PA-19. Eliminación y anonimización de cuentas

**Declaración del cliente:**

> Un cliente pidió que borráramos sus datos. Pero nosotros necesitamos conservar el historial de pagos y reservas.

**Punto a aclarar con el cliente:**

- ¿Qué información personal deberá eliminarse o anonimizarse?
- ¿Qué información comercial deberá conservarse?
- ¿Cómo se tratarán las obligaciones financieras pendientes?
- ¿Quién podrá autorizar la operación?
- ¿Podrá el correo eliminado utilizarse para registrar otra cuenta?
- ¿Qué ocurrirá con los datos presentes en copias de seguridad?

**Escenario pendiente:**

Felipe solicita eliminar su cuenta después de registrar:

- 40 reservas.
- 35 servicios finalizados.
- 50 movimientos financieros.
- 3 devoluciones.
- Una obligación pendiente de restitución por $40.000.

La desactivación de cuentas está incluida en el alcance actual. La eliminación definitiva o anonimización integral requiere una decisión adicional y revisión de las obligaciones legales aplicables.

---

## PA-20. Revocación estricta y recuperación de renovaciones fallidas

**Declaración del cliente:**

> Si alguien está intentando robar una cuenta, queremos cerrar esa sesión. Pero tampoco queremos que un usuario tenga que volver a entrar cada vez que su conexión falle.

**Punto a aclarar con el cliente:**

¿Se mantendrá permanentemente la política estricta de revocación ante reutilización de refresh tokens o se permitirá algún tratamiento especial para reintentos legítimos verificables?

**Escenario pendiente:**

Felipe utiliza REFRESH-A.

El servidor completa su rotación y genera REFRESH-B, pero la respuesta se pierde.

Felipe vuelve a enviar REFRESH-A porque desconoce que la operación anterior fue exitosa.

La política inicial definida en SEG-17 revoca la sesión. Cualquier excepción deberá aprobarse formalmente y demostrar que no permite obtener nuevas credenciales mediante la reutilización de tokens comprometidos.

---

# 23. Condiciones de aceptación de esta especificación

| ID | Condición | Evidencia obligatoria |
|---|---|---|
| ACE-SEG-01 | Autenticación JWT funcional. | Pruebas de emisión, validación y expiración. |
| ACE-SEG-02 | Rotación segura. | Pruebas secuenciales y concurrentes de renovación. |
| ACE-SEG-03 | Revocación efectiva. | Pruebas de logout, suspensión y cambio de contraseña. |
| ACE-SEG-04 | Autorización por recurso. | Matriz de pruebas con usuarios, roles y sedes diferentes. |
| ACE-SEG-05 | Protección de campos. | Pruebas de lectura y escritura no autorizada. |
| ACE-SEG-06 | Prevención de enumeración. | Comparación de respuestas y mediciones de comportamiento. |
| ACE-SEG-07 | Protección contra abuso. | Pruebas de frecuencia y solicitudes concurrentes. |
| ACE-SEG-08 | Protección de archivos. | Validación de formato, tamaño y autorización de descarga. |
| ACE-SEG-09 | Seguridad de errores. | Inspección de respuestas ante fallos inducidos. |
| ACE-SEG-10 | Protección de credenciales. | Inspección de almacenamiento, respuestas y registros técnicos. |
| ACE-SEG-11 | Rendimiento verificable. | Informe de pruebas de carga y percentiles. |
| ACE-SEG-12 | Consultas eficientes. | Evidencia de planes de ejecución y mediciones. |
| ACE-SEG-13 | Consistencia concurrente. | Resultados reproducibles de los escenarios críticos. |
| ACE-SEG-14 | Recuperación operativa. | Prueba documentada de restauración. |
| ACE-SEG-15 | Trazabilidad. | Reconstrucción de operaciones mediante auditoría. |
| ACE-SEG-16 | Calidad técnica. | Cobertura, pruebas y documentación de decisiones. |

---

**FIN DE LA PARTE 4 DE 8**