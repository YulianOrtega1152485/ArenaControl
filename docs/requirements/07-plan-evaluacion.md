# Parte 7 de 8
# SRS — Plan de trabajo, pruebas de aceptación y evaluación técnica

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-007  
**Versión:** 1.0  
**Documentos relacionados:** SRS-AC-001 a SRS-AC-006  
**Metodología de referencia:** desarrollo iterativo mediante Scrum adaptado a un desarrollador individual  
**Stack tecnológico:** Python, Django, Django REST Framework y PostgreSQL  
**Estado:** planificación y criterios de aceptación del producto

---

# 1. Estrategia general de desarrollo

## 1.1. Objetivo contractual

El desarrollador deberá entregar un backend funcional, documentado, desplegable y verificable, capaz de administrar las operaciones comerciales de Arena Norte sin comprometer la seguridad, la disponibilidad de las instalaciones ni la integridad de sus movimientos financieros.

El cliente no considerará suficiente una aplicación que permita realizar operaciones CRUD sobre usuarios, canchas y reservas.

La aceptación del proyecto dependerá especialmente de su comportamiento cuando:

- Existan solicitudes concurrentes.
- Se presenten credenciales comprometidas.
- Se intente acceder a recursos privados de otros usuarios.
- Ocurran fallos durante operaciones financieras.
- Se produzcan cambios administrativos de permisos.
- Los volúmenes de información aumenten considerablemente.
- Se soliciten reportes que combinen múltiples relaciones.

## 1.2. Responsabilidades

| ID | Participante | Responsabilidad |
|---|---|---|
| EQ-01 | Carlos Mendoza — Gerente general | Aprobar decisiones comerciales y modificaciones del alcance. |
| EQ-02 | Laura Ramírez — Administradora de operaciones | Validar reservas, horarios, tarifas, asistencia y mantenimiento. |
| EQ-03 | Miguel Contreras — Analista financiero | Validar pagos, devoluciones, conciliaciones y reportes financieros. |
| EQ-04 | Sebastián Duarte — Responsable tecnológico | Evaluar seguridad, auditoría, despliegue y continuidad operativa. |
| EQ-05 | Desarrollador | Analizar, diseñar, implementar, probar, documentar y desplegar el producto. |
| EQ-06 | Revisor técnico | Evaluar entregables, solicitar justificaciones e identificar defectos. |

En el contexto académico y de portafolio, el desarrollador asumirá las responsabilidades correspondientes a un equipo de ingeniería reducido.

No deberá inventar aprobaciones comerciales que todavía no hayan sido obtenidas.

---

# 2. Cronograma de referencia

## 2.1. Distribución de sprints

Se propone una planificación de cinco sprints de tres semanas, con una dedicación promedio de 20 horas semanales.

| Sprint | Objetivo | Duración | Esfuerzo estimado |
|---|---|---:|---:|
| SP-01 | Fundamentos, identidad y seguridad | 3 semanas | 60 horas |
| SP-02 | Catálogo, precios, disponibilidad y reservas | 3 semanas | 60 horas |
| SP-03 | Operaciones comerciales y pagos | 3 semanas | 60 horas |
| SP-04 | Devoluciones, mantenimiento y automatización | 3 semanas | 60 horas |
| SP-05 | Reportes, rendimiento, despliegue y entrega | 3 semanas | 60 horas |
| **Total** | | **15 semanas** | **300 horas** |

Estas horas representan una estimación inicial de planificación, no un límite obligatorio.

Dada la cantidad de endpoints, pruebas y exigencias de seguridad, un desarrollador junior trabajando individualmente podría requerir más tiempo.

## 2.2. Distribución orientativa del esfuerzo

| Actividad | Porcentaje | Horas |
|---|---:|---:|
| Análisis y diseño | 15% | 45 |
| Implementación | 40% | 120 |
| Pruebas y corrección de errores | 25% | 75 |
| Documentación | 10% | 30 |
| Despliegue y evaluación | 10% | 30 |
| **Total** | **100%** | **300** |

## 2.3. Dependencias entre sprints

| Sprint | Dependencia principal | Condición de avance |
|---|---|---|
| SP-01 | Aprobación inicial del alcance | Identidades, sesiones y permisos verificables. |
| SP-02 | SP-01 | Autenticación y autorización operativas. |
| SP-03 | SP-02 | Reservas temporalmente consistentes. |
| SP-04 | SP-03 | Estados comerciales y pagos confiables. |
| SP-05 | SP-04 | Información comercial y financiera íntegra. |

No deberá construirse el módulo de reportes sobre información cuya integridad todavía no pueda garantizarse.

---

# 3. Preparación previa al desarrollo

## 3.1. Actividades de levantamiento

Las siguientes actividades forman parte de la preparación de SP-01.

| ID | Actividad | Entregable |
|---|---|---|
| PREP-01 | Leer los seis documentos anteriores del SRS. | Registro de revisión documental. |
| PREP-02 | Identificar requerimientos contradictorios o incompletos. | Registro de observaciones. |
| PREP-03 | Clasificar los 28 puntos pendientes de aclaración. | Matriz de decisiones. |
| PREP-04 | Preparar preguntas para el cliente. | Cuestionario de levantamiento. |
| PREP-05 | Determinar los límites del producto inicial. | Declaración de alcance aprobada. |
| PREP-06 | Elaborar el modelo conceptual propio. | Modelo conceptual del dominio. |
| PREP-07 | Elaborar un primer diseño lógico de datos. | Diagrama y diccionario preliminares. |
| PREP-08 | Identificar riesgos técnicos. | Registro de riesgos. |
| PREP-09 | Organizar el backlog. | Historias y tareas priorizadas. |
| PREP-10 | Establecer criterios de aceptación. | Matriz de trazabilidad inicial. |

## 3.2. Definition of Ready — Historia preparada

Una historia podrá incorporarse al desarrollo cuando cumpla las siguientes condiciones.

| ID | Condición |
|---|---|
| DOR-01 | Posee un identificador único. |
| DOR-02 | Se conoce el actor responsable. |
| DOR-03 | Su objetivo comercial está definido. |
| DOR-04 | Posee criterios de aceptación verificables. |
| DOR-05 | Se conocen sus dependencias. |
| DOR-06 | Las ambigüedades críticas que impiden implementarla fueron resueltas. |
| DOR-07 | Se identificaron las restricciones de seguridad aplicables. |
| DOR-08 | Se identificaron las reglas e invariantes afectados. |
| DOR-09 | Su alcance permite evaluarla independientemente. |
| DOR-10 | Se dispone de datos suficientes para probarla. |

Una historia no deberá considerarse preparada únicamente porque el desarrollador ya sabe cómo programarla.

## 3.3. Definition of Done — Historia terminada

| ID | Condición |
|---|---|
| DOD-01 | Todos sus criterios de aceptación fueron comprobados. |
| DOD-02 | Las pruebas automatizadas correspondientes son exitosas. |
| DOD-03 | Los permisos por rol y objeto fueron evaluados. |
| DOD-04 | Los casos de error producen respuestas coherentes con el contrato. |
| DOD-05 | No se vulnera ningún invariante del negocio. |
| DOD-06 | La documentación de la API está actualizada. |
| DOD-07 | Las modificaciones persistentes pueden reproducirse mediante procedimientos versionados. |
| DOD-08 | No se introdujeron secretos en el repositorio. |
| DOD-09 | Los errores conocidos están registrados y clasificados. |
| DOD-10 | Las decisiones técnicas relevantes están documentadas. |
| DOD-11 | El historial Git permite identificar los cambios realizados. |
| DOD-12 | Las pruebas de regresión de funcionalidades anteriores siguen siendo exitosas. |
| DOD-13 | El desarrollador puede explicar su propia implementación. |
| DOD-14 | No existen defectos críticos pendientes asociados con la historia. |
| DOD-15 | La funcionalidad puede reproducirse en un ambiente independiente. |

---

# 4. Sprint 1 — Fundamentos, identidad y seguridad

**Identificador:** SP-01.  
**Duración propuesta:** 3 semanas.  
**Prioridad:** crítica.

## 4.1. Objetivo del sprint

Construir una base tecnológica reproducible y garantizar que el sistema pueda identificar usuarios, establecer sesiones JWT seguras, renovar credenciales y controlar responsabilidades administrativas.

Al finalizar este sprint, el cliente deberá poder responder las siguientes preguntas:

- ¿Quién está realizando una solicitud?
- ¿Su cuenta continúa habilitada?
- ¿Su sesión sigue siendo válida?
- ¿Qué responsabilidades posee actualmente?
- ¿Puede acceder al recurso solicitado?
- ¿Puede revocarse su acceso inmediatamente?

## 4.2. Historias incluidas

| Historia | Funcionalidad | Prioridad |
|---|---|---|
| HU-01 | Registro de clientes | Alta |
| HU-02 | Verificación de correo | Alta |
| HU-03 | Inicio de sesión JWT | Alta |
| HU-04 | Renovación de credenciales | Alta |
| HU-05 | Logout y administración de sesiones | Alta |
| HU-06 | Cambio de contraseña | Alta |
| HU-07 | Recuperación de contraseña | Alta |
| HU-08 | Administración del perfil propio | Alta |
| HU-40 | Administración de empleados, roles y alcance | Alta |

## 4.3. Ambigüedades que deben revisarse

| ID | Asunto | Condición |
|---|---|---|
| PA-02 | Clientes sin cuenta | Definir el tratamiento de identidades comerciales. |
| PA-16 | Roles múltiples | Determinar cardinalidades y responsabilidades. |
| PA-17 | Autenticación multifactor | Confirmar su inclusión o exclusión. |
| PA-18 | Límite de sesiones | Definir si se establecerá una restricción adicional. |
| PA-19 | Eliminación y anonimización | Delimitar el tratamiento inicial de cuentas. |
| PA-20 | Reutilización de refresh tokens | Confirmar la política estricta vigente o aprobar una modificación. |

## 4.4. Backlog técnico y funcional

| ID | Actividad | Dependencia | Esfuerzo estimado |
|---|---|---|---:|
| TK-001 | Preparar repositorio y ambientes reproducibles. | Ninguna | 5 h |
| TK-002 | Diseñar y documentar el dominio de identidad y permisos. | PREP-01 | 7 h |
| TK-003 | Establecer persistencia y evolución controlada de datos. | TK-002 | 4 h |
| TK-004 | Implementar registro y verificación. | TK-003 | 7 h |
| TK-005 | Implementar login y sesiones independientes. | TK-004 | 5 h |
| TK-006 | Implementar renovación, rotación y reutilización de JWT. | TK-005 | 8 h |
| TK-007 | Implementar logout y revocación. | TK-006 | 5 h |
| TK-008 | Implementar cambio y recuperación de contraseña. | TK-005 | 6 h |
| TK-009 | Implementar perfiles, empleados y autorizaciones. | TK-005 | 5 h |
| TK-010 | Ejecutar pruebas de seguridad y documentar la API. | Todas las anteriores | 8 h |
| **Total** | | | **60 h** |

## 4.5. Endpoints comprometidos

- EP-01 a EP-12: autenticación y sesiones.
- EP-13 a EP-19: perfiles, empleados y autorizaciones.
- EP-76 y EP-77: comprobaciones básicas del servicio.

La infraestructura de auditoría necesaria para eventos de autenticación deberá existir desde este sprint, aunque sus interfaces generales de consulta se entreguen posteriormente.

## 4.6. Entregables

| ID | Entregable | Evidencia exigida |
|---|---|---|
| ENT-SP1-01 | Repositorio inicial | Historial de cambios organizado. |
| ENT-SP1-02 | Modelo conceptual de identidad | Relaciones y decisiones justificadas. |
| ENT-SP1-03 | Diccionario de datos inicial | Clasificación de información sensible. |
| ENT-SP1-04 | Backend reproducible | Instrucciones verificadas de ejecución. |
| ENT-SP1-05 | Autenticación JWT | Emisión, expiración, renovación y revocación. |
| ENT-SP1-06 | Administración de identidades | Clientes, empleados y alcance por sede. |
| ENT-SP1-07 | Matriz de permisos | Resultados esperados por rol y recurso. |
| ENT-SP1-08 | Documentación OpenAPI inicial | Endpoints de seguridad disponibles. |
| ENT-SP1-09 | Colección de solicitudes HTTP | Flujos de autenticación reproducibles. |
| ENT-SP1-10 | Informe de pruebas | Evidencia de los casos CP-001 a CP-015. |

## 4.7. Criterios de terminado

| ID | Criterio |
|---|---|
| DONE-SP1-01 | No existen identidades duplicadas por diferencias de normalización. |
| DONE-SP1-02 | Los JWT inválidos o expirados son rechazados. |
| DONE-SP1-03 | Cada inicio de sesión constituye una sesión independiente. |
| DONE-SP1-04 | La rotación no permite múltiples sucesores válidos del mismo refresh token. |
| DONE-SP1-05 | La revocación impide nuevas operaciones protegidas. |
| DONE-SP1-06 | El cambio de contraseña invalida todas las sesiones anteriores. |
| DONE-SP1-07 | Los permisos vigentes prevalecen sobre los privilegios históricos de un token. |
| DONE-SP1-08 | Los procesos públicos no revelan innecesariamente la existencia de cuentas. |
| DONE-SP1-09 | Las contraseñas y credenciales no aparecen en respuestas ni registros técnicos. |
| DONE-SP1-10 | Los casos CP-001 a CP-015 son exitosos. |

---

# 5. Casos de prueba del Sprint 1

Los casos deberán ejecutarse sobre ambientes controlados y utilizar exclusivamente credenciales ficticias.

---

## CP-001. Registro válido

**Referencia:** HU-01, RN-01, EP-01.  
**Tipo:** integración.

**Entrada:**

- Nombre: Andrés.
- Apellido: Castillo.
- Correo: `andres@example.com`.
- Teléfono: `+573000001001`.
- Contraseña: `Montaña azul cobre 2027`.

**Pasos:**

1. Enviar la solicitud de registro.
2. Comprobar la respuesta HTTP.
3. Consultar la persistencia mediante una herramienta de evaluación autorizada.
4. Revisar el mensaje de verificación generado.

**Resultado esperado:**

- HTTP 202.
- Existe una única cuenta.
- Rol customer.
- Estado pending_verification.
- Contraseña protegida criptográficamente.
- Credencial de verificación generada.
- La respuesta no contiene contraseña ni JWT.

---

## CP-002. Registro concurrente con correo duplicado

**Referencia:** RN-01, CB-01, PS-02.  
**Tipo:** concurrencia.

**Entrada:**

Tres solicitudes de registro con los correos:

- `prueba@example.com`
- `PRUEBA@example.com`
- ` prueba@example.com `

**Pasos:**

1. Verificar que el correo no existe inicialmente.
2. Enviar las tres solicitudes simultáneamente.
3. Inspeccionar los registros de usuarios resultantes.

**Resultado esperado:**

- Una única identidad persistente.
- Ninguna cuenta duplicada.
- Ninguna respuesta pública revela indebidamente cuál solicitud creó la cuenta.
- No se produce un error interno inesperado.

---

## CP-003. Escalamiento de privilegios durante el registro

**Referencia:** SEG-50, PS-01.  
**Tipo:** seguridad.

**Entrada:**

Registro con datos personales válidos y campos adicionales:

- role: system_admin.
- email_verified: true.
- status: active.

**Pasos:**

1. Enviar la solicitud al endpoint público de registro.
2. Revisar la respuesta.
3. Comprobar si existe una cuenta creada.

**Resultado esperado:**

- HTTP 400.
- Ningún privilegio administrativo concedido.
- No se registra una cuenta parcialmente válida.
- No se modifica ninguna cuenta existente.

---

## CP-004. Verificación de correo con credencial de uso único

**Referencia:** EP-02, SEG-42.  
**Tipo:** integración y seguridad.

**Entrada:**

Cuenta pendiente y credencial válida de verificación.

**Pasos:**

1. Presentar la credencial.
2. Consultar el estado de la cuenta.
3. Presentar nuevamente la misma credencial.

**Resultado esperado:**

- Primera solicitud: HTTP 200.
- Correo verificado.
- Cuenta habilitada si no existe otra restricción.
- Segunda solicitud: HTTP 400.
- No se repite la transición ni se generan privilegios adicionales.

---

## CP-005. Login válido y sesiones independientes

**Referencia:** FL-AUT-03, SEG-10.  
**Tipo:** integración.

**Entrada:**

Cliente Felipe Hernández con credenciales válidas.

**Pasos:**

1. Iniciar sesión desde el cliente HTTP A.
2. Iniciar sesión desde el cliente HTTP B.
3. Consultar las sesiones propias.
4. Acceder al perfil desde ambas sesiones.

**Resultado esperado:**

- Dos respuestas HTTP 200.
- Dos identificadores de sesión diferentes.
- Dos refresh tokens independientes.
- Access tokens aceptados dentro de su vigencia.
- Cada sesión puede identificarse por separado.

---

## CP-006. Enumeración mediante login

**Referencia:** SEG-13, SEG-24.  
**Tipo:** seguridad.

**Entrada:**

Cuatro escenarios:

1. Correo inexistente.
2. Correo existente con contraseña incorrecta.
3. Cuenta suspendida.
4. Cuenta no verificada.

**Pasos:**

1. Enviar solicitudes estructuralmente válidas para cada escenario.
2. Comparar códigos HTTP, cuerpos y encabezados.
3. Realizar mediciones repetidas del comportamiento temporal.

**Resultado esperado:**

