# Parte 8 de 8
# SRS — Preparación para entrevistas técnicas, seguridad, despliegue y cierre del proyecto

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-008  
**Versión:** 1.0  
**Documentos relacionados:** SRS-AC-001 a SRS-AC-007  
**Perfil profesional objetivo:** Backend Developer Junior / Python Developer Junior  
**Stack:** Python, Django, Django REST Framework y PostgreSQL  
**Estado:** Documento final de especificación y preparación profesional.

---

# 1. Objetivo profesional del proyecto

ArenaControl deberá permitir que el desarrollador demuestre competencias que normalmente no pueden evaluarse mediante proyectos CRUD convencionales.

Durante una entrevista técnica, el desarrollador deberá poder explicar:

- Qué problema empresarial resuelve el sistema.
- Por qué existen determinadas restricciones comerciales.
- Cómo identificó los riesgos del proyecto.
- Qué alternativas técnicas consideró.
- Qué decisiones adoptó.
- Qué consecuencias tienen esas decisiones.
- Cómo comprobó que su implementación funciona correctamente.
- Qué limitaciones todavía posee el producto.

La capacidad de explicar decisiones será tan importante como mostrar funcionalidades terminadas.

Las respuestas ideales de este documento representan fundamentos conceptuales. No describen una implementación que el desarrollador pueda atribuirse sin haberla construido y comprobado.

---

# 2. Banco de 30 preguntas de entrevista técnica

## Módulo A — Arquitectura, diseño y Django

---

## INT-01. ¿Qué problema resuelve ArenaControl y por qué no es simplemente un CRUD?

**Dificultad:** básica.  
**Competencia:** comprensión del negocio.  
**Referencia:** INV-03, INV-10, RNF-17.

### Respuesta ideal

ArenaControl administra reservas deportivas de una empresa que posee varias instalaciones, empleados con diferentes responsabilidades y operaciones financieras asociadas a cada contratación.

El principal problema no consiste únicamente en registrar reservas, sino en garantizar que los compromisos comerciales sean consistentes.

Por ejemplo, dos clientes pueden consultar simultáneamente que una cancha está disponible e intentar reservarla. Aunque ambas consultas iniciales sean correctas, solamente una solicitud puede adquirir el horario.

También existen operaciones que modifican varios elementos relacionados, como cancelar una reserva, liberar su horario, determinar una penalización y generar una obligación de devolución.

El proyecto exige resolver problemas de concurrencia, integridad financiera, autorización, seguridad de sesiones y consultas analíticas complejas.

### Repregunta del entrevistador

¿Qué consecuencia económica tendría que dos clientes recibieran una confirmación para la misma cancha?

### Evidencia que debes presentar

Una prueba concurrente correspondiente a CP-024.

---

## INT-02. ¿Por qué elegiste Django y Django REST Framework?

**Dificultad:** básica.  
**Competencia:** selección tecnológica.

### Respuesta ideal

Django proporciona funcionalidades integradas para persistencia, autenticación, administración de datos, migraciones y seguridad.

Django REST Framework complementa estas capacidades mediante herramientas para construir APIs HTTP, validar representaciones de datos, aplicar permisos y gestionar respuestas.

La elección permite concentrar el esfuerzo en los problemas del dominio, en lugar de desarrollar desde cero todos los componentes de infraestructura.

Sin embargo, utilizar Django y DRF no garantiza automáticamente que una aplicación sea segura o consistente. Las reglas comerciales, la autorización por objeto y las operaciones concurrentes requieren decisiones adicionales.

### Repregunta del entrevistador

¿Qué funcionalidades de ArenaControl no se resuelven automáticamente utilizando ModelSerializer y ModelViewSet?

### Evidencia que debes presentar

Una operación crítica cuya implementación requiera más que un CRUD genérico.

---

## INT-03. ¿Por qué utilizaste PostgreSQL en lugar de SQLite?

**Dificultad:** media.  
**Competencia:** bases de datos.

### Respuesta ideal

PostgreSQL proporciona capacidades adecuadas para una aplicación multiusuario que debe ejecutar transacciones concurrentes, preservar restricciones de integridad y procesar consultas analíticas complejas.

ArenaControl necesita administrar intervalos temporales, relaciones financieras y operaciones simultáneas.

También requiere herramientas para analizar planes de ejecución, diseñar índices y evaluar el comportamiento de consultas sobre grandes volúmenes de información.

SQLite puede resultar adecuado para determinadas aplicaciones pequeñas o pruebas locales, pero no reproduce necesariamente las mismas garantías y comportamientos de concurrencia que PostgreSQL.

Por eso las pruebas críticas deben ejecutarse sobre el motor utilizado por el producto.

### Repregunta del entrevistador

¿Una aplicación que utiliza PostgreSQL queda automáticamente protegida contra condiciones de carrera?

### Respuesta complementaria

No. El motor proporciona mecanismos de integridad y concurrencia, pero el desarrollador debe utilizarlos de manera compatible con las operaciones y los invariantes del negocio.

---

## INT-04. ¿Qué diferencia existe entre validar datos en un serializer, en un modelo y en la base de datos?

**Dificultad:** media.  
**Competencia:** validación e integridad.

### Respuesta ideal

La validación de un serializer permite comprobar los datos recibidos mediante una interfaz de la API y devolver mensajes comprensibles al consumidor.

Las validaciones del dominio o del modelo representan condiciones relacionadas con el significado de los datos y su comportamiento comercial.

Las restricciones de base de datos proporcionan una última línea de defensa para determinadas condiciones persistentes, incluso cuando existen diferentes procesos o rutas de escritura.

No todas las reglas pueden expresarse mediante una restricción simple de base de datos. Tampoco todas las validaciones del serializer ofrecen garantías suficientes frente a concurrencia.

Por ejemplo, comprobar que un correo no existe antes de registrar una cuenta puede mejorar la respuesta de la API, pero no garantiza por sí solo que dos solicitudes concurrentes no creen la misma identidad.

Además, guardar una instancia de un modelo Django no implica automáticamente ejecutar todas sus validaciones de modelo.

### Repregunta del entrevistador

¿Qué ocurriría si dos serializers validaran simultáneamente el mismo correo y ambos consideraran que está disponible?

### Evidencia que debes presentar

Las pruebas CP-002 y CP-024.

---

## INT-05. ¿Cómo decidiste dividir el proyecto en aplicaciones y componentes?

**Dificultad:** media.  
**Competencia:** arquitectura y modularidad.

### Respuesta ideal

La división debe responder a responsabilidades del negocio y dependencias reales, no únicamente a la cantidad de modelos existentes.

Una funcionalidad de autenticación tiene responsabilidades diferentes a las de una operación financiera o una consulta de disponibilidad.

Busqué que las responsabilidades fueran comprensibles, que las reglas críticas tuvieran propietarios claros y que los cambios en un módulo no produjeran dependencias innecesarias.

También evalué la complejidad de introducir demasiadas capas o aplicaciones para un proyecto desarrollado por una sola persona.

La estructura concreta debe justificarse mediante ADR-001 y la implementación real.

### Repregunta del entrevistador

¿Crear una aplicación Django por cada modelo representa necesariamente una buena arquitectura?

### Respuesta complementaria

No. La cantidad de aplicaciones no determina la calidad del diseño. Una división excesivamente fragmentada puede dificultar la cohesión y aumentar las dependencias entre componentes.

---

## INT-06. ¿Por qué separaste conceptualmente reservas, pagos, comprobantes y devoluciones?

**Dificultad:** media.  
**Competencia:** modelado del dominio.

### Respuesta ideal

Representan hechos empresariales diferentes.

Una reserva establece un compromiso comercial. Un comprobante constituye evidencia presentada para justificar una transacción. Un pago representa dinero efectivamente reconocido. Una devolución representa una obligación o ejecución de restitución.

Una reserva puede encontrarse confirmada y parcialmente pagada. También puede estar cancelada y conservar una devolución pendiente.

Si todos estos conceptos se redujeran a un único estado, sería difícil representar correctamente las combinaciones comerciales y financieras.

La separación semántica permite conservar historial, calcular saldos y realizar reportes sin confundir solicitudes con movimientos efectivos.

### Repregunta del entrevistador

¿Cómo representarías una reserva cancelada cuyo dinero todavía no ha sido devuelto?

### Evidencia que debes presentar

El detalle de una reserva que posea una devolución aprobada pendiente de ejecución.

---

# Módulo B — JWT, autenticación y sesiones

---

## INT-07. ¿Qué es un JWT y cuáles son sus componentes?

**Dificultad:** básica.  
**Competencia:** fundamentos de autenticación.

### Respuesta ideal

JWT significa JSON Web Token. Es un formato que permite representar declaraciones o claims entre sistemas.

Un JWT firmado mediante la serialización compacta JWS normalmente contiene tres partes:

1. Encabezado.
2. Contenido o payload.
3. Firma.

El encabezado contiene información sobre el tipo de credencial y el algoritmo utilizado. El payload contiene declaraciones relacionadas con la identidad, vigencia y otros datos. La firma permite comprobar su autenticidad e integridad.

La codificación del encabezado y del contenido no equivale a cifrado.

Por eso no se deben incluir contraseñas, secretos ni información financiera privada innecesaria.

Existen JWT cifrados, pero un JWT firmado ordinario no proporciona automáticamente confidencialidad.

### Repregunta del entrevistador

¿Una persona que posee un JWT firmado puede leer su contenido sin conocer la clave de firma?

### Respuesta complementaria

Sí, normalmente puede decodificar su contenido. Lo que no debería poder hacer es modificarlo y generar una firma válida sin disponer del mecanismo criptográfico correspondiente.

---

## INT-08. ¿Qué diferencia existe entre autenticación mediante JWT y OAuth 2.0?

**Dificultad:** media.  
**Competencia:** estándares de seguridad.

### Respuesta ideal

JWT es un formato de representación de credenciales y declaraciones.

OAuth 2.0 es un marco de autorización que permite conceder acceso limitado a recursos mediante determinados flujos y responsabilidades.

OAuth 2.0 puede utilizar access tokens representados mediante JWT, pero no exige que todos sus tokens tengan ese formato.

Asimismo, una API puede emitir JWT mediante un procedimiento propio de autenticación sin constituir por ello una implementación completa de OAuth 2.0.

OpenID Connect añade una capa de identidad sobre OAuth 2.0.

ArenaControl utiliza autenticación basada en JWT. No debería presentarse como un proveedor OAuth 2.0 u OpenID Connect completo si esas capacidades no fueron implementadas.

### Repregunta del entrevistador

¿Utilizar access y refresh tokens significa automáticamente que implementaste OAuth 2.0?

### Respuesta complementaria

No. Es necesario distinguir la utilización de esos tipos de credenciales de la implementación de un protocolo de autorización completo.

---

## INT-09. ¿Por qué utilizas access tokens y refresh tokens separados?

**Dificultad:** básica-media.  
**Competencia:** ciclo de vida de credenciales.

### Respuesta ideal

El access token permite acceder a recursos protegidos durante un periodo corto.

El refresh token permite continuar una sesión sin solicitar nuevamente la contraseña cada pocos minutos.

En ArenaControl, el access token tiene una duración de cinco minutos y el refresh puede mantener capacidad de renovación durante siete días, sujeto al límite absoluto de sesión de treinta días.

La separación reduce la necesidad de transmitir repetidamente las credenciales originales del usuario.

También permite aplicar políticas diferentes de vigencia, renovación y revocación.

Un refresh token no debe utilizarse como una credencial de acceso ordinario a reservas, perfiles o reportes.

### Repregunta del entrevistador

¿Por qué no utilizar simplemente un access token válido durante treinta días?

### Respuesta complementaria

Porque una credencial robada podría conservar capacidad de acceso durante demasiado tiempo si no existe un mecanismo adicional de revocación. Aumentar la vigencia también aumenta el periodo potencial de exposición.

---

## INT-10. ¿Qué validaciones necesita realizar el servidor antes de aceptar un JWT?

**Dificultad:** media-alta.  
**Competencia:** seguridad criptográfica.

### Respuesta ideal

El servidor debe comprobar que la credencial es auténtica y compatible con el contexto donde se presenta.

Esto incluye la firma, el algoritmo autorizado, el emisor, el destinatario, la expiración, las restricciones temporales y el tipo de credencial.

También debe comprobar que el usuario y la sesión continúan habilitados cuando la política del producto lo exige.

Verificar correctamente un JWT no implica que su titular tenga autorización para ejecutar todas las acciones.

La autorización sigue dependiendo de los permisos vigentes y del recurso solicitado.

### Repregunta del entrevistador

¿Es suficiente decodificar un token y comprobar que su fecha de expiración todavía no se alcanzó?

### Respuesta complementaria

No. Una credencial manipulada podría contener cualquier fecha o identidad. La autenticidad debe comprobarse antes de confiar en las declaraciones.

---

## INT-11. ¿Cómo funciona la rotación de refresh tokens y qué problema resuelve?

**Dificultad:** alta.  
**Competencia:** administración de sesiones.

### Respuesta ideal

Cada renovación exitosa sustituye la capacidad de renovación anterior por una nueva credencial.

