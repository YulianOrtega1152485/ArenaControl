# Parte 9 — Anexo del cliente: respuestas a las ambigüedades

# SRS — Acta de levantamiento, decisiones comerciales y control de cambios

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-009  
**Versión:** 1.1  
**Documentos relacionados:** SRS-AC-001 a SRS-AC-008  
**Tipo de documento:** Anexo de aclaración y modificación de requerimientos.  
**Estado:** Decisiones comerciales aprobadas dentro de la simulación empresarial.

---

# 1. Propósito del anexo

El presente documento registra las respuestas de Arena Norte Deportiva S.A.S. a las 31 ambigüedades identificadas durante la elaboración de la especificación original de ArenaControl API.

Las respuestas representan decisiones del cliente, no soluciones técnicas.

El desarrollador deberá analizar sus consecuencias sobre el modelo conceptual, la persistencia, las restricciones de integridad, la arquitectura, los contratos HTTP y las pruebas automatizadas.

## 1.1. Participantes del levantamiento

| ID | Participante | Cargo | Autoridad de decisión |
|---|---|---|---|
| CLI-01 | Carlos Mendoza | Gerente general | Alcance, políticas comerciales y excepciones empresariales. |
| CLI-02 | Laura Ramírez | Administradora de operaciones | Horarios, reservas, asistencia y mantenimiento. |
| CLI-03 | Miguel Contreras | Analista financiero | Pagos, anticipos, devoluciones y conciliación. |
| CLI-04 | Sebastián Duarte | Responsable tecnológico | Seguridad, sesiones, auditoría y protección de información. |
| ANA-01 | Desarrollador responsable | Analista e ingeniero de software | Levantamiento, análisis de impacto y diseño técnico. |

## 1.2. Interpretación de las decisiones

| Clasificación | Significado |
|---|---|
| Aprobado | La decisión forma parte del producto obligatorio. |
| Fuera del alcance inicial | La funcionalidad no deberá implementarse en la versión inicial. |
| Aprobado para extensión | La decisión únicamente aplica si se desarrolla la extensión correspondiente. |
| Cliente inconsistente | La declaración inicial contradice otra necesidad, contiene excepciones subjetivas o resulta insuficientemente precisa. |
| Solicitud de cambio | La decisión modifica un requisito previamente establecido. |

## 1.3. Precedencia documental

**ANX-R01.** Las decisiones finales aprobadas en este anexo prevalecerán sobre los requisitos anteriores que contradigan expresamente.

**ANX-R02.** Una declaración marcada como Cliente inconsistente no deberá implementarse literalmente cuando contradiga la decisión final aprobada.

**ANX-R03.** Los requisitos anteriores que no resulten afectados conservarán su vigencia.

**ANX-R04.** Las modificaciones deberán incorporarse al backlog y a la matriz de trazabilidad.

**ANX-R05.** Los nuevos requerimientos deberán distinguirse de las funcionalidades originales para conservar una estimación realista del esfuerzo.

**ANX-R06.** No se deberá interpretar una excepción comercial como autorización para vulnerar restricciones de seguridad, integridad financiera o exclusividad temporal.

---

# 2. Resolución de ambigüedades operativas

---

## DEC-PA-01. Duración de reservas y preparación entre servicios

**Responsable:** Laura Ramírez.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Qué duraciones podrán contratar los clientes, cada cuánto podrán comenzar las reservas y cuánto tiempo necesita la empresa entre dos servicios consecutivos?

### Respuesta del cliente

> Normalmente alquilamos por una hora, pero los clientes de fútbol suelen querer una hora y media o dos horas. No queremos ofrecer reservas de quince minutos ni de media hora porque eso nos complica demasiado la operación.
>
> Los clientes pueden comenzar a las siete, siete y media, ocho, ocho y media, y así sucesivamente.
>
> En principio, no queremos perder tiempo entre reservas. Si alguien termina a las ocho, el siguiente grupo puede comenzar a las ocho.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-01.1 | Duraciones permitidas: 60, 90 y 120 minutos. |
| DEC-01.2 | Los servicios deberán comenzar en minutos 00 o 30. |
| DEC-01.3 | No existe un intervalo de preparación obligatorio entre reservas ordinarias. |
| DEC-01.4 | El precio se calculará proporcionalmente a los minutos correspondientes a cada condición tarifaria. |
| DEC-01.5 | La preparación extraordinaria de una instalación deberá registrarse como un bloqueo operativo autorizado. |

### Ejemplo

CAN-01 posee una tarifa de $65.000 por hora.

| Solicitud | Resultado |
|---|---|
| 18:00–19:00 | Válida: $65.000. |
| 18:30–20:00 | Válida: $97.500. |
| 18:00–20:00 | Válida: $130.000. |
| 18:15–19:15 | Inválida por hora de inicio. |
| 18:00–18:30 | Inválida por duración. |

Dos reservas consecutivas de 18:00 a 19:00 y de 19:00 a 20:00 podrán coexistir.

### Cliente inconsistente — INC-01

Laura agrega:

> Aunque en pádel a veces dejamos diez minutos para limpiar. Pero no quiero que el sistema bloquee esos diez minutos siempre.

La declaración no establece cuándo ocurre la limpieza, quién la solicita ni cómo se comunica al cliente.

### Tratamiento que debería realizar el analista

El analista deberá diferenciar una política recurrente de una necesidad operativa excepcional.

No deberá introducir diez minutos ocultos entre todas las reservas de pádel.

La decisión aprobada mantiene intervalos consecutivos y permite registrar bloqueos extraordinarios cuando realmente sean necesarios.

### Razón de negocio

Un intervalo obligatorio de diez minutos entre cada servicio reduciría la capacidad comercializable.

En una cancha con diez reservas diarias, nueve intervalos de preparación representarían 90 minutos adicionales no comercializables.

### Impacto documental

- RN-06 a RN-13.
- RN-21 a RN-25.
- HU-13, HU-14, HU-15 y HU-24.
- EP-31, EP-38, EP-39, EP-40 y EP-45.
- CP-025 y CP-026.
- SQL-42 a SQL-46.
- SP-02.

---

## DEC-PA-02. Reservas para clientes sin cuenta

**Responsables:** Carlos Mendoza y Laura Ramírez.  
**Estado:** Aprobado mediante modificación del alcance.  
**Solicitud de cambio:** CR-001.

### Pregunta que debería formular el analista

¿Una persona que llega presencialmente puede reservar sin registrarse en la plataforma? En ese caso, ¿cómo se identificará al titular y quién administrará la contratación?

### Respuesta del cliente

> Sí. Aproximadamente tres de cada diez clientes llegan directamente a recepción o llaman por teléfono. Muchos no quieren crear cuentas ni verificar correos electrónicos.
>
> Lo único que necesitamos es saber quién es el responsable del equipo y tener un teléfono para contactarlo.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-02.1 | Las reservas en línea requieren una cuenta activa y verificada. |
| DEC-02.2 | Los operadores podrán registrar reservas presenciales y telefónicas para titulares sin cuenta. |
| DEC-02.3 | Se exigirá nombre completo y teléfono de contacto. |
| DEC-02.4 | El correo será opcional para titulares sin cuenta. |
| DEC-02.5 | Un titular sin cuenta no podrá iniciar sesión ni utilizar endpoints privados. |
| DEC-02.6 | Sus cancelaciones y reprogramaciones deberán gestionarse mediante personal autorizado. |
| DEC-02.7 | No se permitirá vincular automáticamente el historial de un titular a una cuenta nueva únicamente porque coincidan sus nombres, correos o teléfonos. |
| DEC-02.8 | Una vinculación posterior requerirá comprobación de titularidad y evidencia administrativa. |
| DEC-02.9 | Los titulares sin cuenta estarán sujetos a las mismas condiciones económicas que los clientes registrados. |

### Ejemplo

Juan Esteban Mora llega a recepción y solicita CAN-02 para las 19:00.

- Nombre: Juan Esteban Mora.
- Teléfono: +573000000101.
- Correo: no proporcionado.
- Precio: $90.000.
- Anticipo: $27.000.
- Pago en efectivo: $30.000.

La reserva podrá confirmarse sin crear credenciales de autenticación para Juan.

### Razón de negocio

Obligar a todos los clientes presenciales a crear cuentas podría reducir las ventas y aumentar el tiempo de atención en recepción.

La empresa necesita distinguir entre una identidad comercial y una identidad autenticable.

### Impacto documental

- ENT-01 y ENT-16.
- HU-01, HU-15 y HU-18.
- RN-01 a RN-05.
- EP-15, EP-40, EP-41 y EP-42.
- MD-02.
- ADR-002.
- SP-01 y SP-02.

### Trabajo del analista

Revisar las cardinalidades originales y determinar qué cambios requiere la representación conceptual de titulares.

No se establece si deberá existir una entidad independiente para clientes invitados.

---

## DEC-PA-03. Reservas recurrentes

**Responsable:** Carlos Mendoza.  
**Estado:** Fuera del alcance inicial.

### Pregunta que debería formular el analista

¿Un equipo podrá reservar automáticamente la misma cancha todos los martes durante varios meses? ¿La contratación recurrente será una sola operación comercial o varias reservas independientes?

### Respuesta del cliente

> Tenemos alrededor de doce equipos que suelen jugar el mismo día todas las semanas.
>
> Nos gustaría que pudieran reservar todos los martes durante tres meses, pero todavía no hemos definido si deben pagar todo por adelantado.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-03.1 | La versión inicial no admitirá contratos recurrentes. |
| DEC-03.2 | Cada servicio deberá contratarse como una reserva independiente. |
| DEC-03.3 | El horizonte máximo de 30 días continuará aplicándose. |
| DEC-03.4 | No se reservarán automáticamente horarios futuros por acuerdos verbales. |
| DEC-03.5 | No se concederán privilegios de disponibilidad a equipos habituales. |

### Ejemplo

Un equipo solicita CAN-01 todos los martes de enero a marzo.

En la versión inicial deberá realizar reservas individuales, respetando el horizonte autorizado.

No se garantiza la disponibilidad de los martes posteriores.

### Razón de negocio

La recurrencia requiere políticas adicionales sobre pagos, cancelaciones parciales, descuentos y conflictos entre semanas.

La empresa prefiere estabilizar primero la contratación individual.

### Impacto documental

- ENT-16.
- RN-06 a RN-20.
- HU-14 y HU-15.
- EP-39 y EP-40.
- MD-01 y MD-18.
- SP-02.

---

## DEC-PA-04. Cancelaciones por lluvia y condiciones climáticas

**Responsables:** Laura Ramírez y Carlos Mendoza.  
**Estado:** Aprobado mediante ampliación de políticas.  
**Solicitud de cambio:** CR-002.

### Pregunta que debería formular el analista

¿Quién determina que una condición climática impide prestar el servicio? ¿Qué ocurre con los anticipos cuando el cliente decide no asistir porque está lloviendo?

### Respuesta del cliente

> Si está lloviendo poquito, normalmente seguimos trabajando.
>
> Pero si la cancha está inundada, hay una tormenta fuerte o el personal determina que no es seguro jugar, debemos responderle al cliente.
>
> Lo que no queremos es que alguien cancele porque vio unas nubes y después exija todo el dinero.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-04.1 | Una predicción meteorológica no constituye por sí misma una causa de devolución excepcional. |
| DEC-04.2 | El administrador de operaciones deberá declarar la imposibilidad o suspensión del servicio. |
| DEC-04.3 | Se identificará la instalación y el intervalo afectado. |
| DEC-04.4 | Los clientes afectados podrán aceptar una reprogramación excepcional o solicitar restitución total de los pagos correspondientes. |
| DEC-04.5 | Una cancelación voluntaria sin declaración operativa conservará las penalizaciones ordinarias. |
| DEC-04.6 | Las condiciones inseguras tendrán prioridad sobre la continuidad del servicio. |
| DEC-04.7 | La excepción climática requerirá motivo y evidencia operativa. |

### Ejemplo

Reserva de CAN-01 a las 19:00.

- Precio: $65.000.
- Pagado: $40.000.
- Hora de decisión: 18:30.

Escenario A: el cliente decide cancelar porque está lloviznando, pero la cancha continúa habilitada.

Resultado: se aplica la política ordinaria de cancelación tardía.

Escenario B: la administración declara cierre por inundación.

Resultado: restitución de $40.000 o reprogramación excepcional aceptada.

### Cliente inconsistente — INC-02

Carlos declara:

> A algunos clientes conocidos sí les devolvemos el dinero aunque la cancha esté funcionando. Depende de quién esté atendiendo.

Esto introduce una excepción subjetiva que impide reproducir la política comercial.

### Tratamiento que debería realizar el analista

El analista deberá solicitar un criterio verificable y una autoridad responsable.

La decisión final no admite devoluciones excepcionales basadas exclusivamente en que el cliente sea conocido.

Cualquier política futura de cortesías comerciales deberá aprobarse mediante control de cambios.

### Razón de negocio

Evitar disputas sobre condiciones climáticas y decisiones arbitrarias de recepción, sin obligar a los clientes a utilizar instalaciones inseguras.

### Impacto documental

- RN-12, RN-37 a RN-45 y RN-49.
- HU-19, HU-20 y HU-31.
- EP-44, EP-45 y EP-60.
- CP-039 y CP-054.
- GAP-03.
- SP-03 y SP-04.

---

## DEC-PA-05. Transferencia de titularidad

**Responsable:** Carlos Mendoza.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Un cliente puede vender, regalar o transferir una reserva a otra persona? ¿Qué ocurre con los pagos y las responsabilidades comerciales?

### Respuesta del cliente

> No queremos convertirnos en una plataforma de reventa de horarios.
>
> Si Felipe reservó y manda a su hermano a jugar, eso no nos molesta. Pero Felipe sigue siendo la persona que responde por la reserva.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-05.1 | No se permitirá transferir comercialmente una reserva a otro titular. |
| DEC-05.2 | El titular podrá designar un asistente responsable del grupo. |
| DEC-05.3 | La designación no concede acceso a la cuenta ni al historial financiero. |
| DEC-05.4 | Los derechos de cancelación y devolución permanecerán asociados al titular original. |
| DEC-05.5 | Una corrección de identidad por error de registro deberá gestionarse conforme a DEC-PA-07. |
| DEC-05.6 | La reventa de reservas queda fuera del alcance. |

### Ejemplo

Felipe reserva CAN-02 por $90.000 y paga $30.000.

Designa a Santiago como responsable presencial del equipo.

Santiago podrá presentarse al servicio, pero no podrá:

- Cambiar la cuenta propietaria.
- Solicitar una devolución a su favor.
- Consultar los pagos privados de Felipe.
- Utilizar las credenciales de Felipe.

### Razón de negocio

La empresa desea permitir flexibilidad operativa sin facilitar reventas, disputas financieras o apropiación de reservas.

### Impacto documental

- ENT-16 y ENT-19.
- HU-18 y HU-21.
- RN-29 a RN-48.
- EP-42, EP-46 y EP-56.
- SEG-46 a SEG-50.
- SP-03.

---

## DEC-PA-06. Límites comerciales contra acaparamiento

**Responsable:** Carlos Mendoza.  
**Estado:** Aprobado mediante nuevos límites comerciales.  
**Solicitud de cambio:** CR-003.

### Pregunta que debería formular el analista

¿Cuántas reservas pendientes y confirmadas puede mantener simultáneamente un cliente? ¿Los operadores están sujetos a las mismas restricciones?

### Respuesta del cliente