- HTTP 401 en los cuatro escenarios.
- Error público AUTH_INVALID.
- Sin mensajes que identifiquen el estado particular de la cuenta.
- Sin diferencias temporales fácilmente explotables bajo las condiciones evaluadas.

---

## CP-007. Validación estricta de JWT

**Referencia:** SEG-07, SEG-08.  
**Tipo:** seguridad.

**Entrada:**

Credenciales de prueba:

- Token válido.
- Token manipulado.
- Token con firma inválida.
- Token emitido para otro ambiente.
- Token de tipo refresh presentado como access.

**Pasos:**

1. Solicitar EP-13 con cada credencial.
2. Registrar los resultados.

**Resultado esperado:**

| Credencial | HTTP |
|---|---:|
| Access token válido | 200 |
| Token manipulado | 401 |
| Firma inválida | 401 |
| Otro ambiente | 401 |
| Refresh utilizado como access | 401 |

Ninguna credencial inválida deberá revelar información privada.

---

## CP-008. Expiración exacta del access token

**Referencia:** JWT-P01, JWT-P15.  
**Tipo:** prueba temporal.

**Entrada:**

Access token emitido a las 10:00:00, con expiración a las 10:05:00.

**Pasos:**

1. Evaluar el acceso a las 10:04:59.
2. Evaluar el acceso a las 10:05:00.
3. Evaluar el acceso a las 10:05:01.

**Resultado esperado:**

- 10:04:59: HTTP 200.
- 10:05:00: HTTP 401.
- 10:05:01: HTTP 401.
- La sesión podrá renovarse si el refresh continúa válido.

No deberá exigirse esperar físicamente cinco minutos durante la prueba automatizada.

---

## CP-009. Rotación ordinaria del refresh token

**Referencia:** SEG-17, EP-05.  
**Tipo:** integración.

**Entrada:**

SES-001 con REFRESH-A vigente.

**Pasos:**

1. Renovar utilizando REFRESH-A.
2. Comprobar las nuevas credenciales.
3. Consultar la identidad de sesión resultante.
4. Inspeccionar de manera autorizada la condición de REFRESH-A.

**Resultado esperado:**

- HTTP 200.
- Emisión de un nuevo access token.
- Emisión de REFRESH-B.
- La sesión continúa siendo SES-001.
- REFRESH-A queda consumido.
- REFRESH-B posee capacidad de renovación.

---

## CP-010. Reutilización de refresh consumido

**Referencia:** FL-AUT-07.  
**Tipo:** seguridad.

**Entrada:**

Felipe posee SES-001 y SES-002.

En SES-001, REFRESH-A ya fue reemplazado por REFRESH-B.

**Pasos:**

1. Presentar nuevamente REFRESH-A.
2. Intentar renovar con REFRESH-B.
3. Acceder con un access token asociado a SES-001.
4. Acceder con un access token válido de SES-002.

**Resultado esperado:**

- Reutilización rechazada mediante HTTP 401.
- SES-001 queda revocada.
- REFRESH-B no funciona.
- Los access tokens de SES-001 no funcionan.
- SES-002 continúa activa.
- Se genera evidencia del incidente.

---

## CP-011. Renovación concurrente

**Referencia:** SEG-18, PS-13.  
**Tipo:** concurrencia y seguridad.

**Entrada:**

Diez solicitudes que presentan el mismo refresh token auténtico y vigente.

**Pasos:**

1. Establecer una sesión válida.
2. Ejecutar las diez renovaciones simultáneamente.
3. Registrar las respuestas.
4. Comprobar los sucesores emitidos.
5. Evaluar el estado final de la sesión.

**Resultado esperado:**

- Como máximo una rotación exitosa.
- Ninguna segunda cadena independiente de refresh tokens.
- Las reutilizaciones detectadas producen la revocación de la sesión según SEG-17.
- Ninguna credencial permanece utilizable después de completarse dicha revocación.

---

## CP-012. Logout antes del vencimiento del access token

**Referencia:** SEG-20, EP-06.  
**Tipo:** seguridad.

**Entrada:**

Access token con cuatro minutos de vigencia restante y refresh válido.

**Pasos:**

1. Consultar el perfil utilizando el access token.
2. Ejecutar logout.
3. Repetir la consulta de perfil.
4. Intentar renovar la sesión.

**Resultado esperado:**

- Consulta inicial: HTTP 200.
- Logout: HTTP 200.
- Consulta posterior: HTTP 401.
- Renovación posterior: HTTP 401.
- Las demás sesiones independientes no se revocan.

---

## CP-013. Cambio de contraseña con múltiples sesiones

**Referencia:** FL-AUT-10.  
**Tipo:** integración y seguridad.

**Entrada:**

Usuario con tres sesiones activas, contraseña actual válida y nueva contraseña autorizada.

**Pasos:**

1. Cambiar la contraseña desde una sesión.
2. Intentar utilizar access tokens de las tres sesiones.
3. Intentar renovar las tres sesiones.
4. Intentar login con la contraseña anterior.
5. Intentar login con la contraseña nueva.

**Resultado esperado:**

- Las tres sesiones quedan revocadas.
- Los seis tokens evaluados no permiten acceso ni renovación.
- Contraseña anterior rechazada.
- Contraseña nueva aceptada.
- No aparecen contraseñas en auditoría ni logs.

---

## CP-014. Recuperación de contraseña concurrente

**Referencia:** FL-AUT-12.  
**Tipo:** concurrencia y seguridad.

**Entrada:**

Una credencial de recuperación válida y dos solicitudes simultáneas con contraseñas nuevas diferentes.

**Pasos:**

1. Solicitar recuperación.
2. Obtener la credencial mediante el servicio de correo de pruebas.
3. Enviar ambas solicitudes concurrentemente.
4. Comprobar el resultado.
5. Intentar iniciar sesión utilizando cada contraseña propuesta.

**Resultado esperado:**

- Como máximo una modificación efectiva.
- La credencial queda consumida.
- Solo la contraseña de la operación exitosa es válida.
- Las sesiones anteriores permanecen revocadas.
- No se generan dos restablecimientos válidos.

---

## CP-015. Retirada inmediata de permisos administrativos

**Referencia:** SEG-52, EP-17.  
**Tipo:** autorización.

**Entrada:**

Kevin posee acceso a SED-01 y SED-02.

Su access token todavía dispone de tres minutos de vigencia.

**Pasos:**

1. Comprobar una operación administrativa inicialmente autorizada sobre SED-02.
2. Retirar esa asignación mediante una cuenta administrativa autorizada.
3. Repetir la operación con el token anterior.
4. Comprobar que una operación equivalente sobre SED-01 continúa permitida.

**Resultado esperado:**

- El acceso a SED-02 es rechazado.
- El acceso autorizado a SED-01 permanece disponible.
- No es necesario esperar la expiración del access token.
- La modificación administrativa conserva evidencia de auditoría.

Si todavía no existe el módulo completo de reservas, deberá utilizarse un recurso de autorización representativo para esta prueba y repetirla durante SP-02.

---

# 6. Sprint 2 — Catálogo, tarifas, disponibilidad y reservas

**Identificador:** SP-02.  
**Duración propuesta:** 3 semanas.  
**Prioridad:** crítica.

## 6.1. Objetivo del sprint

Construir el núcleo temporal y comercial del sistema.

El desarrollador deberá demostrar que ArenaControl puede determinar correctamente qué instalaciones están disponibles, calcular su precio y establecer una retención exclusiva incluso cuando varios clientes intentan contratar simultáneamente.

Este sprint constituye la evaluación principal del diseño de datos y control de concurrencia.

## 6.2. Historias incluidas

| Historia | Funcionalidad |
|---|---|
| HU-09 | Consulta del catálogo deportivo |
| HU-10 | Administración de sedes y canchas |
| HU-11 | Administración de horarios |
| HU-12 | Activación y desactivación |
| HU-13 | Consulta de disponibilidad |
| HU-14 | Creación de reservas en línea |
| HU-15 | Reservas presenciales |
| HU-17 | Expiración de retenciones |
| HU-18 | Consulta e historial de reservas |
| HU-22 | Administración de tarifas |
| HU-23 | Administración de promociones |
| HU-24 | Cotizaciones |

## 6.3. Ambigüedades que deben revisarse

| ID | Asunto |
|---|---|
| PA-01 | Duraciones y preparación entre reservas. |
| PA-03 | Contrataciones recurrentes. |
| PA-06 | Límites comerciales contra acaparamiento. |
| PA-08 | Contrataciones de varias canchas. |
| PA-09 | Horarios que atraviesan la medianoche. |
| PA-22 | Reservas gratuitas. |
| PA-24 | Horarios particulares por instalación. |

## 6.4. Backlog técnico y funcional

| ID | Actividad | Dependencia | Esfuerzo |
|---|---|---|---:|
| TK-011 | Consolidar el diseño conceptual, lógico y físico de reservas. | SP-01 | 7 h |
| TK-012 | Implementar sedes, deportes y canchas. | TK-011 | 5 h |
| TK-013 | Implementar horarios ordinarios y excepcionales. | TK-012 | 5 h |
| TK-014 | Implementar configuración tarifaria y precedencias. | TK-012 | 6 h |
| TK-015 | Implementar promociones y límites de utilización. | TK-014 | 5 h |
| TK-016 | Implementar consulta de disponibilidad. | TK-013 | 7 h |
| TK-017 | Implementar cotizaciones. | TK-014, TK-015 | 4 h |
| TK-018 | Implementar creación segura de reservas e idempotencia. | TK-016, TK-017 | 8 h |
| TK-019 | Implementar expiraciones, historial y reservas presenciales. | TK-018 | 5 h |
| TK-020 | Ejecutar pruebas concurrentes y documentar decisiones. | Todas las anteriores | 8 h |
| **Total** | | | **60 h** |

## 6.5. Endpoints comprometidos

EP-20 a EP-42, con excepción de las operaciones comerciales posteriores a la confirmación.

En esta etapa deberá existir la representación necesaria para considerar bloqueos operativos durante las consultas, aunque la gestión completa de mantenimientos se entregue en SP-04.

## 6.6. Entregables

| ID | Entregable |
|---|---|
| ENT-SP2-01 | Modelo conceptual, lógico y físico actualizado. |
| ENT-SP2-02 | Diagrama entidad-relación elaborado por el desarrollador. |
| ENT-SP2-03 | Diccionario de datos del núcleo comercial. |
| ENT-SP2-04 | Catálogo deportivo funcional. |
| ENT-SP2-05 | Administración de horarios y tarifas. |
| ENT-SP2-06 | Cotizaciones verificables. |
| ENT-SP2-07 | Disponibilidad temporal consistente. |
| ENT-SP2-08 | Reservas pendientes con retención y expiración. |
| ENT-SP2-09 | Evidencia de idempotencia. |
| ENT-SP2-10 | Informe de pruebas concurrentes. |
| ENT-SP2-11 | Actualización de OpenAPI y colección HTTP. |

## 6.7. Criterios de terminado

| ID | Condición |
|---|---|
| DONE-SP2-01 | El precio de una reserva no puede ser determinado arbitrariamente por el cliente. |
| DONE-SP2-02 | Se respetan las precedencias tarifarias. |
| DONE-SP2-03 | Se identifican solapamientos completos y parciales. |
| DONE-SP2-04 | Las retenciones vencidas dejan de impedir nuevas contrataciones. |
| DONE-SP2-05 | Los reintentos compatibles no generan reservas duplicadas. |
| DONE-SP2-06 | Los límites promocionales se conservan ante concurrencia. |
| DONE-SP2-07 | Los empleados no pueden administrar instalaciones ajenas. |
| DONE-SP2-08 | Cien solicitudes concurrentes sobre un mismo horario no generan compromisos incompatibles. |
| DONE-SP2-09 | El catálogo público no revela datos privados de clientes. |
| DONE-SP2-10 | Los casos CP-016 a CP-030 son exitosos. |

---

# 7. Casos de prueba del Sprint 2

## CP-016. Consulta pública del catálogo

**Referencia:** HU-09, EP-23.  
**Tipo:** funcional.

**Entrada:** DATASET-AC-01, DP-03 y DP-04.

**Pasos:**

1. Consultar el catálogo sin autenticación.
2. Filtrar por SED-02.
3. Filtrar adicionalmente por pádel.

**Resultado esperado:**

- Catálogo general: ocho canchas.
- Filtro SED-02: tres canchas.
- Filtro SED-02 y pádel: CAN-04 y CAN-05.
- No aparecen datos personales de clientes.

---

## CP-017. Administración de cancha fuera del alcance

**Referencia:** RN-04, EP-26.  
**Tipo:** autorización.

**Entrada:**

Daniela, autorizada únicamente sobre SED-01.

Cancha objetivo: CAN-06, perteneciente a SED-02.

**Pasos:**

1. Autenticar a Daniela.
2. Intentar modificar el nombre de CAN-06.
3. Consultar el estado persistente de la cancha.

**Resultado esperado:**

- HTTP 404 conforme a la política de recursos privados fuera de alcance.
- CAN-06 conserva sus datos originales.
- No existe una modificación administrativa exitosa.

---

## CP-018. Reserva fuera del horario autorizado

**Referencia:** RN-09.  
**Tipo:** validación.

**Entrada:**

CAN-07 opera de 07:00 a 22:00.

Intervalo solicitado: 21:30–22:30.

**Pasos:**

1. Preparar condiciones comerciales válidas.
2. Solicitar cotización o contratación para el intervalo.
3. Consultar compromisos persistentes.

**Resultado esperado:**

- Solicitud rechazada por horario incompatible.
- No se crea reserva.
- No se genera retención.
- El intervalo no altera la disponibilidad.

---

## CP-019. Precedencia tarifaria por fecha específica

**Referencia:** RN-22, DP-06.  
**Tipo:** funcional.

**Entrada:**

CAN-01:

- Tarifa base: $65.000.
- Tarifa de viernes en horario nocturno: $85.000.
- Tarifa especial del 15 de enero: $100.000.

**Pasos:**

1. Establecer un momento de evaluación anterior al servicio.
2. Cotizar el 15 de enero de 19:00 a 20:00.

**Resultado esperado:**

- Precio: $100.000.
- Anticipo mínimo: $30.000.
- No se aplica la tarifa base ni la tarifa semanal.

---

## CP-020. Cotización con promoción válida

**Referencia:** RN-27, EP-38.  
**Tipo:** funcional.

**Entrada:**

CAN-03 por $70.000.

Promoción ENERO10: descuento del 10%.

**Pasos:**

1. Consultar un intervalo autorizado.
2. Solicitar cotización aplicando ENERO10.
3. Consultar la cantidad de utilizaciones de la promoción.

**Resultado esperado:**

- Subtotal: $70.000.
- Descuento: $7.000.
- Precio final: $63.000.
- Anticipo mínimo: $18.900.
- La cotización no consume ni retiene una utilización promocional.

---

## CP-021. Reserva con precio manipulado

**Referencia:** RN-21, RN-26.  
**Tipo:** seguridad comercial.

**Entrada:**

Cotización auténtica por $65.000.

El consumidor indica accepted_total igual a $10.000.

**Pasos:**

1. Obtener una cotización válida.
2. Manipular el importe aceptado.
3. Solicitar la creación de la reserva.

**Resultado esperado:**

- HTTP 409, PRICE_CHANGED.
- No se crea compromiso por $10.000.
- No se altera disponibilidad ni promociones.

---

## CP-022. Creación válida de reserva pendiente

**Referencia:** EP-39, RN-15.  
**Tipo:** integración.

**Entrada:**

- Hora actual: 10 de enero, 10:00.
- Cancha: CAN-01.
- Servicio: 20 de enero, 18:00–19:00.
- Precio: $65.000.

**Pasos:**

1. Cotizar el servicio.
2. Crear una reserva con identificación idempotente.
3. Consultar el detalle.
4. Consultar disponibilidad posterior.

**Resultado esperado:**

- HTTP 201.
- Estado pending.
- Precio $65.000.
- Anticipo mínimo $19.500.
- Retención vigente hasta las 10:15.
- El intervalo deja de estar disponible mientras la retención permanezca vigente.

---

## CP-023. Anticipación mínima según canal

**Referencia:** RN-07.  
**Tipo:** límites temporales.

**Entrada:**

Hora actual: 17:00.

Intervalo solicitado: 17:15–18:15.

**Pasos:**

1. Intentar la contratación como cliente en línea.
2. Repetir mediante un operador autorizado para reserva presencial.
3. Evaluar el estado resultante.

**Resultado esperado:**

- La solicitud del cliente es rechazada.
- La solicitud presencial puede aceptarse si cumple las demás reglas.
- No se considera una reserva retroactiva.

---

## CP-024. Cien solicitudes concurrentes

**Referencia:** RNF-17.  
**Tipo:** concurrencia crítica.

**Entrada:**

- 100 clientes habilitados.
- Una cancha libre.
- Un mismo intervalo.
- Cotizaciones válidas.
- Identificaciones de operación diferentes.

**Pasos:**

1. Preparar el estado inicial.
2. Ejecutar las 100 solicitudes simultáneamente.
3. Contabilizar respuestas.
4. Inspeccionar compromisos efectivos.
5. Repetir el experimento diez veces.

**Resultado esperado por repetición:**

- Una respuesta HTTP 201.
- 99 conflictos comerciales.
- Cero dobles reservas.
- Cero errores internos inesperados.
- Resolución del lote dentro del objetivo RNF-17.

La prueba deberá evitar que una configuración artificial de rate limiting invalide el escenario.

---

## CP-025. Solapamiento parcial y completo