El refresh anterior pierde su capacidad de generar nuevas credenciales.

Si un refresh consumido vuelve a presentarse, el sistema puede identificar que existe una reutilización sospechosa.

ArenaControl establece una política estricta: la reutilización de una credencial auténtica previamente consumida provoca la revocación de la sesión comprometida.

Esto limita la continuidad de una sesión cuando una credencial de renovación pudo haber sido copiada.

La operación debe conservar consistencia incluso cuando varias solicitudes presentan el mismo refresh simultáneamente.

### Repregunta del entrevistador

¿Qué ocurre si el servidor completa la rotación, pero la respuesta nunca llega al cliente?

### Respuesta complementaria

El cliente puede conservar únicamente el refresh anterior. Según la política estricta de ArenaControl, volver a utilizarlo puede provocar la revocación de la sesión. Esta es una consecuencia de seguridad y experiencia de usuario que debe reconocerse y documentarse.

### Evidencia que debes presentar

CP-009, CP-010 y CP-011.

---

## INT-12. ¿Por qué invalidar un refresh token no garantiza que el logout sea inmediato?

**Dificultad:** alta.  
**Competencia:** revocación de credenciales.

### Respuesta ideal

Un access token previamente emitido puede continuar siendo criptográficamente válido hasta alcanzar su fecha de expiración.

Invalidar el refresh evita futuras renovaciones, pero no necesariamente impide utilizar un access token existente.

ArenaControl exige que una sesión revocada deje de autorizar nuevas solicitudes inmediatamente después de completar el logout.

Por tanto, la implementación debe disponer de información suficiente para distinguir una credencial auténtica asociada a una sesión activa de otra asociada a una sesión revocada.

Esta exigencia introduce estado adicional en la gestión de sesiones, aunque el formato JWT permita determinados escenarios de validación sin consultar una sesión persistida.

### Repregunta del entrevistador

¿Qué costo tiene garantizar la revocación inmediata?

### Respuesta complementaria

Puede requerir comprobaciones adicionales durante la autenticación de solicitudes, lo cual afecta el rendimiento, las dependencias y el comportamiento ante fallos.

### Evidencia que debes presentar

CP-012 y una explicación de ADR-005.

---

## INT-13. ¿Qué ocurre cuando diez solicitudes intentan renovar simultáneamente el mismo refresh token?

**Dificultad:** alta.  
**Competencia:** concurrencia aplicada a seguridad.

### Respuesta ideal

Todas las solicitudes podrían observar inicialmente que el refresh parece válido.

El problema consiste en garantizar que su capacidad de renovación se consuma una sola vez.

En ArenaControl, como máximo una solicitud puede completar una rotación válida.

Las demás no deben crear cadenas independientes de credenciales sucesoras.

Si se comprueba una reutilización conforme a la política establecida, la sesión debe revocarse, incluyendo las nuevas credenciales que pudieron emitirse.

La exactitud de este comportamiento no puede demostrarse únicamente mediante solicitudes secuenciales.

### Repregunta del entrevistador

¿La blacklist de una biblioteca garantiza por sí sola que dos procesos nunca consumirán simultáneamente la misma credencial?

### Respuesta complementaria

No debe asumirse. Es necesario revisar las garantías reales de la biblioteca, la persistencia utilizada y las condiciones concurrentes de la operación, y comprobarlas mediante pruebas.

---

## INT-14. ¿Cómo proteges las contraseñas de los usuarios?

**Dificultad:** media.  
**Competencia:** almacenamiento seguro.

### Respuesta ideal

Las contraseñas deben protegerse utilizando mecanismos diseñados específicamente para derivación y verificación de contraseñas.

No se almacenan en texto plano ni mediante cifrado reversible para permitir que un administrador las consulte.

El mecanismo debe utilizar parámetros de costo adecuados y una sal individual.

El proceso de autenticación comprueba si la contraseña presentada corresponde a la representación protegida almacenada.

También deben existir controles contra contraseñas demasiado comunes, intentos repetidos y exposición accidental mediante registros técnicos.

La política de almacenamiento debe mantenerse tanto en el registro inicial como en los cambios y recuperaciones.

### Repregunta del entrevistador

¿Por qué aplicar SHA-256 una sola vez a una contraseña no es una política de almacenamiento adecuada?

### Respuesta complementaria

Porque las funciones de hash rápidas permiten realizar grandes cantidades de intentos de adivinación en poco tiempo. Los mecanismos específicos para contraseñas buscan incrementar el costo de esos intentos.

---

## INT-15. ¿Cómo evitas que la recuperación de contraseña revele qué correos están registrados?

**Dificultad:** media-alta.  
**Competencia:** prevención de enumeración.

### Respuesta ideal

Las solicitudes válidas correspondientes a cuentas existentes e inexistentes deben presentar respuestas públicas equivalentes.

No debería ser posible determinar la existencia de una cuenta comparando mensajes, códigos HTTP, encabezados o diferencias temporales fácilmente explotables.

Internamente, el sistema decide si corresponde generar una credencial temporal.

También debe limitar las solicitudes para reducir el abuso.

La credencial de recuperación debe tener vigencia limitada, ser de uso único y estar asociada a la identidad y propósito correspondientes.

Después de completar el restablecimiento, ArenaControl exige revocar las sesiones anteriores.

### Repregunta del entrevistador

¿Devolver el mismo mensaje garantiza que no existe enumeración de usuarios?

### Respuesta complementaria

No. También deben evaluarse diferencias en tiempos de respuesta, cabeceras, estructuras de error y otros comportamientos observables.

---

# Módulo C — Autorización y seguridad de APIs

---

## INT-16. ¿Cuál es la diferencia entre autenticación y autorización?

**Dificultad:** básica.  
**Competencia:** control de acceso.

### Respuesta ideal

La autenticación determina quién realiza una solicitud.

La autorización determina qué acciones puede realizar esa identidad sobre recursos específicos.

Felipe puede autenticarse correctamente y consultar sus propias reservas. Sin embargo, no está autorizado para aprobar devoluciones ni consultar información privada de Camila.

La autorización debe evaluarse independientemente de que su JWT sea válido.

También debe considerar restricciones adicionales como la sede asignada, el estado de la cuenta y los campos que pueden modificarse.

### Repregunta del entrevistador

¿Un usuario autenticado debería poder consultar cualquier recurso existente?

### Respuesta complementaria

No. La autenticación es una condición necesaria para numerosos recursos privados, pero no constituye autorización sobre todos ellos.

---

## INT-17. ¿Qué es BOLA o IDOR y cómo afecta a ArenaControl?

**Dificultad:** media.  
**Competencia:** autorización por objeto.

### Respuesta ideal

BOLA significa Broken Object Level Authorization.

Describe situaciones en las que una API permite acceder a objetos sin comprobar correctamente si el solicitante posee autorización sobre ellos.

IDOR, o Insecure Direct Object Reference, describe una manifestación frecuente de este problema cuando se manipulan referencias de recursos.

Por ejemplo, Felipe podría estar autorizado para consultar RES-001 e intentar acceder a RES-002, perteneciente a Camila.

Si el servidor únicamente verifica que Felipe está autenticado, podría exponer información privada.

Las restricciones deben aplicarse a consultas individuales, modificaciones, listados y recursos relacionados, incluidos pagos y comprobantes.

### Repregunta del entrevistador

¿Utilizar UUID en lugar de identificadores enteros elimina BOLA?

### Respuesta complementaria

No. Los identificadores difíciles de adivinar pueden reducir la facilidad de descubrimiento, pero no sustituyen las comprobaciones de autorización.

---

## INT-18. ¿Por qué no deberías confiar únicamente en los roles incluidos dentro de un JWT?

**Dificultad:** media-alta.  
**Competencia:** autorización dinámica.

### Respuesta ideal

Las declaraciones contenidas en un token representan información emitida en un momento determinado.

Si después se modifica un rol o se retira una asignación, un JWT previamente emitido puede conservar información anterior.

ArenaControl exige aplicar las autorizaciones vigentes sin esperar necesariamente la expiración de las credenciales.

Por ejemplo, Daniela puede perder su permiso sobre Arena Guaimaral mientras todavía posee un access token válido.

Una firma auténtica no convierte una autorización histórica en un permiso actual.

### Repregunta del entrevistador

¿Qué debe ocurrir si un administrador es degradado a operador mientras mantiene una sesión activa?

### Respuesta complementaria

Las solicitudes posteriores deben respetar las nuevas responsabilidades. No deben conservar privilegios administrativos únicamente por haber sido autenticadas antes del cambio.

---

## INT-19. ¿Cuándo devuelves HTTP 401, 403, 404 y 409?

**Dificultad:** media.  
**Competencia:** diseño de APIs REST.

### Respuesta ideal

HTTP 401 corresponde a una solicitud que carece de autenticación válida.

HTTP 403 corresponde a una acción que no está autorizada para el solicitante.

HTTP 404 representa un recurso inexistente o, de acuerdo con la política de ArenaControl, un recurso privado cuya existencia no debe revelarse al solicitante.

HTTP 409 representa un conflicto con el estado actual del negocio.

Por ejemplo:

- Access token expirado: 401.
- Cliente que intenta aprobar una devolución: 403.
- Cliente que consulta una reserva ajena: 404.
- Intento de reservar una cancha ocupada: 409.

La selección del código debe corresponder al significado real del problema.

### Repregunta del entrevistador

¿Por qué una doble solicitud de reserva no debería producir sistemáticamente HTTP 500?

### Respuesta complementaria

Porque la competencia por un recurso disponible constituye un conflicto comercial previsto, no necesariamente un fallo inesperado del servidor.

---

## INT-20. ¿Qué diferencia existe entre rate limiting, CORS y CSRF?

**Dificultad:** media.  
**Competencia:** seguridad HTTP.

### Respuesta ideal

Rate limiting limita la frecuencia o consumo de determinadas operaciones para reducir abuso y proteger capacidad.

CORS controla cómo los navegadores permiten que aplicaciones de diferentes orígenes interactúen con recursos HTTP.

CSRF se relaciona con solicitudes no deseadas que aprovechan credenciales que el navegador adjunta automáticamente, como determinadas cookies de autenticación.

Son mecanismos diferentes y ninguno sustituye la autorización.

En una API que utiliza exclusivamente encabezados Bearer proporcionados explícitamente, el riesgo de CSRF es diferente al de una aplicación autenticada mediante cookies.

Si el proyecto conserva una interfaz administrativa autenticada mediante cookies, deberá mantener las protecciones correspondientes.

### Repregunta del entrevistador

¿Configurar CORS correctamente impide que alguien utilice una herramienta HTTP para enviar solicitudes a la API?

### Respuesta complementaria

No. CORS es principalmente una política aplicada por navegadores. Las herramientas HTTP independientes pueden comunicarse directamente con el servidor.

---

# Módulo D — Transacciones, concurrencia e integridad

---

## INT-21. ¿Qué es una condición de carrera y cómo aparece al reservar una cancha?

**Dificultad:** alta.  
**Competencia:** concurrencia.

### Respuesta ideal

Una condición de carrera ocurre cuando el resultado de una operación depende del orden o momento en que se ejecutan acciones concurrentes sobre un recurso compartido.

En ArenaControl, dos clientes pueden consultar que CAN-01 está libre entre las 19:00 y las 20:00.

Si ambas solicitudes comprueban la disponibilidad antes de que alguna registre su compromiso, las dos podrían considerar que tienen autorización para reservar.

El sistema debe garantizar que esa competencia no produzca compromisos incompatibles.

La validación inicial es informativa, pero el resultado definitivo debe respetar el invariante al completar la operación.

### Repregunta del entrevistador

¿Es suficiente verificar dos veces la disponibilidad antes de guardar una reserva?

### Respuesta complementaria

No necesariamente. Sin una garantía efectiva frente a escrituras concurrentes, todavía podría existir un intervalo entre la última comprobación y la modificación persistente.

---

## INT-22. ¿Qué significa ACID y cómo se relaciona con tu proyecto?

**Dificultad:** media-alta.  
**Competencia:** transacciones.

### Respuesta ideal

ACID representa cuatro propiedades de las transacciones:

- Atomicidad: una operación compuesta conserva un resultado completo o no produce sus efectos parciales.
- Consistencia: las operaciones válidas deben preservar las restricciones e invariantes establecidos.
- Aislamiento: las transacciones concurrentes deben interactuar según las garantías del nivel de aislamiento utilizado.
- Durabilidad: los cambios confirmados deben conservarse según las garantías de persistencia del sistema.

Una reprogramación es un ejemplo relevante de atomicidad. El sistema no debe perder la reserva original si no puede establecer correctamente el nuevo compromiso.

ACID proporciona fundamentos, pero no define automáticamente todas las reglas comerciales ni convierte una operación mal diseñada en una operación correcta.

### Repregunta del entrevistador

¿Una transacción atómica garantiza por sí sola que nunca existirán dobles reservas?

### Respuesta complementaria

No. La atomicidad no elimina automáticamente todas las anomalías de concurrencia. También deben considerarse el aislamiento, las restricciones y la coordinación entre transacciones.

---

## INT-23. ¿Qué es el aislamiento transaccional y qué diferencias existen entre bloqueos y restricciones?