> No quiero que una persona bloquee diez horarios sin pagar y deje a todo el mundo sin disponibilidad.
>
> Dos reservas pendientes me parecen suficientes. Para las reservas pagadas podemos permitir algo más de flexibilidad.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-06.1 | Máximo dos reservas pendientes con retención vigente por titular. |
| DEC-06.2 | Máximo cinco reservas futuras confirmadas por titular. |
| DEC-06.3 | Una reserva expirada o cancelada no consume estos límites. |
| DEC-06.4 | El límite se aplica considerando todas las sedes. |
| DEC-06.5 | Los operadores ordinarios no podrán ignorar los límites. |
| DEC-06.6 | Un administrador de operaciones podrá autorizar hasta diez reservas futuras confirmadas para un titular. |
| DEC-06.7 | La excepción administrativa requiere una justificación y anticipo suficiente. |
| DEC-06.8 | El máximo de dos retenciones pendientes no admite excepciones administrativas. |
| DEC-06.9 | Los límites deberán conservarse ante solicitudes concurrentes. |

### Ejemplo

Felipe mantiene:

- Una reserva pendiente en Arena Atalaya.
- Una reserva pendiente en Arena Guaimaral.
- Tres reservas confirmadas.

Una tercera solicitud de retención deberá rechazarse, incluso si corresponde a Arena Caobos.

### Cliente inconsistente — INC-03

Carlos agrega:

> Los capitanes que vienen todas las semanas deberían poder reservar sin límite. Ellos siempre cumplen.

Esta preferencia contradice el objetivo de prevenir el acaparamiento y no establece cómo identificar a un capitán habitual.

### Tratamiento que debería realizar el analista

La excepción deberá convertirse en una condición cuantificable y autorizada.

Se aprueba un límite excepcional de diez reservas futuras confirmadas, sin permitir retenciones pendientes ilimitadas.

### Razón de negocio

Una retención de quince minutos no representa una pérdida definitiva, pero una cantidad elevada de retenciones simultáneas puede impedir ventas legítimas.

### Impacto documental

- RN-15 a RN-20.
- INV-03.
- HU-14, HU-15 y HU-16.
- EP-39, EP-40 y EP-43.
- DP-ADV-01 y DP-ADV-09.
- CP-024 y CP-029.
- SP-02 y SP-03.

### Caso adicional de aceptación — CP-ANX-01

Un cliente posee una retención activa.

Envía simultáneamente veinte solicitudes válidas para horarios diferentes.

Resultado esperado: como máximo una retención adicional válida.

---

## DEC-PA-07. Correcciones administrativas

**Responsables:** Miguel Contreras y Laura Ramírez.  
**Estado:** Aprobado mediante ampliación del contrato.  
**Solicitud de cambio:** CR-004.

### Pregunta que debería formular el analista

¿Qué errores pueden corregir los empleados y cómo debemos conservar evidencia de los valores originales?

### Respuesta del cliente

> A veces un operador registra mal un pago, marca una inasistencia por equivocación o escribe incorrectamente el nombre del cliente.
>
> Necesitamos corregirlo, pero no quiero que después alguien borre un pago y nadie sepa qué pasó.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-07.1 | Los operadores podrán corregir información descriptiva propia de su alcance cuando no altere titularidad ni importes. |
| DEC-07.2 | Las correcciones de titularidad por error requerirán aprobación del administrador de operaciones. |
| DEC-07.3 | Los movimientos financieros reconocidos no podrán eliminarse ni modificarse silenciosamente. |
| DEC-07.4 | Las correcciones financieras deberán conservar el movimiento original y evidencia del ajuste autorizado. |
| DEC-07.5 | Una inasistencia incorrecta podrá corregirse mediante un procedimiento excepcional. |
| DEC-07.6 | La corrección operativa deberá considerar pagos, penalizaciones y devoluciones ya ejecutadas. |
| DEC-07.7 | Las correcciones deberán indicar motivo, evidencia, responsable y momento. |
| DEC-07.8 | Una corrección no podrá crear retroactivamente un compromiso incompatible. |
| DEC-07.9 | El empleado que solicita una corrección financiera no podrá aprobarla por sí mismo. |

### Ejemplo

Daniela registra un pago de $80.000 cuando realmente recibió $30.000.

La empresa deberá reconocer un ajuste de $50.000 sobre el error, conservando evidencia del valor inicialmente registrado.

El dinero recibido real deberá quedar representado como $30.000.

El procedimiento no deberá confundirse con una devolución de dinero, porque los $50.000 adicionales nunca fueron recibidos.

### Cliente inconsistente — INC-04

Miguel indica:

> Si el error pasó hace menos de cinco minutos, debería poder borrarse y listo.

La petición contradice las condiciones de conservación financiera y auditoría.

### Tratamiento que debería realizar el analista

El analista deberá explicar que un registro recién creado también puede haber sido consultado, utilizado en un reporte o haber producido una confirmación.

La eliminación directa no queda aprobada.

Se utilizarán operaciones de corrección comercialmente identificables y auditables.

### Razón de negocio

Corregir errores humanos sin permitir alteraciones financieras difíciles de investigar.

### Impacto documental

- RN-29 a RN-48 y RN-54.
- INV-10 e INV-15.
- ENT-18, ENT-19, ENT-20, ENT-22 y ENT-26.
- HU-21, HU-25, HU-27, HU-28 y HU-39.
- EP-47, EP-48, EP-50, EP-54, EP-58 y EP-74.
- GAP-03.
- Se requieren contratos adicionales de corrección.
- SP-03 y SP-04.

---

## DEC-PA-08. Contratación simultánea de varias canchas

**Responsable:** Carlos Mendoza.  
**Estado:** Fuera del alcance inicial.

### Pregunta que debería formular el analista

¿Un torneo podrá contratar tres canchas mediante una sola reserva, un único pago y una política común de cancelación?

### Respuesta del cliente

> Organizamos alrededor de dos torneos al mes. Normalmente utilizan varias canchas al mismo tiempo.
>
> Sin embargo, no necesitamos automatizar todavía la organización completa de torneos.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-08.1 | Cada reserva ordinaria corresponde a una cancha. |
| DEC-08.2 | La contratación de varias canchas requerirá reservas independientes. |
| DEC-08.3 | Cada reserva tendrá sus propias condiciones económicas. |
| DEC-08.4 | No existirán confirmaciones colectivas de todo o nada. |
| DEC-08.5 | No se distribuirá automáticamente un único pago entre varias reservas. |
| DEC-08.6 | La administración de torneos queda fuera del producto inicial. |

### Ejemplo

Un organizador solicita tres canchas:

- CAN-01: $65.000.
- CAN-02: $90.000.
- CAN-03: $70.000.

Valor combinado: $225.000.

Se deberán generar tres contrataciones independientes.

El hecho de que dos sean aceptadas no garantiza que la tercera también pueda contratarse.

### Razón de negocio

La contratación agrupada introduce responsabilidades adicionales sobre pagos parciales, confirmaciones colectivas y cancelaciones de componentes.

### Impacto documental

- ENT-16, ENT-17 y ENT-20.
- HU-14 y HU-15.
- EP-38, EP-39, EP-40 y EP-50.
- MD-01 y MD-18.
- SP-02.

---

## DEC-PA-09. Horarios que atraviesan la medianoche

**Responsable:** Laura Ramírez.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Las instalaciones podrán operar después de medianoche? ¿Podrá una reserva comenzar un día y finalizar al siguiente?

### Respuesta del cliente

> Los viernes algunos equipos nos piden jugar hasta las doce o una de la madrugada.
>
> De momento no queremos ofrecer esos horarios automáticamente. Nos generan costos de personal y problemas con los vecinos.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-09.1 | La versión inicial no admitirá reservas que atraviesen la medianoche. |
| DEC-09.2 | La apertura y el cierre de un intervalo comercial deberán corresponder a la misma fecha calendario. |
| DEC-09.3 | El cierre máximo configurable será a las 23:59. |
| DEC-09.4 | Los horarios ordinarios de cada sede conservarán sus restricciones particulares. |
| DEC-09.5 | Los mantenimientos sí podrán abarcar varios días. |
| DEC-09.6 | Toda interpretación comercial utilizará America/Bogota. |

### Ejemplo

Si se configura una sede con cierre a las 23:30:

- 22:30–23:30: potencialmente válido.
- 23:00–00:00: inválido.
- 23:30–00:30: inválido.

### Razón de negocio

Simplificar la operación inicial y evitar habilitar servicios nocturnos sin políticas de seguridad, personal y costos.

### Impacto documental

- ENT-11.
- RN-06 a RN-13.
- HU-11, HU-13 y HU-14.
- EP-28, EP-29, EP-30 y EP-39.
- SQL-44.
- SP-02.

---

## DEC-PA-10. Cancelaciones después de una reprogramación

**Responsables:** Carlos Mendoza y Miguel Contreras.  
**Estado:** Aprobado mediante modificación comercial.  
**Solicitud de cambio:** CR-005.

### Pregunta que debería formular el analista

¿La penalización de una reserva reprogramada debe calcularse utilizando la fecha original o la nueva fecha?

### Respuesta del cliente

> Si una persona iba a jugar mañana, cambia la reserva para dentro de dos semanas y después cancela, no quiero que utilice ese cambio para recuperar dinero que normalmente habría perdido.

### Decisión comercial definitiva

Para cancelaciones voluntarias de reservas reprogramadas se evaluarán las condiciones correspondientes tanto al horario original como al horario vigente.

Se aplicará la condición menos favorable para el porcentaje de restitución voluntaria.

| ID | Condición |
|---|---|
| DEC-10.1 | Se conservará el instante de inicio original. |
| DEC-10.2 | Se evaluará la anticipación respecto al servicio original y al servicio vigente. |
| DEC-10.3 | Se aplicará el menor porcentaje de devolución resultante. |
| DEC-10.4 | La cancelación ordinaria deberá solicitarse antes del inicio del servicio vigente. |
| DEC-10.5 | Cuando la fecha original ya haya pasado, su porcentaje ordinario será 0%. |
| DEC-10.6 | Las cancelaciones atribuibles a la empresa no utilizarán esta penalización. |
| DEC-10.7 | Una reprogramación excepcional causada por la empresa no reducirá los derechos de restitución del cliente por la fecha original. |
| DEC-10.8 | Las condiciones deberán informarse antes de aceptar una reprogramación ordinaria. |

### Ejemplo

Reserva original: 20 de febrero, 19:00.

Reprogramación: 18 de febrero, 10:00.

Nueva fecha: 28 de febrero, 19:00.

Cancelación: 20 de febrero, 14:00.

Pagos efectivos: $60.000.

- Anticipación respecto al servicio original: cinco horas.
- Anticipación respecto al nuevo servicio: más de ocho días.
- Porcentaje original: 0%.
- Porcentaje nuevo: 100%.

Resultado: devolución voluntaria de $0.

### Cliente inconsistente — INC-05

Laura comenta:

> Pero cuando cambiamos una fecha por lluvia, el cliente debería poder cancelar después como si fuera una reserva nueva.

La declaración es razonable, pero contradice una aplicación indiscriminada de la política anterior.

### Tratamiento que debería realizar el analista

Distinguir las reprogramaciones ordinarias solicitadas por el cliente de las causadas por la empresa.

La restricción de DEC-10.3 no se aplicará a reprogramaciones empresariales excepcionales.

### Razón de negocio

Evitar el uso abusivo de las reprogramaciones para recuperar anticipos sujetos a penalización, sin perjudicar al cliente cuando el cambio es responsabilidad de la empresa.

### Impacto documental

- RN-37 a RN-45.
- ENT-17 y ENT-18.
- HU-19 y HU-20.
- EP-44 y EP-45.
- CP-039, CP-041 y CP-042.
- DP-ADV-12.
- SP-03.

---

# 3. Resolución de ambigüedades financieras

---

## DEC-PA-11. Comprobantes presentados antes del vencimiento

**Responsable:** Miguel Contreras.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Qué sucede cuando un cliente presenta un comprobante dentro de los quince minutos, pero el analista lo verifica después del vencimiento?

### Respuesta del cliente

> El comprobante no garantiza que el dinero realmente haya llegado.
>
> Si dejamos reservada la cancha durante una hora esperando que alguien revise una imagen, perdemos oportunidades de venta.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-11.1 | La presentación de un comprobante no amplía la retención. |
| DEC-11.2 | La confirmación exige reconocimiento financiero efectivo antes del vencimiento. |
| DEC-11.3 | Un comprobante presentado oportunamente podrá revisarse después del vencimiento. |
| DEC-11.4 | Si el dinero existe, deberá reconocerse como movimiento financiero. |
| DEC-11.5 | La reserva expirada no se reactivará. |
| DEC-11.6 | El dinero recibido después de perder la retención generará una obligación susceptible de restitución. |
| DEC-11.7 | El cliente podrá realizar una contratación nueva de forma independiente. |

### Ejemplo

| Evento | Hora |
|---|---|
| Creación de reserva | 10:00 |
| Transferencia del cliente | 10:12 |
| Presentación de comprobante | 10:14 |
| Vencimiento | 10:15 |
| Verificación financiera | 10:18 |

Importe transferido: $30.000.

Resultado:

- Reserva expirada.
- Pago efectivo reconocido por $30.000.
- Restitución susceptible de aprobación por $30.000.
- Sin reactivación automática.

### Cliente inconsistente — INC-06

Miguel añade:

> Si veo que el cliente sí pagó a las 10:14, preferiría confirmarle la reserva de todas formas.

Esto puede producir una doble contratación si otra persona adquirió el horario después de las 10:15.

### Tratamiento que debería realizar el analista

Conservar la regla estricta de expiración.

Una contratación nueva deberá satisfacer nuevamente la disponibilidad y las condiciones comerciales.

No se autoriza recuperar retroactivamente una retención perdida.

### Razón de negocio

Evitar compromisos duplicados y bloqueos prolongados basados únicamente en evidencias todavía no verificadas.

### Impacto documental

- RN-16 a RN-18 y RN-29 a RN-36.
- HU-16, HU-17, HU-26 y HU-27.
- EP-43, EP-51 y EP-54.
- CP-033, CP-036 y CP-037.
- DP-ADV-03.
- SP-03.

---

## DEC-PA-12. Reutilización de saldos y anticipos

**Responsable:** Miguel Contreras.  
**Estado:** Fuera del alcance inicial.

### Pregunta que debería formular el analista

¿El dinero asociado a una reserva cancelada o expirada podrá utilizarse para pagar una contratación diferente?

### Respuesta del cliente

> Algunos clientes nos dicen que dejemos el dinero guardado para la próxima semana.
>
> Sin embargo, eso nos ha generado problemas porque después no sabemos cuánto tiene cada persona a favor.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-12.1 | No existirá una billetera interna de clientes. |
| DEC-12.2 | No se transferirán anticipos entre reservas diferentes. |
| DEC-12.3 | Cada pago conservará su relación con la contratación original. |
| DEC-12.4 | El dinero susceptible de devolución deberá gestionarse mediante el flujo de restitución. |
| DEC-12.5 | Una reprogramación válida de la misma reserva sí conservará sus pagos previos. |
| DEC-12.6 | Los operadores no podrán crear movimientos ficticios para representar transferencias de saldo. |

### Ejemplo

Felipe cancela RES-001 y tiene derecho a recuperar $40.000.

Posteriormente solicita RES-002 por $90.000.

No podrá utilizar automáticamente los $40.000 como pago de RES-002.

La primera contratación conserva su obligación de restitución y la segunda requiere sus propios pagos.

### Razón de negocio

Evitar introducir una contabilidad de saldos individuales antes de estabilizar los movimientos financieros básicos.

### Impacto documental

- ENT-20 y ENT-22.
- RN-29 a RN-42.
- HU-25, HU-28 y HU-29.
- EP-45, EP-50 y EP-56.
- INV-10.
- SP-03 y SP-04.

---

## DEC-PA-13. Pagos revertidos o desconocidos

**Responsable:** Miguel Contreras.  
**Estado:** Aprobado mediante ampliación financiera.  
**Solicitud de cambio:** CR-006.