**Referencia:** RN-10, CB-02, CB-03, CB-04.  
**Tipo:** consistencia temporal.

**Entrada:**

Reserva confirmada: 18:00–19:00.

Solicitudes independientes:

- 17:30–18:30.
- 18:30–19:30.
- 18:15–18:45.
- 17:00–20:00.

**Pasos:**

1. Establecer una reserva existente.
2. Ejecutar cada solicitud por separado.
3. Verificar la situación final.

**Resultado esperado:**

Las cuatro solicitudes son incompatibles.

Ninguna adquiere una retención válida.

Las duraciones deberán considerarse previamente autorizadas para aislar la evaluación del solapamiento.

---

## CP-026. Intervalos consecutivos

**Referencia:** RN-10, PA-01.  
**Tipo:** límites temporales.

**Entrada:**

Reserva existente: 18:00–19:00.

Nueva solicitud: 19:00–20:00.

**Pasos:**

1. Preparar el compromiso existente.
2. Evaluar solapamiento.
3. Ejecutar la nueva contratación según la política de preparación aprobada.

**Resultado esperado:**

- No existe solapamiento temporal.
- Si no se exige intervalo de preparación, la nueva contratación puede aceptarse.
- Si existe preparación obligatoria, deberá aplicarse esa restricción específica.

La prueba no resolverá PA-01 por sí misma.

---

## CP-027. Retención vencida sin procesamiento administrativo

**Referencia:** RN-18, CB-08.  
**Tipo:** consistencia temporal.

**Entrada:**

Reserva pendiente con vencimiento a las 10:15.

Hora de evaluación: 10:20.

El proceso que actualiza estados todavía no se ejecutó.

**Pasos:**

1. Consultar disponibilidad.
2. Intentar crear una nueva reserva sobre el mismo intervalo.
3. Comprobar si el compromiso anterior puede confirmarse.

**Resultado esperado:**

- El intervalo puede contratarse si no existen otros bloqueos.
- La retención anterior no conserva vigencia efectiva.
- La reserva anterior no puede confirmarse posteriormente.

---

## CP-028. Idempotencia en creación de reservas

**Referencia:** RN-20, IDEM-01 a IDEM-07.  
**Tipo:** integración.

**Entrada:**

Una solicitud de reserva y una identificación idempotente válida.

**Pasos:**

1. Crear la reserva.
2. Repetir cinco veces la solicitud original.
3. Reutilizar la misma identificación cambiando la cancha.

**Resultado esperado:**

- Una única reserva efectiva.
- Los reintentos compatibles no modifican el vencimiento.
- La solicitud modificada produce HTTP 409, IDEMPOTENCY_CONFLICT.
- No aparece una segunda contratación.

---

## CP-029. Última utilización promocional concurrente

**Referencia:** RN-28.  
**Tipo:** concurrencia.

**Entrada:**

Promoción limitada a 20 utilizaciones.

Existen 19 utilizaciones consumidas o retenidas.

Diez clientes solicitan la última utilización sobre horarios diferentes.

**Pasos:**

1. Preparar diez contrataciones individualmente válidas.
2. Ejecutarlas simultáneamente utilizando la promoción.
3. Contabilizar las utilizaciones resultantes.

**Resultado esperado:**

- Una nueva utilización promocional efectiva como máximo.
- Total comprometido no superior a 20.
- Los otros clientes no adquieren descuentos inválidos.
- No se establecen precios alternativos sin aceptación.

---

## CP-030. Protección del historial de reservas

**Referencia:** SEG-46, SEG-47, SEG-48.  
**Tipo:** autorización por objeto.

**Entrada:**

DATASET-AC-01.

Felipe posee siete reservas históricas.

**Pasos:**

1. Autenticar a Felipe.
2. Consultar su historial sin filtros.
3. Intentar consultar RES-002, perteneciente a Camila.
4. Solicitar un filtro administrativo para seleccionar otro cliente.

**Resultado esperado:**

- El historial propio contiene siete reservas.
- El total de paginación corresponde exclusivamente a Felipe.
- RES-002 devuelve HTTP 404.
- El filtro administrativo es rechazado.
- No se revela información de Camila.

---

# 8. Sprint 3 — Operaciones comerciales y pagos

**Identificador:** SP-03.  
**Duración propuesta:** 3 semanas.  
**Prioridad:** crítica.

## 8.1. Objetivo del sprint

Implementar el ciclo comercial completo de las reservas y reconocer movimientos financieros sin inconsistencias.

El sistema deberá distinguir claramente entre:

- Una reserva pendiente.
- Una contratación confirmada.
- Un comprobante presentado.
- Un pago efectivamente reconocido.
- Una obligación económica.
- Un resultado operativo definitivo.

## 8.2. Historias incluidas

| Historia | Funcionalidad |
|---|---|
| HU-16 | Confirmación de reserva |
| HU-19 | Cancelación |
| HU-20 | Reprogramación |
| HU-21 | Asistencia, finalización e inasistencia |
| HU-25 | Registro de pagos |
| HU-26 | Presentación de comprobantes |
| HU-27 | Revisión financiera |
| HU-28 | Saldos e historial económico |

También deberán completarse las partes de HU-17 necesarias para garantizar consistencia entre expiraciones y pagos.

## 8.3. Ambigüedades que deben revisarse

| ID | Asunto |
|---|---|
| PA-05 | Transferencia de titularidad. |
| PA-06 | Abuso comercial y restricciones. |
| PA-07 | Correcciones administrativas. |
| PA-10 | Cancelaciones después de reprogramar. |
| PA-11 | Comprobantes próximos al vencimiento. |
| PA-14 | Crédito empresarial. |
| PA-21 | Promociones durante reprogramaciones. |
| PA-23 | Reprogramaciones con anticipo adicional. |

## 8.4. Backlog técnico y funcional

| ID | Actividad | Esfuerzo |
|---|---|---:|
| TK-021 | Consolidar estados y transiciones del dominio comercial. | 5 h |
| TK-022 | Implementar registro de pagos efectivos. | 6 h |
| TK-023 | Implementar presentación y protección de comprobantes. | 6 h |
| TK-024 | Implementar revisión financiera y control de duplicidad. | 7 h |
| TK-025 | Implementar confirmación y consistencia con vencimientos. | 6 h |
| TK-026 | Implementar cancelación y consecuencias financieras. | 6 h |
| TK-027 | Implementar reprogramación y conservación histórica. | 7 h |
| TK-028 | Implementar asistencia, finalización e inasistencia. | 5 h |
| TK-029 | Implementar consultas financieras por reserva. | 4 h |
| TK-030 | Ejecutar pruebas financieras, concurrentes y de seguridad. | 8 h |
| **Total** | | **60 h** |

## 8.5. Endpoints comprometidos

- EP-43 a EP-48.
- EP-49 a EP-54.
- Actualización de EP-39 a EP-42 cuando corresponda.

La generación de obligaciones de restitución causadas por cancelaciones, pagos tardíos o inasistencias deberá ser consistente desde SP-03.

La aprobación y ejecución completa de devoluciones se entregará en SP-04.

## 8.6. Entregables

| ID | Entregable |
|---|---|
| ENT-SP3-01 | Ciclo comercial de reservas funcional. |
| ENT-SP3-02 | Registro seguro de pagos efectivos. |
| ENT-SP3-03 | Presentación y descarga privada de comprobantes. |
| ENT-SP3-04 | Revisión financiera autorizada. |
| ENT-SP3-05 | Cálculo de saldos verificable. |
| ENT-SP3-06 | Políticas de cancelación implementadas. |
| ENT-SP3-07 | Reprogramaciones con conservación histórica. |
| ENT-SP3-08 | Registro de asistencia y resultados operativos. |
| ENT-SP3-09 | Evidencia de integridad financiera. |
| ENT-SP3-10 | Informe de pruebas concurrentes. |

## 8.7. Criterios de terminado

| ID | Condición |
|---|---|
| DONE-SP3-01 | Una reserva no se confirma ignorando el anticipo mínimo. |
| DONE-SP3-02 | Un comprobante pendiente no reduce el saldo exigible. |
| DONE-SP3-03 | Una transacción externa no genera pagos duplicados. |
| DONE-SP3-04 | La reprogramación fallida conserva el compromiso original. |
| DONE-SP3-05 | Los pagos tardíos no reactivan reservas expiradas. |
| DONE-SP3-06 | Las cancelaciones respetan los límites temporales exactos. |
| DONE-SP3-07 | Las operaciones financieras concurrentes preservan los invariantes. |
| DONE-SP3-08 | Los archivos privados no son accesibles públicamente. |
| DONE-SP3-09 | No se permite una transición comercial contradictoria. |
| DONE-SP3-10 | Los casos CP-031 a CP-045 son exitosos. |

---

# 9. Casos de prueba del Sprint 3

## CP-031. Anticipo insuficiente

**Referencia:** RN-16.  
**Tipo:** financiero.

**Entrada:**

Reserva pendiente de $90.000.

Pago efectivo: $26.999.

**Pasos:**

1. Registrar el pago autorizado.
2. Consultar la reserva.
3. Intentar confirmación manual.

**Resultado esperado:**

- Dinero recibido: $26.999.
- Saldo pendiente: $63.001.
- La reserva continúa pendiente mientras su retención sea válida.
- La confirmación es rechazada.
- No se modifica incorrectamente el precio contratado.

---

## CP-032. Anticipo exacto

**Referencia:** RN-16, RN-17.  
**Tipo:** financiero.

**Entrada:**

Reserva pendiente de $90.000.

Pago efectivo: $27.000.

Retención vigente.

**Pasos:**

1. Registrar el pago.
2. Verificar que se cumplen las demás condiciones.
3. Completar la confirmación correspondiente.

**Resultado esperado:**

- Reserva confirmada.
- Dinero recibido: $27.000.
- Saldo pendiente: $63.000.
- No existe un segundo pago ni una segunda reserva.
- Se conserva evidencia de confirmación.

---

## CP-033. Comprobante pendiente sin reconocimiento financiero

**Referencia:** RN-32.  
**Tipo:** integración.

**Entrada:**

Reserva de $90.000 sin pagos efectivos.

Comprobante presentado por $30.000.

**Pasos:**

1. Presentar el comprobante.
2. Consultar el estado comercial.
3. Consultar el saldo.
4. Consultar la evidencia presentada.

**Resultado esperado:**

- Comprobante pendiente de revisión.
- Dinero efectivamente recibido: $0.
- Saldo pendiente: $90.000.
- No se satisface el anticipo mínimo.
- La reserva no queda confirmada únicamente por presentar la evidencia.

---

## CP-034. Aprobación concurrente de comprobante

**Referencia:** CB-23, RN-31.  
**Tipo:** concurrencia financiera.

**Entrada:**

Comprobante pendiente por $30.000.

Dos analistas autorizados.

**Pasos:**

1. Ejecutar dos aprobaciones simultáneas.
2. Consultar los pagos efectivos.
3. Consultar el estado del comprobante.

**Resultado esperado:**

- Una única aprobación efectiva.
- Un único pago por $30.000.
- Ninguna duplicación del importe.
- El intento incompatible recibe una respuesta coherente con el estado final.

---

## CP-035. Reutilización de una transacción externa

**Referencia:** RN-31, CB-28.  
**Tipo:** seguridad financiera.

**Entrada:**

Dos reservas independientes.

Un mismo proveedor y referencia bancaria correspondiente a $50.000.

**Pasos:**

1. Presentar la evidencia en la primera reserva.
2. Aprobarla.
3. Presentar la misma transacción en la segunda reserva.
4. Intentar reconocerla nuevamente si el flujo permite su revisión.

**Resultado esperado:**

- Importe acumulado reconocido: $50.000.
- No se generan dos pagos.
- Se identifica el conflicto o la evidencia duplicada.
- No se revela la identidad privada del titular de la primera reserva.

---

## CP-036. Pago reconocido después de expirar

**Referencia:** RN-36.  
**Tipo:** financiero y temporal.

**Entrada:**

Reserva de $65.000.

Vencimiento: 14:15.

Transferencia verificada por $25.000 a las 14:20.

**Pasos:**

1. Expirar efectivamente la retención.
2. Reconocer la transferencia realmente recibida.
3. Consultar la situación comercial y financiera.

**Resultado esperado:**

- Reserva expirada.
- Dinero recibido: $25.000.
- Obligación susceptible de restitución: $25.000.
- La reserva no vuelve a confirmarse.
- No se pierde evidencia del dinero recibido.

---

## CP-037. Confirmación concurrente con expiración

**Referencia:** CB-09.  
**Tipo:** concurrencia crítica.

**Entrada:**

Reserva de $90.000 con vencimiento a las 14:15 y comprobante de $30.000.

**Pasos:**

1. Ejecutar simultáneamente la aprobación del comprobante y el procesamiento de expiración.
2. Repetir el escenario en instantes próximos al vencimiento.
3. Inspeccionar estados e importes finales.

**Resultado esperado:**

- Si la confirmación reúne sus condiciones antes del vencimiento, puede quedar confirmada.
- Si vence primero, permanece expirada.
- El pago efectivo se conserva una sola vez.
- No existen estados terminales contradictorios.
- Si procede restitución, queda identificada.

---

## CP-038. Pagos concurrentes sobre el saldo

**Referencia:** RN-33, CB-26.  
**Tipo:** concurrencia financiera.

**Entrada:**

Reserva de $100.000.

Pagos efectivos previos: $80.000.

Dos solicitudes ordinarias de pago por $20.000.

**Pasos:**

1. Ejecutar ambas solicitudes simultáneamente.
2. Consultar pagos y saldo.
3. Verificar que no se reconocieron voluntariamente dos pagos incompatibles con el saldo disponible.

**Resultado esperado:**

- Total ordinario: $100.000.
- Saldo pendiente: $0.
- Una solicitud adicional incompatible es rechazada.
- Si el escenario documenta recepción física real de ambos importes, el excedente se registra como incidencia, conforme a RN-33.

---

## CP-039. Cancelación en los límites exactos

**Referencia:** RN-37.  
**Tipo:** prueba temporal y financiera.

**Entrada:**

Reserva con pagos efectivos de $60.000.

**Pasos:**

Ejecutar cuatro escenarios independientes variando el tiempo restante antes del servicio.

**Resultado esperado:**

| Anticipación | Devolución |
|---|---:|
| 24 horas exactas | $60.000 |
| 23 h 59 min 59 s | $30.000 |
| 6 horas exactas | $30.000 |
| 5 h 59 min 59 s | $0 |

Cada ejecución deberá comenzar con una reserva confirmada independiente.

---

## CP-040. Cancelación repetida

**Referencia:** CB-17.  
**Tipo:** idempotencia.

**Entrada:**

Reserva confirmada de $90.000 con $60.000 pagados.

Cancelación anticipada con derecho a restitución total.

**Pasos:**

1. Ejecutar la cancelación.
2. Simular pérdida de respuesta.
3. Repetir diez veces la operación original.
4. Consultar el estado y las obligaciones económicas.

**Resultado esperado:**

- Una única cancelación.
- Una obligación de restitución por $60.000.
- Ninguna obligación acumulada superior a $60.000.
- Saldo exigible por el servicio cancelado: $0.

---

## CP-041. Reprogramación exitosa

**Referencia:** RN-43, RN-44, RN-45.  
**Tipo:** integración.

**Entrada:**

Reserva confirmada:

- Precio original: $65.000.
- Pagado: $30.000.
- Nuevo precio: $90.000.
- Nuevo horario disponible.
- Más de 24 horas de anticipación.

**Pasos:**

1. Obtener cotización para el nuevo intervalo.
2. Aceptar el nuevo precio.
3. Solicitar reprogramación.
4. Consultar ambos horarios y el detalle histórico.

**Resultado esperado:**

- Misma referencia comercial de reserva.
- Nuevo precio: $90.000.
- Anticipo mínimo: $27.000.
- Saldo: $60.000.
- Horario anterior liberado.
- Nuevo horario comprometido.
- Una reprogramación ordinaria utilizada.
- Evidencia del estado anterior.

---

## CP-042. Fallo durante una reprogramación

**Referencia:** CB-19.  
**Tipo:** recuperación ante fallos.

**Entrada:**

Reserva confirmada por $65.000.

Nueva cotización: $90.000.

**Pasos:**

1. Preparar una reprogramación válida.
2. Inducir un fallo antes de que la modificación comercial se complete.
3. Consultar la reserva original.
4. Consultar ambos intervalos.

**Resultado esperado:**

- La reserva original conserva su horario.
- Precio original: $65.000.
- El nuevo horario no queda comprometido indebidamente.
- No se consume el beneficio de reprogramación.
- No se crea una obligación adicional de $25.000.

---

## CP-043. Asistencia con saldo pendiente

**Referencia:** RN-34, RN-46.  
**Tipo:** operativo y financiero.

**Entrada:**

- Reserva confirmada de $90.000.
- Pago efectivo: $30.000.
- Horario: 19:00–20:00.
- Llegada: 18:50.

**Pasos:**

1. Registrar asistencia.
2. Consultar la autorización de uso.
3. Registrar el pago de los $60.000 restantes.
4. Evaluar nuevamente las condiciones de utilización.

**Resultado esperado:**

- La llegada puede registrarse.
- Inicialmente no se autoriza utilizar la cancha.
- Después del pago completo, se satisface la condición financiera.
- El inicio efectivo del uso sigue sujeto al horario contratado y las restricciones operativas.

---

## CP-044. Inasistencia y finalización incompatibles

**Referencia:** RN-47, RN-48, INV-15.  
**Tipo:** transiciones de estado.