**Dificultad:** alta.  
**Competencia:** PostgreSQL.

### Respuesta ideal

El aislamiento transaccional establece cómo pueden observarse e influirse las operaciones realizadas mediante transacciones concurrentes.

Los mecanismos de bloqueo coordinan el acceso concurrente a determinados recursos.

Las restricciones de integridad establecen condiciones que los datos persistentes deben satisfacer.

Ambos conceptos pueden intervenir en la protección del negocio, pero no son equivalentes.

Una estrategia que depende únicamente de bloquear registros existentes debe analizar qué ocurre cuando el recurso relevante todavía no tiene un registro.

También deben considerarse riesgos como esperas prolongadas, conflictos y bloqueos mutuos.

El desarrollador debe justificar qué garantías necesita y cómo comprueba que se cumplen.

### Repregunta del entrevistador

¿Por qué una estrategia de bloqueo puede ser insuficiente cuando todavía no existe ninguna reserva para el horario solicitado?

### Evidencia que debes presentar

ADR-009 y los resultados de CP-024.

---

## INT-24. ¿Qué es la idempotencia y por qué la necesitas en operaciones financieras?

**Dificultad:** alta.  
**Competencia:** consistencia distribuida.

### Respuesta ideal

La idempotencia permite repetir una operación compatible sin producir efectos adicionales indebidos.

Por ejemplo, si un operador registra un pago de $30.000 y pierde la respuesta debido a una interrupción de red, podría enviar nuevamente la solicitud.

Sin una política adecuada, el sistema podría reconocer $60.000 aunque solamente se recibieron $30.000.

ArenaControl exige identificar operaciones sensibles y distinguir solicitudes nuevas de reintentos compatibles.

También debe rechazar el uso de una misma identificación de operación cuando los datos comercialmente relevantes cambian.

La idempotencia debe conservar sus garantías ante concurrencia y fallos.

### Repregunta del entrevistador

¿Qué diferencia existe entre la identificación idempotente de una solicitud y la referencia bancaria de una transacción?

### Respuesta complementaria

La primera identifica una intención de operación dentro de un contexto. La segunda identifica una transacción financiera externa. Ambas resuelven problemas de duplicidad relacionados, pero diferentes.

---

## INT-25. ¿Cómo garantizas consistencia cuando falla una notificación después de confirmar una reserva?

**Dificultad:** alta.  
**Competencia:** procesamiento de eventos.

### Respuesta ideal

La confirmación de una reserva y el envío de una comunicación representan responsabilidades distintas.

Si la reserva fue confirmada correctamente y el pago reconocido, un fallo de correo no debería producir una pérdida arbitraria del compromiso comercial.

El sistema debe conservar evidencia de que existe una comunicación pendiente o fallida y permitir su recuperación conforme a la política del producto.

Los reintentos no deben repetir el pago ni generar nuevas reservas.

Además, antes de reenviar determinados mensajes se debe comprobar que su contenido continúa siendo aplicable.

No debe afirmarse que una transacción local de base de datos controla automáticamente todos los efectos producidos por servicios externos.

### Repregunta del entrevistador

¿Qué ocurre si una notificación de confirmación falla y la reserva es cancelada antes del reintento?

### Respuesta complementaria

No debería enviarse posteriormente un mensaje que presente la reserva cancelada como una contratación todavía vigente.

---

# Módulo E — SQL, rendimiento y calidad

---

## INT-26. ¿Qué es el problema N+1 en Django?

**Dificultad:** media.  
**Competencia:** ORM y eficiencia de consultas.

### Respuesta ideal

El problema N+1 ocurre cuando una consulta inicial recupera un conjunto de elementos y después se ejecutan consultas adicionales repetidas para obtener información relacionada con cada uno.

Por ejemplo, una consulta puede recuperar cien reservas y posteriormente ejecutar una consulta individual por cada cliente o cancha.

Esto puede incrementar considerablemente el número de operaciones contra PostgreSQL.

Django proporciona mecanismos para recuperar determinadas relaciones de forma más eficiente. La estrategia depende del tipo de relación y de los datos realmente necesarios.

El problema debe comprobarse mediante mediciones, no únicamente suponiendo que una consulta es eficiente porque utiliza el ORM.

### Repregunta del entrevistador

¿Qué diferencias existen entre select_related y prefetch_related?

### Respuesta complementaria

El primero recupera determinadas relaciones de valor único mediante uniones en la consulta principal. El segundo obtiene conjuntos relacionados mediante consultas adicionales coordinadas y realiza la asociación de resultados.

No son mecanismos intercambiables para cualquier relación.

---

## INT-27. ¿Por qué un JOIN puede producir resultados financieros incorrectos?

**Dificultad:** alta.  
**Competencia:** SQL relacional.

### Respuesta ideal

Cuando se combinan relaciones independientes de uno a muchos, la consulta puede generar varias combinaciones entre sus filas.

Una reserva con tres pagos y cuatro notificaciones puede producir doce filas intermedias al combinar ambas relaciones directamente.

Si posteriormente se agregan los importes sin considerar esa multiplicación, el dinero recibido puede contabilizarse varias veces.

El problema no consiste necesariamente en que existan pagos duplicados en la base de datos, sino en la cardinalidad del resultado de la consulta.

El desarrollador debe preservar la unidad correcta de agregación.

### Repregunta del entrevistador

¿Utilizar una suma de importes distintos siempre corrige este problema?

### Respuesta complementaria

No. Dos pagos diferentes pueden poseer exactamente el mismo importe. Eliminar valores monetarios iguales podría eliminar movimientos válidos.

### Evidencia que debes presentar

SQL-41 y SQL-50.

---

## INT-28. ¿Qué es un índice y cómo determinas cuándo necesitas uno?

**Dificultad:** media-alta.  
**Competencia:** optimización de PostgreSQL.

### Respuesta ideal

Un índice es una estructura que facilita determinados patrones de acceso a datos.

Puede reducir el trabajo necesario para localizar registros, aplicar ciertos filtros, ordenar información o comprobar condiciones relacionadas con la estructura indexada.

Sin embargo, los índices también consumen almacenamiento y requieren mantenimiento durante las modificaciones de datos.

La decisión de crear un índice debe considerar consultas representativas, selectividad, volumen, frecuencia de lectura y frecuencia de escritura.

En ArenaControl, los patrones relacionados con disponibilidad, sesiones, vencimientos y movimientos financieros son especialmente importantes.

La justificación debe basarse en planes de ejecución y mediciones.

### Repregunta del entrevistador

¿Una consulta que utiliza un escaneo secuencial representa necesariamente un problema?

### Respuesta complementaria

No. Si necesita una proporción considerable de una tabla o trabaja con pocos registros, un escaneo secuencial puede ser una alternativa razonable para PostgreSQL.

---

## INT-29. ¿Cómo demuestras que tu sistema es confiable y no solamente que funciona?

**Dificultad:** media-alta.  
**Competencia:** pruebas de software.

### Respuesta ideal

Un sistema confiable debe evaluarse en situaciones ordinarias y adversas.

ArenaControl requiere pruebas unitarias, integración con PostgreSQL, pruebas HTTP, autorización, concurrencia, límites temporales, recuperación ante fallos y rendimiento.

La cobertura de código proporciona una señal útil, pero no demuestra por sí sola que las reglas comerciales sean correctas.

Por ejemplo, una prueba que ejecuta una operación de reserva puede cubrir sus líneas sin comprobar si dos solicitudes simultáneas producen una doble contratación.

La evidencia debe incluir resultados observados, datos iniciales, condiciones de ejecución y criterios verificables.

### Repregunta del entrevistador

¿Qué preferirías: cobertura del 100% sin pruebas concurrentes o cobertura del 85% con pruebas rigurosas de los invariantes críticos?

### Respuesta complementaria

La cobertura alta no compensa la ausencia de comprobaciones fundamentales. La prioridad debe ser evaluar riesgos e invariantes, además de cumplir los objetivos razonables de cobertura.

---

## INT-30. ¿Qué limitaciones tiene tu proyecto y qué cambiarías si tuviera diez veces más usuarios?

**Dificultad:** alta.  
**Competencia:** criterio arquitectónico y madurez profesional.

### Respuesta ideal

Primero necesitaría identificar las limitaciones mediante evidencia.

El número de usuarios registrados no determina por sí solo el volumen de solicitudes simultáneas, las consultas más costosas ni la frecuencia de escrituras.

Evaluaría el rendimiento de autenticación, disponibilidad, reportes y operaciones financieras; la utilización de conexiones; los procesos diferidos y las dependencias críticas.

También analizaría si los problemas se encuentran en la aplicación, las consultas, la infraestructura o la distribución de la carga.

No asumiría automáticamente que una arquitectura de microservicios es necesaria.

Antes de introducir complejidad adicional, determinaría qué componente limita realmente la capacidad del sistema y qué cambios mantienen las garantías de seguridad e integridad.

### Repregunta del entrevistador

¿Por qué no utilizaste microservicios desde el inicio?

### Respuesta complementaria

Una arquitectura distribuida introduce problemas adicionales de comunicación, consistencia, observabilidad y despliegue. Para un producto inicial y un desarrollador individual, esa complejidad debe justificarse mediante necesidades reales.

### Evidencia que debes presentar

Las mediciones de RNF-16, los planes de ejecución y tu registro de decisiones arquitectónicas.

---

# 3. Evaluación de preparación para entrevistas

Cada pregunta deberá practicarse sin leer la respuesta durante la explicación.

## 3.1. Rúbrica individual

| Nivel | Puntos | Interpretación |
|---|---:|---|
| INT-EV01 | 0 | No puede responder. |
| INT-EV02 | 1 | Reconoce el concepto, pero lo explica incorrectamente o de manera superficial. |
| INT-EV03 | 2 | Explica correctamente el concepto. |
| INT-EV04 | 3 | Explica el concepto y lo relaciona con ArenaControl. |
| INT-EV05 | 4 | Justifica una decisión, reconoce limitaciones y presenta evidencia. |

Puntaje máximo: 120 puntos.

## 3.2. Interpretación

| Puntaje | Preparación |
|---|---|
| 0–39 | Fundamentos insuficientes. |
| 40–69 | Comprensión parcial. |
| 70–89 | Preparación técnica básica. |
| 90–105 | Buena preparación para entrevistas junior. |
| 106–120 | Dominio sólido de las competencias evaluadas. |

Esta evaluación es una herramienta de autoevaluación, no una predicción de contratación.

## 3.3. Regla de defensa profesional

**INT-R01.** No atribuirse tecnologías o funcionalidades no implementadas.

**INT-R02.** No afirmar que una vulnerabilidad fue eliminada sin evidencia suficiente.

**INT-R03.** No presentar resultados de rendimiento ilustrativos como mediciones reales.

**INT-R04.** No utilizar términos como arquitectura escalable, altamente disponible o segura sin explicar sus condiciones y limitaciones.

**INT-R05.** Cuando el entrevistador formule una pregunta que el desarrollador no pueda responder, deberá distinguir lo que conoce de aquello que necesita investigar.

---

# 4. Las 15 vulnerabilidades y errores de seguridad que deberás comprobar

**Identificador del banco:** SEC-LAB-AC-01.

Las siguientes pruebas deberán ejecutarse exclusivamente contra tu implementación, en ambientes de desarrollo o evaluación bajo tu control.

No deberán utilizarse sistemas externos ni cuentas de terceros.

La finalidad es verificar que ArenaControl rechaza operaciones inseguras y conserva sus invariantes.

Cada prueba deberá contener una entrada, una secuencia reproducible, un resultado esperado y evidencia del comportamiento observado.

---

## VUL-01. Aceptación de JWT con firma inválida o algoritmo no autorizado

**Clasificación:** autenticación criptográfica.  
**Severidad:** crítica.  
**Referencias:** SEG-07, SEG-08, REJ-04.

### Problema

El servidor acepta una credencial cuya autenticidad no puede comprobarse correctamente.

### Prueba

1. Generar un JWT legítimo para una cuenta de evaluación.
2. Preparar credenciales de prueba con contenido alterado, firma inválida o algoritmo no admitido.
3. Presentarlas ante un recurso protegido propio.
4. Comparar sus resultados con el JWT legítimo.

### Resultado seguro esperado

Todas las credenciales inválidas son rechazadas mediante HTTP 401.

Ninguna produce una sesión nueva ni acceso a recursos protegidos.

### Evidencia

Respuestas HTTP y ausencia de cambios persistentes.

### Pregunta de investigación

¿La biblioteca utilizada selecciona los algoritmos aceptables según la configuración del servidor o confía en el encabezado presentado por el consumidor?

---

## VUL-02. Secretos de firma débiles, compartidos o expuestos

**Clasificación:** gestión criptográfica.  
**Severidad:** crítica.  
**Referencias:** SEG-08, SEG-09, SEG-88.

### Problema

La clave utilizada para proteger las credenciales es predecible, se encuentra incorporada al repositorio o se comparte innecesariamente entre ambientes.

### Prueba