### Pregunta que debería formular el analista

¿Qué debe ocurrir si una transferencia reconocida posteriormente es revertida o si el proveedor financiero informa que el dinero dejó de estar disponible?

### Respuesta del cliente

> No podemos seguir considerando recibido un dinero que realmente nos quitaron.
>
> Pero tampoco quiero que desaparezca el registro original. Necesitamos saber qué ocurrió y quién revisó la situación.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-13.1 | Una reversión deberá estar respaldada por evidencia financiera verificable. |
| DEC-13.2 | El movimiento original deberá conservarse. |
| DEC-13.3 | La reversión representará una disminución efectiva de los fondos reconocidos. |
| DEC-13.4 | Una reversión no constituye una devolución voluntaria al cliente. |
| DEC-13.5 | No podrá reconocerse dos veces la misma reversión. |
| DEC-13.6 | Los saldos y límites de devolución deberán considerar las reversiones efectivas. |
| DEC-13.7 | Si una reserva futura confirmada pierde su anticipo mínimo, se abrirá una incidencia financiera. |
| DEC-13.8 | La reserva afectada no podrá utilizarse hasta regularizar su situación económica. |
| DEC-13.9 | Su cancelación requerirá una resolución administrativa; la reversión no liberará automáticamente el horario. |
| DEC-13.10 | Si el servicio ya se prestó, la diferencia deberá identificarse como una obligación económica pendiente de resolución. |

### Ejemplo

Reserva confirmada por $90.000.

- Pago reconocido: $30.000.
- Reversión posterior: $20.000.
- Fondos efectivos restantes: $10.000.
- Anticipo mínimo: $27.000.
- Diferencia para regularizar el anticipo: $17.000.

El sistema deberá identificar una incidencia.

No se deberá declarar falsamente que la reserva continúa cumpliendo las condiciones financieras ordinarias.

### Razón de negocio

Conservar la trazabilidad de los cambios económicos y evitar prestar servicios utilizando dinero que dejó de estar disponible.

### Impacto documental

- RN-29 a RN-36, RN-41, RN-52 y RN-53.
- INV-10.
- ENT-20, ENT-23 y ENT-26.
- HU-16, HU-25, HU-27, HU-28, HU-29 y HU-36.
- EP-42, EP-49, EP-54, EP-57, EP-68 y EP-69.
- REP-02, REP-04, REP-10 y REP-14.
- Se requiere un contrato específico para reconocer reversiones.
- SP-03 y SP-04.

### Modificación de indicadores

El flujo financiero deberá incorporar las reversiones efectivas como una categoría diferenciada.

Los conjuntos originales de la Parte 6 no poseen reversiones, por lo que sus totales no deberían cambiar por esta decisión.

---

## DEC-PA-14. Crédito empresarial

**Responsable:** Carlos Mendoza.  
**Estado:** Fuera del alcance inicial.

### Pregunta que debería formular el analista

¿Las empresas podrán contratar canchas sin pagar anticipos y liquidar sus servicios al finalizar el mes?

### Respuesta del cliente

> Una empresa de transporte nos alquila canchas varias veces al mes y normalmente nos paga al final.
>
> Nos interesa ofrecer crédito empresarial en algún momento, pero todavía no tenemos límites ni contratos suficientemente claros.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-14.1 | No se concederá crédito empresarial mediante ArenaControl v1. |
| DEC-14.2 | Todas las contrataciones ordinarias deberán satisfacer el anticipo mínimo del 30%. |
| DEC-14.3 | Los servicios deberán estar completamente pagados antes de autorizar su utilización. |
| DEC-14.4 | No se permitirá confirmar reservas mediante promesas de pago. |
| DEC-14.5 | Los operadores no podrán utilizar un pago ficticio para representar crédito. |

### Ejemplo

Una organización solicita cinco servicios de $90.000.

Valor total: $450.000.

Anticipo mínimo acumulado: $135.000, distribuido entre las reservas correspondientes.

La empresa no podrá obtener las cinco confirmaciones con un pago de $0.

### Razón de negocio

El crédito requiere políticas de cartera, responsables autorizados, límites, fechas de pago y gestión de incumplimientos.

Estas responsabilidades exceden el alcance inicial.

### Impacto documental

- RN-16, RN-17, RN-29 y RN-34.
- HU-16, HU-25 y HU-28.
- EP-43, EP-46 y EP-50.
- CP-031, CP-032 y CP-043.
- SP-03.

---

## DEC-PA-15. Correcciones de reportes históricos

**Responsable:** Miguel Contreras.  
**Estado:** Aprobado mediante ampliación analítica.  
**Solicitud de cambio:** CR-007.

### Pregunta que debería formular el analista

Si enero ya fue reportado a gerencia y en febrero aparece un pago que realmente ocurrió en enero, ¿se modifica el reporte anterior o se conserva su versión original?

### Respuesta del cliente

> Necesitamos poder explicar por qué en una reunión mostramos diez millones y después aparecen diez millones trescientos mil.
>
> No quiero que un reporte cambie y nadie pueda comprobar lo que presentamos anteriormente.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-15.1 | Un reporte histórico podrá consultarse según la información reconocida hasta un corte determinado. |
| DEC-15.2 | Los reportes oficialmente publicados deberán conservar su versión y momento de emisión. |
| DEC-15.3 | El reconocimiento tardío de un movimiento podrá modificar una versión recalculada del periodo. |
| DEC-15.4 | La versión anterior no deberá sobrescribirse silenciosamente. |
| DEC-15.5 | Deberá identificarse la diferencia entre versiones. |
| DEC-15.6 | Las correcciones de periodos oficialmente cerrados requerirán justificación financiera. |
| DEC-15.7 | Los reportes operativos ordinarios no necesitan almacenarse permanentemente como publicaciones oficiales. |

### Ejemplo

Reporte de enero publicado el 2 de febrero:

- Dinero recibido: $10.000.000.

El 5 de febrero se reconoce una transferencia de $300.000 cuya fecha efectiva fue el 31 de enero.

Resultado:

| Versión | Importe | Condición |
|---|---:|---|
| V1 | $10.000.000 | Información reconocida al 2 de febrero. |
| V2 | $10.300.000 | Información corregida al 5 de febrero. |
| Diferencia | $300.000 | Reconocimiento tardío documentado. |

### Razón de negocio

Mantener la posibilidad de reproducir decisiones administrativas anteriores sin renunciar a corregir información económica.

### Impacto documental

- RN-52 a RN-54.
- ANA-12.
- ENT-30.
- HU-36, HU-38 y HU-39.
- EP-68, EP-69, EP-72 y EP-73.
- REP-02, REP-04, REP-11 y REP-14.
- SQL-48 y SQL-50.
- SP-05.

---

# 4. Resolución de ambigüedades de seguridad e identidad

---

## DEC-PA-16. Usuarios con múltiples roles

**Responsable:** Sebastián Duarte.  
**Estado:** Aprobado mediante modificación de autorizaciones.  
**Solicitud de cambio:** CR-008.

### Pregunta que debería formular el analista

¿Una persona puede desempeñar simultáneamente varios roles? ¿Cómo deben manejarse las autorizaciones que podrían entrar en conflicto?

### Respuesta del cliente

> Somos una empresa pequeña. Laura administra operaciones, pero cuando falta un empleado también atiende recepción.
>
> No queremos que tenga que manejar dos correos o dos contraseñas.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-16.1 | Cada persona tendrá una identidad autenticable independiente. |
| DEC-16.2 | Una identidad podrá poseer varios roles compatibles. |
| DEC-16.3 | Las responsabilidades operativas conservarán sus restricciones por sede. |
| DEC-16.4 | La combinación operator y operations_admin estará permitida. |
| DEC-16.5 | La combinación de funciones financieras y operativas podrá autorizarse expresamente. |
| DEC-16.6 | Poseer varios roles no elimina restricciones de separación de responsabilidades. |
| DEC-16.7 | El administrador del sistema no adquiere automáticamente autorización financiera. |
| DEC-16.8 | La aprobación y ejecución de una misma devolución requerirán personas diferentes. |
| DEC-16.9 | Ningún usuario podrá aprobar una corrección financiera que él mismo haya solicitado. |
| DEC-16.10 | Las asignaciones deberán reflejarse inmediatamente en las solicitudes posteriores. |

### Ejemplo

Laura posee los roles:

- operator para SED-01.
- operations_admin para SED-01 y SED-02.

Puede atender recepción en SED-01 y administrar instalaciones en ambas sedes.

No adquiere automáticamente autorización para registrar operaciones ordinarias de recepción en SED-02 únicamente por poseer el rol operator en SED-01, salvo que dicha acción esté incluida en su responsabilidad administrativa autorizada.

### Cliente inconsistente — INC-07

Carlos afirma:

> Si Miguel es el único financiero que está trabajando, debería poder aprobar y ejecutar una devolución él mismo.

Sebastián señala que esta excepción eliminaría la separación de responsabilidades.

### Tratamiento que debería realizar el analista

El analista deberá elevar la contradicción a una decisión empresarial explícita.

**Decisión ratificada:** no se autoriza la autoejecución de una devolución previamente aprobada por la misma persona. La empresa deberá disponer de un segundo analista autorizado.

La falta temporal de personal no elimina esta condición.

### Razón de negocio

Reducir cuentas duplicadas y facilitar la operación sin otorgar privilegios excesivos.

### Impacto documental

- RN-04 y RN-05.
- SEG-46 a SEG-52.
- ENT-01 a ENT-04.
- HU-08, HU-29 y HU-40.
- EP-04, EP-13, EP-16, EP-17, EP-57 y EP-58.
- MD-02 y MD-03.
- ADR-002 y ADR-003.
- SP-01 y SP-04.

### Corrección contractual obligatoria

Las representaciones públicas que anteriormente mostraban un único campo role deberán revisarse para representar responsabilidades múltiples.

El ejemplo de EP-58 donde USR-020 aprueba y ejecuta DEV-001 ya no será válido.

La aprobación podrá corresponder a USR-020 y la ejecución a USR-021.

No se determina cómo deberá diseñarse físicamente esta relación.

---

## DEC-PA-17. Autenticación multifactor

**Responsable:** Sebastián Duarte.  
**Estado:** Aprobado mediante ampliación de seguridad.  
**Solicitud de cambio:** CR-009.

### Pregunta que debería formular el analista

¿Los clientes y empleados deberán utilizar un segundo factor de autenticación? ¿Qué operaciones requieren protección adicional?

### Respuesta del cliente

> No queremos complicarle el ingreso a una persona que únicamente reserva una cancha.
>
> Sin embargo, quien puede aprobar devoluciones, cambiar tarifas o administrar usuarios sí necesita una protección adicional.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-17.1 | La autenticación multifactor será opcional para clientes ordinarios en la versión inicial; su implementación para ellos queda aplazada. |
| DEC-17.2 | Será obligatoria para todas las cuentas de empleados. |
| DEC-17.3 | Se utilizarán códigos temporales generados mediante una aplicación autenticadora compatible. |
| DEC-17.4 | Los empleados deberán completar la configuración del segundo factor antes de recibir acceso operativo. |
| DEC-17.5 | La contraseña correcta no será suficiente para emitir una sesión operativa de empleado. |
| DEC-17.6 | Se proporcionarán ocho códigos individuales de recuperación de uso único. |
| DEC-17.7 | Una recuperación del segundo factor requerirá comprobación adicional de identidad. |
| DEC-17.8 | Deshabilitar o restablecer un segundo factor deberá revocar las sesiones anteriores. |
| DEC-17.9 | Los códigos incorrectos estarán sujetos a límites de frecuencia. |
| DEC-17.10 | Los códigos y secretos del segundo factor no podrán aparecer en logs o auditoría. |

### Ejemplo

Miguel introduce su correo y contraseña correctos.

Todavía deberá completar el segundo factor.

Antes de esa comprobación:

- No podrá consultar comprobantes.
- No podrá aprobar devoluciones.
- No podrá recibir un access token operativo con privilegios financieros.

### Razón de negocio

Una cuenta financiera comprometida puede generar devoluciones indebidas y acceder a información privada de clientes.

El impacto potencial justifica una protección adicional para el personal.

### Impacto documental

- HU-03, HU-05, HU-07 y HU-40.
- FL-AUT-03 y FL-AUT-10.
- EP-04, EP-16 y EP-18.
- SEG-07 a SEG-25.
- VUL-01 a VUL-05 y VUL-12.
- GAP-01.
- SP-01.

### Nota de alcance

El SRS original deberá ampliarse con los contratos de configuración, comprobación y recuperación del segundo factor.

No se establece su implementación técnica.

---

## DEC-PA-18. Cantidad máxima de sesiones

**Responsable:** Sebastián Duarte.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Cuántos dispositivos puede utilizar simultáneamente una persona? ¿Qué debe ocurrir cuando alcanza ese límite?

### Respuesta del cliente

> Un cliente puede tener el celular, un portátil y quizá otro dispositivo.
>
> Para los empleados prefiero que el límite sea menor porque normalmente trabajan desde equipos autorizados.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-18.1 | Clientes: máximo cinco sesiones activas simultáneas. |
| DEC-18.2 | Empleados: máximo tres sesiones activas simultáneas. |
| DEC-18.3 | Una identidad que también posea responsabilidades de empleado estará sujeta al límite más restrictivo. |
| DEC-18.4 | Las sesiones expiradas y revocadas no consumirán el límite. |
| DEC-18.5 | Alcanzado el límite, no se emitirá otra sesión. |
| DEC-18.6 | No se cerrará silenciosamente una sesión anterior. |
| DEC-18.7 | El motivo de límite alcanzado solo podrá comunicarse después de comprobar las credenciales y factores de autenticación exigidos. |
| DEC-18.8 | Los inicios concurrentes deberán conservar el límite establecido. |
| DEC-18.9 | Los usuarios podrán administrar sus sesiones existentes mediante los mecanismos autorizados. |

### Ejemplo

Felipe posee cuatro sesiones activas.

Intenta iniciar sesión simultáneamente desde dos dispositivos adicionales.

Resultado: como máximo una nueva sesión.

La cantidad final de sesiones activas no deberá superar cinco.

### Razón de negocio

Limitar la exposición de credenciales y reducir el número de sesiones que pueden permanecer olvidadas.

### Impacto documental

- ENT-05.
- JWT-P01 a JWT-P15.
- HU-03 y HU-05.
- EP-04, EP-07, EP-08 y EP-09.
- CP-005 y CP-011.
- SP-01.

---

## DEC-PA-19. Eliminación de cuentas y anonimización

**Responsables:** Carlos Mendoza y Sebastián Duarte.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Qué debe ocurrir cuando un cliente solicita cerrar definitivamente su cuenta? ¿Podemos eliminar sus reservas y movimientos financieros?

### Respuesta del cliente

> No quiero perder el historial de ventas solamente porque alguien deje de utilizar el sistema.
>
> Pero tampoco necesitamos seguir conservando indefinidamente el teléfono y el correo de una persona que ya no tiene relación con nosotros.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-19.1 | El cierre de cuenta deberá impedir nuevas autenticaciones. |
| DEC-19.2 | Todas las sesiones existentes deberán revocarse. |
| DEC-19.3 | Una cuenta con obligaciones pendientes no podrá recibir anonimización definitiva hasta resolverlas o establecer un tratamiento autorizado. |
| DEC-19.4 | Las operaciones financieras y comerciales históricas deberán conservarse conforme a las políticas de retención aplicables. |
| DEC-19.5 | La anonimización deberá retirar la información personal que ya no resulte necesaria. |
| DEC-19.6 | Se conservará una referencia histórica no identificativa cuando resulte necesaria para mantener integridad y estadísticas. |
| DEC-19.7 | No se reasignarán las reservas históricas automáticamente si otra persona registra posteriormente el mismo correo. |
| DEC-19.8 | La solicitud deberá conservar estado y evidencia de resolución. |
| DEC-19.9 | La empresa establece un objetivo interno de revisión inicial de diez días hábiles. |
| DEC-19.10 | Los plazos de conservación obligatoria deberán validarse antes de utilizar el sistema con datos reales. |