**Entrada:**

Reserva de $90.000, pagada completamente, con asistencia registrada.

El intervalo ya finalizó.

**Pasos:**

1. Intentar declarar inasistencia.
2. Ejecutar finalización válida.
3. Intentar nuevamente declarar inasistencia.

**Resultado esperado:**

- Primera inasistencia rechazada.
- Finalización aceptada.
- Segunda inasistencia rechazada.
- Estado definitivo completed.
- No se genera una penalización ni devolución por ausencia inexistente.

---

## CP-045. Protección de comprobantes financieros

**Referencia:** SEG-67 a SEG-72.  
**Tipo:** seguridad.

**Entrada:**

Cuatro escenarios independientes:

1. PDF válido de 1 MiB.
2. Archivo superior a 5 MiB.
3. Archivo no permitido presentado como PDF.
4. Descarga realizada por un cliente ajeno.

**Pasos:**

1. Ejecutar las cargas correspondientes.
2. Verificar los comprobantes persistentes.
3. Intentar descargar una evidencia ajena.

**Resultado esperado:**

| Escenario | Resultado |
|---|---|
| PDF válido | HTTP 201, si cumple las demás condiciones |
| Archivo demasiado grande | HTTP 413 |
| Formato no permitido | HTTP 415 |
| Descarga ajena | HTTP 404 |

Los archivos rechazados no deberán quedar disponibles como comprobantes válidos.

---

# 10. Sprint 4 — Devoluciones, mantenimiento y automatización

**Identificador:** SP-04.  
**Duración propuesta:** 3 semanas.  
**Prioridad:** alta.

## 10.1. Objetivo del sprint

Completar las operaciones empresariales que requieren coordinación entre diferentes responsabilidades y garantizar que los fallos secundarios no comprometan operaciones comerciales ya realizadas.

Este sprint deberá demostrar que la empresa puede responder ante:

- Averías inesperadas.
- Cancelaciones con devolución.
- Mantenimientos simultáneos.
- Procesos interrumpidos.
- Notificaciones fallidas.
- Incidentes financieros.
- Investigación de operaciones históricas.

## 10.2. Historias incluidas

| Historia | Funcionalidad |
|---|---|
| HU-29 | Devoluciones |
| HU-30 | Mantenimiento preventivo |
| HU-31 | Cierres de emergencia |
| HU-32 | Finalización de bloqueos |
| HU-33 | Notificaciones automáticas |
| HU-34 | Consulta y seguimiento de notificaciones |
| HU-39 | Auditoría |

## 10.3. Ambigüedades que deben revisarse

| ID | Asunto |
|---|---|
| PA-04 | Circunstancias climáticas. |
| PA-07 | Correcciones administrativas. |
| PA-12 | Saldos reutilizables. |
| PA-13 | Pagos revertidos. |
| PA-16 | Separación de responsabilidades en usuarios con varios roles. |

## 10.4. Backlog técnico y funcional

| ID | Actividad | Esfuerzo |
|---|---|---:|
| TK-031 | Consolidar políticas y estados de devoluciones. | 5 h |
| TK-032 | Implementar solicitudes y decisiones financieras. | 6 h |
| TK-033 | Implementar ejecución simulada y control de límites. | 7 h |
| TK-034 | Implementar mantenimiento preventivo. | 6 h |
| TK-035 | Implementar cierres de emergencia. | 6 h |
| TK-036 | Implementar reapertura y resolución de restricciones. | 4 h |
| TK-037 | Implementar procesamiento diferido de eventos. | 7 h |
| TK-038 | Implementar notificaciones y recuperación de fallos. | 6 h |
| TK-039 | Completar auditoría y seguimiento de incidentes. | 5 h |
| TK-040 | Ejecutar pruebas de fallos, concurrencia y recuperación. | 8 h |
| **Total** | | **60 h** |

## 10.5. Endpoints comprometidos

- EP-55 a EP-58: devoluciones.
- EP-59 a EP-62: mantenimiento.
- EP-63 a EP-66: notificaciones.
- EP-74 y EP-75: auditoría y seguridad.

Deberán completarse los procesos internos PROC-01, PROC-02, PROC-03, PROC-04, PROC-05, PROC-06, PROC-07 y PROC-09.

## 10.6. Entregables

| ID | Entregable |
|---|---|
| ENT-SP4-01 | Gestión completa de devoluciones. |
| ENT-SP4-02 | Identificación de obligaciones vencidas. |
| ENT-SP4-03 | Mantenimiento y restricciones operativas. |
| ENT-SP4-04 | Gestión de cierres inesperados. |
| ENT-SP4-05 | Procesamiento reproducible de tareas diferidas. |
| ENT-SP4-06 | Notificaciones comerciales y de seguridad. |
| ENT-SP4-07 | Auditoría comercial y técnica consultable. |
| ENT-SP4-08 | Informe de recuperación ante fallos. |
| ENT-SP4-09 | Evidencia de separación de responsabilidades. |
| ENT-SP4-10 | Actualización de documentación y pruebas. |

## 10.7. Criterios de terminado

| ID | Condición |
|---|---|
| DONE-SP4-01 | Las devoluciones ejecutadas y comprometidas no superan los fondos susceptibles de restitución. |
| DONE-SP4-02 | Una devolución no se ejecuta dos veces por reintentos. |
| DONE-SP4-03 | Los clientes no aprueban sus propias solicitudes. |
| DONE-SP4-04 | Los mantenimientos impiden nuevas contrataciones incompatibles. |
| DONE-SP4-05 | Los cierres de emergencia conservan las reservas afectadas. |
| DONE-SP4-06 | Finalizar un mantenimiento no elimina otros bloqueos activos. |
| DONE-SP4-07 | Los fallos de notificación no revierten reservas válidas. |
| DONE-SP4-08 | Los procesos interrumpidos pueden recuperarse sin duplicidad. |
| DONE-SP4-09 | Las operaciones críticas conservan trazabilidad obligatoria. |
| DONE-SP4-10 | Los casos CP-046 a CP-060 son exitosos. |

---

# 11. Casos de prueba del Sprint 4

## CP-046. Solicitud de devolución válida

**Referencia:** EP-56, RN-41.  
**Tipo:** financiero.

**Entrada:**

Reserva cancelada con derecho a restitución de $60.000.

No existen devoluciones anteriores.

**Pasos:**

1. Autenticar al cliente titular.
2. Solicitar devolución por $60.000.
3. Consultar el estado financiero.

**Resultado esperado:**

- HTTP 201.
- Estado requested.
- Importe solicitado: $60.000.
- Importe ejecutado: $0.
- El dinero todavía no se contabiliza como devuelto.

---

## CP-047. Cliente que intenta aprobar una devolución

**Referencia:** RN-05, EP-57.  
**Tipo:** autorización.

**Entrada:**

Cliente Felipe con una devolución propia solicitada por $30.000.

**Pasos:**

1. Autenticar a Felipe.
2. Intentar aprobar su devolución.
3. Consultar su estado.

**Resultado esperado:**

- HTTP 403.
- La devolución permanece solicitada.
- No existe importe aprobado.
- No se modifica el saldo financiero.
- No se concede ningún privilegio administrativo.

---

## CP-048. Aprobación financiera con cálculo de vencimiento

**Referencia:** RN-42.  
**Tipo:** financiero y temporal.

**Entrada:**

Devolución solicitada por $40.000.

Fecha de aprobación: lunes 11 de enero de 2027.

Calendario de prueba sin festivos adicionales.

**Pasos:**

1. Aprobar la devolución mediante un analista autorizado.
2. Consultar la fecha límite.
3. Inspeccionar el estado financiero.

**Resultado esperado:**

- Estado approved.
- Importe aprobado: $40.000.
- Fecha límite: lunes 18 de enero de 2027.
- Importe ejecutado: $0.
- El flujo de dinero todavía no disminuye por la aprobación.

---

## CP-049. Aprobaciones concurrentes sobre un límite

**Referencia:** RN-41, CB-27.  
**Tipo:** concurrencia financiera.

**Entrada:**

- Dinero susceptible de devolución: $100.000.
- Devoluciones ejecutadas: $40.000.
- Dos solicitudes adicionales por $60.000.

**Pasos:**

1. Ejecutar las dos aprobaciones concurrentemente.
2. Consultar los compromisos aprobados.
3. Calcular el importe acumulado devuelto y comprometido.

**Resultado esperado:**

- Como máximo una nueva aprobación por $60.000.
- Total ejecutado más aprobado pendiente no superior a $100.000.
- No existe obligación financiera duplicada.

---

## CP-050. Ejecución repetida de devolución

**Referencia:** EP-58, CB-25.  
**Tipo:** idempotencia.

**Entrada:**

Devolución aprobada por $20.000.

**Pasos:**

1. Ejecutar la devolución simulada.
2. Simular pérdida de respuesta.
3. Repetir la operación cinco veces.
4. Consultar el historial financiero.

**Resultado esperado:**

- Un único movimiento efectivo de devolución.
- Importe devuelto: $20.000.
- Estado executed.
- Ninguna duplicación del movimiento.

---

## CP-051. Ejecución superior al importe aprobado

**Referencia:** EP-58.  
**Tipo:** validación financiera.

**Entrada:**

Devolución aprobada por $30.000.

Solicitud de ejecución: $45.000.

**Pasos:**

1. Autenticar al analista autorizado.
2. Solicitar ejecución por $45.000.
3. Consultar la obligación financiera.

**Resultado esperado:**

- Operación rechazada.
- Importe ejecutado: $0.
- La devolución conserva el estado aprobado.
- No se reconoce un movimiento económico por encima de la autorización.

---

## CP-052. Mantenimiento preventivo compatible

**Referencia:** HU-30, EP-60.  
**Tipo:** operativo.

**Entrada:**

CAN-01.

Intervalo libre de 08:00 a 12:00.

**Pasos:**

1. Registrar mantenimiento preventivo.
2. Consultar disponibilidad.
3. Intentar reservar de 09:00 a 10:00.
4. Consultar un intervalo posterior no afectado.

**Resultado esperado:**

- Mantenimiento creado.
- Cuatro horas bloqueadas.
- Reserva incompatible rechazada.
- Los intervalos restantes conservan su disponibilidad correspondiente.

---

## CP-053. Mantenimiento preventivo con reservas existentes

**Referencia:** CB-29, EP-60.  
**Tipo:** operativo.

**Entrada:**

Reserva confirmada de 10:00 a 11:00.

Mantenimiento preventivo solicitado de 09:00 a 12:00.

**Pasos:**

1. Establecer el compromiso confirmado.
2. Solicitar el mantenimiento.
3. Consultar la reserva y la instalación.

**Resultado esperado:**

- HTTP 409.
- El mantenimiento preventivo incompatible no se establece por el procedimiento ordinario.
- La reserva permanece confirmada.
- No se genera una cancelación automática.

---

## CP-054. Cierre inesperado con reservas pagadas

**Referencia:** RN-12, RN-40.  
**Tipo:** operativo y financiero.

**Entrada:**

CAN-06 posee tres reservas futuras con pagos de:

- $95.000.
- $30.000.
- $50.000.

**Pasos:**

1. Registrar un cierre de emergencia incompatible.
2. Consultar las reservas afectadas.
3. Intentar crear una reserva nueva.
4. Resolver las tres contrataciones mediante cancelación atribuible a la empresa.

**Resultado esperado:**

- Tres reservas identificadas como afectadas.
- Nuevas contrataciones incompatibles rechazadas.
- Historial comercial conservado.
- Importe total susceptible de devolución: $175.000.
- Ninguna penalización voluntaria aplicada.

---

## CP-055. Finalización de un bloqueo superpuesto

**Referencia:** RN-49.  
**Tipo:** consistencia temporal.

**Entrada:**

CAN-01:

- Mantenimiento A: 08:00–12:00.
- Mantenimiento B: 10:00–14:00.

Hora actual: 10:30.

**Pasos:**

1. Finalizar anticipadamente A.
2. Consultar disponibilidad de 11:00 a 12:00.
3. Consultar disponibilidad posterior a las 14:00.

**Resultado esperado:**

- A queda finalizado.
- B conserva su vigencia.
- El intervalo 11:00–12:00 continúa bloqueado.
- No se produce reapertura comercial indebida.

---

## CP-056. Procesamiento interrumpido de expiraciones

**Referencia:** CB-44, RNF-31.  
**Tipo:** recuperación.

**Entrada:**

200 reservas pendientes vencidas.

**Pasos:**

1. Iniciar el procesamiento correspondiente.
2. Interrumpirlo después de resolver 75 registros.
3. Reiniciar el procesamiento.
4. Consultar las 200 reservas.

**Resultado esperado:**

- Las 200 reservas terminan correctamente evaluadas.
- Las primeras 75 no reciben efectos secundarios duplicados.
- No se reactivan compromisos expirados.
- Ningún horario continúa bloqueado por una retención vencida.

---

## CP-057. Fallo de notificación después de confirmar

**Referencia:** RN-55, CB-42.  
**Tipo:** tolerancia a fallos.

**Entrada:**

Reserva confirmada de $90.000.

Pago efectivo: $30.000.

Servicio de notificaciones temporalmente indisponible.

**Pasos:**

1. Completar la confirmación.
2. Inducir el fallo de comunicación.
3. Consultar reserva, pago y saldo.
4. Restablecer el servicio secundario.
5. Reprocesar la notificación.

**Resultado esperado:**

- Una única reserva confirmada.
- Pago efectivo de $30.000.
- Saldo de $60.000.
- Fallo de comunicación identificable.
- Ningún pago o reserva adicional durante el reprocesamiento.

---

## CP-058. Reenvío de una comunicación obsoleta

**Referencia:** RNF-36, EP-66.  
**Tipo:** consistencia de eventos.

**Entrada:**

Una notificación de confirmación fallida.

Antes de reintentarse, la reserva correspondiente fue cancelada.

**Pasos:**

1. Solicitar el reprocesamiento.
2. Verificar el estado comercial actual.
3. Inspeccionar el resultado de la comunicación.

**Resultado esperado:**

- No se envía una confirmación que presente como vigente una reserva cancelada.
- Se identifica el carácter obsoleto del mensaje.
- La reserva permanece cancelada.
- No se reactivan compromisos.

---

## CP-059. Fallo de auditoría durante una operación crítica

**Referencia:** CB-43, RNF-39.  
**Tipo:** consistencia ante fallos.

**Entrada:**

Modificación administrativa de una tarifa de $65.000 a $95.000.

**Pasos:**

1. Preparar la operación autorizada.
2. Inducir un fallo que impida conservar la evidencia obligatoria.
3. Consultar la respuesta y el estado persistente.

**Resultado esperado:**

- La operación no se declara exitosamente completada sin evidencia.
- No queda un cambio comercial confirmado carente de auditoría obligatoria.
- Se registra información diagnóstica segura cuando sea posible.

---

## CP-060. Investigación de una operación histórica

**Referencia:** RN-54, EP-74.  
**Tipo:** auditoría y autorización.

**Entrada:**

Una reserva con los siguientes eventos:

1. Creación.
2. Confirmación.
3. Reprogramación.
4. Cancelación.
5. Aprobación de devolución.
6. Ejecución de devolución.

**Pasos:**

1. Consultar los eventos desde una identidad autorizada.
2. Ordenarlos cronológicamente.
3. Reconstruir la historia comercial y financiera.
4. Intentar acceder mediante un usuario cliente sin permiso de auditoría general.

**Resultado esperado:**

- Los seis eventos pueden reconstruirse.
- Se identifican responsables, instantes y cambios pertinentes.
- No aparecen secretos de autenticación.
- El cliente no obtiene acceso a la auditoría administrativa general.

---

# 12. Sprint 5 — Reportes, rendimiento y entrega final

**Identificador:** SP-05.  
**Duración propuesta:** 3 semanas.  
**Prioridad:** alta.

## 12.1. Objetivo del sprint

Transformar el backend funcional en un producto técnicamente defendible, demostrando exactitud analítica, seguridad, rendimiento, recuperación y facilidad de instalación.

La aprobación final no dependerá exclusivamente de que los endpoints respondan correctamente.

El desarrollador deberá presentar evidencia objetiva sobre el comportamiento del sistema.

## 12.2. Historias incluidas

| Historia | Funcionalidad |
|---|---|
| HU-35 | Reportes de ocupación |
| HU-36 | Reportes financieros |
| HU-37 | Análisis de clientes y resultados comerciales |
| HU-38 | Comparaciones, saldos y exportaciones |

También deberán completarse los requisitos no funcionales y las actividades de regresión de los sprints anteriores.

## 12.3. Ambigüedades que deben revisarse

| ID | Asunto |
|---|---|
| PA-15 | Corrección de reportes de periodos cerrados. |
| PA-25 | Rentabilidad y costos. |
| PA-26 | Medición de utilización real. |
| PA-27 | Clasificación de clientes frecuentes. |
| PA-28 | Presentación histórica de cuentas desactivadas. |

## 12.4. Backlog técnico y funcional

| ID | Actividad | Esfuerzo |
|---|---|---:|
| TK-041 | Construir y comprobar DATASET-AC-01. | 4 h |
| TK-042 | Resolver y verificar el banco de 50 ejercicios SQL. | 12 h |
| TK-043 | Implementar reportes operativos. | 6 h |
| TK-044 | Implementar reportes financieros y comparativos. | 7 h |
| TK-045 | Implementar exportaciones y consultas de diagnóstico. | 4 h |
| TK-046 | Generar DATASET-AC-03. | 5 h |
| TK-047 | Analizar planes de ejecución y optimizar consultas. | 6 h |
| TK-048 | Ejecutar pruebas de carga, cobertura y seguridad. | 6 h |
| TK-049 | Documentar y probar copias de seguridad y recuperación. | 5 h |
| TK-050 | Desplegar, documentar y preparar demostración final. | 5 h |
| **Total** | | **60 h** |