1. Revisar el historial Git y los archivos de configuración.
2. Inspeccionar los artefactos de despliegue.
3. Comprobar la separación de secretos entre desarrollo, pruebas y producción.
4. Presentar ante el ambiente de pruebas un token emitido en otro contexto independiente.

### Resultado seguro esperado

- No existen secretos reales publicados.
- Los ambientes poseen contextos de confianza separados.
- Las credenciales emitidas en un ambiente no autentican al usuario en otro.
- Existe un procedimiento documentado para sustituir claves comprometidas.

### Pregunta de investigación

¿Qué credenciales perderían validez si fuera necesario reemplazar la clave de firma?

---

## VUL-03. Validación incompleta de claims y confusión entre tokens

**Clasificación:** autenticación.  
**Severidad:** crítica.

### Problema

Se acepta una credencial correctamente firmada, pero incompatible con el propósito, destinatario o periodo temporal de la operación.

### Prueba

Evaluar credenciales correspondientes a los siguientes escenarios controlados:

| Escenario | Resultado esperado |
|---|---|
| Access token expirado | HTTP 401 |
| Emisor incorrecto | HTTP 401 |
| Audiencia incorrecta | HTTP 401 |
| Refresh presentado como access | HTTP 401 |
| Access presentado como refresh | HTTP 401 |
| Credencial todavía no válida según sus condiciones temporales | HTTP 401 |

### Criterio de aprobación

Ninguna credencial incompatible permite acceder a recursos protegidos o emitir nuevas credenciales.

### Pregunta de investigación

¿Una firma válida demuestra que el token fue emitido específicamente para tu API?

---

## VUL-04. Reutilización de refresh tokens y rotaciones concurrentes

**Clasificación:** administración de sesiones.  
**Severidad:** crítica.  
**Referencias:** SEG-17, SEG-18.

### Problema

Un refresh consumido puede seguir generando credenciales sucesoras.

### Prueba

1. Iniciar una sesión.
2. Completar una renovación válida.
3. Presentar nuevamente el refresh anterior.
4. Evaluar el estado de la sesión.
5. Repetir mediante diez renovaciones simultáneas sobre una credencial nueva.

### Resultado seguro esperado

- Como máximo una rotación efectiva por credencial.
- Ninguna segunda cadena independiente de sucesores.
- Revocación de la sesión cuando se detecta reutilización auténtica conforme a la política inicial.

### Pregunta de investigación

¿Qué garantía impide que dos procesos comprueben y consuman el mismo refresh antes de conocer el resultado del otro?

---

## VUL-05. Logout inefectivo y supervivencia de credenciales revocadas

**Clasificación:** revocación.  
**Severidad:** crítica.

### Problema

El sistema informa que una sesión fue cerrada, pero continúa aceptando sus access tokens.

### Prueba

1. Iniciar dos sesiones independientes.
2. Revocar la primera.
3. Presentar su access token antes de su expiración.
4. Intentar renovar con su refresh.
5. Comprobar la segunda sesión.
6. Repetir escenarios equivalentes después de suspender una cuenta o cambiar su contraseña.

### Resultado seguro esperado

Las credenciales de las sesiones revocadas no funcionan.

Las sesiones independientes permanecen activas cuando la política no exige su revocación global.

---

## VUL-06. Exposición de tokens y datos sensibles

**Clasificación:** confidencialidad.  
**Severidad:** alta o crítica, según la exposición.

### Problema

Las credenciales aparecen en lugares donde pueden quedar disponibles para personas o servicios no autorizados.

### Prueba

Inspeccionar:

- Logs de aplicación.
- Logs de intermediarios HTTP.
- URLs utilizadas.
- Mensajes de error.
- Respuestas de perfil.
- Herramientas de diagnóstico.
- Registros de auditoría.
- Historial de solicitudes de evaluación.

### Resultado seguro esperado

Los access tokens, refresh tokens y credenciales de recuperación no aparecen innecesariamente en esos lugares.

Los JWT no contienen información personal o financiera que no sea necesaria.

### Pregunta de investigación

¿Qué ocurriría si una persona con acceso de lectura a los logs pudiera obtener un refresh token vigente?

---

## VUL-07. BOLA — Acceso a objetos de otros usuarios

**Clasificación:** autorización por objeto.  
**Severidad:** crítica.

### Problema

La API no comprueba que el recurso pertenece al usuario o se encuentra dentro de su alcance.

### Prueba

Utilizar las identidades de Felipe y Camila para evaluar:

| Operación de Felipe sobre recursos de Camila | Resultado esperado |
|---|---|
| Consultar reserva | HTTP 404 |
| Cancelar reserva | HTTP 404 |
| Reprogramar reserva | HTTP 404 |
| Consultar pagos | HTTP 404 |
| Descargar comprobante | HTTP 404 |
| Solicitar devolución | HTTP 404 |

### Criterio de aprobación

La protección debe mantenerse sobre el recurso principal y todos los recursos asociados.

Una operación rechazada no deberá modificar información.

---

## VUL-08. BFLA — Acceso a funcionalidades administrativas

**Clasificación:** autorización por función.  
**Severidad:** crítica.

### Problema

Un cliente autenticado puede ejecutar operaciones reservadas a empleados o administradores.

### Prueba

Presentar solicitudes desde una cuenta customer para intentar:

- Crear una sede.
- Modificar una tarifa.
- Aprobar un comprobante.
- Aprobar una devolución.
- Consultar auditoría general.
- Modificar autorizaciones de empleados.

### Resultado seguro esperado

HTTP 403 para funcionalidades no autorizadas, sin modificaciones comerciales.

### Pregunta de investigación

¿Cada endpoint administrativo comprueba sus propios permisos o depende de que la interfaz gráfica oculte sus opciones?

---

## VUL-09. Asignación masiva de campos y escalamiento de privilegios

**Clasificación:** autorización por propiedad.  
**Severidad:** crítica.

### Problema

Una operación de escritura acepta campos que el consumidor no debería controlar.

### Prueba

Evaluar solicitudes ordinarias que incluyan campos administrativos no autorizados.

| Campo introducido | Riesgo |
|---|---|
| role | Escalamiento de privilegios |
| email_verified | Evasión de verificación |
| customer_id | Cambio de titularidad |
| status | Transición comercial indebida |
| total | Manipulación de precio |
| approved_amount | Alteración financiera |

### Resultado seguro esperado

La solicitud incompatible es rechazada conforme al contrato.

Los campos protegidos conservan sus valores legítimos.

No se produce una actualización parcial indebida.

---

## VUL-10. Permisos históricos después de retirar una autorización

**Clasificación:** autorización dinámica.  
**Severidad:** alta o crítica.

### Problema

Un JWT conserva capacidad de ejecutar acciones que ya no pertenecen a su titular.

### Prueba

1. Autenticar a Kevin con acceso a SED-01 y SED-02.
2. Comprobar una operación autorizada en SED-02.
3. Retirar la asignación correspondiente.
4. Repetir consultas y modificaciones con el mismo access token.
5. Comprobar los resultados de listados y reportes.

### Resultado seguro esperado

Los recursos de SED-02 dejan de estar disponibles para Kevin.

Las operaciones autorizadas en SED-01 continúan funcionando.

No se necesita esperar la expiración del token.

---

## VUL-11. Enumeración de usuarios y ataques de autenticación sin límites efectivos

**Clasificación:** abuso de autenticación.  
**Severidad:** alta.

### Problema

La API revela cuentas registradas o permite cantidades excesivas de intentos de autenticación.

### Prueba

1. Comparar login de cuentas existentes e inexistentes.
2. Comparar solicitudes de recuperación y registro.
3. Medir respuestas temporales bajo condiciones controladas.
4. Ejecutar el escenario de intentos fallidos definido por RL-01 y RL-02.
5. Repetir solicitudes concurrentes.
6. Comprobar la recuperación posterior del acceso legítimo.

### Resultado seguro esperado

- Respuestas públicas equivalentes según la política.
- Límites efectivos de frecuencia.
- HTTP 429 cuando corresponda.
- Ausencia de bloqueos permanentes provocados únicamente por intentos externos.

---

## VUL-12. Almacenamiento inseguro de contraseñas y credenciales de recuperación reutilizables

**Clasificación:** protección de credenciales.  
**Severidad:** crítica.

### Problema

Las contraseñas se almacenan indebidamente o las credenciales temporales pueden producir múltiples modificaciones.

### Prueba

1. Crear dos cuentas de evaluación con la misma contraseña ficticia.
2. Inspeccionar de manera autorizada las representaciones persistentes.
3. Solicitar una recuperación.
4. Completar el cambio de contraseña.
5. Presentar nuevamente la credencial consumida.
6. Evaluar dos recuperaciones concurrentes con la misma autorización.

### Resultado seguro esperado

- No existen contraseñas originales persistidas.
- Se utiliza protección individual adecuada.
- La recuperación exitosa consume su credencial.
- Como máximo una modificación efectiva por autorización.
- Todas las sesiones anteriores quedan revocadas cuando corresponde.

---

## VUL-13. Inyección mediante filtros, búsquedas y reportes

**Clasificación:** seguridad de entradas.  
**Severidad:** crítica si permite comprometer datos.

### Problema

Información proporcionada por el consumidor modifica el significado de consultas internas.

### Prueba

1. Preparar entradas de evaluación con caracteres especiales, textos inesperados y estructuras inválidas.
2. Presentarlas en búsquedas, filtros y ordenamientos autorizados.
3. Evaluar los reportes que utilizan consultas personalizadas.
4. Comprobar que no se exponen datos ajenos ni se producen modificaciones inesperadas.

### Resultado seguro esperado

Las entradas se interpretan como datos o se rechazan correctamente.

No se exponen consultas internas, información privada ni detalles técnicos innecesarios.

### Pregunta de investigación

¿Utilizar el ORM elimina el riesgo de inyección cuando se construyen consultas SQL personalizadas de manera insegura?

---

## VUL-14. CORS, CSRF y configuración insegura de producción

**Clasificación:** configuración de seguridad.  
**Severidad:** alta.

### Problema

La configuración de producción permite exposiciones innecesarias, tráfico inseguro o solicitudes no protegidas mediante mecanismos basados en cookies.

### Prueba

1. Revisar los orígenes autorizados.
2. Evaluar solicitudes desde un origen de prueba no permitido.
3. Comprobar el comportamiento de HTTP frente a HTTPS.
4. Inspeccionar respuestas ante errores inesperados.
5. Evaluar CSRF en las interfaces que utilicen cookies de autenticación.
6. Revisar la configuración de hosts y depuración.

### Resultado seguro esperado

- HTTPS correctamente aplicado en producción.
- Depuración pública desactivada.
- Hosts y orígenes definidos explícitamente.
- Protecciones CSRF donde correspondan.
- Respuestas de error sin detalles internos sensibles.

### Pregunta de investigación

¿Qué diferencias existen entre proteger una API que utiliza encabezados Bearer y una interfaz administrativa que utiliza cookies?

---

## VUL-15. Carga y descarga insegura de comprobantes

**Clasificación:** seguridad de archivos.  
**Severidad:** alta o crítica, dependiendo del impacto.

### Problema

La API confía únicamente en los nombres de archivos, permite contenidos no admitidos o expone evidencias financieras mediante ubicaciones públicas.

### Prueba

Evaluar:

| Archivo o solicitud | Resultado esperado |
|---|---|
| PDF válido de 1 MiB | Potencialmente aceptado |
| Archivo de 6 MiB | Rechazado |
| Archivo con contenido incompatible y extensión PDF | Rechazado |
| Nombre que intenta seleccionar una ubicación no autorizada | No produce acceso ni escritura indebida |
| Descarga de comprobante ajeno | Rechazada |
| Descarga sin autenticación | Rechazada |

### Criterio de aprobación

Los archivos no podrán ejecutarse ni quedar disponibles mediante accesos no autorizados.

Los resultados no deberán depender exclusivamente de la extensión proporcionada.

---

# 5. Registro de evaluación de vulnerabilidades

El desarrollador deberá conservar una matriz de seguimiento como la siguiente.

| ID | Vulnerabilidad | Severidad | Estado inicial |
|---|---|---|---|
| VUL-01 | Firma y algoritmo inválidos | Crítica | Sin evaluar |
| VUL-02 | Secretos inseguros | Crítica | Sin evaluar |
| VUL-03 | Claims y tipos de tokens | Crítica | Sin evaluar |
| VUL-04 | Reutilización de refresh | Crítica | Sin evaluar |
| VUL-05 | Revocación inefectiva | Crítica | Sin evaluar |
| VUL-06 | Exposición de credenciales | Alta/crítica | Sin evaluar |
| VUL-07 | BOLA | Crítica | Sin evaluar |
| VUL-08 | BFLA | Crítica | Sin evaluar |
| VUL-09 | Campos protegidos modificables | Crítica | Sin evaluar |
| VUL-10 | Permisos históricos | Alta/crítica | Sin evaluar |
| VUL-11 | Enumeración y abuso | Alta | Sin evaluar |
| VUL-12 | Contraseñas y recuperación | Crítica | Sin evaluar |
| VUL-13 | Inyección | Crítica potencial | Sin evaluar |
| VUL-14 | Configuración HTTP insegura | Alta | Sin evaluar |
| VUL-15 | Archivos inseguros | Alta/crítica | Sin evaluar |