### Ejemplo

Valentina solicita cerrar su cuenta.

No posee reservas, pagos ni devoluciones pendientes.

Podrá procesarse su desactivación y posterior eliminación o anonimización de información innecesaria.

Felipe solicita cerrar su cuenta, pero posee una devolución aprobada por $40.000.

La autenticación podrá deshabilitarse, pero deberá mantenerse la información estrictamente necesaria para resolver dicha obligación.

### Razón de negocio

Equilibrar continuidad de registros, atención de obligaciones y minimización de datos personales.

### Impacto documental

- RN-02, RN-03, RN-54.
- ENT-01 y ENT-26.
- HU-08, HU-39 y HU-40.
- EP-13, EP-14, EP-18 y EP-74.
- SEG-46 a SEG-52.
- RET-01 a RET-07.
- REP-07 y REP-13.
- SP-01.

### Nota

Esta decisión representa una política del cliente ficticio. No constituye una determinación jurídica sobre los periodos de conservación de una empresa real.

---

## DEC-PA-20. Reutilización de refresh tokens

**Responsable:** Sebastián Duarte.  
**Estado:** Aprobado sin modificar la política estricta original.

### Pregunta que debería formular el analista

¿Se permitirá utilizar temporalmente un refresh token anterior para tolerar solicitudes simultáneas o respuestas perdidas?

### Respuesta del cliente

> Prefiero que un usuario tenga que volver a iniciar sesión antes que permitir que una credencial robada siga funcionando sin control.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-20.1 | Cada refresh token podrá producir como máximo una renovación efectiva. |
| DEC-20.2 | El refresh consumido no podrá reutilizarse. |
| DEC-20.3 | No existirá periodo de gracia. |
| DEC-20.4 | La reutilización auténtica detectada provocará revocación de la sesión correspondiente. |
| DEC-20.5 | Las credenciales sucesoras de esa sesión también perderán autorización. |
| DEC-20.6 | Las sesiones independientes no quedarán revocadas automáticamente por ese único evento. |
| DEC-20.7 | Una credencial inválida o manipulada no deberá permitir revocar arbitrariamente sesiones ajenas. |
| DEC-20.8 | Los consumidores deberán contemplar la necesidad de un nuevo login cuando se pierda una respuesta de renovación. |

### Ejemplo

Una sesión utiliza REFRESH-A y recibe REFRESH-B.

Posteriormente se presenta nuevamente REFRESH-A.

Resultado:

- REFRESH-A rechazado.
- Sesión revocada.
- REFRESH-B inutilizable.
- Access tokens correspondientes rechazados.
- Evento de seguridad registrado.

### Razón de negocio

Priorizar la contención de credenciales potencialmente comprometidas.

La empresa acepta un aumento ocasional de solicitudes de inicio de sesión.

### Impacto documental

- SEG-17 a SEG-20.
- JWT-P01 a JWT-P15.
- HU-04 y HU-05.
- EP-05 y EP-06.
- CP-009, CP-010 y CP-011.
- VUL-04 y VUL-05.
- ADR-004 y ADR-005.
- SP-01.

---

# 5. Resolución de ambigüedades comerciales adicionales

---

## DEC-PA-21. Promociones durante reprogramaciones

**Responsable:** Carlos Mendoza.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Una promoción se conserva después de cambiar de fecha o instalación? ¿Se recupera la utilización original cuando la promoción deja de aplicarse?

### Respuesta del cliente

> Si el descuento era para enero, no quiero que automáticamente lo utilicen en marzo.
>
> Las promociones existen para incentivar determinados horarios o temporadas.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-21.1 | Una reprogramación ordinaria deberá cotizarse nuevamente. |
| DEC-21.2 | La elegibilidad promocional se evaluará sobre las nuevas condiciones. |
| DEC-21.3 | Si la promoción original continúa siendo aplicable, podrá mantenerse sin consumir una segunda utilización de la misma promoción. |
| DEC-21.4 | Si deja de ser aplicable, se calculará el nuevo precio sin ese descuento. |
| DEC-21.5 | Una utilización originalmente consumida por una reserva confirmada conservará su condición histórica y no se liberará automáticamente. |
| DEC-21.6 | Si se aplica una promoción diferente, deberá existir una utilización disponible. |
| DEC-21.7 | Una reprogramación fallida no modificará las utilizaciones originales. |
| DEC-21.8 | Si la reprogramación es atribuible a la empresa, el cliente no deberá asumir un incremento respecto a su precio original sin aceptarlo expresamente. |

### Ejemplo

Precio original: $100.000.

Promoción: 20%.

Precio contratado: $80.000.

Nueva fecha sin promoción: $100.000.

Reprogramación solicitada por el cliente:

- Nuevo precio: $100.000.
- Diferencia: $20.000.
- Utilización original: permanece registrada como consumida.

Reprogramación causada por un cierre empresarial:

- La empresa deberá ofrecer una alternativa que conserve el precio original o gestionar la restitución correspondiente.

### Razón de negocio

Evitar que los descuentos promocionales se conviertan en beneficios indefinidos, sin perjudicar a clientes afectados por fallos empresariales.

### Impacto documental

- RN-25, RN-27, RN-28 y RN-45.
- ENT-13, ENT-14, ENT-17 y ENT-18.
- HU-20, HU-23 y HU-24.
- EP-36, EP-37, EP-38 y EP-45.
- CP-029, CP-041 y CP-042.
- SP-03.

---

## DEC-PA-22. Reservas gratuitas

**Responsable:** Carlos Mendoza.  
**Estado:** Fuera del alcance inicial.

### Pregunta que debería formular el analista

¿Se admitirán promociones del 100% o contrataciones cuyo importe final sea cero?

### Respuesta del cliente

> A veces regalamos una hora de juego en aniversarios o inauguraciones.
>
> Pero eso puede manejarse inicialmente fuera de la contratación promocional ordinaria. No quiero introducir reservas sin pago antes de definir cómo las vamos a controlar.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-22.1 | No se permitirán reservas ordinarias con precio final de $0. |
| DEC-22.2 | El precio final mínimo será de $1.000 COP. |
| DEC-22.3 | Una promoción podrá alcanzar como máximo el descuento que mantenga dicho precio mínimo. |
| DEC-22.4 | No se admitirán pagos de cero pesos. |
| DEC-22.5 | El bloqueo de una cancha por una actividad promocional gratuita deberá identificarse como actividad operativa no comercial, sin simular una reserva pagada. |
| DEC-22.6 | El sistema no deberá contabilizar como ingresos un importe ficticio por dicha actividad. |

### Ejemplo

Tarifa: $65.000.

Promoción solicitada: 100%.

Resultado: configuración o aplicación rechazada.

Promoción del 90%:

- Precio final: $6.500.
- Anticipo mínimo: $1.950.
- Contratación potencialmente válida.

### Razón de negocio

Mantener coherencia entre contratación, anticipos y movimientos financieros mientras se define una política formal de cortesías.

### Impacto documental

- RN-16, RN-21, RN-27 y RN-29.
- HU-14 y HU-23.
- EP-36, EP-38, EP-39 y EP-43.
- VAL de importes monetarios.
- SP-02.

---

## DEC-PA-23. Reprogramación con anticipo adicional

**Responsable:** Miguel Contreras.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

Si el cliente quiere cambiar a una cancha más costosa y sus pagos anteriores son insuficientes, ¿se bloqueará temporalmente el nuevo horario?

### Respuesta del cliente

> No quiero que una persona mantenga reservada la cancha anterior y también bloquee otra mientras decide si paga la diferencia.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-23.1 | No existirá una segunda retención para completar el anticipo de una reprogramación ordinaria. |
| DEC-23.2 | El compromiso original permanecerá vigente hasta completar correctamente el cambio. |
| DEC-23.3 | Los pagos existentes deberán satisfacer el anticipo correspondiente al nuevo precio. |
| DEC-23.4 | El cliente podrá aumentar previamente el pago de la contratación original dentro de su saldo permitido. |
| DEC-23.5 | El pago adicional no garantiza que el nuevo horario siga disponible. |
| DEC-23.6 | Si la reprogramación falla, el dinero adicional continuará asociado a la reserva original. |
| DEC-23.7 | No se aceptarán pagos ordinarios superiores al saldo original con el propósito de financiar una reprogramación todavía no aprobada. |

### Ejemplo

| Concepto | Importe |
|---|---:|
| Precio original | $65.000 |
| Pagado | $20.000 |
| Nuevo precio | $90.000 |
| Nuevo anticipo | $27.000 |
| Diferencia necesaria | $7.000 |

El cliente podrá completar $7.000 sobre la reserva original.

Posteriormente solicitará el cambio.

Si otra persona adquirió el nuevo horario, la reprogramación se rechaza y la reserva original conserva pagos por $27.000.

### Razón de negocio

Evitar que una sola contratación bloquee dos recursos comercializables.

### Impacto documental

- RN-16, RN-33, RN-44 y RN-45.
- HU-20 y HU-25.
- EP-45 y EP-50.
- CP-041 y CP-042.
- DP-ADV-11.
- SP-03.

---

## DEC-PA-24. Horarios particulares por cancha

**Responsable:** Laura Ramírez.  
**Estado:** Aprobado mediante ampliación del catálogo.  
**Solicitud de cambio:** CR-010.

### Pregunta que debería formular el analista

¿Una cancha puede poseer horarios diferentes a los de su sede? ¿Puede abrir cuando el establecimiento se encuentra cerrado?

### Respuesta del cliente

> Sí, necesitamos horarios particulares.
>
> Por ejemplo, una cancha cercana a viviendas puede tener restricciones de ruido. Pero ninguna cancha debería funcionar cuando toda la sede está cerrada.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-24.1 | Cada cancha podrá tener restricciones horarias particulares. |
| DEC-24.2 | Las restricciones particulares solo podrán reducir el horario general de la sede. |
| DEC-24.3 | Una cancha sin configuración particular utilizará el horario de su sede. |
| DEC-24.4 | Un cierre general de sede prevalecerá sobre la configuración particular. |
| DEC-24.5 | Los mantenimientos podrán reducir adicionalmente la disponibilidad. |
| DEC-24.6 | Los cambios deberán identificar compromisos futuros afectados. |
| DEC-24.7 | No se cancelarán silenciosamente reservas existentes mediante cambios de horario. |

### Ejemplo

Arena Atalaya:

- Horario general: 06:00–23:00.

CAN-01:

- Horario particular: 08:00–21:00.

Horario comercial efectivo de CAN-01: 08:00–21:00.

Si el establecimiento posee una excepción de cierre a las 18:00, el horario efectivo de CAN-01 será 08:00–18:00.

### Razón de negocio

Representar restricciones particulares sin permitir que una cancha funcione independientemente del establecimiento.

### Impacto documental

- ENT-08, ENT-10 y ENT-11.
- RN-09 y RN-12.
- HU-11 y HU-13.
- EP-28, EP-29, EP-30 y EP-31.
- REP-01 y REP-09.
- SQL-43 a SQL-46.
- GAP-04.
- SP-02.

---

# 6. Resolución de ambigüedades analíticas

---

## DEC-PA-25. Rentabilidad de las instalaciones

**Responsables:** Carlos Mendoza y Miguel Contreras.  
**Estado:** Fuera del alcance inicial.

### Pregunta que debería formular el analista

¿Qué costos deben registrarse y cómo se distribuirán los gastos compartidos para calcular la rentabilidad real de cada cancha?

### Respuesta del cliente

> Tenemos costos de electricidad, nómina, mantenimiento y arriendo, pero actualmente no sabemos cuánto corresponde exactamente a cada cancha.
>
> Por ahora quiero saber cuánto dinero genera cada instalación.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-25.1 | ArenaControl v1 no calculará utilidad neta ni rentabilidad contable. |
| DEC-25.2 | Los reportes distinguirán valor de servicios prestados, dinero recibido y flujo neto. |
| DEC-25.3 | Podrán presentarse indicadores de generación de ingresos y utilización. |
| DEC-25.4 | El valor potencial de capacidad bloqueada no se presentará como pérdida contable real. |
| DEC-25.5 | La contabilidad de costos queda fuera del alcance. |

### Ejemplo

| Cancha | Valor prestado | Costos reales hipotéticos | Utilidad hipotética |
|---|---:|---:|---:|
| CAN-01 | $15.000.000 | $12.000.000 | $3.000.000 |
| CAN-06 | $12.000.000 | $6.000.000 | $6.000.000 |

CAN-01 presenta mayor valor prestado, pero CAN-06 tendría mayor utilidad según esos costos hipotéticos.

ArenaControl no deberá calcular la última columna sin contar con información suficiente.

### Razón de negocio

Evitar indicadores financieramente engañosos.

### Impacto documental

- KPI-01 a KPI-08.
- ANA-16.
- REP-02, REP-03, REP-09 y REP-14.
- EP-68 y EP-72.
- HU-36 y HU-38.
- SP-05.

---

## DEC-PA-26. Medición de utilización real

**Responsable:** Laura Ramírez.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿La utilización representa el tiempo contratado o los minutos que realmente permanecieron jugando los usuarios?

### Respuesta del cliente

> No tenemos sensores ni personal dedicado a registrar exactamente cuándo empieza y termina cada partido.
>
> Lo que podemos medir de forma confiable son las horas contratadas de los servicios que finalmente prestamos.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-26.1 | La utilización inicial se calculará mediante la duración contratada de reservas finalizadas. |
| DEC-26.2 | El indicador deberá identificarse como utilización operativa basada en servicios prestados. |
| DEC-26.3 | Una inasistencia no se contabilizará como utilización efectiva. |
| DEC-26.4 | El tiempo de espera previo al servicio no se considerará utilización deportiva. |
| DEC-26.5 | El ingreso y la salida física no determinarán automáticamente la duración utilizada. |
| DEC-26.6 | La medición mediante sensores queda fuera del alcance. |

### Ejemplo

Reserva contratada: 18:00–20:00.

Los jugadores llegan a las 18:20 y salen a las 19:40.

- Uso físico aproximado: 80 minutos.
- Utilización reconocida para el indicador inicial: 120 minutos.

### Razón de negocio

Obtener un indicador reproducible con los datos que la empresa realmente puede registrar.

### Impacto documental

- KPI-09 a KPI-13.
- ANA-13.
- HU-21 y HU-35.
- EP-46, EP-47 y EP-67.
- REP-01, REP-03 y REP-08.
- SQL-45, SQL-46 y SQL-50.
- SP-05.

---

## DEC-PA-27. Clasificación de clientes frecuentes

**Responsable:** Carlos Mendoza.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿La empresa desea identificar clientes frecuentes para análisis, otorgar descuentos automáticos o establecer prioridades de contratación?

### Respuesta del cliente

> Primero quiero saber quién viene más seguido. Después podemos pensar en premiarlos.
>
> No quiero que desde el primer día el sistema regale descuentos automáticamente.

### Decisión comercial definitiva

Se utilizará una ventana móvil de 90 días para la clasificación comercial descriptiva.

| Clasificación | Servicios finalizados en 90 días |
|---|---:|
| Sin actividad reciente | 0 |
| Ocasional | 1–3 |
| Frecuente | 4–11 |
| Habitual | 12 o más |

### Restricciones