El esfuerzo de este sprint deberá ampliarse si las consultas complejas, el volumen de pruebas o las exigencias de rendimiento requieren más tiempo del estimado.

No deberán omitirse entregables para cumplir artificialmente la estimación de 60 horas.

## 12.5. Endpoints comprometidos

- EP-67 a EP-73.
- Validación final de EP-76 y EP-77.
- Revisión integral de EP-01 a EP-77.

Los reportes de la Parte 6 que todavía no dispongan de un contrato HTTP individual deberán entregarse como consultas reproducibles y resultados documentados.

Si el cliente exige su exposición mediante endpoints independientes, deberán aprobarse los contratos correspondientes.

## 12.6. Entregables

| ID | Entregable |
|---|---|
| ENT-SP5-01 | Conjunto principal de datos reproducible. |
| ENT-SP5-02 | Banco resuelto por el desarrollador de 50 consultas SQL. |
| ENT-SP5-03 | Reportes REP-01 a REP-14. |
| ENT-SP5-04 | Exportaciones verificables. |
| ENT-SP5-05 | Generador de datos ampliados. |
| ENT-SP5-06 | Evidencia de planes de ejecución. |
| ENT-SP5-07 | Informe de rendimiento. |
| ENT-SP5-08 | Informe de cobertura y regresión. |
| ENT-SP5-09 | Informe de pruebas de seguridad. |
| ENT-SP5-10 | Procedimiento de backup y restauración probado. |
| ENT-SP5-11 | Backend desplegado en ambiente demostrable. |
| ENT-SP5-12 | Documentación OpenAPI completa. |
| ENT-SP5-13 | README profesional. |
| ENT-SP5-14 | Registro final de decisiones técnicas. |
| ENT-SP5-15 | Demostración funcional del producto. |

## 12.7. Criterios de terminado

| ID | Condición |
|---|---|
| DONE-SP5-01 | Los totales maestros de DATASET-AC-01 coinciden. |
| DONE-SP5-02 | Los 50 ejercicios SQL producen los resultados establecidos. |
| DONE-SP5-03 | Los reportes respetan la autorización por alcance. |
| DONE-SP5-04 | Las agregaciones financieras no presentan duplicidades. |
| DONE-SP5-05 | Los indicadores temporales consideran correctamente los bloqueos. |
| DONE-SP5-06 | Se cumplen o documentan honestamente los resultados de rendimiento. |
| DONE-SP5-07 | Se alcanzan los objetivos de cobertura exigidos. |
| DONE-SP5-08 | Se demuestra una restauración controlada. |
| DONE-SP5-09 | El producto puede instalarse siguiendo su documentación. |
| DONE-SP5-10 | El ambiente desplegado protege secretos y datos privados. |
| DONE-SP5-11 | No existen defectos críticos o altos sin resolución para la entrega. |
| DONE-SP5-12 | Los casos CP-061 a CP-075 son exitosos. |

---

# 13. Casos de prueba del Sprint 5

## CP-061. Integridad del conjunto principal

**Referencia:** DATASET-AC-01, CTRL-01 a CTRL-46.  
**Tipo:** integración de datos.

**Entrada:** conjunto principal completo.

**Pasos:**

1. Preparar una base de datos de evaluación vacía.
2. Cargar los datos mediante el procedimiento reproducible del desarrollador.
3. Ejecutar las consultas de control.
4. Comparar los 46 totales maestros.

**Resultado esperado:**

Entre otros:

- 18 usuarios.
- 8 canchas.
- 30 reservas.
- 34 pagos efectivos.
- 6 devoluciones.
- $1.598.000 recibidos acumulados.
- $144.000 devueltos.
- Cero compromisos temporalmente incompatibles.

Todos los controles aplicables deberán coincidir.

---

## CP-062. Flujo financiero mensual

**Referencia:** REP-02, EP-68.  
**Tipo:** analítico.

**Entrada:** DATASET-AC-01, enero de 2027.

**Pasos:**

1. Consultar el reporte financiero empresarial.
2. Agrupar por sede.
3. Comparar resultados y totales.

**Resultado esperado:**

| Sede | Recibido | Devuelto | Neto |
|---|---:|---:|---:|
| SED-01 | $693.000 | $19.000 | $674.000 |
| SED-02 | $540.000 | $125.000 | $415.000 |
| SED-03 | $340.000 | $0 | $340.000 |
| Total | $1.573.000 | $144.000 | $1.429.000 |

El pago de diciembre por $25.000 no forma parte de los ingresos de enero.

---

## CP-063. Exactitud ante relaciones múltiples

**Referencia:** RN-53, SQL-41.  
**Tipo:** regresión analítica.

**Entrada:**

RES-013 posee tres pagos por un total de $100.000 y dos notificaciones.

**Pasos:**

1. Obtener el reporte financiero por reserva.
2. Incorporar diez notificaciones adicionales como datos controlados.
3. Repetir el reporte.
4. Comparar importes.

**Resultado esperado:**

- Pagos efectivos: tres.
- Total recibido: $100.000.
- Notificaciones: doce.
- Dinero recibido sin modificaciones.
- Ningún importe financiero multiplicado por las relaciones adicionales.

---

## CP-064. Consolidación de mantenimientos

**Referencia:** REP-09, SQL-43.  
**Tipo:** analítico temporal.

**Entrada:** DP-21.

**Pasos:**

1. Calcular duración bruta de mantenimientos.
2. Obtener la duración comercial efectivamente bloqueada.
3. Agrupar por cancha.
4. Comparar los resultados.

**Resultado esperado:**

- Duración bruta: 46 horas.
- Tiempo duplicado: 1 hora.
- Tiempo fuera de funcionamiento: 2 horas.
- Bloqueo comercial efectivo: 43 horas.
- CAN-01: cuatro horas bloqueadas.

---

## CP-065. Reporte con capacidad comercializable cero

**Referencia:** SQL-46.  
**Tipo:** caso límite analítico.

**Entrada:**

CAN-04, 24 de enero de 2027.

Mantenimiento durante todo el horario comercial.

**Pasos:**

1. Consultar el reporte diario.
2. Revisar el denominador de utilización.
3. Inspeccionar la representación JSON.

**Resultado esperado:**

- Horas operativas: 17.
- Horas bloqueadas: 17.
- Horas comercializables: 0.
- Horas utilizadas: 0.
- Utilización: null.
- No existe división entre cero ni error interno.

---

## CP-066. Restricción de reportes según sede

**Referencia:** SEG-48, REP-R02.  
**Tipo:** autorización.

**Entrada:**

Una cuenta con autorización exclusiva sobre SED-01 y permiso válido para consultar el reporte financiero.

**Pasos:**

1. Consultar el reporte sin especificar sede.
2. Comparar sus totales.
3. Intentar solicitar expresamente SED-02.

**Resultado esperado:**

Para la consulta autorizada:

- Dinero recibido: $693.000.
- Dinero devuelto: $19.000.
- Flujo neto: $674.000.

La consulta no incluye información de otras sedes.

El filtro no autorizado se rechaza conforme al contrato y la política de acceso.

---

## CP-067. Comparación financiera con periodo inicial vacío

**Referencia:** REP-11, CB-41.  
**Tipo:** caso límite.

**Entrada:**

- Periodo A: flujo neto $0.
- Periodo B: flujo neto $500.000.

**Pasos:**

1. Consultar la comparación.
2. Revisar el resultado absoluto.
3. Revisar el porcentaje.

**Resultado esperado:**

- Variación absoluta: $500.000.
- Variación porcentual: null.
- El resultado identifica que el porcentaje ordinario no es aplicable.
- No se presenta crecimiento ficticio del 100%.

---

## CP-068. Consistencia entre reporte y exportación

**Referencia:** EP-73, REP-R11.  
**Tipo:** integración.

**Entrada:**

Reporte financiero de enero para SED-01.

**Pasos:**

1. Obtener el reporte JSON.
2. Exportar utilizando los mismos filtros.
3. Comparar cantidades y valores.
4. Evaluar el tratamiento de campos textuales potencialmente peligrosos para hojas de cálculo.

**Resultado esperado:**

- Resultados monetarios equivalentes.
- CSV válido.
- Exportación limitada al alcance autorizado.
- No se exponen campos innecesarios.
- Los datos no generan fórmulas peligrosas al abrirse en una hoja de cálculo compatible.

---

## CP-069. Límites de paginación y complejidad

**Referencia:** API-P05, QRY-01 a QRY-08.  
**Tipo:** validación y rendimiento.

**Entrada:**

Solicitudes independientes:

- page_size igual a 100.
- page_size igual a 101.
- page_size igual a 100.000.
- Consulta analítica superior a 366 días.
- Consulta pública de disponibilidad superior a siete días.

**Pasos:**

1. Ejecutar cada solicitud.
2. Comparar los resultados.
3. Verificar el volumen de datos procesado y devuelto.

**Resultado esperado:**

- Tamaño 100: permitido.
- Tamaños superiores: HTTP 400.
- Periodos fuera de los límites: rechazados.
- No se producen respuestas desproporcionadas ni errores internos.

---

## CP-070. Detección de consultas repetitivas

**Referencia:** RNF-24.  
**Tipo:** rendimiento.

**Entrada:**

Tres conjuntos de historial con 10, 50 y 100 reservas.

**Pasos:**

1. Consultar cada conjunto.
2. Medir las operaciones ejecutadas contra PostgreSQL.
3. Comparar los resultados.
4. Revisar el acceso a información relacionada.

**Resultado esperado:**

El número de consultas no deberá crecer innecesariamente por recuperar individualmente los datos relacionados de cada reserva.

No se fija un número absoluto de consultas, porque depende del diseño adoptado.

El desarrollador deberá justificar el comportamiento medido y demostrar que no existe un patrón repetitivo injustificado.

---

## CP-071. Prueba de carga ordinaria

**Referencia:** RNF-16.  
**Tipo:** rendimiento.

**Entrada:**

DATASET-AC-03 y distribución de operaciones establecida en RNF-16.

**Pasos:**

1. Documentar las características del ambiente.
2. Preparar consumidores distribuidos.
3. Ejecutar 50 solicitudes por segundo durante diez minutos.
4. Medir percentiles, errores y recursos.
5. Verificar invariantes después de la prueba.

**Resultado esperado:**

- Aproximadamente 30.000 solicitudes.
- Objetivos de latencia evaluados por operación.
- Menos del 0,5% de errores internos inesperados sobre solicitudes ordinarias elegibles.
- Cero violaciones de invariantes.
- Informe de p50, p95 y p99.

No deberán ocultarse resultados desfavorables.

---

## CP-072. Protección frente a abuso de la API

**Referencia:** RL-01 a RL-22.  
**Tipo:** seguridad y carga.

**Entrada:**

Una fuente controlada de evaluación realiza:

- 100 intentos fallidos de login.
- 1.000 solicitudes de recuperación.
- 1.000 consultas públicas.
- Solicitudes de exportación superiores al límite establecido.

**Pasos:**

1. Ejecutar cada escenario de manera aislada.
2. Registrar códigos HTTP.
3. Comprobar encabezados Retry-After.
4. Verificar el comportamiento de solicitudes legítimas independientes.

**Resultado esperado:**

- Aplicación efectiva de los límites correspondientes.
- HTTP 429 cuando proceda.
- No se producen sesiones ni operaciones comerciales indebidas.
- Los controles no pueden eludirse sistemáticamente mediante solicitudes concurrentes.
- Los resultados se encuentran documentados.

---

## CP-073. Restauración de base de datos

**Referencia:** RNF-48 a RNF-57.  
**Tipo:** recuperación.

**Entrada:**

Una copia de seguridad controlada que contiene usuarios, reservas, pagos y auditoría.

**Pasos:**

1. Generar o seleccionar el punto de recuperación.
2. Restaurarlo en un ambiente independiente.
3. Consultar los totales comerciales.
4. Verificar relaciones con comprobantes.
5. Ejecutar operaciones funcionales de prueba.
6. Medir el tiempo de recuperación.

**Resultado esperado:**

- La restauración es utilizable.
- Se identifican el RPO y RTO observados.
- No existen relaciones comerciales huérfanas.
- No aparecen reservas incompatibles.
- Las posibles diferencias posteriores al punto recuperado quedan identificadas.

---

## CP-074. Restauración de una sesión previamente revocada

**Referencia:** RNF-56.  
**Tipo:** seguridad y recuperación.

**Entrada:**

- Una sesión activa.
- Una copia de seguridad anterior a su revocación.
- Credenciales cuyo vencimiento todavía no ha sido alcanzado.

**Pasos:**

1. Revocar la sesión.
2. Verificar que sus credenciales no funcionan.
3. Restaurar el punto anterior mediante el procedimiento aprobado.
4. Intentar utilizar las credenciales históricas.

**Resultado esperado:**

- Las credenciales previamente revocadas no vuelven a obtener acceso.
- La recuperación conserva una condición de confianza segura.
- El procedimiento está documentado y es reproducible.

---

## CP-075. Demostración integral desde una instalación limpia

**Referencia:** RNF-58 a RNF-76, DOC-API-01 a DOC-API-05.  
**Tipo:** aceptación final.

**Entrada:**

Repositorio del proyecto y documentación de instalación.

**Pasos:**

1. Preparar un ambiente sin instalaciones previas del proyecto.
2. Seguir exclusivamente las instrucciones documentadas.
3. Preparar PostgreSQL y los datos iniciales.
4. Ejecutar las pruebas automatizadas.
5. Realizar login.
6. Crear una reserva.
7. Registrar y reconocer un pago.
8. Confirmar la contratación.
9. Cancelarla o completar el servicio, según el escenario.
10. Consultar el reporte correspondiente.

**Resultado esperado:**

- El proyecto funciona sin depender de configuraciones personales no documentadas.
- Los datos y credenciales de evaluación son ficticios.
- La API responde según su contrato.
- Los flujos críticos pueden demostrarse de principio a fin.
- El conjunto de pruebas es ejecutable.
- No existen secretos reales incorporados al repositorio.

---

# 14. Matriz general de pruebas

| Sprint | Casos | Cantidad | Área principal |
|---|---|---:|---|
| SP-01 | CP-001 a CP-015 | 15 | Identidad y seguridad |
| SP-02 | CP-016 a CP-030 | 15 | Disponibilidad y concurrencia |
| SP-03 | CP-031 a CP-045 | 15 | Estados comerciales y pagos |
| SP-04 | CP-046 a CP-060 | 15 | Devoluciones y recuperación |
| SP-05 | CP-061 a CP-075 | 15 | Reportes, rendimiento y despliegue |
| **Total** | | **75** | |

Estos 75 casos representan las pruebas principales de aceptación por sprint.

No sustituyen los criterios individuales de las 40 historias de usuario, los casos borde de la Parte 3, la matriz de seguridad de la Parte 4 ni las pruebas de regresión adicionales.

---

# 15. Protocolo de ejecución y evidencia de pruebas

## 15.1. Estados permitidos

| ID | Estado | Significado |
|---|---|---|
| TST-E01 | No ejecutada | La prueba todavía no ha sido realizada. |
| TST-E02 | Exitosa | El resultado coincide con las condiciones esperadas. |
| TST-E03 | Fallida | Existe una diferencia verificable. |
| TST-E04 | Bloqueada | Una dependencia impide ejecutar la prueba. |
| TST-E05 | No aplicable | Existe una justificación aprobada de exclusión. |

Una prueba bloqueada no deberá contabilizarse como exitosa.

## 15.2. Registro obligatorio

Cada ejecución deberá conservar la siguiente información.

| Campo | Contenido |
|---|---|
| Identificador | CP-XXX. |
| Fecha de ejecución | Momento real de evaluación. |
| Versión evaluada | Commit o versión del proyecto. |
| Ambiente | Desarrollo, pruebas o producción demostrable. |
| Precondiciones | Estado inicial necesario. |
| Entrada | Datos utilizados. |
| Resultado esperado | Resultado del SRS. |
| Resultado observado | Comportamiento obtenido. |
| Estado | Exitosa, fallida, bloqueada, etc. |
| Evidencia | Resultado automatizado, registro o respuesta HTTP. |
| Incidencia asociada | Identificador del defecto, si existe. |
| Observaciones | Restricciones o particularidades. |

## 15.3. Ejemplo de registro de evaluación

Los siguientes valores son ilustrativos y no corresponden a pruebas realmente ejecutadas.

| Campo | Ejemplo |
|---|---|
| Identificador | CP-024 |
| Versión | Commit de referencia del Sprint 2 |
| Solicitudes concurrentes | 100 |
| Reservas creadas | 1 |
| Conflictos | 99 |
| Errores internos | 0 |
| Violaciones de invariantes | 0 |
| Duración del lote | 4,2 segundos |
| Estado | Exitosa |

---

# 16. Clasificación y gestión de defectos

## 16.1. Niveles de severidad