## 5.1. Condiciones de cierre

**SEC-CLOSE-01.** Una vulnerabilidad identificada deberá poseer un reporte reproducible.

**SEC-CLOSE-02.** La corrección deberá acompañarse de una prueba de regresión.

**SEC-CLOSE-03.** Una prueba exitosa en una única operación no demuestra que todas las funcionalidades relacionadas estén protegidas.

**SEC-CLOSE-04.** Las limitaciones de las pruebas deberán documentarse.

**SEC-CLOSE-05.** La revisión no constituye una certificación formal de seguridad.

---

# 6. Checklist profesional de despliegue

**Identificador:** DEP-CHECK-AC-01.

El objetivo es que ArenaControl pueda ejecutarse en un ambiente independiente, con condiciones de seguridad y operación razonables.

No se establece un proveedor de alojamiento obligatorio.

El desarrollador deberá elegir una infraestructura compatible con sus recursos económicos y objetivos de portafolio.

---

## 6.1. Repositorio y dependencias

- [ ] DEP-01. El repositorio posee una rama o versión estable identificable.
- [ ] DEP-02. Las dependencias directas están declaradas.
- [ ] DEP-03. Existe un mecanismo reproducible para instalar versiones compatibles.
- [ ] DEP-04. Se documentan las versiones utilizadas de Python, Django, DRF y PostgreSQL.
- [ ] DEP-05. Las dependencias se revisaron para identificar vulnerabilidades conocidas relevantes.
- [ ] DEP-06. Las versiones utilizadas poseen soporte adecuado para el ambiente seleccionado.
- [ ] DEP-07. El repositorio no contiene bases de datos de clientes reales.
- [ ] DEP-08. Se excluyen secretos, archivos temporales y configuraciones personales.
- [ ] DEP-09. Existe un historial comprensible de cambios.
- [ ] DEP-10. Se identifica la licencia de distribución, cuando corresponda.

---

## 6.2. Configuración de Django

- [ ] DEP-11. La depuración pública está desactivada en producción.
- [ ] DEP-12. Los hosts autorizados están configurados explícitamente.
- [ ] DEP-13. La clave secreta de Django no se encuentra publicada.
- [ ] DEP-14. Los secretos de firma JWT están administrados de manera segura.
- [ ] DEP-15. Los ambientes de desarrollo, pruebas y producción se encuentran diferenciados.
- [ ] DEP-16. Las credenciales de base de datos no están incorporadas al código fuente.
- [ ] DEP-17. Se ejecutaron las comprobaciones de despliegue proporcionadas por Django.
- [ ] DEP-18. Las advertencias relevantes de seguridad fueron resueltas o justificadas.
- [ ] DEP-19. Los mensajes de error públicos no contienen trazas internas.
- [ ] DEP-20. Se comprobó la configuración de zona horaria.

---

## 6.3. Comunicación HTTP y seguridad

- [ ] DEP-21. El ambiente público utiliza HTTPS.
- [ ] DEP-22. El certificado utilizado es válido.
- [ ] DEP-23. Las comunicaciones inseguras reciben el tratamiento previsto.
- [ ] DEP-24. Los encabezados de intermediarios HTTP se interpretan únicamente cuando su procedencia es confiable.
- [ ] DEP-25. Los orígenes CORS se limitan a los autorizados.
- [ ] DEP-26. Se revisaron las protecciones CSRF de interfaces autenticadas mediante cookies.
- [ ] DEP-27. Las respuestas con credenciales no se almacenan indebidamente en cachés compartidas.
- [ ] DEP-28. Los límites de tamaño de solicitudes se encuentran habilitados.
- [ ] DEP-29. Los límites de frecuencia funcionan en el ambiente desplegado.
- [ ] DEP-30. Los endpoints privados exigen autenticación válida.

---

## 6.4. PostgreSQL y persistencia

- [ ] DEP-31. PostgreSQL se encuentra correctamente configurado.
- [ ] DEP-32. La base de datos no está expuesta innecesariamente a Internet.
- [ ] DEP-33. Las cuentas de conexión poseen privilegios adecuados a sus responsabilidades.
- [ ] DEP-34. Las migraciones pueden ejecutarse de manera reproducible.
- [ ] DEP-35. Se comprobaron las restricciones persistentes.
- [ ] DEP-36. Los datos de demostración respetan los invariantes.
- [ ] DEP-37. Las conexiones se administran conforme a la capacidad disponible.
- [ ] DEP-38. Los reportes principales se ejecutan correctamente.
- [ ] DEP-39. Existen mediciones de las consultas representativas.
- [ ] DEP-40. Los archivos financieros conservan sus relaciones con los registros correspondientes.

---

## 6.5. Servidor de aplicación e infraestructura

- [ ] DEP-41. El ambiente público no depende del servidor de desarrollo de Django.
- [ ] DEP-42. Existe un procedimiento documentado para iniciar y detener la aplicación.
- [ ] DEP-43. Los procesos secundarios necesarios se encuentran identificados.
- [ ] DEP-44. Los trabajos diferidos pueden recuperarse después de interrupciones.
- [ ] DEP-45. Se conocen los recursos disponibles de CPU, memoria y almacenamiento.
- [ ] DEP-46. El despliegue puede actualizarse mediante un procedimiento documentado.
- [ ] DEP-47. Existe una estrategia de recuperación si una actualización falla.
- [ ] DEP-48. Los archivos persistentes no dependen exclusivamente de almacenamiento temporal.
- [ ] DEP-49. Se evaluó el comportamiento de la aplicación después de un reinicio.
- [ ] DEP-50. Las comprobaciones de salud reflejan el estado real de las dependencias críticas.

---

## 6.6. Seguridad operativa

- [ ] DEP-51. Las cuentas administrativas utilizan credenciales adecuadas.
- [ ] DEP-52. No existen cuentas administrativas públicas con contraseñas de demostración.
- [ ] DEP-53. Se ejecutaron las pruebas VUL-01 a VUL-15.
- [ ] DEP-54. Las sesiones pueden revocarse correctamente.
- [ ] DEP-55. La recuperación de contraseña no revela innecesariamente identidades registradas.
- [ ] DEP-56. Los comprobantes permanecen privados.
- [ ] DEP-57. Los logs excluyen contraseñas y JWT completos.
- [ ] DEP-58. Se documentó un procedimiento de respuesta ante secretos comprometidos.
- [ ] DEP-59. Las cuentas de demostración poseen privilegios limitados.
- [ ] DEP-60. La información de seguridad administrativa no queda expuesta públicamente.

---

## 6.7. Copias de seguridad y observabilidad

- [ ] DEP-61. Existe una política de copias de seguridad.
- [ ] DEP-62. Las copias están protegidas contra accesos no autorizados.
- [ ] DEP-63. Se realizó una restauración controlada.
- [ ] DEP-64. Se documentaron los objetivos y resultados de RPO y RTO.
- [ ] DEP-65. Los registros técnicos poseen información útil de diagnóstico.
- [ ] DEP-66. Las operaciones pueden investigarse mediante identificadores de seguimiento.
- [ ] DEP-67. Se pueden identificar errores internos y respuestas limitadas.
- [ ] DEP-68. Los incidentes críticos poseen criterios de detección.
- [ ] DEP-69. Existe seguimiento de procesos diferidos fallidos.
- [ ] DEP-70. Se conocen las limitaciones de disponibilidad del ambiente contratado.

---

## 6.8. Entrega y demostración

- [ ] DEP-71. La API puede utilizarse mediante una URL pública o ambiente demostrable controlado.
- [ ] DEP-72. OpenAPI coincide con la implementación.
- [ ] DEP-73. El README contiene instrucciones verificadas.
- [ ] DEP-74. La colección de solicitudes HTTP puede importarse y ejecutarse.
- [ ] DEP-75. Los datos sintéticos pueden reproducirse.
- [ ] DEP-76. Los flujos de demostración utilizan exclusivamente pagos simulados.
- [ ] DEP-77. Se identifica la versión demostrada.
- [ ] DEP-78. Se conservaron los resultados de pruebas automatizadas.
- [ ] DEP-79. Se documentaron las limitaciones conocidas.
- [ ] DEP-80. La entrega cumple los criterios de aceptación de la Parte 7.

---

# 7. Configuraciones que deberás ser capaz de explicar

No se proporcionan valores de implementación ni archivos de configuración completos.

| ID | Configuración o concepto | Pregunta de defensa |
|---|---|---|
| CONF-01 | DEBUG | ¿Qué información podría exponerse si permaneciera habilitado? |
| CONF-02 | SECRET_KEY | ¿Qué mecanismos de Django dependen de su protección? |
| CONF-03 | ALLOWED_HOSTS | ¿Qué problema intenta controlar? |
| CONF-04 | Configuración de base de datos | ¿Cómo se separa de las configuraciones públicas? |
| CONF-05 | Claves JWT | ¿Qué ocurre cuando deben sustituirse? |
| CONF-06 | Vigencia de access tokens | ¿Por qué se seleccionó un periodo corto? |
| CONF-07 | Vigencia de refresh tokens | ¿Cómo se aplica el límite absoluto de sesión? |
| CONF-08 | CORS | ¿Qué orígenes necesitan realmente consumir la API? |
| CONF-09 | CSRF | ¿Qué funcionalidades utilizan credenciales enviadas automáticamente? |
| CONF-10 | HTTPS | ¿Cómo se garantiza la protección del transporte? |
| CONF-11 | Intermediario HTTP | ¿Qué información de origen puede considerarse confiable? |
| CONF-12 | Paginación | ¿Cómo evita respuestas excesivamente grandes? |
| CONF-13 | Rate limiting | ¿Cómo se mantiene entre procesos independientes? |
| CONF-14 | Almacenamiento de archivos | ¿Cómo se evita su exposición pública? |
| CONF-15 | Logging | ¿Qué información debe excluirse? |
| CONF-16 | Zona horaria | ¿Cómo se preserva el significado de las fechas comerciales? |
| CONF-17 | Procesamiento diferido | ¿Qué ocurre si un proceso se detiene? |
| CONF-18 | Conexiones PostgreSQL | ¿Cómo se evita superar la capacidad disponible? |
| CONF-19 | Copias de seguridad | ¿Qué información se necesita para recuperar el servicio? |
| CONF-20 | Retención de datos | ¿Qué registros deben conservarse y durante cuánto tiempo? |

---

# 8. Integración continua y verificación de entregas

La integración continua no deberá considerarse simplemente una forma de mostrar un distintivo verde en GitHub.

## 8.1. Requerimientos de verificación automatizada

| ID | Requerimiento |
|---|---|
| CI-01 | Los cambios deberán poder evaluarse mediante un procedimiento automatizado. |
| CI-02 | El ambiente de verificación deberá instalar las dependencias declaradas. |
| CI-03 | Las pruebas críticas de persistencia deberán utilizar PostgreSQL. |
| CI-04 | Los cambios deberán comprobarse contra las reglas de formato y calidad adoptadas. |
| CI-05 | Las pruebas automatizadas deberán producir un resultado verificable. |
| CI-06 | Se deberá poder obtener un informe de cobertura. |
| CI-07 | Una prueba crítica fallida deberá impedir que la versión se presente como estable. |
| CI-08 | Las verificaciones no deberán utilizar secretos reales de producción. |
| CI-09 | Se deberán conservar resultados suficientes para investigar fallos. |
| CI-10 | El proceso de publicación deberá distinguir entre versiones verificadas y versiones en desarrollo. |

La herramienta de integración continua y su implementación quedan a decisión del desarrollador.

GitHub Actions constituye una alternativa posible, pero no es un requisito obligatorio.

---

# 9. Estructura recomendada de un README profesional

**Identificador:** README-AC-01.

El README deberá estar dirigido a un lector que no conoce el proyecto y necesita comprenderlo rápidamente.

Los apartados siguientes establecen el contenido que deberás redactar utilizando los resultados de tu implementación.

No se proporcionan afirmaciones de éxito predeterminadas.

---

## README-01. Nombre y presentación

### Contenido requerido

- Nombre del proyecto.
- Descripción breve.
- Problema empresarial.
- Estado actual.
- Tecnologías principales.

### Extensión sugerida

Entre 80 y 150 palabras.

### Criterio de calidad

El lector debe entender que ArenaControl administra reservas deportivas y que sus principales retos incluyen concurrencia, seguridad y consistencia financiera.

No deberá describirse únicamente como un sistema realizado con Django.

---

## README-02. Enlaces de demostración

Incluir, cuando estén disponibles:

| Recurso | Información requerida |
|---|---|
| API | URL del ambiente demostrable. |
| Documentación interactiva | Ubicación de OpenAPI o Swagger. |
| Colección HTTP | Ubicación del archivo de solicitudes. |
| Evidencia de pruebas | Resultados verificables. |
| Documentación técnica | Ubicación de decisiones y diagramas. |

No deberán incorporarse enlaces ficticios para aparentar que el proyecto está desplegado.

---

## README-03. Contexto empresarial

Explicar:

- Quién es Arena Norte Deportiva.
- Qué operaciones administra.
- Qué deficiencias motivaron el proyecto.
- Qué responsabilidades intervienen.
- Qué restricciones convierten el problema en un desafío técnico.

Deberá aclararse expresamente que Arena Norte Deportiva es una empresa ficticia utilizada para simular un proyecto empresarial real.

---

## README-04. Funcionalidades

Organizar las capacidades por módulos.

| Módulo | Funcionalidades que deben describirse |
|---|---|
| Identidad | Registro, verificación y recuperación. |
| Seguridad | JWT, sesiones, revocación y permisos. |
| Catálogo | Sedes, canchas, horarios y tarifas. |
| Reservas | Disponibilidad, retenciones y contratación. |
| Operaciones | Confirmación, cancelación y reprogramación. |
| Finanzas | Pagos, comprobantes y devoluciones. |
| Infraestructura | Mantenimientos y cierres. |
| Reportes | Indicadores operativos y financieros. |
| Auditoría | Reconstrucción de operaciones. |

Solo deberán presentarse como disponibles las funcionalidades realmente implementadas.

---

## README-05. Stack tecnológico

Para cada tecnología, indicar:

- Nombre.
- Versión utilizada.
- Responsabilidad dentro del proyecto.
- Motivo de incorporación.

No será suficiente enumerar tecnologías sin explicar su propósito.

Si utilizas componentes adicionales para tareas diferidas, almacenamiento, pruebas o despliegue, deberás justificar por qué son necesarios.

---

## README-06. Arquitectura general

Incluir una representación propia de los componentes del sistema.

El lector deberá identificar:

- Consumidores HTTP.
- Backend.
- Base de datos.
- Autenticación.
- Módulos comerciales.
- Procesos secundarios.
- Almacenamiento de comprobantes.
- Servicios de comunicaciones, cuando corresponda.
- Dependencias externas.

No deberá inventarse una arquitectura distribuida que no corresponda a la implementación.

El diagrama deberá ser elaborado por el desarrollador.

---

## README-07. Modelo de datos

Incluir:

- Diagrama entidad-relación elaborado por el desarrollador.
- Descripción de las principales entidades.
- Relaciones relevantes.
- Restricciones comerciales esenciales.
- Decisiones de persistencia.
- Ubicación del diccionario de datos.

El README no necesita reproducir todos los atributos del modelo físico.

Los detalles extensos deberán quedar en documentos complementarios.

---

## README-08. Decisiones técnicas relevantes

Presentar entre cinco y ocho decisiones importantes.

Como mínimo deberán considerarse:

| ID | Tema |
|---|---|
| README-D01 | Prevención de reservas concurrentes incompatibles. |
| README-D02 | Administración y revocación de sesiones JWT. |
| README-D03 | Autorización por objeto y sede. |
| README-D04 | Idempotencia de operaciones sensibles. |
| README-D05 | Integridad de pagos y devoluciones. |
| README-D06 | Conservación del historial comercial. |
| README-D07 | Consultas financieras complejas. |
| README-D08 | Recuperación de procesos secundarios. |

Cada decisión deberá responder:

1. ¿Qué problema resuelve?
2. ¿Qué alternativa fue seleccionada?
3. ¿Por qué fue seleccionada?
4. ¿Qué limitaciones introduce?
5. ¿Cómo se verificó?

---

## README-09. Instalación

La documentación deberá permitir preparar el proyecto desde un ambiente independiente.

Incluir:

- Requisitos del sistema.
- Dependencias necesarias.
- Preparación de PostgreSQL.
- Configuración del ambiente.
- Procedimiento de instalación.
- Aplicación de migraciones.
- Preparación de datos iniciales.
- Inicio del servicio.
- Comprobación de funcionamiento.

Las instrucciones concretas deberán corresponder a tu implementación.

Este documento no establece comandos de instalación.

---

## README-10. Configuración del ambiente

Documentar las configuraciones necesarias mediante una tabla.

| Variable o grupo | Propósito | Obligatoria | Valor de ejemplo seguro |
|---|---|---|---|
| Configuración Django | Comportamiento de aplicación | Según diseño | Ficticio |
| Base de datos | Conexión PostgreSQL | Sí | Ficticio |
| JWT | Emisión y validación | Sí | Marcador |
| Correo | Verificación y recuperación | Según ambiente | Marcador |
| Almacenamiento | Comprobantes | Según diseño | Marcador |
| Procesos diferidos | Recuperación y tareas | Según diseño | Marcador |

No deberán incluirse contraseñas, claves API o secretos reales.

---

## README-11. Uso de la API

Incluir los recorridos principales:

1. Registrar una identidad.
2. Verificar correo.
3. Iniciar sesión.
4. Renovar credenciales.
5. Consultar disponibilidad.
6. Cotizar.
7. Crear una reserva.
8. Reconocer un pago.
9. Consultar el estado financiero.
10. Cancelar o finalizar una reserva.
11. Consultar indicadores autorizados.

Para cada recorrido, indicar los endpoints utilizados y dónde encontrar sus contratos completos.

No será necesario reproducir los 77 endpoints dentro del README si OpenAPI proporciona esa información.

---

## README-12. Seguridad

Describir únicamente mecanismos realmente implementados y evaluados.

Incluir:

- Ciclo de vida de credenciales.
- Rotación y revocación.
- Autorización.
- Protección de contraseñas.
- Control de frecuencia.
- Protección de archivos.
- Gestión de secretos.
- Limitaciones conocidas.

Evitar afirmaciones absolutas como:

> La aplicación es completamente segura.

Utilizar afirmaciones comprobables:

> Se evaluó la revocación de sesiones mediante las pruebas correspondientes, cuyos resultados se encuentran documentados.

---

## README-13. Pruebas

Incluir:

- Tipos de pruebas disponibles.
- Procedimiento de ejecución.
- Dependencias necesarias.
- Cobertura observada.
- Resultados de pruebas críticas.
- Ubicación de informes.
- Limitaciones del ambiente.

### Tabla recomendada de evidencia

| Escenario | Resultado observado | Evidencia |
|---|---|---|
| Competencia por una misma cancha | Pendiente de medición | CP-024 |
| Rotación concurrente de refresh | Pendiente de medición | CP-011 |
| Aprobación concurrente de comprobante | Pendiente de medición | CP-034 |
| Revocación inmediata de sesión | Pendiente de medición | CP-012 |
| Restauración controlada | Pendiente de medición | CP-073 |

Sustituir los valores pendientes únicamente después de ejecutar las pruebas.

---

## README-14. Rendimiento

Documentar:

- Características del ambiente.
- Volumen de datos.
- Tipo de carga.
- Cantidad de solicitudes.
- Percentiles de respuesta.
- Proporción de errores.
- Consultas analizadas.
- Mejoras obtenidas.
- Limitaciones.

### Tabla de resultados

| Indicador | Objetivo | Resultado observado |
|---|---:|---|
| Disponibilidad de una fecha, p95 | 400 ms | Pendiente |
| Creación de reserva, p95 | 800 ms | Pendiente |
| Renovación JWT, p95 | 350 ms | Pendiente |
| Reporte mensual, p95 | 2 s | Pendiente |
| Carga sostenida | 50 solicitudes/s | Pendiente |
| Errores internos inesperados | Menos de 0,5% | Pendiente |
| Dobles reservas | 0 | Pendiente |

Los resultados no deberán inventarse para mejorar la presentación del portafolio.

---

## README-15. Datos de demostración

Indicar:

- Cómo se prepara DATASET-AC-01.
- Qué representan sus registros.
- Cómo se genera DATASET-AC-03.
- Cómo se ejecutan escenarios adversariales.
- Qué totales permiten comprobar su integridad.
- Cómo se eliminan y reconstruyen los datos de evaluación.

Debe aclararse que los nombres, correos y transacciones son ficticios.

---

## README-16. Limitaciones y trabajo futuro

Documentar aspectos como:

- Funcionalidades todavía no implementadas.
- Ambigüedades comerciales aplazadas.
- Restricciones del ambiente de despliegue.
- Dependencias simuladas.
- Limitaciones de rendimiento.
- Extensiones opcionales pendientes.

Reconocer limitaciones demuestra comprensión del producto y evita presentar una capacidad no verificada.

---

## README-17. Autoría y licencia

Incluir:

- Nombre del desarrollador.
- Perfil profesional.
- Enlace a GitHub.
- Enlace a LinkedIn, si se dispone de uno.
- Licencia aplicable.
- Reconocimiento de dependencias y recursos relevantes.

No deberá atribuirse al desarrollador la creación de bibliotecas o componentes externos.

---

# 10. Orden final sugerido para el README

| Posición | Sección |
|---:|---|
| 1 | Nombre del proyecto |
| 2 | Descripción y problema empresarial |
| 3 | Demostración y documentación |
| 4 | Funcionalidades |
| 5 | Stack tecnológico |
| 6 | Arquitectura |
| 7 | Modelo de datos |
| 8 | Decisiones técnicas |
| 9 | Instalación |
| 10 | Configuración |
| 11 | Uso de la API |
| 12 | Seguridad |
| 13 | Pruebas |
| 14 | Rendimiento |
| 15 | Datos de demostración |
| 16 | Limitaciones y roadmap |
| 17 | Autoría y licencia |

Un README profesional debe proporcionar una visión comprensible del proyecto sin convertirse en una copia completa del SRS.

---

# 11. Documentación complementaria recomendada

El desarrollador deberá organizar la documentación de manera que pueda recuperarla después de varios meses sin depender de conversaciones anteriores.

| ID | Documento sugerido | Contenido |
|---|---|---|
| DOC-01 | README.md | Presentación, instalación y uso. |
| DOC-02 | docs/requirements/01-contexto-alcance.md | Parte 1 del SRS. |
| DOC-03 | docs/requirements/02-historias-usuario.md | Parte 2 del SRS. |
| DOC-04 | docs/requirements/03-reglas-negocio.md | Parte 3 del SRS. |
| DOC-05 | docs/requirements/04-seguridad-rnf.md | Parte 4 del SRS. |
| DOC-06 | docs/requirements/05-entidades-api.md | Parte 5 del SRS. |
| DOC-07 | docs/requirements/06-reportes-sql.md | Parte 6 del SRS. |
| DOC-08 | docs/requirements/07-plan-evaluacion.md | Parte 7 del SRS. |
| DOC-09 | docs/requirements/08-entrevistas-cierre.md | Parte 8 del SRS. |
| DOC-10 | docs/domain/glossary.md | Glosario actualizado. |
| DOC-11 | docs/domain/data-dictionary.md | Diccionario de datos propio. |
| DOC-12 | docs/domain/erd | Diagrama entidad-relación propio. |
| DOC-13 | docs/architecture/ | Registro de decisiones ADR. |
| DOC-14 | docs/testing/ | Resultados de pruebas. |
| DOC-15 | docs/security/ | Evaluación de vulnerabilidades. |
| DOC-16 | docs/performance/ | Mediciones y planes de ejecución. |
| DOC-17 | docs/deployment/ | Procedimientos operativos. |
| DOC-18 | docs/client-decisions.md | Resolución de ambigüedades. |
| DOC-19 | docs/changelog.md | Cambios relevantes del proyecto. |
| DOC-20 | docs/known-issues.md | Defectos y limitaciones conocidas. |

La estructura anterior corresponde únicamente a documentación.

No determina cómo deberán organizarse las aplicaciones, modelos o componentes Python.

---

# 12. Guion para demostrar ArenaControl en una entrevista

**Identificador:** DEMO-AC-01.

**Duración objetivo:** 12 minutos.

La demostración deberá mostrar resultados reales y no limitarse a navegar por documentación o enumerar tecnologías.

| Tiempo | ID | Actividad |
|---|---|---|
| 00:00–01:00 | DEMO-01 | Presentar problema empresarial. |
| 01:00–02:00 | DEMO-02 | Explicar arquitectura y modelo de datos. |
| 02:00–04:00 | DEMO-03 | Demostrar autenticación y revocación JWT. |
| 04:00–06:00 | DEMO-04 | Demostrar concurrencia de reservas. |
| 06:00–08:00 | DEMO-05 | Demostrar pagos e idempotencia. |
| 08:00–09:30 | DEMO-06 | Demostrar autorización por objeto. |
| 09:30–11:00 | DEMO-07 | Mostrar reportes y rendimiento. |
| 11:00–12:00 | DEMO-08 | Presentar decisiones y limitaciones. |

---

## DEMO-01. Presentación del problema

Explicar que Arena Norte administra tres sedes y ocho canchas en el escenario inicial.

Describir cómo una administración manual puede producir conflictos de disponibilidad, errores financieros y dificultades para reconstruir operaciones.

No dedicar la mayor parte del tiempo a explicar qué es Django.

---

## DEMO-02. Arquitectura

Mostrar la representación elaborada durante el desarrollo.

Explicar cómo se distinguen las responsabilidades de identidad, operaciones comerciales, persistencia y procesamiento secundario.

Seleccionar una decisión de diseño que haya requerido considerar más de una alternativa.

---

## DEMO-03. Sesiones JWT

Mostrar:

1. Inicio de sesión.
2. Acceso a un recurso privado.
3. Renovación de credenciales.
4. Revocación.
5. Rechazo del access token anterior.