| ID | Condición |
|---|---|
| DEC-27.1 | Solo se contabilizarán servicios finalizados. |
| DEC-27.2 | Los clientes no recibirán descuentos automáticos por pertenecer a una categoría. |
| DEC-27.3 | La clasificación no modificará permisos ni límites de retenciones. |
| DEC-27.4 | Los rankings podrán ordenarse alternativamente por frecuencia o valor de servicios prestados. |
| DEC-27.5 | KPI-19 conservará su significado anterior para consultas de recurrencia analítica dentro de un periodo seleccionado. |

### Ejemplo

Durante los últimos 90 días:

| Cliente | Finalizadas | Valor prestado | Clasificación |
|---|---:|---:|---|
| Felipe | 14 | $910.000 | Habitual |
| Camila | 6 | $600.000 | Frecuente |
| Elena | 3 | $225.000 | Ocasional |
| Valentina | 0 | $0 | Sin actividad reciente |

### Cliente inconsistente — INC-08

Carlos comenta:

> Quien venga doce veces debería tener automáticamente un descuento del 10%, aunque todavía no sé si nos conviene.

### Tratamiento que debería realizar el analista

La preferencia representa una posible iniciativa de fidelización, no una política aprobada.

Se mantiene la clasificación exclusivamente descriptiva.

El descuento automático queda aplazado hasta evaluar su impacto económico.

### Razón de negocio

Separar los indicadores descriptivos de las decisiones promocionales que podrían afectar ingresos.

### Impacto documental

- KPI-19.
- HU-23 y HU-37.
- EP-35, EP-36 y EP-71.
- REP-07.
- SQL-20, SQL-31 y SQL-33.
- SP-05.

---

## DEC-PA-28. Reportes de clientes desactivados y anonimizados

**Responsable:** Sebastián Duarte.  
**Estado:** Aprobado.

### Pregunta que debería formular el analista

¿Los reportes históricos deberán mostrar nombres y otros datos personales después de desactivar o anonimizar una cuenta?

### Respuesta del cliente

> Necesitamos que las ventas sigan apareciendo.
>
> No necesitamos que todos los empleados puedan ver los datos personales de antiguos clientes.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-28.1 | La desactivación no eliminará la contribución histórica de una persona a los indicadores. |
| DEC-28.2 | Una identidad desactivada no equivale automáticamente a una identidad anonimizada. |
| DEC-28.3 | El acceso a información personal conservada continuará sujeto a permisos y necesidad. |
| DEC-28.4 | Una identidad anonimizada se representará mediante una referencia histórica no identificativa. |
| DEC-28.5 | Los reportes agregados deberán conservar sus resultados comerciales. |
| DEC-28.6 | Los rankings podrán incluir identidades anonimizadas sin intentar reconstruir sus datos originales. |
| DEC-28.7 | Las exportaciones deberán aplicar las mismas restricciones que las consultas ordinarias. |

### Ejemplo

Antes de anonimizar:

| Cliente | Servicios | Valor |
|---|---:|---:|
| Felipe Hernández | 120 | $8.400.000 |

Después de anonimizar:

| Cliente | Servicios | Valor |
|---|---:|---:|
| Cliente histórico H-00482 | 120 | $8.400.000 |

El valor empresarial no cambia.

### Razón de negocio

Conservar estadísticas históricas sin exponer información personal innecesaria.

### Impacto documental

- DEC-PA-19.
- ANA-09 y ANA-12.
- HU-37, HU-38 y HU-39.
- EP-71, EP-73 y EP-74.
- REP-07 y REP-13.
- SEG-46 a SEG-52.
- SP-05.

---

# 7. Resolución de ambigüedades de las extensiones opcionales

Las siguientes decisiones están aprobadas exclusivamente para sus respectivas extensiones.

No convierten EXT-01, EXT-02 ni EXT-03 en funcionalidades obligatorias de ArenaControl v1.

---

## DEC-PA-29. Prioridades de la lista de espera

**Responsable:** Laura Ramírez.  
**Estado:** Aprobado para EXT-01.

### Pregunta que debería formular el analista

¿Cómo se ordenarán los clientes en espera? ¿Existirán prioridades para clientes habituales y qué ocurre con solicitudes parcialmente superpuestas?

### Respuesta del cliente

> Quiero que sea fácil de explicar. El primero que se inscribió debería tener la primera oportunidad, siempre que el horario liberado realmente le sirva.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-29.1 | Se aplicará orden cronológico de inscripción. |
| DEC-29.2 | Los clientes habituales no tendrán prioridad adicional. |
| DEC-29.3 | Cada cliente podrá mantener hasta tres solicitudes de espera activas. |
| DEC-29.4 | No se admitirán solicitudes equivalentes duplicadas. |
| DEC-29.5 | Un horario liberado solo permitirá ofrecer una oportunidad a una solicitud completamente compatible con la disponibilidad resultante. |
| DEC-29.6 | La oportunidad exclusiva tendrá una duración de diez minutos. |
| DEC-29.7 | Un cliente no podrá poseer más de una oportunidad exclusiva simultánea. |
| DEC-29.8 | La oportunidad expirada o rechazada perderá su posición para esa solicitud. |
| DEC-29.9 | El cliente podrá inscribirse nuevamente al final de la lista. |
| DEC-29.10 | Al aceptar una oportunidad vigente podrá establecerse una retención ordinaria de quince minutos, sin duplicar el compromiso temporal. |
| DEC-29.11 | La asignación deberá respetar los límites comerciales de DEC-PA-06. |

### Ejemplo

Se libera CAN-01 de 19:00 a 20:00.

| Cliente | Solicitud | Inscripción |
|---|---|---|
| Felipe | 18:30–20:00 | 10:00 |
| Camila | 19:00–20:00 | 10:05 |
| Santiago | 19:00–20:00 | 10:10 |

Si el horario de 18:30 a 19:00 continúa ocupado, la solicitud de Felipe no resulta completamente compatible.

Camila deberá recibir la primera oportunidad.

### Razón de negocio

Utilizar una política transparente y verificable sin desperdiciar horarios ofreciendo intervalos que no satisfacen la solicitud.

### Impacto documental

- EXT-01.
- EXT1-R01 a EXT1-R10.
- HU-EXT01-01 a HU-EXT01-03.
- EXT1-CP01 a EXT1-CP05.
- RN-10, RN-15 y RN-18.
- DEC-PA-06.

---

## DEC-PA-30. Política de integración financiera externa

**Responsables:** Miguel Contreras y Carlos Mendoza.  
**Estado:** Aprobado para EXT-02.

### Pregunta que debería formular el analista

¿Qué proveedor desea utilizar la empresa, quién asumirá las comisiones y cuándo se considerará efectivo un pago externo?

### Respuesta del cliente

> Para la demostración quiero que utilicemos Wompi, siempre que podamos trabajar completamente en un ambiente de pruebas.
>
> No quiero cobrarle una comisión adicional al cliente. El precio que ve al reservar debe ser el que paga.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-30.1 | Wompi será el proveedor empresarial de referencia para evaluar la extensión. |
| DEC-30.2 | La integración utilizará exclusivamente un entorno de pruebas. |
| DEC-30.3 | La empresa asumirá las comisiones del proveedor. |
| DEC-30.4 | Los clientes deberán conocer el precio final antes de iniciar el pago. |
| DEC-30.5 | Una autorización provisional o un pago en procesamiento no confirmará la reserva. |
| DEC-30.6 | Se reconocerá el movimiento únicamente cuando exista evidencia verificable de su éxito financiero según el contrato del proveedor. |
| DEC-30.7 | El importe recibido y las comisiones se distinguirán comercialmente. |
| DEC-30.8 | Las diferencias de importes generarán incidencias financieras. |
| DEC-30.9 | Los contracargos y reversiones seguirán DEC-PA-13. |
| DEC-30.10 | La verificación manual se conservará como alternativa para transferencias independientes. |
| DEC-30.11 | Los eventos tardíos seguirán DEC-PA-11. |
| DEC-30.12 | No se permitirá reconocer la misma operación mediante verificación manual y notificación automática como si fueran dos pagos diferentes. |

### Ejemplo

Reserva por $90.000.

Pago simulado: $30.000.

Comisión hipotética del ejercicio: $1.000.

- Pago reconocido al cliente: $30.000.
- Comisión empresarial: $1.000.
- Importe neto hipotéticamente recibido por la empresa: $29.000.
- Saldo de la reserva: $60.000.

El cliente no deberá pagar nuevamente los $1.000 de comisión.

La cifra de comisión es un dato sintético de prueba, no una tarifa comercial real del proveedor.

### Razón de negocio

Simplificar el proceso de pago sin introducir recargos inesperados ni perder capacidad de conciliación.

### Impacto documental

- EXT-02.
- EXT2-R01 a EXT2-R12.
- HU-EXT02-01 a HU-EXT02-03.
- EXT2-CP01 a EXT2-CP07.
- RN-29 a RN-36.
- DEC-PA-11 y DEC-PA-13.

### Condición de preparación

Antes de implementar la extensión deberán comprobarse las capacidades vigentes del proveedor, su entorno de pruebas y los mecanismos oficiales de autenticación de eventos.

La elección empresarial no determina la arquitectura de integración.

---

## DEC-PA-31. Identidades compartidas entre organizaciones

**Responsables:** Carlos Mendoza y Sebastián Duarte.  
**Estado:** Aprobado para EXT-03.

### Pregunta que debería formular el analista

¿Los usuarios tendrán una cuenta por organización o una identidad compartida? ¿Qué ocurrirá con los datos cuando una empresa abandone la plataforma?

### Respuesta del cliente

> Si Felipe utiliza tres clubes diferentes, no debería necesitar tres contraseñas.
>
> Pero los administradores de un club no deberían conocer qué hace Felipe en los otros clubes.

### Decisión comercial definitiva

| ID | Condición |
|---|---|
| DEC-31.1 | Una persona podrá utilizar una identidad global en varias organizaciones. |
| DEC-31.2 | Los correos de autenticación serán únicos globalmente. |
| DEC-31.3 | Los roles y autorizaciones comerciales se interpretarán dentro de cada organización. |
| DEC-31.4 | Una persona podrá trabajar para dos organizaciones mediante asignaciones independientes. |
| DEC-31.5 | Las reservas, pagos, promociones y reportes tendrán un contexto empresarial inequívoco. |
| DEC-31.6 | La retirada de permisos en una organización no deberá eliminar los correspondientes a otra. |
| DEC-31.7 | Un administrador de plataforma no adquiere acceso comercial automático a todas las organizaciones. |
| DEC-31.8 | El cierre de una organización requerirá un procedimiento de exportación y finalización de sus operaciones. |
| DEC-31.9 | Se ofrecerá un periodo de treinta días para solicitar exportaciones después de finalizar el servicio contratado. |
| DEC-31.10 | El acceso posterior al cierre será limitado a consulta autorizada de información necesaria. |
| DEC-31.11 | La conservación y eliminación posterior deberá respetar obligaciones aplicables y el contrato empresarial. |

### Ejemplo

Kevin trabaja para:

- ORG-01: operador en Arena Atalaya.
- ORG-02: administrador de operaciones en Deportivo Central.

La retirada de su responsabilidad en ORG-02 no deberá impedirle trabajar en ORG-01.

### Razón de negocio

Reducir cuentas duplicadas y conservar una experiencia de autenticación común sin mezclar responsabilidades ni datos comerciales.

### Impacto documental

- EXT-03.
- EXT3-R01 a EXT3-R15.
- HU-EXT03-01 a HU-EXT03-04.
- EXT3-CP01 a EXT3-CP08.
- ENT-01 a ENT-05.
- SEG-46 a SEG-52.
- DEC-PA-16 y DEC-PA-19.

---

# 8. Simulación de reunión de levantamiento de requerimientos

**Identificador:** MEET-AC-001.  
**Duración simulada:** 75 minutos.  
**Modalidad:** reunión presencial.  
**Lugar:** oficina administrativa de Arena Atalaya, Cúcuta.  
**Objetivo:** validar decisiones, descubrir excepciones y detectar nuevos requerimientos.

La siguiente conversación representa una sesión de levantamiento entre el desarrollador, que desempeña el rol de analista, y los representantes de la empresa.

Contiene 30 preguntas principales.

Las respuestas espontáneas pueden ser incompletas o contradictorias. El analista deberá obtener una decisión verificable antes de cerrar cada asunto.

---

## REU-01. Duración de las reservas

**Analista:**

¿El cliente puede elegir cualquier duración o ustedes comercializan bloques determinados?

**Laura:**

Vendemos una hora, una hora y media o dos horas. Media hora no nos interesa porque mover a los equipos toma tiempo.

**Analista:**

¿Una reserva de 18:15 a 19:15 sería válida?

**Laura:**

No. Prefiero que comiencen en horas enteras o medias horas.

**Acuerdo:** DEC-PA-01.

---

## REU-02. Preparación entre servicios

**Analista:**

Si un grupo termina a las 19:00, ¿otro puede comenzar exactamente a las 19:00?

**Laura:**

Sí, aunque algunas veces limpiamos las canchas de pádel durante diez minutos.

**Analista:**

¿Esos diez minutos ocurren siempre o alguien debe decidir cuándo son necesarios?

**Laura:**

No ocurren siempre. Cuando sea necesario, nosotros deberíamos poder bloquear ese tiempo.

**Hallazgo:** INC-01.

**Acuerdo:** no establecer preparación obligatoria; registrar restricciones extraordinarias cuando sean necesarias.

---

## REU-03. Clientes sin cuenta

**Analista:**

¿Todos los titulares de reservas deben registrarse y verificar su correo?

**Carlos:**

No. Aproximadamente el 30% de nuestros clientes llega directamente a recepción. Si los obligamos a crear una cuenta, seguramente muchos se irán.

**Analista:**

Entonces, ¿qué información mínima necesita la empresa?

**Carlos:**

Nombre y teléfono. El operador registra la reserva por ellos.

**Acuerdo:** DEC-PA-02.

---

## REU-04. Reservas de equipos habituales

**Analista:**

¿Necesitan contratar un horario recurrente durante varios meses?

**Carlos:**

Sí nos gustaría. Hay doce equipos que juegan semanalmente, pero aún no sabemos cómo cobrarles.

**Analista:**

Sin una política de pago y cancelación recurrente, ¿aceptan que inicialmente cada servicio se contrate por separado?

**Carlos:**

Sí. Dejemos la recurrencia para después.

**Acuerdo:** DEC-PA-03 y DEC-PA-08.

---

## REU-05. Condiciones climáticas

**Analista:**

Si está lloviendo y el cliente cancela veinte minutos antes, ¿qué porcentaje se devuelve?

**Laura:**

Depende. Si la cancha está bien, no deberíamos devolverle. Si está inundada, sí.

**Carlos:**

Aunque a algunos clientes conocidos les hacemos excepciones.

**Analista:**

¿Podemos establecer que la excepción dependa de una declaración operativa y no de que el empleado conozca al cliente?

**Carlos:**

Sí. Eso es más fácil de controlar.

**Hallazgo:** INC-02.

**Acuerdo:** DEC-PA-04.

---

## REU-06. Personas diferentes al titular

**Analista:**

¿Qué ocurre si Felipe reserva una cancha y envía a otra persona a utilizarla?

**Carlos:**

Eso está bien, siempre que alguien responda por el equipo.

**Analista:**

¿La otra persona podrá cancelar la reserva y solicitar el dinero?

**Carlos:**

No. El responsable comercial debe seguir siendo Felipe.

**Acuerdo:** DEC-PA-05.

---

## REU-07. Acaparamiento de horarios

**Analista:**

¿Cuántos horarios puede retener simultáneamente un cliente sin haber completado el anticipo?

**Carlos:**

Dos.

**Analista:**

¿Y cuántas reservas confirmadas puede mantener para fechas futuras?

**Carlos:**

Cinco. Aunque los clientes que vienen siempre deberían tener más.

**Analista:**