| ID | Severidad | Definición | Ejemplo |
|---|---|---|---|
| DEF-S01 | Crítica | Compromete seguridad, integridad financiera o invariantes esenciales. | Dos reservas confirmadas sobre la misma cancha e intervalo. |
| DEF-S02 | Alta | Impide una funcionalidad esencial o produce resultados empresariales incorrectos. | Un reporte financiero duplica todos los pagos. |
| DEF-S03 | Media | Afecta una funcionalidad sin comprometer directamente la integridad fundamental. | Un filtro autorizado devuelve resultados incompletos. |
| DEF-S04 | Baja | Afecta aspectos secundarios de documentación, presentación o comodidad. | Descripción incompleta de un parámetro de consulta. |

## 16.2. Priorización de resolución

| Severidad | Condición de avance |
|---|---|
| Crítica | Impide aprobar el sprint afectado. |
| Alta | Debe resolverse antes de aceptar las funcionalidades dependientes. |
| Media | Puede incorporarse al backlog con justificación y fecha objetivo. |
| Baja | Puede incorporarse al backlog de mejora. |

No deberá aprobarse la entrega final con defectos críticos o altos sin resolución.

## 16.3. Formato de reporte de defecto

| Campo | Contenido |
|---|---|
| ID | BUG-XXX |
| Título | Descripción breve y específica. |
| Historia relacionada | HU-XX |
| Regla vulnerada | RN-XX, SEG-XX o RNF-XX |
| Caso de prueba | CP-XXX |
| Severidad | Crítica, alta, media o baja. |
| Ambiente | Configuración evaluada. |
| Precondiciones | Datos iniciales. |
| Pasos de reproducción | Secuencia mínima. |
| Resultado esperado | Comportamiento contractual. |
| Resultado observado | Comportamiento real. |
| Evidencia | Respuestas, registros o mediciones. |
| Causa | Una vez identificada. |
| Corrección | Referencia al cambio realizado. |
| Regresión | Prueba que evita su reaparición. |

## 16.4. Ejemplos de defectos que invalidan funcionalidades

### BUG-REF-01. Doble reserva concurrente

**Severidad:** crítica.

Dos solicitudes simultáneas reciben HTTP 201 y establecen compromisos incompatibles sobre CAN-01.

**Consecuencia comercial:** dos clientes poseen derecho aparente a utilizar la misma instalación.

**Requerimientos afectados:** RN-10, INV-03, RNF-17.

### BUG-REF-02. Refresh reutilizable

**Severidad:** crítica.

Un refresh token consumido puede generar tres nuevas sucesiones independientes de credenciales.

**Consecuencia:** no existe control confiable sobre el ciclo de vida de las sesiones.

**Requerimientos afectados:** SEG-17 y SEG-18.

### BUG-REF-03. Exposición de reservas ajenas

**Severidad:** crítica.

Felipe puede consultar reservas pertenecientes a Camila cambiando el identificador solicitado.

**Consecuencia:** exposición de información comercial y personal privada.

**Requerimiento afectado:** SEG-46.

### BUG-REF-04. Reporte financiero inflado

**Severidad:** alta.

Una reserva con tres pagos de $20.000 y cuatro notificaciones aparece con ingresos por $240.000.

**Resultado correcto:** $60.000.

**Requerimiento afectado:** RN-53.

### BUG-REF-05. Devolución superior a fondos disponibles

**Severidad:** crítica.

Una reserva con $100.000 efectivamente recibidos permite ejecutar devoluciones acumuladas por $140.000.

**Consecuencia comercial:** restitución indebida de $40.000.

**Requerimiento afectado:** INV-10.

---

# 17. Rúbrica de evaluación técnica

**Identificador:** RUB-AC-01.  
**Puntaje máximo:** 100 puntos.

La rúbrica evaluará el producto final y la capacidad del desarrollador para justificar sus decisiones.

No se otorgará el puntaje completo únicamente por utilizar determinadas bibliotecas, patrones arquitectónicos o nombres de tecnologías.

## 17.1. Distribución general

| Categoría | Puntaje |
|---|---:|
| RUB-A — Modelo de datos e integridad | 20 |
| RUB-B — Autenticación y seguridad | 25 |
| RUB-C — Calidad de código, arquitectura y consultas | 20 |
| RUB-D — Pruebas y confiabilidad | 20 |
| RUB-E — Documentación profesional | 8 |
| RUB-F — Despliegue y operación | 7 |
| **Total** | **100** |

---

# 18. RUB-A — Modelo de datos e integridad

**Puntaje máximo: 20 puntos.**

| ID | Criterio | Evidencia esperada | Puntos |
|---|---|---|---:|
| RUB-A01 | Modelado del dominio | Entidades coherentes con las necesidades comerciales. | 4 |
| RUB-A02 | Cardinalidades y normalización | Relaciones justificadas y ausencia de redundancias problemáticas. | 3 |
| RUB-A03 | Restricciones de integridad | Protección verificable de invariantes persistentes. | 4 |
| RUB-A04 | Concurrencia de reservas | Ausencia de compromisos incompatibles ante solicitudes simultáneas. | 4 |
| RUB-A05 | Integridad financiera | Pagos, devoluciones y estados económicos consistentes. | 3 |
| RUB-A06 | Historial y evolución | Conservación de cambios y procedimientos reproducibles de evolución de datos. | 2 |
| **Total** | | | **20** |

## Evidencia insuficiente

- Presentar un diagrama sin explicar las relaciones.
- Utilizar únicamente validaciones superficiales de formularios.
- No comprobar concurrencia real.
- Eliminar registros financieros para corregir errores.
- Almacenar importes contradictorios sin una política de consistencia.
- Confundir estados comerciales con estados de pago.

---

# 19. RUB-B — Autenticación y seguridad

**Puntaje máximo: 25 puntos.**

| ID | Criterio | Evidencia esperada | Puntos |
|---|---|---|---:|
| RUB-B01 | Autenticación JWT | Validación de firma, propósito, emisor, audiencia y vigencia. | 4 |
| RUB-B02 | Rotación de refresh tokens | Invalidación, reutilización y concurrencia correctamente evaluadas. | 4 |
| RUB-B03 | Revocación y sesiones | Logout inmediato, sesiones independientes y revocaciones globales. | 4 |
| RUB-B04 | Contraseñas y recuperación | Almacenamiento seguro, credenciales temporales y uso único. | 3 |
| RUB-B05 | Autorización | Permisos por rol, sede, objeto y campo. | 5 |
| RUB-B06 | Protección contra abuso | Rate limiting y comportamiento concurrente. | 2 |
| RUB-B07 | Protección de datos | Errores, archivos, secretos, registros y CORS. | 3 |
| **Total** | | | **25** |

## Evidencia insuficiente

- Verificar únicamente que el usuario está autenticado.
- Permitir acceder a objetos privados conociendo su identificador.
- Considerar suficiente la firma del JWT para autorizar cualquier operación.
- Invalidar solamente refresh tokens cuando se exige revocar la sesión completa.
- Exponer credenciales en respuestas o logs.
- Permitir modificar roles desde el perfil ordinario.
- Confiar en información administrativa enviada por el consumidor.

---

# 20. RUB-C — Calidad de código, arquitectura y consultas

**Puntaje máximo: 20 puntos.**

| ID | Criterio | Evidencia esperada | Puntos |
|---|---|---|---:|
| RUB-C01 | Separación de responsabilidades | Componentes comprensibles con dependencias justificadas. | 4 |
| RUB-C02 | Reglas de negocio | Ausencia de duplicación incoherente y responsabilidades bien delimitadas. | 3 |
| RUB-C03 | Manejo de errores | Contrato consistente y fallos comerciales correctamente identificados. | 3 |
| RUB-C04 | Dominio de SQL y ORM | Banco de consultas resuelto y comportamiento explicable. | 4 |
| RUB-C05 | Rendimiento de consultas | Planes de ejecución, mediciones y optimizaciones justificadas. | 3 |
| RUB-C06 | Legibilidad y mantenibilidad | Nombres coherentes, cambios comprensibles y complejidad razonable. | 3 |
| **Total** | | | **20** |

## Evidencia insuficiente

- Concentrar responsabilidades sin justificación en componentes excesivamente grandes.
- Repetir reglas financieras contradictorias.
- Capturar errores de manera indiscriminada y ocultar fallos reales.
- Ejecutar consultas individuales innecesarias por cada elemento.
- Añadir índices sin analizar patrones de consulta.
- Construir abstracciones que aumentan complejidad sin resolver una necesidad concreta.
- No poder explicar código incorporado al proyecto.

---

# 21. RUB-D — Pruebas y confiabilidad

**Puntaje máximo: 20 puntos.**

| ID | Criterio | Evidencia esperada | Puntos |
|---|---|---|---:|
| RUB-D01 | Pruebas unitarias e integración | Reglas comerciales y persistencia verificadas. | 4 |
| RUB-D02 | Pruebas de API y autorización | Contrato HTTP y recursos privados evaluados. | 4 |
| RUB-D03 | Concurrencia | Pruebas reales de solicitudes simultáneas. | 4 |
| RUB-D04 | Fallos y recuperación | Interrupciones controladas y consistencia posterior. | 3 |
| RUB-D05 | Cobertura | Cumplimiento justificado de RNF-71 a RNF-73. | 3 |
| RUB-D06 | Rendimiento y regresión | Resultados reproducibles y pruebas de comportamiento previo. | 2 |
| **Total** | | | **20** |

## Evidencia insuficiente

- Presentar únicamente capturas de Postman.
- Probar solo casos exitosos.
- Considerar una ejecución secuencial como prueba concurrente.
- Utilizar una base de datos diferente para verificar restricciones específicas de PostgreSQL.
- Obtener alta cobertura sin comprobar resultados importantes.
- Modificar pruebas para aceptar resultados incorrectos.

---

# 22. RUB-E — Documentación profesional

**Puntaje máximo: 8 puntos.**

| ID | Criterio | Evidencia esperada | Puntos |
|---|---|---|---:|
| RUB-E01 | README | Instalación, funcionamiento, demostración y propósito claros. | 2 |
| RUB-E02 | OpenAPI | Contratos, autenticación, errores y ejemplos actualizados. | 2 |
| RUB-E03 | Modelo y decisiones | Diagrama, diccionario y registro de decisiones técnicas. | 2 |
| RUB-E04 | Trazabilidad | Relación entre historias, pruebas, reglas y cambios. | 1 |
| RUB-E05 | Historial Git | Commits comprensibles y evolución verificable. | 1 |
| **Total** | | | **8** |

## Evidencia insuficiente

- README limitado al nombre del proyecto.
- Instrucciones que dependen de rutas personales.
- Documentación de endpoints inexistentes.
- Diagrama desactualizado respecto a la implementación.
- Commits sin significado o un único commit que incorpora todo el sistema.

---

# 23. RUB-F — Despliegue y operación

**Puntaje máximo: 7 puntos.**

| ID | Criterio | Evidencia esperada | Puntos |
|---|---|---|---:|
| RUB-F01 | Instalación reproducible | Ambiente independiente preparado mediante instrucciones verificadas. | 2 |
| RUB-F02 | Configuración segura | Secretos protegidos, ambientes separados y depuración pública desactivada. | 2 |
| RUB-F03 | Copias y recuperación | Restauración controlada y resultados documentados. | 2 |
| RUB-F04 | Observabilidad | Comprobaciones de salud y registros útiles para diagnóstico. | 1 |
| **Total** | | | **7** |

## Evidencia insuficiente

- Proyecto funcional exclusivamente en el computador del desarrollador.
- Contraseñas reales incorporadas al repositorio.
- Ausencia de procedimiento de restauración.
- Exposición de trazas de error en producción.
- Afirmar disponibilidad mensual sin mediciones suficientes.

---

# 24. Método de asignación de puntaje

Cada criterio de la rúbrica podrá recibir una proporción del puntaje máximo.

| Nivel | Proporción | Interpretación |
|---|---:|---|
| EV-00 | 0% | No implementado o sin evidencia. |
| EV-01 | 25% | Implementación inicial con deficiencias importantes. |
| EV-02 | 50% | Funcional en situaciones ordinarias, pero incompleto en casos críticos. |
| EV-03 | 75% | Implementación sólida con limitaciones menores o evidencia incompleta. |
| EV-04 | 100% | Cumplimiento completo, verificable y justificable. |

### Ejemplo de calificación

Criterio RUB-B02: máximo cuatro puntos.

| Evaluación | Proporción | Puntaje |
|---|---:|---:|
| No existe rotación | 0% | 0 |
| Existe rotación con deficiencias graves | 25% | 1 |
| Rotación ordinaria correcta, sin concurrencia suficiente | 50% | 2 |
| Rotación y concurrencia correctas, evidencia incompleta | 75% | 3 |
| Cumplimiento completo y demostrable | 100% | 4 |

Los puntos parciales no eliminan la obligación de corregir defectos críticos.

---

# 25. Condiciones de rechazo crítico

Existen defectos cuya gravedad impide aprobar el proyecto aunque el resultado aritmético de la rúbrica sea elevado.

| ID | Condición de rechazo |
|---|---|
| REJ-01 | Dos compromisos incompatibles sobre una misma cancha. |
| REJ-02 | Exposición de información privada de clientes ajenos. |
| REJ-03 | Almacenamiento de contraseñas originales o recuperables indebidamente. |
| REJ-04 | Aceptación de JWT manipulados o no auténticos. |
| REJ-05 | Reutilización no controlada de refresh tokens. |
| REJ-06 | Una sesión revocada continúa autorizando operaciones protegidas. |
| REJ-07 | Escalamiento de privilegios mediante datos enviados por el usuario. |
| REJ-08 | Reconocimiento duplicado de una misma transacción financiera. |
| REJ-09 | Devoluciones superiores a los fondos susceptibles de restitución. |
| REJ-10 | Pérdida de un compromiso válido durante una reprogramación fallida. |
| REJ-11 | Exposición de secretos operativos reales. |
| REJ-12 | Una operación crítica se confirma sin evidencia obligatoria. |
| REJ-13 | Restauración que reactiva credenciales previamente comprometidas. |
| REJ-14 | Manipulación deliberada de resultados de pruebas o rendimiento. |
| REJ-15 | Incapacidad de reproducir las funcionalidades fundamentales del producto. |

La evaluación deberá conservar el puntaje observado y declarar el resultado como no aprobado mientras persista la condición crítica.

No se considerará que una buena documentación compensa una vulnerabilidad grave.

---

# 26. Interpretación de resultados

| Puntaje | Clasificación | Interpretación |
|---|---|---|
| 95–100 | Sobresaliente | Producto sólido, evidencia rigurosa y decisiones defendibles. |
| 85–94,99 | Muy bueno | Proyecto de portafolio fuerte, con limitaciones menores. |
| 75–84,99 | Bueno | Backend funcional y razonablemente estructurado, con oportunidades relevantes de mejora. |
| 65–74,99 | Insuficiente para aceptación | Requiere completar componentes importantes. |
| Menos de 65 | Insuficiente | Presenta deficiencias importantes de implementación o comprensión. |

### EV-FINAL-01. Condiciones mínimas de aprobación

El proyecto se considerará aprobado cuando:

1. Obtenga al menos 75 puntos.
2. No presente condiciones de rechazo crítico.
3. No posea defectos altos sin resolución.
4. Las 40 historias obligatorias estén terminadas, salvo modificaciones de alcance aprobadas.
5. Las 75 pruebas principales sean exitosas o exista una exclusión formalmente aprobada que no reduzca la seguridad ni la integridad.
6. Los entregables sean reproducibles.

### EV-FINAL-02. Objetivo de portafolio

Se establece como objetivo deseable alcanzar al menos 85 puntos y poder defender verbalmente las decisiones técnicas principales.

La calificación representa una rúbrica de este proyecto ficticio, no una certificación profesional ni una garantía de contratación laboral.

---

# 27. Calificación progresiva por sprint

No todas las categorías de la rúbrica final pueden evaluarse completamente desde el primer sprint.

Se utilizarán evaluaciones parciales ajustadas al alcance comprometido.

| Categoría | SP-01 | SP-02 | SP-03 | SP-04 | SP-05 |
|---|---:|---:|---:|---:|---:|
| Modelo de datos | 15 | 30 | 25 | 20 | 20 |
| Seguridad | 40 | 15 | 20 | 15 | 25 |
| Calidad técnica | 15 | 20 | 20 | 20 | 20 |
| Pruebas | 20 | 25 | 25 | 30 | 20 |
| Documentación | 5 | 5 | 5 | 10 | 8 |
| Despliegue y operación | 5 | 5 | 5 | 5 | 7 |
| **Total** | **100** | **100** | **100** | **100** | **100** |

La calificación de cada sprint deberá interpretar los criterios dentro de sus entregables comprometidos.

Por ejemplo, SP-01 no pierde puntos porque todavía no existan reportes financieros. Sí podrá perderlos por no garantizar la seguridad de las sesiones.

Las condiciones de rechazo crítico aplicarán desde el momento en que la funcionalidad correspondiente exista.

La nota final del proyecto será una evaluación independiente mediante RUB-AC-01. No será necesariamente el promedio aritmético de las notas de los sprints.

---

# 28. Registro de decisiones arquitectónicas

El desarrollador deberá conservar un registro de decisiones técnicas relevantes.

No se exige utilizar un formato o herramienta específica, pero cada decisión deberá poder investigarse posteriormente.

## 28.1. Decisiones mínimas que deben documentarse