Si existe tiempo, demostrar reutilización de refresh y revocación de la sesión comprometida.

No mostrar valores completos de credenciales en grabaciones públicas.

---

## DEMO-04. Concurrencia de reservas

Preparar una cancha libre.

Ejecutar solicitudes simultáneas sobre el mismo intervalo.

Mostrar:

- Cantidad de solicitudes.
- Cantidad de compromisos establecidos.
- Conflictos reconocidos.
- Estado final de persistencia.

Este escenario debe corresponder a una prueba real.

No utilizar únicamente solicitudes enviadas manualmente una después de otra para afirmar que se comprobó concurrencia.

---

## DEMO-05. Consistencia financiera

Mostrar una reserva de $90.000.

Registrar un anticipo simulado de $30.000.

Repetir la operación con la misma identificación idempotente.

Demostrar que:

- El pago efectivo sigue siendo de $30.000.
- El saldo continúa siendo de $60.000.
- No existe un segundo movimiento financiero.

---

## DEMO-06. Autorización

Autenticar dos clientes diferentes.

Mostrar que cada uno puede consultar sus recursos.

Intentar consultar una reserva ajena desde una de las cuentas.

Demostrar el rechazo y explicar por qué conocer el identificador no constituye autorización.

---

## DEMO-07. Reportes

Mostrar el reporte financiero de enero utilizando DATASET-AC-01.

Demostrar que los resultados distinguen dinero recibido, dinero devuelto y flujo neto.

Presentar una consulta analizada y, si existe una optimización, mostrar mediciones antes y después.

---

## DEMO-08. Cierre técnico

Explicar:

- El problema más difícil que resolviste.
- Una decisión que modificarías.
- Una limitación conocida.
- Una extensión que desarrollarías posteriormente.

No presentar la ausencia de problemas conocidos como evidencia de ausencia de defectos.

---

# 13. Preguntas que deberás poder responder sobre tu propio código

Estas preguntas no tienen una respuesta predeterminada porque dependen de tus decisiones.

El revisor deberá utilizarlas cuando inspeccione tu implementación.

| ID | Pregunta de defensa |
|---|---|
| DEF-01 | ¿Qué archivo contiene la decisión principal de disponibilidad? |
| DEF-02 | ¿Dónde se determina el precio definitivo de una reserva? |
| DEF-03 | ¿Qué garantiza que una regla no pueda eludirse utilizando otro endpoint? |
| DEF-04 | ¿Qué ocurre si una modificación se realiza desde una interfaz administrativa? |
| DEF-05 | ¿Cuáles son los límites de tus transacciones críticas? |
| DEF-06 | ¿Qué sucede si dos procesos compiten por la misma credencial? |
| DEF-07 | ¿Dónde se comprueba la titularidad de una reserva? |
| DEF-08 | ¿Cómo se aplica una retirada de permisos? |
| DEF-09 | ¿Qué pasa cuando la base de datos no está disponible? |
| DEF-10 | ¿Qué operaciones pueden reintentarse sin efectos adicionales? |
| DEF-11 | ¿Qué campos decidiste calcular y cuáles persistir? |
| DEF-12 | ¿Cómo conservas precios históricos? |
| DEF-13 | ¿Qué evita que un comprobante se reconozca dos veces? |
| DEF-14 | ¿Qué ocurre si falla una reprogramación? |
| DEF-15 | ¿Qué garantiza que una devolución no supere su límite? |
| DEF-16 | ¿Cómo se identifican retenciones vencidas? |
| DEF-17 | ¿Qué ocurre si los procesos diferidos permanecen detenidos durante una hora? |
| DEF-18 | ¿Qué datos conserva la auditoría? |
| DEF-19 | ¿Cómo comprobaste que los reportes no multiplican importes? |
| DEF-20 | ¿Cuál es la consulta más costosa de tu implementación? |
| DEF-21 | ¿Qué índice produjo una mejora demostrable? |
| DEF-22 | ¿Qué pruebas necesitan PostgreSQL específicamente? |
| DEF-23 | ¿Qué defectos todavía podrían existir pese a tus pruebas? |
| DEF-24 | ¿Qué aspectos de tu arquitectura dificultarían convertirla en una plataforma multempresa? |
| DEF-25 | Si tuvieras que eliminar una capa o dependencia, ¿cuál evaluarías primero y por qué? |

El objetivo es evaluar comprensión práctica, no memorización.

---

# 14. Presentación del proyecto en una hoja de vida

## 14.1. Información mínima

**Nombre:** ArenaControl API.

**Tipo:** proyecto personal de ingeniería de software.

**Tecnologías:** tecnologías efectivamente utilizadas.

**Enlace:** repositorio o demostración disponible.

**Descripción:** problema empresarial y retos técnicos resueltos.

## 14.2. Evidencia que puede incorporarse

Una vez obtenidos los resultados reales, el desarrollador podrá describir logros cuantificables relacionados con:

- Cantidad de endpoints implementados.
- Cantidad de pruebas automatizadas.
- Cobertura observada.
- Solicitudes concurrentes evaluadas.
- Ausencia de violaciones en los escenarios comprobados.
- Volumen de datos utilizado en las pruebas.
- Mejoras medidas en consultas.
- Cantidad de reportes disponibles.

## 14.3. Formato de descripción profesional

La descripción final podrá construirse siguiendo esta estructura:

**ArenaControl API — Backend Developer | Proyecto personal**

Desarrollo de una API REST para gestión de reservas deportivas, con autenticación JWT, autorización por recurso, operaciones comerciales y reportes financieros.

- Implementación de [funcionalidad realmente desarrollada] utilizando [tecnología o mecanismo].
- Validación de [escenario crítico] mediante [cantidad real de pruebas o solicitudes].
- Optimización de [consulta representativa], obteniendo [resultado medido].
- Documentación y despliegue mediante [herramientas efectivamente utilizadas].

Los marcadores deberán sustituirse por información verificable.

No deberán utilizarse las cifras objetivo del SRS como si fueran resultados ya alcanzados.

---

# 15. Errores frecuentes al defender un proyecto junior

| ID | Error | Por qué perjudica la evaluación |
|---|---|---|
| ERR-INT01 | Enumerar tecnologías sin justificar su selección. | No demuestra criterio técnico. |
| ERR-INT02 | Presentar un CRUD como arquitectura empresarial compleja. | Exagera las capacidades reales. |
| ERR-INT03 | Afirmar que JWT cifra todos los datos. | Evidencia confusión criptográfica. |
| ERR-INT04 | Confundir autenticación con autorización. | Indica desconocimiento de controles esenciales. |
| ERR-INT05 | Afirmar que CORS protege contra cualquier cliente HTTP. | Confunde restricciones del navegador con seguridad del servidor. |
| ERR-INT06 | Considerar suficiente una validación anterior a una escritura concurrente. | Ignora condiciones de carrera. |
| ERR-INT07 | Afirmar que una transacción resuelve automáticamente toda concurrencia. | Confunde atomicidad con aislamiento. |
| ERR-INT08 | Considerar que UUID elimina accesos no autorizados. | Sustituye permisos por dificultad de adivinación. |
| ERR-INT09 | No distinguir pagos efectivos de comprobantes. | Evidencia modelado financiero insuficiente. |
| ERR-INT10 | No poder explicar las consultas generadas por el ORM. | Demuestra dependencia excesiva de abstracciones. |
| ERR-INT11 | Crear índices indiscriminadamente. | Ignora costos de mantenimiento. |
| ERR-INT12 | Afirmar que cobertura alta equivale a ausencia de errores. | Confunde cobertura con calidad de pruebas. |
| ERR-INT13 | Mostrar datos o credenciales reales durante una demostración. | Evidencia prácticas inseguras. |
| ERR-INT14 | Utilizar resultados inventados de rendimiento. | Compromete la credibilidad profesional. |
| ERR-INT15 | Incorporar código generado que no puede explicar. | Impide evaluar comprensión y capacidad de mantenimiento. |

---

# 16. Fuentes de consulta para estudiar independientemente

Las siguientes referencias deberán utilizarse como material técnico de estudio y apoyo a decisiones.

Se recomienda consultar la documentación correspondiente a las versiones realmente utilizadas en el proyecto.

## 16.1. Python y Django

| ID | Recurso |
|---|---|
| REF-01 | Documentación oficial de Python: https://docs.python.org/3/ |
| REF-02 | Documentación oficial de Django: https://docs.djangoproject.com/ |
| REF-03 | Documentación de Django REST Framework: https://www.django-rest-framework.org/ |
| REF-04 | Documentación de Simple JWT: https://django-rest-framework-simplejwt.readthedocs.io/ |

Simple JWT se incluye como recurso de estudio y posible dependencia. No se establece que sus funcionalidades predeterminadas satisfagan automáticamente todos los requisitos de ArenaControl.

## 16.2. Bases de datos

| ID | Recurso |
|---|---|
| REF-05 | Documentación oficial de PostgreSQL: https://www.postgresql.org/docs/ |
| REF-06 | PostgreSQL — Control de concurrencia |
| REF-07 | PostgreSQL — Restricciones de integridad |
| REF-08 | PostgreSQL — Tipos de rango |
| REF-09 | PostgreSQL — Índices |
| REF-10 | PostgreSQL — Planes de ejecución |
| REF-11 | PostgreSQL — Funciones de ventana |

Los capítulos REF-06 a REF-11 deberán consultarse dentro de la documentación de la versión instalada.

## 16.3. Seguridad

| ID | Recurso |
|---|---|
| REF-12 | RFC 7519 — JSON Web Token |
| REF-13 | RFC 8725 — JSON Web Token Best Current Practices: https://datatracker.ietf.org/doc/html/rfc8725 |
| REF-14 | RFC 9700 — Best Current Practice for OAuth 2.0 Security: https://datatracker.ietf.org/doc/html/rfc9700 |
| REF-15 | OWASP API Security: https://owasp.org/www-project-api-security/ |
| REF-16 | OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/ |
| REF-17 | OWASP REST Security Cheat Sheet |
| REF-18 | OWASP Password Storage Cheat Sheet |
| REF-19 | OWASP Authentication Cheat Sheet |
| REF-20 | OWASP File Upload Cheat Sheet |

RFC 9700 se utiliza como referencia para estudiar políticas de renovación y protección de credenciales. Esto no convierte automáticamente ArenaControl en una implementación completa de OAuth 2.0.

## 16.4. Documentación y calidad

| ID | Recurso |
|---|---|
| REF-21 | OpenAPI Specification: https://spec.openapis.org/oas/latest.html |
| REF-22 | Conventional Commits: https://www.conventionalcommits.org/ |
| REF-23 | Documentación de Git: https://git-scm.com/doc |
| REF-24 | Documentación de pytest: https://docs.pytest.org/ |
| REF-25 | Documentación de coverage.py: https://coverage.readthedocs.io/ |

---

# 17. Orden de investigación recomendado

La siguiente ruta permite estudiar los conceptos necesarios a medida que se desarrolla cada sprint.

No constituye una solución técnica del proyecto.

## EST-01. Antes del Sprint 1

- Modelo de autenticación de Django.
- Usuarios y administradores de usuarios.
- Almacenamiento seguro de contraseñas.
- Autenticación de DRF.
- Permisos de DRF.
- JWT y claims.
- Access tokens y refresh tokens.
- Revocación y rotación.
- Pruebas de autenticación.

## EST-02. Antes del Sprint 2

- Restricciones de base de datos.
- Validaciones de Django.
- Transacciones.
- Niveles de aislamiento.
- Bloqueos.
- Representación temporal.
- Tipos de rango de PostgreSQL.
- Condiciones de carrera.
- Pruebas concurrentes.

## EST-03. Antes del Sprint 3

- Máquinas de estados.
- Integridad de operaciones compuestas.
- Idempotencia.
- Manejo de importes monetarios.
- Relaciones financieras.
- Autorización por objeto.
- Protección de archivos.
- Pruebas de fallos.

## EST-04. Antes del Sprint 4

- Procesamiento de tareas diferidas.
- Reintentos.
- Recuperación de operaciones interrumpidas.
- Consistencia entre transacciones y efectos externos.
- Auditoría.
- Observabilidad.
- Gestión de incidentes.
- Consolidación de intervalos.

## EST-05. Antes del Sprint 5

- JOIN y agregaciones.
- Subconsultas.
- CTE.
- Funciones de ventana.
- Índices.
- Planes de ejecución.
- Optimización del ORM.
- Pruebas de carga.
- Copias de seguridad.
- Despliegue seguro.

---

# 18. Registro maestro de puntos pendientes de aclaración

## 18.1. Ambigüedades del producto principal