¿Podemos limitar esa excepción a diez confirmadas, autorizadas por un administrador y con sus anticipos completos?

**Carlos:**

Sí, pero no les permitamos mantener más de dos pendientes.

**Hallazgo:** INC-03.

**Acuerdo:** DEC-PA-06.

---

## REU-08. Corrección de pagos

**Analista:**

¿Qué ocurre si un operador registra $80.000 cuando realmente recibió $30.000?

**Miguel:**

Que lo corrija. Si acaba de hacerlo, podría borrar el pago.

**Analista:**

¿Y si ese pago ya provocó una confirmación o apareció en el reporte de caja?

**Miguel:**

Entonces necesitamos saber que inicialmente se registraron $80.000 y después se corrigió el error.

**Analista:**

¿Aprueba conservar ambas evidencias y exigir una revisión financiera independiente?

**Miguel:**

Sí.

**Hallazgo:** INC-04.

**Acuerdo:** DEC-PA-07.

---

## REU-09. Contrataciones nocturnas

**Analista:**

¿Una reserva puede comenzar a las 23:30 y terminar a las 00:30?

**Laura:**

Por ahora no. Cuando trabajamos después de medianoche debemos pagar horas adicionales y organizar seguridad.

**Analista:**

¿Los mantenimientos sí pueden durar toda la noche?

**Laura:**

Sí. Eso no es un servicio comercial.

**Acuerdo:** DEC-PA-09.

---

## REU-10. Cancelaciones posteriores a cambios

**Analista:**

Si una persona reprograma para una fecha lejana y cancela después, ¿debemos aplicar únicamente la nueva fecha?

**Miguel:**

No. Podría utilizar el cambio para recuperar un anticipo que iba a perder.

**Laura:**

Pero cuando nosotros causamos el cambio, no deberíamos penalizarla.

**Analista:**

Entonces necesitamos distinguir reprogramaciones ordinarias y empresariales.

**Miguel:**

Correcto.

**Hallazgo:** INC-05.

**Acuerdo:** DEC-PA-10.

---

## REU-11. Comprobante presentado a tiempo

**Analista:**

Un cliente paga a las 10:12, presenta el comprobante a las 10:14 y la retención vence a las 10:15. Ustedes revisan la evidencia a las 10:18. ¿Qué debemos hacer?

**Miguel:**

Si realmente pagó, me gustaría confirmarlo.

**Analista:**

¿Qué ocurre si otro cliente reservó a las 10:16?

**Miguel:**

No podemos quitarle el horario al segundo.

**Analista:**

¿Acepta reconocer el dinero sin reactivar la reserva expirada?

**Miguel:**

Sí. Gestionaremos la devolución.

**Hallazgo:** INC-06.

**Acuerdo:** DEC-PA-11.

---

## REU-12. Dinero guardado para otra reserva

**Analista:**

¿Los clientes podrán dejar dinero como saldo para una contratación posterior?

**Miguel:**

Eso lo hacemos informalmente, pero es difícil controlarlo.

**Analista:**

¿Quieren administrar una billetera interna o mantener pagos independientes?

**Miguel:**

Pagos independientes. La billetera puede esperar.

**Acuerdo:** DEC-PA-12.

---

## REU-13. Reversiones financieras

**Analista:**

¿Qué sucede si una transferencia de $30.000 fue aprobada y posteriormente se revierten $20.000?

**Miguel:**

El pago original no debe desaparecer, pero tampoco podemos decir que todavía tenemos los $30.000.

**Analista:**

¿Y si la reserva quedó confirmada con ese dinero?

**Miguel:**

Debe quedar señalada para que la revisemos. No podemos dejar jugar al equipo sin regularizar el saldo.

**Acuerdo:** DEC-PA-13.

---

## REU-14. Crédito para empresas

**Analista:**

¿Una empresa puede reservar varios horarios y pagar al finalizar el mes?

**Carlos:**

Tenemos una que lo hace, pero no contamos con un procedimiento formal.

**Analista:**

¿Acepta que no exista crédito empresarial durante la primera versión?

**Carlos:**

Sí. Los anticipos serán obligatorios para todos.

**Acuerdo:** DEC-PA-14.

---

## REU-15. Cambios en reportes históricos

**Analista:**

Si un reporte publicado en febrero cambia porque apareció una transferencia de enero, ¿qué versión debemos conservar?

**Miguel:**

Las dos. Necesito explicar por qué una cifra cambió.

**Analista:**

¿Debemos mostrar el momento de generación y la diferencia?

**Miguel:**

Sí. Especialmente en los reportes que presentamos a gerencia.

**Acuerdo:** DEC-PA-15.

---

## REU-16. Responsabilidades múltiples

**Analista:**

¿Laura puede administrar operaciones y atender recepción con la misma cuenta?

**Carlos:**

Sí. No quiero dos cuentas para la misma persona.

**Sebastián:**

Pero las autorizaciones deben distinguir las funciones y las sedes.

**Analista:**

¿Una misma persona podrá aprobar y ejecutar la misma devolución?

**Carlos:**

Si estamos cortos de personal, me gustaría.

**Miguel:**

Eso nos dejaría sin una comprobación independiente.

**Analista:**

¿La empresa acepta exigir dos personas diferentes?

**Carlos:**

Sí. Mantengamos ese control.

**Hallazgo:** INC-07.

**Acuerdo:** DEC-PA-16.

---

## REU-17. Segundo factor de autenticación

**Analista:**

¿Qué cuentas necesitan autenticación multifactor?

**Sebastián:**

Todas las cuentas de empleados. No quiero que una contraseña robada permita modificar tarifas o aprobar devoluciones.

**Analista:**

¿Los clientes ordinarios también?

**Sebastián:**

No inicialmente. Para ellos queremos mantener un ingreso sencillo.

**Acuerdo:** DEC-PA-17.

---

## REU-18. Sesiones simultáneas

**Analista:**

¿Cuántos dispositivos puede utilizar una persona al mismo tiempo?

**Sebastián:**

Cinco para clientes y tres para empleados.

**Analista:**

Si un cliente inicia una sexta sesión, ¿cerramos automáticamente la más antigua?

**Sebastián:**

Prefiero que le informemos que alcanzó el límite, después de comprobar que realmente es él. Que pueda cerrar una de las otras.

**Acuerdo:** DEC-PA-18.

---

## REU-19. Eliminación de cuentas

**Analista:**

Si un cliente solicita eliminar su cuenta, ¿debemos eliminar también sus reservas y pagos?

**Carlos:**

No. Perderíamos las estadísticas de ventas.

**Sebastián:**

Pero no debemos conservar todos sus datos personales si ya no son necesarios.

**Analista:**

¿Aceptan conservar la historia económica y anonimizar lo que corresponda?

**Ambos:**

Sí.

**Acuerdo:** DEC-PA-19 y DEC-PA-28.

---

## REU-20. Reutilización de credenciales

**Analista:**

¿Qué prefieren si una renovación de sesión funciona, pero el usuario pierde la respuesta? ¿Permitir durante unos segundos el refresh anterior o exigirle iniciar sesión otra vez?

**Sebastián:**

Prefiero exigirle ingresar nuevamente.

**Analista:**

Eso puede ocasionar cierres de sesión cuando dos solicitudes legítimas intentan renovar simultáneamente.

**Sebastián:**

Aceptamos esa consecuencia. No queremos que una credencial consumida siga generando otras.

**Acuerdo:** DEC-PA-20.

---

## REU-21. Descuentos después de reprogramar

**Analista:**

Si un cliente obtuvo un descuento del 20% durante enero y cambia su reserva para febrero, ¿conserva el descuento?

**Carlos:**

No necesariamente. La promoción era de enero.

**Analista:**

¿Y si nosotros causamos el cambio porque la cancha se dañó?

**Carlos:**

En ese caso debemos ofrecerle una alternativa que no le cueste más sin su consentimiento.

**Acuerdo:** DEC-PA-21.

---

## REU-22. Reservas gratuitas y cambios más costosos

**Analista:**

¿Debemos permitir una reserva gratuita? ¿Y bloquear una segunda cancha mientras un cliente completa el anticipo necesario para cambiarse?

**Miguel:**

No quiero ninguna de las dos cosas inicialmente.

**Analista:**

Entonces una reserva ordinaria tendrá precio positivo y una reprogramación no podrá mantener dos horarios comprometidos.

**Miguel:**

Correcto.

**Acuerdo:** DEC-PA-22 y DEC-PA-23.

---

## REU-23. Horarios particulares

**Analista:**

Si Arena Atalaya abre a las 06:00, ¿CAN-01 puede comenzar a operar a las 08:00?

**Laura:**

Sí.

**Analista:**

¿Y podría seguir funcionando después de que cierre toda la sede?

**Laura:**

No. Las restricciones particulares deben quedar dentro del horario general.

**Acuerdo:** DEC-PA-24.

---

## REU-24. Utilización, rentabilidad y fidelización

**Analista:**

¿Ustedes necesitan medir el tiempo real de juego, la utilidad económica y otorgar beneficios automáticos a clientes frecuentes?

**Carlos:**

Quiero saber quién viene más, qué cancha se utiliza más y cuál nos deja más dinero.

**Miguel:**

Todavía no tenemos los costos distribuidos por cancha.

**Laura:**

Tampoco medimos exactamente cuándo empieza y termina cada partido.

**Carlos:**

Entonces primero midamos servicios prestados, ingresos y frecuencia. Después estudiamos los descuentos.

**Analista:**

¿La clasificación de clientes no producirá beneficios automáticos?

**Carlos:**

Correcto, aunque quisiera evaluar un descuento del 10% más adelante.

**Hallazgo:** INC-08.

**Acuerdo:** DEC-PA-25, DEC-PA-26 y DEC-PA-27.

---

## REU-25. Extensiones futuras

**Analista:**

Si posteriormente desarrollamos la lista de espera, pagos externos y plataforma multempresa, ¿qué principios comerciales debemos respetar?

**Laura:**

En la lista de espera, el primero compatible con el horario liberado debe tener prioridad.

**Miguel:**

Para pagos externos queremos probar Wompi, sin recargos adicionales al cliente.

**Carlos:**

Y una persona debería poder utilizar su misma cuenta en diferentes clubes.

**Sebastián:**

Siempre que cada club conserve sus propios datos y autorizaciones.

**Acuerdo:** DEC-PA-29, DEC-PA-30 y DEC-PA-31.

---

# Descubrimiento de cinco requerimientos nuevos

---

## REU-26. Diferencias al finalizar el turno de recepción

**Analista:**

¿Cómo comprueban actualmente cuánto dinero en efectivo recibió cada operador durante su jornada?

**Miguel:**

Tenemos una libreta. Al final del turno, el empleado dice cuánto dinero tiene y lo comparamos con las reservas.

**Analista:**

¿Qué ocurre si el sistema registra $600.000 y el operador entrega $580.000?

**Miguel:**

Necesitamos identificar los $20.000 faltantes y dejar una explicación.

**Analista:**

¿Se pueden modificar los pagos originales para hacer coincidir el efectivo?

**Miguel:**

No. La diferencia debe quedar registrada.

### Requerimiento descubierto

**NR-01 — Cierre y conciliación de caja por turno.**

---

## REU-27. Evidencia entregada al cliente

**Analista:**

¿Qué evidencia recibe una persona después de pagar un anticipo en efectivo?

**Laura:**

Normalmente le mandamos una foto por WhatsApp o le escribimos un recibo.

**Analista:**

¿Quieren que pueda consultar un comprobante emitido por ArenaControl?

**Miguel:**

Sí. Que diga cuánto pagó, qué reserva tiene y cuánto le falta.

**Analista:**

¿Ese documento será una factura fiscal?

**Miguel:**

No. Solamente una constancia informativa del pago registrado.

### Requerimiento descubierto

**NR-02 — Constancia descargable de pago efectivo.**

---

## REU-28. Preferencias de instalaciones

**Analista:**

¿Los clientes suelen buscar una cancha específica o comparan todas las instalaciones cada vez que ingresan?

**Laura:**

Muchos siempre juegan en la misma. Felipe, por ejemplo, casi siempre solicita La Bombonera.

**Analista:**

¿Les resultaría útil que pudieran guardar sus canchas favoritas?

**Laura:**

Sí. No queremos que eso les dé prioridad para reservar. Solo que encuentren más rápido las instalaciones.

### Requerimiento descubierto

**NR-03 — Catálogo personal de canchas favoritas.**

---

## REU-29. Reclamos por servicios prestados

**Analista:**

Si un cliente utiliza la cancha, pero encuentra que la iluminación no funciona correctamente, ¿dónde registra su inconformidad?

**Carlos:**

Nos escribe por WhatsApp. El problema es que algunas quejas quedan olvidadas.

**Analista:**

¿Quieren poder relacionar una queja con una reserva y saber quién debe responder?

**Carlos:**

Sí. Al menos que alguien la revise durante las siguientes 48 horas.

**Analista:**

¿Registrar una queja implica automáticamente devolver dinero?

**Carlos:**

No. Debemos evaluar cada caso.

### Requerimiento descubierto

**NR-04 — Gestión de reclamos asociados a servicios.**

---

## REU-30. Demanda que no logra convertirse en reservas

**Analista:**

Los reportes muestran cuántas reservas consiguieron vender. ¿Saben cuántos clientes intentaron contratar un horario que estaba ocupado?

**Carlos:**

No. Los viernes creemos que perdemos muchas ventas, pero no tenemos cifras.

**Analista:**

¿Quieren identificar qué instalaciones concentran más intentos válidos rechazados por falta de disponibilidad?

**Carlos:**

Sí. Eso podría ayudarnos a decidir si necesitamos otra cancha.

**Analista:**

¿Un cliente que reintenta veinte veces debería contabilizarse como veinte oportunidades de venta?

**Carlos:**

No. Quiero una estimación que no se infle por reintentos.

### Requerimiento descubierto

**NR-05 — Reporte de demanda insatisfecha.**

---

# 9. Formalización de los cinco requerimientos nuevos

Los siguientes requerimientos no estaban definidos como funcionalidades independientes en la especificación original.

Su incorporación representa una ampliación del alcance y deberá evaluarse mediante solicitudes de cambio.

---

## NR-01. Cierre y conciliación de caja por turno

**Solicitud de cambio:** CR-011.  
**Solicitante:** Miguel Contreras.  
**Prioridad:** alta.  
**Estado:** aprobado para la versión inicial ampliada.  
**Sprint sugerido:** SP-04.

### HU-41. Conciliación de caja

Como analista financiero, quiero conocer el efectivo recibido y entregado durante cada turno para identificar diferencias de caja y determinar quién debe responder por ellas.

### Requerimientos

| ID | Condición |
|---|---|
| NR01-R01 | Cada turno de caja deberá identificar sede, operador, apertura y cierre. |
| NR01-R02 | Se identificará el efectivo inicial disponible. |
| NR01-R03 | Los pagos en efectivo reconocidos durante el turno deberán poder conciliarse. |
| NR01-R04 | Las salidas efectivas de dinero deberán distinguirse de las devoluciones mediante transferencia. |
| NR01-R05 | El operador deberá declarar el importe contado al cierre. |
| NR01-R06 | Se calculará la diferencia entre efectivo esperado y declarado. |
| NR01-R07 | Cualquier diferencia distinta de cero requerirá explicación. |
| NR01-R08 | Las diferencias iguales o superiores a $20.000 en valor absoluto requerirán revisión financiera antes de aceptar el cierre. |
| NR01-R09 | No se modificarán pagos históricos para hacer coincidir la caja. |
| NR01-R10 | Un turno aceptado conservará su evidencia y no podrá reabrirse silenciosamente. |

### Ejemplo de negocio