| ID | Tema |
|---|---|
| ADR-001 | Organización de aplicaciones Django. |
| ADR-002 | Representación de usuarios e identidades. |
| ADR-003 | Roles y autorización por sede. |
| ADR-004 | Administración del ciclo de vida de JWT. |
| ADR-005 | Identificación y revocación de sesiones. |
| ADR-006 | Protección de contraseñas y credenciales temporales. |
| ADR-007 | Estrategia de rate limiting. |
| ADR-008 | Representación de horarios e intervalos. |
| ADR-009 | Prevención de reservas incompatibles. |
| ADR-010 | Delimitación de transacciones críticas. |
| ADR-011 | Estrategia de idempotencia. |
| ADR-012 | Conservación de precios e historial comercial. |
| ADR-013 | Representación de pagos y comprobantes. |
| ADR-014 | Control de límites de devolución. |
| ADR-015 | Almacenamiento y protección de archivos. |
| ADR-016 | Procesamiento de tareas diferidas. |
| ADR-017 | Auditoría y registros técnicos. |
| ADR-018 | Consultas complejas y estrategias de indexación. |
| ADR-019 | Copias de seguridad y recuperación. |
| ADR-020 | Configuración y despliegue. |

## 28.2. Formato mínimo de una decisión

| Campo | Información |
|---|---|
| Identificador | ADR-XXX |
| Título | Decisión evaluada. |
| Estado | Propuesta, aceptada, reemplazada o descartada. |
| Contexto | Problema que necesita resolverse. |
| Requerimientos relacionados | Identificadores del SRS. |
| Alternativas consideradas | Opciones razonables. |
| Decisión | Alternativa adoptada por el desarrollador. |
| Justificación | Razones técnicas y comerciales. |
| Consecuencias positivas | Beneficios esperados. |
| Consecuencias negativas | Costos, restricciones o riesgos. |
| Evidencia | Pruebas, mediciones o documentación. |

Una decisión no deberá justificarse únicamente indicando que determinada tecnología es popular.

---

# 29. Gestión de riesgos del proyecto

| ID | Riesgo | Probabilidad | Impacto | Evidencia de tratamiento |
|---|---|---|---|---|
| RSK-01 | Doble contratación concurrente. | Alta | Crítico | Pruebas RNF-17. |
| RSK-02 | Revocación incompleta de JWT. | Alta | Crítico | CP-010 a CP-013. |
| RSK-03 | Exposición de recursos ajenos. | Alta | Crítico | Matriz de autorización. |
| RSK-04 | Duplicación de pagos. | Media | Crítico | Pruebas financieras concurrentes. |
| RSK-05 | Devoluciones excesivas. | Media | Crítico | CP-049 y casos borde. |
| RSK-06 | Multiplicación de importes en reportes. | Alta | Alto | SQL-41 y CP-063. |
| RSK-07 | Requerimientos comerciales sin aclarar. | Alta | Alto | Registro de decisiones PA. |
| RSK-08 | Consultas demasiado costosas. | Alta | Alto | Planes de ejecución y mediciones. |
| RSK-09 | Pérdida de archivos de comprobantes. | Media | Alto | Prueba de recuperación. |
| RSK-10 | Dependencia excesiva de servicios externos. | Media | Alto | Ambientes y simulaciones reproducibles. |
| RSK-11 | Crecimiento descontrolado del alcance. | Alta | Alto | Control formal de cambios. |
| RSK-12 | Falta de tiempo del desarrollador individual. | Alta | Alto | Priorización y planificación por sprint. |
| RSK-13 | Código difícil de explicar o mantener. | Media | Alto | Revisión técnica y ADR. |
| RSK-14 | Secretos publicados accidentalmente. | Media | Crítico | Inspección de repositorio y configuración. |
| RSK-15 | Pruebas insuficientes para condiciones concurrentes. | Alta | Alto | Repeticiones y evidencia reproducible. |
| RSK-16 | Datos sintéticos inconsistentes. | Media | Alto | Totales maestros e invariantes. |
| RSK-17 | Restauración que recupera sesiones comprometidas. | Media | Crítico | CP-074. |
| RSK-18 | Diferencias entre documentación e implementación. | Alta | Medio | Pruebas contractuales. |

---

# 30. Control de cambios de requerimientos

Las ambigüedades intencionales representan situaciones que deberán tratarse durante el proyecto, no errores que puedan resolverse arbitrariamente mediante código.

## 30.1. Formato de solicitud de cambio

| Campo | Información |
|---|---|
| Identificador | CR-XXX |
| Solicitante | Actor empresarial autorizado. |
| Fecha | Momento de solicitud. |
| Descripción | Modificación requerida. |
| Motivo comercial | Necesidad que origina el cambio. |
| Requerimientos afectados | HU, RN, EP, SEG, RNF y CP. |
| Impacto en datos | Cambios conceptuales o persistentes. |
| Impacto en seguridad | Permisos, confidencialidad e integridad. |
| Impacto en pruebas | Casos nuevos o modificados. |
| Impacto en esfuerzo | Estimación revisada. |
| Decisión | Aprobada, rechazada o aplazada. |

## 30.2. Ejercicio de cambio comercial

### CR-EJ-01. Modificación de anticipos

Carlos Mendoza solicita aumentar el anticipo mínimo del 30% al 50% para los viernes y sábados entre las 18:00 y las 22:00.

**El desarrollador deberá analizar:**

- Qué requerimientos deben modificarse.
- Qué ocurre con reservas contratadas previamente.
- Cómo se determina la política aplicable.
- Qué cambios requieren las cotizaciones.
- Cómo se prueban los límites horarios.
- Qué efectos produce sobre las confirmaciones.
- Qué información histórica debe conservarse.

La solicitud no forma parte del alcance inicial y deberá evaluarse antes de implementarse.

## 30.3. Precisiones documentales pendientes

Se identifican aspectos del contrato que deberán completarse antes de aprobar las funcionalidades correspondientes.

| ID | Aspecto | Tratamiento requerido |
|---|---|---|
| GAP-01 | Activación inicial de empleados. | Completar el contrato del procedimiento seguro de establecimiento de contraseña y verificación. |
| GAP-02 | Reportes REP-01 a REP-14 frente a EP-67 a EP-73. | Determinar cuáles requieren nuevos endpoints y cuáles se entregarán mediante consultas reproducibles. |
| GAP-03 | Reprogramaciones excepcionales por cierre empresarial. | Precisar permisos y condiciones específicas diferentes de las reprogramaciones ordinarias. |
| GAP-04 | Horarios particulares por cancha. | Resolver PA-24 antes de consolidar su contrato. |
| GAP-05 | Políticas de promociones durante reprogramaciones. | Resolver PA-21 sin modificar arbitrariamente condiciones históricas. |

Estos puntos no deberán interpretarse como funcionalidades resueltas por el presente plan.

---

# 31. Ceremonias de trabajo adaptadas

## 31.1. Planificación del sprint

**Identificador:** CER-01.

Al inicio de cada sprint deberán revisarse:

- Historias comprometidas.
- Dependencias.
- Ambigüedades pendientes.
- Riesgos.
- Capacidad disponible.
- Entregables.
- Pruebas de aceptación.

**Resultado esperado:** backlog de sprint con tareas verificables.

## 31.2. Seguimiento individual

**Identificador:** CER-02.

Durante cada jornada de desarrollo deberá mantenerse un registro breve que responda:

1. ¿Qué funcionalidad se completó?
2. ¿Qué se está desarrollando?
3. ¿Qué problema impide avanzar?
4. ¿Qué decisión necesita validación?
5. ¿Qué evidencia nueva existe?

No se exige realizar reuniones ficticias ni simular participantes inexistentes.

## 31.3. Revisión del sprint

**Identificador:** CER-03.

Al finalizar cada sprint deberán demostrarse las funcionalidades comprometidas mediante:

- Solicitudes reales a la API.
- Resultados de pruebas.
- Consultas autorizadas a PostgreSQL cuando corresponda.
- Escenarios de error.
- Evidencia de seguridad.
- Justificación de decisiones.

Una presentación de diapositivas sin producto verificable no sustituye la demostración.

## 31.4. Retrospectiva

**Identificador:** CER-04.

El desarrollador deberá documentar:

- Qué decisiones funcionaron.
- Qué problemas consumieron más tiempo.
- Qué defectos aparecieron.
- Qué conocimientos necesita reforzar.
- Qué prácticas deben modificarse.
- Qué acciones concretas aplicará en el siguiente sprint.

---

# 32. Gestión del repositorio

## 32.1. Requisitos del historial Git

| ID | Requisito |
|---|---|
| GIT-01 | El repositorio deberá mostrar una evolución incremental. |
| GIT-02 | Los commits deberán representar cambios coherentes. |
| GIT-03 | Las modificaciones de seguridad deberán poder identificarse. |
| GIT-04 | Los cambios de estructura persistente deberán permanecer versionados. |
| GIT-05 | Los secretos y datos privados deberán quedar excluidos. |
| GIT-06 | Las correcciones de defectos deberán asociarse con pruebas de regresión cuando corresponda. |
| GIT-07 | Las decisiones comerciales relevantes deberán relacionarse con los requerimientos afectados. |
| GIT-08 | Las versiones demostradas al final de cada sprint deberán poder identificarse. |

No se exige un flujo específico de ramas si el desarrollador puede justificar una organización alternativa.

## 32.2. Convención de commits

Se recomienda utilizar Conventional Commits como referencia.

| Tipo | Propósito |
|---|---|
| feat | Introducción de una funcionalidad. |
| fix | Corrección de un comportamiento incorrecto. |
| refactor | Reorganización interna sin cambio funcional intencional. |
| test | Incorporación o modificación de pruebas. |
| docs | Modificación de documentación. |
| perf | Mejora de rendimiento. |
| chore | Mantenimiento técnico o configuración. |
| ci | Cambios relacionados con integración continua. |

### Ejemplos ilustrativos

- `feat(auth): add independent user sessions`
- `feat(reservations): enforce booking expiration`
- `fix(payments): prevent duplicated payment recognition`
- `test(reservations): cover concurrent booking requests`
- `perf(reports): optimize monthly revenue aggregation`
- `docs(api): document reservation conflict responses`

Los ejemplos describen cambios de referencia. No constituyen una implementación ni determinan cómo organizar internamente el proyecto.

---

# 33. Extensiones opcionales de dificultad avanzada

Las extensiones siguientes no forman parte de la aceptación inicial.

Deberán desarrollarse únicamente después de garantizar los invariantes, seguridad y pruebas del producto principal.

No otorgarán puntos que compensen defectos críticos del sistema base.

---

# EXT-01. Lista de espera inteligente y asignación concurrente

**Dificultad:** alta.  
**Esfuerzo orientativo:** 25 a 45 horas.  
**Cliente solicitante:** Laura Ramírez.

## 33.1. Problema empresarial

Los viernes entre las 18:00 y las 22:00, las instalaciones de fútbol suelen agotarse.

Actualmente, cuando una persona cancela, otros clientes deben consultar manualmente la disponibilidad para intentar obtener el horario liberado.

Arena Norte desea ofrecer un mecanismo formal de lista de espera.

## 33.2. Historias adicionales

### HU-EXT01-01. Registro en lista de espera

Como cliente autenticado, quiero registrar mi interés por una cancha y horario ocupado para recibir una oportunidad de contratación si se libera.

### HU-EXT01-02. Asignación temporal de oportunidad

Como administradora de operaciones, quiero que un horario liberado pueda asignarse provisionalmente a un cliente elegible sin generar una doble reserva.

### HU-EXT01-03. Expiración de oportunidad

Como cliente en lista de espera, quiero que la oportunidad pase al siguiente interesado cuando una persona no responda dentro del plazo.

## 33.3. Requerimientos funcionales

| ID | Requerimiento |
|---|---|
| EXT1-R01 | Un cliente podrá registrar interés sobre un intervalo actualmente no disponible. |
| EXT1-R02 | El mismo cliente no podrá generar múltiples solicitudes equivalentes activas. |
| EXT1-R03 | La lista deberá conservar un orden de prioridad verificable. |
| EXT1-R04 | Cuando se libere un horario, como máximo un cliente recibirá una oportunidad exclusiva incompatible con las demás. |
| EXT1-R05 | La oportunidad tendrá una duración máxima de diez minutos. |
| EXT1-R06 | Una oportunidad expirada no podrá utilizarse posteriormente para contratar. |
| EXT1-R07 | Si una oportunidad no se utiliza, podrá evaluarse al siguiente interesado. |
| EXT1-R08 | La cancelación de una entrada deberá liberar su participación en la lista. |
| EXT1-R09 | Un cliente deberá consultar únicamente sus propias solicitudes. |
| EXT1-R10 | Los reintentos y eventos duplicados no deberán asignar el mismo horario varias veces. |

## 33.4. Ejemplo empresarial

CAN-01 se encuentra reservada el viernes de 19:00 a 20:00.

Existen cuatro clientes interesados:

| Cliente | Momento de inscripción |
|---|---|
| Felipe | 10:00 |
| Camila | 10:05 |
| Santiago | 10:10 |
| Elena | 10:12 |

La reserva original se cancela a las 14:00.

El sistema deberá ofrecer una oportunidad conforme a la política aprobada.

Si el primer cliente dispone hasta las 14:10 y no contrata, su oportunidad pierde vigencia.

La siguiente asignación deberá respetar las restricciones de disponibilidad y prioridad.

## 33.5. Casos de evaluación

| ID | Escenario | Resultado esperado |
|---|---|---|
| EXT1-CP01 | Dos eventos duplicados informan la liberación. | Una única oportunidad efectiva. |
| EXT1-CP02 | Cliente acepta exactamente al vencimiento. | Oportunidad rechazada. |
| EXT1-CP03 | Cliente ordinario intenta reservar un horario retenido para la lista. | No obtiene compromiso incompatible. |
| EXT1-CP04 | Falla la notificación de oportunidad. | No se crean asignaciones duplicadas. |
| EXT1-CP05 | Cien clientes esperan una misma cancha. | Prioridad y exclusividad verificables. |

## 33.6. PA-29 — Prioridades de la lista de espera

**Punto a aclarar con el cliente:**

- ¿Se utilizará estrictamente el orden de inscripción?
- ¿Los clientes frecuentes tendrán prioridad?
- ¿Una persona podrá mantener varias solicitudes de espera?
- ¿La prioridad cambia si un cliente rechazó oportunidades anteriores?
- ¿Cómo se administrarán solicitudes parcialmente solapadas?

---

# EXT-02. Integración con proveedor de pagos en entorno de pruebas

**Dificultad:** muy alta.  
**Esfuerzo orientativo:** 35 a 60 horas.  
**Cliente solicitante:** Miguel Contreras.

## 34.1. Problema empresarial

La verificación manual de transferencias genera demoras y obliga al personal financiero a revisar cada comprobante.

Arena Norte desea evaluar una integración automatizada utilizando un proveedor que disponga de un entorno de pruebas.

No deberán utilizarse credenciales bancarias reales ni efectuar pagos monetarios reales durante el desarrollo de portafolio.

## 34.2. Historias adicionales

### HU-EXT02-01. Inicio de pago externo

Como cliente, quiero iniciar un pago simulado asociado a una reserva para completar su anticipo sin presentar comprobantes manuales.

### HU-EXT02-02. Notificación financiera autenticada

Como analista financiero, quiero recibir eventos verificables del proveedor para reconocer movimientos autorizados sin duplicidad.

### HU-EXT02-03. Conciliación automática

Como analista financiero, quiero detectar diferencias entre la información del proveedor y los registros de ArenaControl.

## 34.3. Requerimientos funcionales y de seguridad

| ID | Requerimiento |
|---|---|
| EXT2-R01 | Cada intento de pago deberá vincularse a una contratación identificable. |
| EXT2-R02 | El importe solicitado deberá proceder de condiciones comerciales autorizadas. |
| EXT2-R03 | El resultado mostrado en el navegador del cliente no constituirá por sí solo evidencia de pago efectivo. |
| EXT2-R04 | Los eventos del proveedor deberán comprobarse mediante sus mecanismos oficiales de autenticidad. |
| EXT2-R05 | Una notificación financiera repetida no deberá duplicar el pago. |
| EXT2-R06 | Los eventos recibidos fuera de orden deberán tratarse sin producir estados contradictorios. |
| EXT2-R07 | Los eventos tardíos deberán respetar RN-36. |
| EXT2-R08 | Las diferencias de importes deberán generar incidencias verificables. |
| EXT2-R09 | Las credenciales del proveedor deberán permanecer protegidas. |
| EXT2-R10 | Deberá existir un procedimiento de conciliación reproducible. |
| EXT2-R11 | La ausencia temporal del proveedor no deberá generar confirmaciones ficticias. |
| EXT2-R12 | La integración utilizará exclusivamente un entorno de pruebas. |

## 34.4. Ejemplo empresarial

Reserva: $90.000.

Anticipo mínimo: $27.000.

El cliente inicia un pago simulado por $30.000.

Posteriormente, el proveedor remite cinco notificaciones correspondientes a la misma transacción.

**Resultado esperado:**

- Un pago efectivo de $30.000 como máximo.
- Saldo pendiente de $60.000.
- Una única confirmación comercial, cuando proceda.
- Evidencia de los eventos recibidos.
- Ninguna multiplicación del ingreso por las cinco notificaciones.

## 34.5. Casos de evaluación

| ID | Escenario | Resultado esperado |
|---|---|---|
| EXT2-CP01 | Evento cuya autenticidad no puede comprobarse. | No se reconoce el pago. |
| EXT2-CP02 | Diez notificaciones de una misma transacción. | Un único reconocimiento efectivo. |
| EXT2-CP03 | Evento válido recibido después de expirar la reserva. | No reactivar; gestionar incidencia y restitución. |
| EXT2-CP04 | Importe informado diferente del esperado. | Diferencia identificada y tratada. |
| EXT2-CP05 | Eventos recibidos fuera de orden. | Estado financiero coherente. |
| EXT2-CP06 | Fallo durante reconocimiento del pago. | Recuperación sin duplicidad. |
| EXT2-CP07 | Conciliación encuentra una transacción no registrada. | Incidencia verificable, sin inventar movimientos. |