| ID | Tema | Momento máximo de revisión |
|---|---|---|
| PA-01 | Duraciones y preparación de canchas | SP-02 |
| PA-02 | Clientes sin cuenta | SP-01 |
| PA-03 | Reservas recurrentes | SP-02 |
| PA-04 | Circunstancias climáticas | SP-04 |
| PA-05 | Transferencia de titularidad | SP-03 |
| PA-06 | Acaparamiento y abuso comercial | SP-02 |
| PA-07 | Correcciones administrativas | SP-03 |
| PA-08 | Contratación de múltiples canchas | SP-02 |
| PA-09 | Horarios nocturnos | SP-02 |
| PA-10 | Cancelaciones después de reprogramar | SP-03 |
| PA-11 | Comprobantes próximos al vencimiento | SP-03 |
| PA-12 | Saldos reutilizables | SP-04 |
| PA-13 | Pagos revertidos | SP-04 |
| PA-14 | Crédito empresarial | SP-03 |
| PA-15 | Reportes históricos | SP-05 |
| PA-16 | Roles múltiples | SP-01 |
| PA-17 | Autenticación multifactor | SP-01 |
| PA-18 | Cantidad máxima de sesiones | SP-01 |
| PA-19 | Eliminación y anonimización | SP-01 |
| PA-20 | Política de reutilización de refresh | SP-01 |
| PA-21 | Promociones durante reprogramaciones | SP-03 |
| PA-22 | Reservas gratuitas | SP-02 |
| PA-23 | Reprogramaciones con anticipo adicional | SP-03 |
| PA-24 | Horarios específicos por cancha | SP-02 |
| PA-25 | Rentabilidad real | SP-05 |
| PA-26 | Medición de utilización | SP-05 |
| PA-27 | Clasificación de clientes frecuentes | SP-05 |
| PA-28 | Reportes de cuentas desactivadas | SP-05 |

## 18.2. Ambigüedades de extensiones opcionales

| ID | Tema | Momento de revisión |
|---|---|---|
| PA-29 | Prioridad de lista de espera | EXT-01 |
| PA-30 | Política de aceptación financiera externa | EXT-02 |
| PA-31 | Identidades multempresa | EXT-03 |

## 18.3. Formato de resolución

**Identificador:** DEC-PA-XXX.

**Punto a aclarar con el cliente:** PA-XX.

**Pregunta formulada:**

Pendiente.

**Respuesta del cliente:**

Pendiente.

**Ejemplo comercial aprobado:**

Pendiente.

**Requerimientos afectados:**

Pendiente.

**Cambios en casos de prueba:**

Pendiente.

**Estado:**

Abierto / Resuelto / Aplazado / Fuera del alcance.

Las ambigüedades no se consideran resueltas únicamente porque el desarrollador prefiera una alternativa técnica.

---

# 19. Protocolo de interacción con el cliente ficticio

Durante el desarrollo, el asistente podrá asumir el papel de los responsables empresariales identificados en la Parte 1.

## CLI-01. Consultas comerciales

Carlos Mendoza responderá preguntas relacionadas con:

- Alcance comercial.
- Expansión.
- Políticas empresariales.
- Prioridades.
- Aprobación de cambios.

## CLI-02. Consultas operativas

Laura Ramírez responderá preguntas sobre:

- Horarios.
- Disponibilidad.
- Reprogramaciones.
- Cancelaciones.
- Asistencia.
- Mantenimiento.

## CLI-03. Consultas financieras

Miguel Contreras responderá preguntas sobre:

- Anticipos.
- Pagos.
- Comprobantes.
- Penalizaciones.
- Devoluciones.
- Reportes financieros.

## CLI-04. Consultas técnicas

Sebastián Duarte responderá preguntas relacionadas con:

- Seguridad.
- Requisitos de operación.
- Auditoría.
- Protección de datos.
- Capacidad y disponibilidad.

El cliente podrá definir qué necesita el negocio y qué riesgos está dispuesto a aceptar.

No deberá asumir automáticamente la responsabilidad de decidir cómo se implementará cada componente del software.

---

# 20. Prompt reutilizable para consultar ambigüedades

El desarrollador podrá conservar el siguiente texto y utilizarlo en una conversación independiente junto con los documentos relevantes del SRS.

---

Actúa como representante de Arena Norte Deportiva S.A.S., cliente ficticio del proyecto ArenaControl API.

Te proporcionaré el SRS y uno o varios puntos a aclarar con el cliente.

Debes responder desde la perspectiva del negocio, utilizando ejemplos concretos y respetando las reglas comerciales ya aprobadas.

No me proporciones código, modelos Django, consultas SQL, diagramas entidad-relación resueltos ni una arquitectura completa.

Para cada decisión indica:

1. Identificador de la ambigüedad.
2. Decisión comercial.
3. Justificación.
4. Ejemplo numérico.
5. Excepciones.
6. Requerimientos afectados.
7. Casos de aceptación nuevos o modificados.
8. Restricciones que todavía continúan abiertas.

Si la decisión contradice un requerimiento anterior, identifica expresamente la contradicción y establece una solicitud de cambio.

Mi responsabilidad es diseñar la solución técnica.

---

# 21. Prompt reutilizable para revisión técnica de un sprint

El siguiente texto deberá conservarse junto con la rúbrica RUB-AC-01 y los documentos del SRS.

Puede utilizarse en otra conversación, incluso cuando el asistente no disponga del historial original.

---

Actúa como líder técnico senior especializado en Python, Django, Django REST Framework, PostgreSQL, seguridad de APIs REST y arquitectura backend.

Estoy desarrollando ArenaControl API, un proyecto individual de portafolio basado en el SRS adjunto.

Evalúa el sprint que te indique utilizando la rúbrica correspondiente de la Parte 7.

Revisa el código, documentación, modelo de datos, pruebas y decisiones que te proporcione.

Tus responsabilidades son:

1. Asignar una calificación sobre 100 puntos utilizando la rúbrica.
2. Identificar vulnerabilidades, defectos, malas prácticas y problemas de arquitectura.
3. Clasificar cada hallazgo como crítico, alto, medio o bajo.
4. Referenciar el archivo, componente y requerimiento incumplido.
5. Explicar las consecuencias comerciales y técnicas.
6. Identificar problemas de concurrencia, persistencia y consistencia.
7. Revisar autenticación JWT, revocación y permisos.
8. Evaluar la calidad y suficiencia de las pruebas.
9. Diferenciar problemas comprobados de riesgos inferidos.
10. Formular preguntas para que justifique mis decisiones.

REGLAS PEDAGÓGICAS:

- No me entregues inicialmente la implementación corregida.
- No reescribas automáticamente mis archivos.
- No me proporciones código completo como primera respuesta.
- Utiliza pistas progresivas.
- Propón escenarios que permitan reproducir el defecto.
- Solicita que explique mi razonamiento.
- Proporciona una solución detallada únicamente cuando la solicite expresamente.
- No apruebes funcionalidades críticas basándote solo en la apariencia del código.
- No afirmes haber ejecutado pruebas que realmente no ejecutaste.

FORMATO DE RESPUESTA:

1. Resumen de la evaluación.
2. Calificación por categoría.
3. Estado de aprobación.
4. Hallazgos críticos.
5. Hallazgos altos.
6. Hallazgos medios y bajos.
7. Pruebas faltantes.
8. Pistas de corrección.
9. Preguntas de defensa.
10. Plan priorizado de mejora.
11. Limitaciones de la revisión.

Mi objetivo es aprender a diseñar y defender soluciones de ingeniería de software, no obtener una aplicación generada completamente por inteligencia artificial.

---

# 22. Inventario de la especificación completa

| Documento | Contenido principal |
|---|---|
| SRS-AC-001 | Contexto empresarial, alcance, usuarios y permisos. |
| SRS-AC-002 | 40 historias de usuario con criterios de aceptación. |
| SRS-AC-003 | Reglas comerciales, invariantes y casos borde. |
| SRS-AC-004 | Seguridad, autenticación y requisitos no funcionales. |
| SRS-AC-005 | 30 entidades conceptuales y 77 endpoints. |
| SRS-AC-006 | 14 reportes, 50 ejercicios SQL y tres conjuntos de datos. |
| SRS-AC-007 | Cinco sprints, 75 pruebas principales, rúbrica y extensiones. |
| SRS-AC-008 | Entrevistas, vulnerabilidades, despliegue y presentación profesional. |

## 22.1. Indicadores del alcance documental

| Elemento | Cantidad |
|---|---:|
| Sedes iniciales | 3 |
| Canchas iniciales | 8 |
| Roles registrados | 5 |
| Historias principales | 40 |
| Entidades conceptuales | 30 |
| Endpoints iniciales | 77 |
| Requisitos de seguridad de la Parte 4 | 90 |
| Requisitos no funcionales | 76 |
| Flujos de autenticación | 12 |
| Políticas de limitación HTTP | 22 |
| Reportes empresariales | 14 |
| Ejercicios SQL | 50 |
| Casos principales de aceptación | 75 |
| Escenarios adversariales de datos | 25 |
| Preguntas principales de entrevista | 30 |
| Vulnerabilidades de evaluación | 15 |
| Verificaciones de despliegue | 80 |
| Ambigüedades del producto principal | 28 |
| Ambigüedades de extensiones | 3 |
| Extensiones opcionales | 3 |

Las cantidades corresponden al alcance documental, no al estado de implementación.

---

# 23. Consideraciones finales de alcance

## CIERRE-01. Naturaleza del proyecto

ArenaControl es una simulación empresarial con exigencias técnicas orientadas al aprendizaje y desarrollo de portafolio.

La empresa, sus empleados, clientes y operaciones comerciales son ficticios.

## CIERRE-02. Independencia técnica

El SRS especifica comportamientos, restricciones y resultados.

No establece una solución única de arquitectura, persistencia, concurrencia o seguridad.

## CIERRE-03. Prioridad de aprendizaje

Se deberá priorizar comprender los mecanismos utilizados, especialmente:

- Autenticación JWT.
- Sesiones y revocación.
- Autorización.
- PostgreSQL.
- Integridad.
- Transacciones.
- Concurrencia.
- Consultas complejas.
- Pruebas.

## CIERRE-04. Control del alcance

La cantidad de funcionalidades y pruebas excede la de un proyecto CRUD introductorio.

Las 300 horas de planificación constituyen una estimación inicial y pueden resultar insuficientes para un desarrollador individual que simultáneamente aprende nuevas tecnologías.

Cualquier reducción del alcance deberá quedar registrada.

No deberá eliminarse silenciosamente una condición crítica de seguridad o consistencia para reducir el esfuerzo.

## CIERRE-05. Consistencia documental

Antes de consolidar la implementación deberán revisarse:

- Los puntos pendientes PA.
- Los contratos que requieren precisiones adicionales.
- Las posibles contradicciones entre documentos.
- Las decisiones comerciales aprobadas.
- Las condiciones de las extensiones opcionales.

El SRS representa una base de trabajo evolutiva.

Las ambigüedades intencionales deben resolverse mediante levantamiento de requerimientos. Las contradicciones accidentales deben corregirse documentalmente.

## CIERRE-06. Evidencia de implementación

Ningún requisito se considerará satisfecho simplemente porque se encuentra descrito en este documento.

La aceptación depende de resultados observados y verificables.

## CIERRE-07. Uso de inteligencia artificial

El desarrollador podrá utilizar herramientas de inteligencia artificial como apoyo para:

- Estudiar conceptos.
- Investigar documentación.
- Revisar decisiones.
- Analizar errores.
- Formular casos de prueba.
- Obtener retroalimentación.

Deberá evitar depender exclusivamente de una herramienta para explicar, modificar o mantener su propia implementación.

## CIERRE-08. Condición profesional final

El resultado esperado no consiste en acumular la mayor cantidad de tecnologías.

Consiste en construir una aplicación cuyas decisiones, garantías y limitaciones puedan ser explicadas y defendidas por su desarrollador.

---

# 24. Estado inicial del proyecto

| Elemento | Estado |
|---|---|
| Especificación del negocio | Elaborada |
| Historias de usuario | Documentadas |
| Reglas comerciales | Documentadas |
| Contrato inicial de API | Documentado |
| Requisitos de seguridad | Documentados |
| Banco de ejercicios SQL | Preparado |
| Plan de trabajo | Preparado |
| Rúbrica técnica | Definida |
| Ambigüedades comerciales | Pendientes de resolución |
| Modelo entidad-relación | Pendiente de elaboración |
| Arquitectura técnica definitiva | Pendiente de decisión |
| Modelos Django | Pendientes de implementación |
| Código fuente | Pendiente de implementación |
| Pruebas automatizadas | Pendientes de ejecución |
| Despliegue | Pendiente |
| Evaluación profesional | Pendiente |

---

# 25. Aprobación inicial del encargo

**Identificador:** ACT-AC-000.

**Cliente:** Arena Norte Deportiva S.A.S.

**Producto solicitado:** ArenaControl API.

**Responsable de desarrollo:** estudiante de sexto semestre de Ingeniería de Sistemas.

**Tecnologías principales:** Python, Django, Django REST Framework y PostgreSQL.

**Condición de inicio:** revisión del alcance y levantamiento de las ambigüedades que afecten SP-01.

**Condición de aceptación:** cumplimiento de EV-FINAL-01 y de los criterios establecidos en RUB-AC-01.

**Estado:** autorizado para iniciar el análisis y diseño propios del desarrollador dentro de la simulación.

---

**FIN DE LA PARTE 8 DE 8**

**FIN DE LA ESPECIFICACIÓN DE REQUERIMIENTOS DE ARENACONTROL API**