| Concepto | Importe |
|---|---:|
| Efectivo inicial | $100.000 |
| Pagos en efectivo | $850.000 |
| Devoluciones ejecutadas en efectivo | $50.000 |
| Efectivo esperado | $900.000 |
| Efectivo declarado | $875.000 |
| Diferencia | -$25.000 |

La diferencia requerirá explicación y revisión financiera.

### Criterios de aceptación

**CA-NR01-01**

Dado un turno con $100.000 iniciales y $850.000 en pagos efectivos, cuando se registren $50.000 en salidas de efectivo, entonces el importe esperado será $900.000.

**CA-NR01-02**

Dado un efectivo esperado de $900.000, cuando el operador declare $875.000, entonces se identificará una diferencia negativa de $25.000.

**CA-NR01-03**

Dado un turno con diferencia negativa de $25.000, cuando el operador solicite su cierre definitivo, entonces deberá quedar pendiente de revisión financiera.

**CA-NR01-04**

Dado un pago mediante transferencia bancaria por $100.000, cuando se calcule la caja física, entonces ese importe no incrementará el efectivo esperado.

**CA-NR01-05**

Dado un turno aceptado, cuando un operador intente modificarlo directamente, entonces la modificación deberá rechazarse.

### Casos de error

- ERR-NR01-01: cerrar una caja con diferencia no explicada.
- ERR-NR01-02: utilizar un movimiento financiero de otra sede.
- ERR-NR01-03: reconocer dos veces un pago dentro de la misma conciliación.

### Impacto

- HU-25, HU-28, HU-36 y HU-39.
- ENT-20 y ENT-26.
- EP-50 y EP-68.
- REP-02 y REP-10.
- Se requieren nuevos contratos de apertura, cierre y revisión de caja.

---

## NR-02. Constancia descargable de pago efectivo

**Solicitud de cambio:** CR-012.  
**Solicitante:** Miguel Contreras.  
**Prioridad:** media.  
**Estado:** aprobado para una versión posterior a la entrega inicial.  
**Sprint sugerido:** backlog posterior a SP-05.

### HU-42. Constancia informativa de pago

Como cliente titular, quiero descargar una constancia de un pago reconocido para verificar cuánto dinero entregué y a qué contratación corresponde.

### Requerimientos

| ID | Condición |
|---|---|
| NR02-R01 | Solamente podrán emitirse constancias de pagos efectivamente reconocidos. |
| NR02-R02 | La constancia identificará la empresa, referencia de pago, reserva, importe, medio y fecha efectiva. |
| NR02-R03 | Deberá indicar expresamente que no constituye una factura fiscal. |
| NR02-R04 | Los comprobantes pendientes o rechazados no producirán constancias de dinero recibido. |
| NR02-R05 | Solo podrán descargarla el titular autorizado o personal con permisos suficientes. |
| NR02-R06 | El documento deberá conservar información histórica del movimiento. |
| NR02-R07 | Una corrección o reversión posterior deberá identificarse cuando afecte la validez de la constancia. |
| NR02-R08 | El formato comercial solicitado será PDF. |

### Ejemplo

Constancia AC-REC-000145.

- Reserva: RES-001.
- Pago: PAY-001.
- Fecha: 4 de enero de 2027.
- Importe: $20.000.
- Medio: transferencia bancaria.
- Saldo al momento del reconocimiento: $45.000.

Si posteriormente se recibe otro pago, la constancia anterior no deberá modificar silenciosamente su saldo histórico.

### Criterios de aceptación

**CA-NR02-01**

Dado un pago reconocido por $20.000, cuando el titular solicite su constancia, entonces deberá obtener un documento que identifique ese movimiento.

**CA-NR02-02**

Dado un comprobante pendiente por $30.000, cuando se solicite una constancia de pago efectivo, entonces deberá rechazarse.

**CA-NR02-03**

Dado un pago perteneciente a Camila, cuando Felipe solicite su documento, entonces deberá rechazarse el acceso.

**CA-NR02-04**

Dada una constancia emitida antes de un pago adicional, cuando se consulte posteriormente, entonces deberá conservar su contexto histórico.

**CA-NR02-05**

Dado un pago revertido, cuando se consulte su evidencia, entonces la reversión deberá resultar identificable.

### Casos de error

- ERR-NR02-01: emitir constancia sobre un comprobante rechazado.
- ERR-NR02-02: descargar constancia perteneciente a otro cliente.

### Impacto

- HU-28.
- ENT-20 y ENT-21.
- EP-49, EP-53 y EP-54.
- SEG-46 a SEG-48.
- Se requiere un endpoint específico de descarga.

---

## NR-03. Canchas favoritas

**Solicitud de cambio:** CR-013.  
**Solicitante:** Laura Ramírez.  
**Prioridad:** baja.  
**Estado:** aprobado para una versión posterior.  
**Sprint sugerido:** backlog posterior a SP-05.

### HU-43. Administración de instalaciones favoritas

Como cliente autenticado, quiero guardar las canchas que utilizo frecuentemente para encontrarlas sin buscar nuevamente en todo el catálogo.

### Requerimientos

| ID | Condición |
|---|---|
| NR03-R01 | Cada cliente podrá guardar hasta veinte canchas favoritas. |
| NR03-R02 | No se permitirán favoritos equivalentes duplicados. |
| NR03-R03 | El cliente podrá agregar y retirar favoritos propios. |
| NR03-R04 | La condición de favorito no otorga prioridad comercial. |
| NR03-R05 | Una cancha desactivada podrá conservarse históricamente como favorita, pero deberá identificarse como no contratable. |
| NR03-R06 | Los favoritos no consumirán cupos de reservas pendientes ni confirmadas. |
| NR03-R07 | Los listados deberán respetar la privacidad del titular. |

### Ejemplo

Felipe marca CAN-01, CAN-03 y CAN-08 como favoritas.

Si CAN-01 está ocupada, Felipe deberá recibir exactamente las mismas restricciones que cualquier otro cliente.

### Criterios de aceptación

**CA-NR03-01**

Dado un cliente sin favoritos, cuando agregue CAN-01, entonces aparecerá en su catálogo personal.

**CA-NR03-02**

Dado CAN-01 previamente guardada, cuando el cliente repita la operación, entonces no se generará una segunda relación equivalente.

**CA-NR03-03**

Dado un cliente con veinte favoritos, cuando intente añadir otro, entonces la operación deberá rechazarse.

**CA-NR03-04**

Dada una cancha favorita desactivada, cuando el cliente consulte su listado, entonces deberá identificarse como no contratable.

**CA-NR03-05**

Dada una cancha favorita ocupada, cuando el cliente intente reservarla, entonces se aplicarán las mismas restricciones comerciales ordinarias.

### Casos de error

- ERR-NR03-01: agregar una instalación inexistente.
- ERR-NR03-02: modificar el listado de otro cliente.

### Impacto

- HU-08 y HU-09.
- ENT-01 y ENT-10.
- EP-23 y EP-24.
- Requiere contratos adicionales de consulta y administración de favoritos.

---

## NR-04. Gestión de reclamos asociados a servicios

**Solicitud de cambio:** CR-014.  
**Solicitante:** Carlos Mendoza.  
**Prioridad:** media.  
**Estado:** aprobado para una versión posterior.  
**Sprint sugerido:** backlog posterior a SP-05.

### HU-44. Registro y resolución de reclamos

Como cliente titular, quiero registrar una inconformidad relacionada con un servicio deportivo para recibir una respuesta formal de la empresa.

### Requerimientos

| ID | Condición |
|---|---|
| NR04-R01 | El reclamo deberá relacionarse con una reserva propia identificable. |
| NR04-R02 | Podrá presentarse hasta siete días calendario después de la prestación o resultado definitivo del servicio. |
| NR04-R03 | Las categorías iniciales serán infraestructura, atención, condiciones comerciales y otros. |
| NR04-R04 | El cliente deberá proporcionar una descripción entre 20 y 2.000 caracteres. |
| NR04-R05 | La empresa dispondrá de un objetivo interno de 48 horas para efectuar la primera revisión. |
| NR04-R06 | Se identificarán los reclamos abiertos, en revisión, resueltos y cerrados. |
| NR04-R07 | Los operadores podrán responder dentro de su alcance autorizado. |
| NR04-R08 | Una resolución financiera deberá utilizar los procedimientos ordinarios de devolución o corrección. |
| NR04-R09 | Crear un reclamo no generará automáticamente una devolución. |
| NR04-R10 | El titular podrá consultar el historial de respuestas de su reclamo. |

### Ejemplo

Elena utiliza CAN-08 el 10 de enero.

Informa el 12 de enero que parte de la iluminación no funcionaba.

Reserva: RES-008.

Valor: $75.000.

El reclamo deberá quedar disponible para revisión administrativa.

No se generará automáticamente una restitución de $75.000.

### Criterios de aceptación

**CA-NR04-01**

Dada una reserva finalizada hace dos días, cuando su titular presente un reclamo válido, entonces quedará registrado como abierto.

**CA-NR04-02**

Dada una reserva finalizada hace ocho días, cuando se presente una solicitud ordinaria, entonces se rechazará por encontrarse fuera de la ventana autorizada.

**CA-NR04-03**

Dado un reclamo abierto, cuando transcurran más de 48 horas sin revisión, entonces deberá identificarse el incumplimiento del objetivo de atención.

**CA-NR04-04**

Dado un reclamo sobre una reserva ajena, cuando otro cliente intente consultarlo, entonces se rechazará el acceso.

**CA-NR04-05**

Dado un reclamo que solicita $50.000 de compensación, cuando sea registrado, entonces no deberá generarse automáticamente una devolución efectiva.

### Casos de error

- ERR-NR04-01: registrar un reclamo sobre una reserva ajena.
- ERR-NR04-02: cerrar un reclamo mediante una respuesta no autorizada.

### Impacto

- HU-18, HU-21, HU-29, HU-33 y HU-39.
- ENT-16 y ENT-26.
- EP-42, EP-56 y EP-63.
- Nuevos contratos de registro, consulta y resolución.

---

## NR-05. Reporte de demanda insatisfecha

**Solicitud de cambio:** CR-015.  
**Solicitante:** Carlos Mendoza.  
**Prioridad:** media-alta.  
**Estado:** aprobado para la versión inicial ampliada.  
**Sprint sugerido:** SP-05.

### HU-45. Análisis de demanda no atendida

Como gerente, quiero identificar intentos válidos de contratación rechazados por falta de disponibilidad para evaluar posibles ampliaciones de capacidad.

### Requerimientos

| ID | Condición |
|---|---|
| NR05-R01 | Se contabilizarán solicitudes de contratación válidas rechazadas por falta de disponibilidad. |
| NR05-R02 | No se contabilizarán consultas informativas de catálogo o disponibilidad como intentos efectivos de contratación. |
| NR05-R03 | Se excluirán errores de autenticación, validación, precio y abuso de frecuencia. |
| NR05-R04 | Los reintentos de una misma operación no generarán múltiples oportunidades estadísticas. |
| NR05-R05 | Las solicitudes equivalentes del mismo titular para el mismo intervalo dentro de treinta minutos se contabilizarán como una sola oportunidad estimada. |
| NR05-R06 | El reporte permitirá agrupar por sede, cancha, deporte, día y franja. |
| NR05-R07 | Podrá mostrar el precio aceptado asociado a las oportunidades identificadas. |
| NR05-R08 | El importe se presentará como demanda potencial, no como ingreso perdido comprobado. |
| NR05-R09 | La retención inicial de estos registros analíticos será de 180 días, salvo modificación aprobada. |
| NR05-R10 | Los reportes no deberán mostrar datos personales innecesarios. |
| NR05-R11 | El mecanismo de registro no deberá debilitar la protección contra abuso de la API. |

### Ejemplo

Durante un viernes se presentan solicitudes rechazadas para CAN-01, de 19:00 a 20:00.

| Cliente | Solicitudes | Precio aceptado |
|---|---:|---:|
| Felipe | 10 | $85.000 |
| Camila | 1 | $85.000 |
| Santiago | 3 | $85.000 |

Todas ocurren dentro de la misma ventana de treinta minutos.

Resultado esperado:

- Solicitudes HTTP rechazadas: 14.
- Oportunidades de demanda estimadas: 3.
- Valor potencial solicitado: $255.000.

La empresa no podrá afirmar que perdió efectivamente $255.000, puesto que una sola cancha no podía prestar simultáneamente tres servicios sobre el mismo horario.

### Criterios de aceptación

**CA-NR05-01**

Dada una cancha ocupada, cuando un cliente habilitado presente una contratación comercialmente válida para el mismo intervalo, entonces se identificará una oportunidad de demanda insatisfecha.

**CA-NR05-02**

Dada una solicitud rechazada por precio manipulado, cuando se genere el reporte, entonces no deberá contabilizarse.

**CA-NR05-03**

Dadas veinte solicitudes equivalentes de un mismo cliente dentro de treinta minutos, cuando se calcule el indicador, entonces representarán una sola oportunidad estimada.

**CA-NR05-04**

Dados tres clientes diferentes con solicitudes válidas sobre un mismo horario ocupado, cuando se genere el reporte, entonces se contabilizarán tres oportunidades.

**CA-NR05-05**

Dado un administrador autorizado únicamente sobre SED-01, cuando consulte el reporte, entonces no deberá obtener demanda privada correspondiente a otras sedes.

### Casos de error

- ERR-NR05-01: contabilizar solicitudes rechazadas por abuso.
- ERR-NR05-02: sumar reintentos como oportunidades independientes.
- ERR-NR05-03: presentar demanda potencial como pérdida económica efectiva.

### Impacto

- HU-13, HU-14, HU-35 y HU-38.
- EP-31, EP-39, EP-40 y EP-67.
- REP-01 y REP-08.
- RNF de rendimiento y protección contra abuso.
- Se requiere un nuevo reporte empresarial.

---

# 10. Backlog revisado

## 10.1. Incorporación de nuevas historias

| ID | Historia | Prioridad | Estado | Sprint |
|---|---|---|---|---|
| HU-41 | Cierre y conciliación de caja | Alta | Aprobada | SP-04 |
| HU-42 | Constancia descargable de pago | Media | Aplazada | Posterior a SP-05 |
| HU-43 | Canchas favoritas | Baja | Aplazada | Posterior a SP-05 |
| HU-44 | Gestión de reclamos | Media | Aplazada | Posterior a SP-05 |
| HU-45 | Demanda insatisfecha | Media-alta | Aprobada | SP-05 |

## 10.2. Reestimación del esfuerzo

La planificación original establecía 300 horas de referencia.

Las decisiones del presente anexo introducen funcionalidades y restricciones adicionales que no estaban completamente contempladas.

| ID | Modificación | Esfuerzo adicional orientativo |
|---|---|---:|
| EST-ANX-01 | Titulares sin cuenta y vinculación posterior | 12–20 h |
| EST-ANX-02 | Roles múltiples y separación de responsabilidades | 10–18 h |
| EST-ANX-03 | Autenticación multifactor de empleados | 16–26 h |
| EST-ANX-04 | Correcciones administrativas y reversiones | 20–35 h |
| EST-ANX-05 | Versionado y reconstrucción de reportes históricos | 12–20 h |
| EST-ANX-06 | Horarios particulares y políticas de reprogramación | 12–20 h |
| EST-ANX-07 | Conciliación de caja | 15–25 h |
| EST-ANX-08 | Reporte de demanda insatisfecha | 10–18 h |
| EST-ANX-09 | Actualización documental y pruebas adicionales | 15–25 h |
| **Total adicional** | | **122–207 h** |

### Nueva planificación orientativa

- Esfuerzo original: 300 horas.
- Esfuerzo adicional: entre 122 y 207 horas.
- Total estimado revisado: entre 422 y 507 horas.

Con una dedicación de 20 horas semanales, el esfuerzo equivaldría aproximadamente a entre 21 y 26 semanas.