## 34.6. PA-30 — Política de aceptación financiera externa

**Punto a aclarar con el cliente:**

- ¿Qué proveedor utilizará Arena Norte?
- ¿Quién asumirá las comisiones?
- ¿Qué ocurrirá con pagos autorizados pero todavía no liquidados?
- ¿Cómo se resolverán diferencias de importe?
- ¿Qué tratamiento recibirán los contracargos?
- ¿Se conservará la verificación manual como alternativa?

La elección definitiva del proveedor y sus mecanismos deberán documentarse al iniciar la extensión.

---

# EXT-03. Plataforma multempresa con aislamiento de datos

**Dificultad:** muy alta.  
**Esfuerzo orientativo:** 45 a 80 horas.  
**Cliente solicitante:** Carlos Mendoza.

## 35.1. Problema empresarial

Después de utilizar ArenaControl, otras organizaciones deportivas manifiestan interés en contratar el sistema.

Carlos Mendoza desea evaluar la transformación del producto en una plataforma de software como servicio.

Cada organización deberá administrar sus propias sedes, usuarios autorizados, tarifas, reservas y movimientos financieros.

Los datos de una empresa no deberán quedar disponibles para otra.

## 35.2. Organizaciones de evaluación

| ID | Organización | Sedes | Canchas |
|---|---|---:|---:|
| ORG-01 | Arena Norte Deportiva S.A.S. | 3 | 8 |
| ORG-02 | Deportivo Central S.A.S. | 2 | 5 |
| ORG-03 | Club Horizonte Deportivo | 1 | 4 |

Total inicial: tres organizaciones, seis sedes y 17 canchas.

## 35.3. Historias adicionales

### HU-EXT03-01. Administración independiente de organización

Como administrador empresarial, quiero gestionar las instalaciones y empleados de mi organización sin acceder a información de otras empresas.

### HU-EXT03-02. Aislamiento comercial

Como cliente empresarial de la plataforma, quiero que mis reservas y movimientos financieros permanezcan aislados de las demás organizaciones.

### HU-EXT03-03. Reportes independientes

Como gerente, quiero consultar indicadores que correspondan únicamente a mi organización.

### HU-EXT03-04. Administración de plataforma

Como responsable tecnológico, quiero administrar la operación general de la plataforma sin adquirir automáticamente permisos comerciales sobre cada empresa.

## 35.4. Requerimientos funcionales

| ID | Requerimiento |
|---|---|
| EXT3-R01 | Los recursos comerciales deberán pertenecer inequívocamente a una organización. |
| EXT3-R02 | Las autorizaciones deberán considerar organización, sede, rol y objeto. |
| EXT3-R03 | Una identidad de usuario no podrá seleccionar arbitrariamente otra organización mediante un campo de solicitud. |
| EXT3-R04 | Los listados y totales deberán permanecer aislados. |
| EXT3-R05 | Las promociones podrán tener códigos equivalentes en organizaciones diferentes sin conflicto comercial indebido. |
| EXT3-R06 | Las referencias financieras deberán interpretarse dentro de su contexto autorizado. |
| EXT3-R07 | Las políticas de anticipos y cancelaciones podrán diferir entre empresas. |
| EXT3-R08 | Los cambios de contexto empresarial deberán respetar las autorizaciones vigentes. |
| EXT3-R09 | Las exportaciones no deberán mezclar información de organizaciones diferentes. |
| EXT3-R10 | Los procesos automáticos deberán identificar el contexto empresarial afectado. |
| EXT3-R11 | Las notificaciones deberán asociarse con la organización correspondiente. |
| EXT3-R12 | Los administradores de plataforma deberán poseer responsabilidades diferenciadas de los administradores empresariales. |
| EXT3-R13 | Los mecanismos de caché no deberán compartir respuestas privadas entre organizaciones. |
| EXT3-R14 | Las operaciones concurrentes de una empresa no deberán alterar compromisos independientes de otra. |
| EXT3-R15 | El diseño deberá documentar los límites de aislamiento adoptados y sus consecuencias operativas. |

## 35.5. Ejemplo empresarial

Arena Norte y Deportivo Central poseen una promoción denominada ENERO10.

- Arena Norte aplica un descuento del 10%.
- Deportivo Central aplica un descuento del 15%.

Ambas organizaciones poseen una cancha cuya referencia comercial visible es CAN-01.

Un cliente autorizado únicamente sobre Arena Norte no deberá obtener los recursos de Deportivo Central utilizando referencias aparentemente equivalentes.

## 35.6. Casos de evaluación

| ID | Escenario | Resultado esperado |
|---|---|---|
| EXT3-CP01 | Usuario intenta consultar otra organización. | Acceso rechazado. |
| EXT3-CP02 | Existen referencias de reserva equivalentes. | Se conserva el contexto comercial correcto. |
| EXT3-CP03 | Dos empresas poseen tarifas diferentes. | Cada cotización utiliza su propia política. |
| EXT3-CP04 | Un reporte empresarial se solicita sin filtro explícito. | Solo contiene información autorizada. |
| EXT3-CP05 | Caché recibe consultas de dos organizaciones. | No intercambia respuestas privadas. |
| EXT3-CP06 | Se retira una autorización empresarial con JWT vigente. | La modificación tiene efecto inmediato. |
| EXT3-CP07 | Dos instalaciones equivalentes se reservan simultáneamente en empresas distintas. | Ambas operaciones pueden completarse independientemente. |
| EXT3-CP08 | Un proceso automático evalúa reservas vencidas. | No produce acciones sobre una organización incorrecta. |

## 35.7. PA-31 — Identidades compartidas entre organizaciones

**Punto a aclarar con el cliente:**

- ¿Un cliente podrá utilizar una misma cuenta en varias organizaciones?
- ¿Un empleado podrá trabajar para dos empresas independientes?
- ¿Los correos serán únicos globalmente o dentro de cada organización?
- ¿Cómo se gestionará el cambio de contexto empresarial?
- ¿Qué ocurrirá cuando una organización abandone la plataforma?
- ¿Se ofrecerá exportación o restauración individual de su información?

Estas decisiones modificarían significativamente el diseño del sistema inicial.

No deberán resolverse simplemente añadiendo un identificador empresarial sin analizar sus efectos.

---

# 36. Comparación de extensiones opcionales

| Aspecto | EXT-01 | EXT-02 | EXT-03 |
|---|---|---|---|
| Nombre | Lista de espera | Pagos externos | Plataforma multempresa |
| Complejidad | Alta | Muy alta | Muy alta |
| Concurrencia | Alta | Alta | Alta |
| Seguridad | Media-alta | Muy alta | Muy alta |
| Diseño de datos | Media-alta | Alta | Muy alta |
| Integraciones externas | Baja | Muy alta | Variable |
| Procesamiento de eventos | Alto | Muy alto | Alto |
| Autorización | Media | Alta | Muy alta |
| Esfuerzo estimado | 25–45 h | 35–60 h | 45–80 h |

## 36.1. Criterio de selección

| Objetivo de aprendizaje | Extensión recomendada |
|---|---|
| Profundizar en concurrencia, vencimientos y procesamiento de eventos. | EXT-01 |
| Practicar integraciones, autenticidad de eventos e idempotencia financiera. | EXT-02 |
| Dominar autorización compleja, aislamiento de datos y arquitectura empresarial. | EXT-03 |

Para un proyecto individual de portafolio será suficiente implementar correctamente una extensión opcional después de terminar el alcance principal.

No se exige desarrollar las tres.

---

# 37. Protocolo de entrega de avances para revisión técnica

Cuando el desarrollador solicite la evaluación de un sprint, deberá proporcionar evidencia suficiente para revisar la implementación real.

## 37.1. Entregables mínimos de revisión

| ID | Material solicitado |
|---|---|
| REV-ENT-01 | Identificación del sprint. |
| REV-ENT-02 | Versión o commit evaluado. |
| REV-ENT-03 | Archivos relevantes del código fuente. |
| REV-ENT-04 | Diagrama o descripción actualizada del modelo de datos. |
| REV-ENT-05 | Historias implementadas. |
| REV-ENT-06 | Pruebas automatizadas y sus resultados. |
| REV-ENT-07 | Decisiones arquitectónicas adoptadas. |
| REV-ENT-08 | Problemas conocidos. |
| REV-ENT-09 | Endpoints disponibles. |
| REV-ENT-10 | Ambigüedades que fueron resueltas o continúan pendientes. |

Podrá utilizarse un repositorio accesible, un archivo comprimido o los archivos relevantes del proyecto.

Las configuraciones privadas, credenciales reales y secretos deberán eliminarse antes de compartir el material.

## 37.2. Formato de respuesta del revisor

Toda evaluación deberá contener las siguientes secciones.

### REV-01. Calificación

| Categoría | Máximo | Obtenido | Justificación |
|---|---:|---:|---|
| Modelo de datos | Según sprint | Por evaluar | Evidencia revisada |
| Seguridad | Según sprint | Por evaluar | Evidencia revisada |
| Calidad técnica | Según sprint | Por evaluar | Evidencia revisada |
| Pruebas | Según sprint | Por evaluar | Evidencia revisada |
| Documentación | Según sprint | Por evaluar | Evidencia revisada |
| Despliegue | Según sprint | Por evaluar | Evidencia revisada |
| Total | 100 | Por evaluar | |

### REV-02. Estado de aprobación

- Aprobado.
- Requiere correcciones.
- No aprobado por condición crítica.
- Evidencia insuficiente para evaluar.

### REV-03. Hallazgos

Cada hallazgo deberá contener:

- Identificador.
- Archivo o componente afectado.
- Severidad.
- Requerimiento incumplido.
- Explicación del problema.
- Consecuencia posible.
- Evidencia observada.

### REV-04. Pistas de corrección

Se utilizará una progresión de ayuda:

| Nivel | Tipo de ayuda |
|---|---|
| PISTA-01 | Pregunta orientadora para identificar el problema. |
| PISTA-02 | Escenario concreto que evidencia el defecto. |
| PISTA-03 | Concepto técnico que conviene investigar. |
| PISTA-04 | Comparación de alternativas y consecuencias. |
| PISTA-05 | Explicación detallada cuando el desarrollador la solicite expresamente. |

Durante la primera revisión no se entregará automáticamente la solución completa.

El objetivo será que el desarrollador identifique y corrija el problema con comprensión propia.

### REV-05. Preguntas de defensa

El revisor formulará preguntas relacionadas directamente con las decisiones adoptadas por el desarrollador.

No deberán limitarse a definiciones teóricas memorizadas.

### REV-06. Plan de correcciones

Se establecerán acciones priorizadas:

1. Defectos críticos.
2. Defectos altos.
3. Riesgos técnicos.
4. Mejoras de mantenibilidad.
5. Mejoras de documentación.
6. Extensiones opcionales.

### REV-07. Limitaciones de la evaluación

El revisor deberá distinguir entre:

- Código inspeccionado.
- Comportamiento realmente ejecutado.
- Resultados aportados por el desarrollador.
- Resultados no verificados independientemente.
- Riesgos inferidos.
- Información faltante.

No deberá declarar que una prueba fue exitosa únicamente porque su implementación aparenta ser correcta.

---

# 38. Plantilla de presentación de avance

El desarrollador podrá utilizar el siguiente formato para solicitar una revisión.

---

## Solicitud de revisión del proyecto ArenaControl API

**Sprint:** SP-XX.  
**Versión evaluada:**  
**Repositorio o archivos adjuntos:**  

### 1. Historias implementadas

- HU-XX:
- HU-XX:

### 2. Endpoints funcionales

- EP-XX:
- EP-XX:

### 3. Decisiones técnicas adoptadas

- ADR-XXX:
- ADR-XXX:

### 4. Ambigüedades resueltas

- PA-XX:
- Decisión aprobada:
- Requerimientos afectados:

### 5. Pruebas ejecutadas

- Cantidad total:
- Exitosas:
- Fallidas:
- Bloqueadas:
- Cobertura observada:

### 6. Problemas conocidos

- BUG-XXX:
- Severidad:
- Estado:

### 7. Aspectos que deseo revisar especialmente

- Diseño de datos.
- Autenticación.
- Permisos.
- Concurrencia.
- Consultas SQL.
- Arquitectura.
- Pruebas.
- Rendimiento.

### 8. Solicitud al revisor

Evalúa mi implementación utilizando la rúbrica de ArenaControl API correspondiente al sprint presentado.

Identifica defectos, vulnerabilidades y malas prácticas.

No me entregues inicialmente las soluciones completas.

Proporciona pistas, preguntas de análisis y casos reproducibles para que pueda corregir los problemas por mi cuenta.

Distingue entre resultados comprobados y observaciones inferidas.

---

# 39. Checklist de aceptación final

## 39.1. Modelo e integridad

- [ ] FIN-01. Modelo conceptual completo.
- [ ] FIN-02. Modelo lógico y físico justificados.
- [ ] FIN-03. Diccionario de datos actualizado.
- [ ] FIN-04. Restricciones de integridad verificadas.
- [ ] FIN-05. Ausencia de reservas incompatibles.
- [ ] FIN-06. Ausencia de duplicaciones financieras.
- [ ] FIN-07. Conservación del historial.

## 39.2. Seguridad

- [ ] FIN-08. Registro y verificación funcionales.
- [ ] FIN-09. Login seguro.
- [ ] FIN-10. Rotación de refresh tokens.
- [ ] FIN-11. Detección de reutilización.
- [ ] FIN-12. Logout con revocación efectiva.
- [ ] FIN-13. Cambio y recuperación de contraseña.
- [ ] FIN-14. Autorización por rol y objeto.
- [ ] FIN-15. Restricciones de alcance por sede.
- [ ] FIN-16. Protección contra enumeración.
- [ ] FIN-17. Rate limiting verificable.
- [ ] FIN-18. Archivos privados protegidos.
- [ ] FIN-19. Secretos ausentes del repositorio.

## 39.3. Operaciones comerciales

- [ ] FIN-20. Catálogo y horarios.
- [ ] FIN-21. Tarifas y promociones.
- [ ] FIN-22. Cotizaciones.
- [ ] FIN-23. Disponibilidad.
- [ ] FIN-24. Creación y expiración de reservas.
- [ ] FIN-25. Confirmación.
- [ ] FIN-26. Cancelación.
- [ ] FIN-27. Reprogramación.
- [ ] FIN-28. Asistencia e inasistencia.
- [ ] FIN-29. Pagos y comprobantes.
- [ ] FIN-30. Devoluciones.
- [ ] FIN-31. Mantenimiento.
- [ ] FIN-32. Notificaciones.
- [ ] FIN-33. Auditoría.

## 39.4. Reportes y rendimiento

- [ ] FIN-34. DATASET-AC-01 reproducible.
- [ ] FIN-35. Totales maestros comprobados.
- [ ] FIN-36. Cincuenta ejercicios SQL resueltos.
- [ ] FIN-37. Reportes empresariales completos.
- [ ] FIN-38. Exportaciones consistentes.
- [ ] FIN-39. DATASET-AC-03 generado.
- [ ] FIN-40. Planes de ejecución analizados.
- [ ] FIN-41. Pruebas de carga ejecutadas.
- [ ] FIN-42. Resultados de rendimiento documentados.

## 39.5. Calidad y entrega

- [ ] FIN-43. Setenta y cinco casos principales evaluados.
- [ ] FIN-44. Invariantes cubiertos por pruebas.
- [ ] FIN-45. Cobertura global comprobada.
- [ ] FIN-46. Cobertura de componentes críticos comprobada.
- [ ] FIN-47. Pruebas concurrentes reproducibles.
- [ ] FIN-48. Restauración ejecutada.
- [ ] FIN-49. OpenAPI actualizado.
- [ ] FIN-50. Colección de solicitudes HTTP.
- [ ] FIN-51. README profesional.
- [ ] FIN-52. Registro de decisiones arquitectónicas.
- [ ] FIN-53. Historial Git comprensible.
- [ ] FIN-54. Ambiente desplegable y demostrable.
- [ ] FIN-55. Ausencia de defectos críticos.
- [ ] FIN-56. Ausencia de defectos altos pendientes.
- [ ] FIN-57. Ambigüedades críticas resueltas.
- [ ] FIN-58. Defensa técnica preparada.

---

# 40. Acta de aceptación del producto

**Identificador:** ACT-AC-001.

| Campo | Resultado |
|---|---|
| Proyecto | ArenaControl API |
| Cliente | Arena Norte Deportiva S.A.S. |
| Versión entregada | Pendiente |
| Historias comprometidas | 40 |
| Historias terminadas | Pendiente |
| Endpoints contractuales iniciales | 77 |
| Endpoints implementados | Pendiente |
| Casos principales de aceptación | 75 |
| Casos exitosos | Pendiente |
| Ejercicios SQL | 50 |
| Reportes empresariales | 14 |
| Cobertura global | Pendiente |
| Defectos críticos | Pendiente |
| Defectos altos | Pendiente |
| Puntaje de evaluación | Pendiente |
| Estado de aceptación | Pendiente |

## Condición de firma

La aceptación del producto dependerá de la evidencia realmente obtenida durante la evaluación.

Ningún campo pendiente deberá completarse con resultados supuestos.

---

**FIN DE LA PARTE 7 DE 8**