La estimación excluye las tres extensiones opcionales y las historias HU-42, HU-43 y HU-44 aplazadas.

Estas cifras son estimaciones de planificación, no mediciones reales ni garantías de duración.

### ANX-PLAN-01

El desarrollador deberá actualizar el alcance de cada sprint y justificar sus propias estimaciones.

No se considerará razonable mantener artificialmente los 60 horas originales por sprint después de aprobar modificaciones sustanciales.

---

# 11. Casos de prueba adicionales derivados del levantamiento

Los siguientes casos complementan los 75 casos de aceptación originales.

Los cinco nuevos requerimientos también deberán evaluarse mediante sus propios criterios de aceptación.

| ID | Escenario | Resultado esperado |
|---|---|---|
| CP-ANX-01 | Cliente con una retención realiza veinte solicitudes simultáneas. | Máximo dos retenciones activas acumuladas. |
| CP-ANX-02 | Reserva de 45 minutos. | Rechazada por duración no autorizada. |
| CP-ANX-03 | Reserva de 90 minutos comenzando a las 18:30. | Aceptable si satisface las demás reglas. |
| CP-ANX-04 | Operador registra titular sin correo electrónico. | Reserva presencial admisible. |
| CP-ANX-05 | Titular sin cuenta intenta autenticarse. | No obtiene una sesión. |
| CP-ANX-06 | Registro nuevo con teléfono de un titular existente. | No adquiere automáticamente sus reservas históricas. |
| CP-ANX-07 | Cancelación por llovizna sin declaración de cierre. | Política ordinaria de cancelación. |
| CP-ANX-08 | Cancelación causada por cierre climático autorizado. | Restitución total de los pagos aplicables. |
| CP-ANX-09 | Asistente designado intenta solicitar devolución. | Rechazada si no es titular ni empleado autorizado. |
| CP-ANX-10 | Operador intenta eliminar pago registrado por error. | Eliminación rechazada. |
| CP-ANX-11 | Corrección financiera solicitada y aprobada por la misma persona. | Operación rechazada. |
| CP-ANX-12 | Reserva atraviesa medianoche. | Rechazada. |
| CP-ANX-13 | Reprogramación ordinaria seguida de cancelación para evitar penalización. | Aplicación del menor porcentaje de restitución. |
| CP-ANX-14 | Reprogramación empresarial y cancelación posterior. | No se aplica indebidamente la penalización por la fecha original. |
| CP-ANX-15 | Comprobante oportuno verificado después de vencer. | Pago reconocido sin reactivar reserva. |
| CP-ANX-16 | Transferencia de saldo entre reservas independientes. | Rechazada. |
| CP-ANX-17 | Reversión de $20.000 sobre un pago de $30.000. | Fondos efectivos restantes: $10.000. |
| CP-ANX-18 | Cliente empresarial solicita confirmación sin anticipo. | Rechazada. |
| CP-ANX-19 | Reconocimiento tardío modifica un reporte publicado. | Versión anterior conservada. |
| CP-ANX-20 | Usuario con roles múltiples solicita recurso de una sede no autorizada. | Acceso rechazado. |
| CP-ANX-21 | Financiero intenta ejecutar una devolución aprobada por él mismo. | Rechazada. |
| CP-ANX-22 | Empleado presenta contraseña válida sin segundo factor. | Sin sesión operativa. |
| CP-ANX-23 | Reutilización de código de recuperación multifactor. | Rechazada. |
| CP-ANX-24 | Dos inicios simultáneos compiten por la última sesión permitida. | Límite conservado. |
| CP-ANX-25 | Cuenta solicita cierre con devolución pendiente. | Sesiones revocadas y obligación financiera preservada. |
| CP-ANX-26 | Usuario reutiliza refresh consumido. | Revocación de la sesión correspondiente. |
| CP-ANX-27 | Reprogramación hacia periodo donde la promoción no aplica. | Nuevo precio calculado sin descuento anterior. |
| CP-ANX-28 | Promoción del 100%. | Rechazada para contratación ordinaria. |
| CP-ANX-29 | Reprogramación con anticipo insuficiente. | Reserva original conservada sin segundo bloqueo. |
| CP-ANX-30 | Horario particular de cancha excede el horario de sede. | Configuración rechazada. |
| CP-ANX-31 | Servicio finalizado de 120 minutos con uso físico estimado de 80. | Indicador inicial reconoce 120 minutos. |
| CP-ANX-32 | Cliente con doce servicios en 90 días. | Clasificación habitual, sin descuento automático. |
| CP-ANX-33 | Anonimización de cliente con 120 reservas históricas. | Indicadores históricos conservados. |
| CP-ANX-34 | Cierre de caja con faltante de $25.000. | Revisión financiera obligatoria. |
| CP-ANX-35 | Veinte reintentos equivalentes por horario ocupado. | Una oportunidad estimada de demanda insatisfecha. |

Estos casos deberán formalizarse con precondiciones, entradas, pasos reproducibles y evidencias observadas.

---

# 12. Conflictos documentales que deberán corregirse

Las ambigüedades intencionales no deben confundirse con contradicciones documentales producidas por modificar una decisión ya establecida.

El desarrollador deberá mantener un registro independiente de estos cambios.

| ID | Documento afectado | Conflicto o actualización requerida |
|---|---|---|
| DOC-CONF-01 | Parte 1 | Incorporar titulares comerciales sin cuenta. |
| DOC-CONF-02 | Parte 1 | Revisar la matriz de permisos para roles múltiples y separación de responsabilidades. |
| DOC-CONF-03 | Parte 2 | Actualizar los criterios de aceptación afectados e incorporar HU-41 a HU-45 al backlog. |
| DOC-CONF-04 | Parte 3 | Formalizar las duraciones de 60, 90 y 120 minutos. |
| DOC-CONF-05 | Parte 3 | Incorporar límites comerciales de retenciones y reservas confirmadas. |
| DOC-CONF-06 | Parte 3 | Actualizar cancelaciones posteriores a reprogramaciones. |
| DOC-CONF-07 | Parte 3 | Incorporar las reversiones y correcciones financieras diferenciadas. |
| DOC-CONF-08 | Parte 4 | Ampliar los flujos de autenticación con segundo factor obligatorio para empleados. |
| DOC-CONF-09 | Parte 4 | Incorporar límites de sesiones simultáneas. |
| DOC-CONF-10 | Parte 5 | Revisar las cardinalidades conceptuales de usuarios, titulares, roles y asignaciones. |
| DOC-CONF-11 | Parte 5 | Actualizar las representaciones de rol único. |
| DOC-CONF-12 | Parte 5 | Completar el procedimiento de activación segura de empleados. |
| DOC-CONF-13 | Parte 5 | Corregir ejemplos donde un mismo financiero aprueba y ejecuta una devolución. |
| DOC-CONF-14 | Parte 5 | Incorporar contratos de correcciones, reversiones y conciliaciones. |
| DOC-CONF-15 | Parte 5 | Completar contratos de horarios particulares y reprogramaciones excepcionales. |
| DOC-CONF-16 | Parte 6 | Incorporar indicadores financieros de reversiones en los escenarios adicionales. |
| DOC-CONF-17 | Parte 6 | Ampliar las pruebas de reconstrucción de reportes históricos. |
| DOC-CONF-18 | Parte 7 | Reestimar los cinco sprints y ampliar las pruebas. |
| DOC-CONF-19 | Parte 8 | Incorporar defensa técnica del segundo factor, los nuevos límites y las decisiones adicionales. |
| DOC-CONF-20 | Rúbrica | Evaluar los requisitos ampliados dentro de las categorías correspondientes sin modificar arbitrariamente los 100 puntos totales. |

---

# 13. Qué debe hacer un analista cuando el cliente es inconsistente

Esta sección establece el procedimiento esperado durante futuras reuniones.

## ANA-PROC-01. Identificar contradicciones

Cuando dos declaraciones produzcan comportamientos incompatibles, deberán registrarse ambas antes de solicitar una decisión.

### Ejemplo

Declaración A:

> Ninguna reserva puede confirmarse después de vencer.

Declaración B:

> Si el cliente pagó antes, podemos confirmarla más tarde.

El analista deberá demostrar qué ocurre cuando otro cliente obtiene el horario después del vencimiento.

No deberá seleccionar silenciosamente la alternativa que resulte más fácil de programar.

## ANA-PROC-02. Convertir expresiones subjetivas en condiciones verificables

| Expresión del cliente | Pregunta que debería formular el analista |
|---|---|
| A veces | ¿En qué circunstancias concretas? |
| Clientes conocidos | ¿Cómo se identifica y autoriza esa clasificación? |
| Rápidamente | ¿Cuántos segundos, minutos u horas? |
| Un monto alto | ¿Desde qué importe? |
| Administrador | ¿Qué rol y qué alcance de autorización? |
| Excepcionalmente | ¿Quién puede autorizarlo y qué evidencia debe conservarse? |
| No debería pasar | ¿Cuál es el resultado esperado si realmente ocurre? |
| Siempre hacemos eso | ¿Existe alguna excepción conocida? |

## ANA-PROC-03. Distinguir necesidad de implementación

Cuando el cliente indique:

> Necesito que el empleado pueda corregir un pago.

La necesidad comercial consiste en representar correctamente el dinero recibido y conservar evidencia.

No implica que deba permitirse modificar cualquier registro directamente.

El mecanismo técnico seguirá siendo responsabilidad del desarrollador.

## ANA-PROC-04. Solicitar ejemplos de límites

Para cada regla cuantificable deberán evaluarse:

- Un valor inferior al límite.
- El límite exacto.
- Un valor superior al límite.
- La ausencia del dato.
- La ejecución simultánea de operaciones relacionadas.

## ANA-PROC-05. Formalizar excepciones

Toda excepción deberá identificar:

1. Condición que permite aplicarla.
2. Actor autorizado.
3. Recurso afectado.
4. Límite temporal.
5. Límite económico.
6. Evidencia requerida.
7. Consecuencia comercial.
8. Relación con las reglas ordinarias.

## ANA-PROC-06. Controlar ampliaciones de alcance

Cuando el cliente formule una nueva necesidad, el analista deberá determinar si corresponde a:

- Una aclaración de un requerimiento existente.
- Una corrección documental.
- Una modificación de alcance.
- Una nueva funcionalidad.
- Una extensión futura.

La clasificación deberá acompañarse de análisis de impacto y reestimación.

---

# 14. Acta de cierre del levantamiento

**Identificador:** ACT-AC-002.

| Campo | Resultado |
|---|---|
| Ambigüedades principales examinadas | 28 |
| Ambigüedades de extensiones examinadas | 3 |
| Ambigüedades con decisión comercial definitiva | 31 |
| Declaraciones inconsistentes identificadas | 8 |
| Nuevos requerimientos descubiertos | 5 |
| Nuevas historias incorporadas al alcance inicial ampliado | 2 |
| Nuevas historias aplazadas | 3 |
| Solicitudes de cambio registradas | 15 |
| Casos adicionales de aceptación identificados | 35 |
| Implementación técnica | Pendiente |
| Actualización del modelo de datos | Pendiente |
| Actualización contractual de endpoints | Pendiente |
| Actualización de estimaciones | Requerida |

La aprobación de este anexo establece las necesidades comerciales.

No implica que los contratos técnicos modificados, la persistencia ni los mecanismos de seguridad se encuentren implementados.

---

# 15. Registro de decisiones

| ID de la ambigüedad | Decisión final | Impacto |
|---|---|---|
| PA-01 | Duraciones de 60, 90 y 120 minutos; inicio cada media hora; sin preparación obligatoria. | Disponibilidad, tarifas, reservas y pruebas temporales. |
| PA-02 | Titulares sin cuenta permitidos para contratación presencial o telefónica. | Identidad comercial, modelo conceptual y EP-40. |
| PA-03 | Reservas recurrentes excluidas de la versión inicial. | Contratación individual y horizonte comercial. |
| PA-04 | Excepción climática únicamente mediante declaración operativa autorizada. | Cancelaciones, cierres, restituciones y reprogramación. |
| PA-05 | Titularidad intransferible; asistente presencial permitido. | Autorización, asistencia y devoluciones. |
| PA-06 | Dos retenciones activas y cinco confirmadas futuras; máximo excepcional de diez confirmadas. | Concurrencia, límites comerciales y control de abuso. |
| PA-07 | Correcciones autorizadas y auditadas; prohibición de eliminar movimientos financieros. | Historial, integridad y nuevos contratos administrativos. |
| PA-08 | Una cancha por reserva; contratación múltiple fuera del alcance. | Modelo de reservas y pagos. |
| PA-09 | No se admiten reservas que atraviesen medianoche. | Horarios, validación temporal y disponibilidad. |
| PA-10 | En reprogramaciones ordinarias se aplica el menor porcentaje de devolución entre fecha original y vigente. | Penalizaciones, historial y cancelaciones. |
| PA-11 | La presentación de comprobante no prolonga la retención. | Expiración, confirmación y pagos tardíos. |
| PA-12 | No se admiten billeteras internas ni transferencia de anticipos entre reservas. | Pagos, saldos y devoluciones. |
| PA-13 | Reversiones financieras diferenciadas, auditables y consideradas en los saldos. | Estados comerciales, incidencias y reportes financieros. |
| PA-14 | Crédito empresarial excluido. | Anticipos y autorización de utilización. |
| PA-15 | Los reportes publicados conservarán versiones y fechas de corte. | Reconstrucción histórica, reportes y auditoría. |
| PA-16 | Roles múltiples compatibles; separación obligatoria de responsabilidades financieras. | Identidad, permisos, JWT y contratos administrativos. |
| PA-17 | Segundo factor obligatorio para empleados. | Login, activación, recuperación y seguridad de sesiones. |
| PA-18 | Máximo cinco sesiones para clientes y tres para empleados. | Autenticación, persistencia y concurrencia. |
| PA-19 | Desactivación, revocación y anonimización compatible con obligaciones pendientes. | Identidades, privacidad e historial comercial. |
| PA-20 | Rotación estricta de refresh tokens sin periodo de gracia. | JWT, sesiones y detección de reutilización. |
| PA-21 | Reevaluación promocional durante reprogramaciones, con excepciones empresariales. | Tarifas, promociones e historial económico. |
| PA-22 | No se admiten reservas ordinarias gratuitas; precio mínimo de $1.000. | Promociones, anticipos y validaciones monetarias. |
| PA-23 | No se bloquea una segunda cancha para completar el anticipo de un cambio. | Reprogramaciones, concurrencia y pagos. |
| PA-24 | Horarios particulares únicamente reducen el horario general de sede. | Configuración temporal, disponibilidad y ocupación. |
| PA-25 | Rentabilidad contable fuera del alcance inicial. | Definición e interpretación de indicadores financieros. |
| PA-26 | Utilización medida mediante duración contratada de servicios finalizados. | Reportes operativos y métricas temporales. |
| PA-27 | Clasificación descriptiva de clientes en ventana móvil de 90 días. | Rankings y análisis comercial. |
| PA-28 | Los indicadores históricos conservan identidades anonimizadas cuando corresponda. | Privacidad, reportes y exportaciones. |
| PA-29 | Lista de espera cronológica por compatibilidad, con oportunidades de diez minutos. | EXT-01, expiración y exclusividad temporal. |
| PA-30 | Wompi como proveedor de referencia en pruebas; comisiones asumidas por la empresa. | EXT-02, idempotencia, pagos y conciliación. |
| PA-31 | Identidad global compartida con autorizaciones independientes por organización. | EXT-03, aislamiento y administración multempresa. |

---

**FIN DE LA PARTE 9 — ANEXO DEL CLIENTE**

**FIN DEL LEVANTAMIENTO COMPLEMENTARIO DE REQUERIMIENTOS DE ARENACONTROL API**
