# Parte 3 de 8
# SRS — Reglas de negocio, casos borde y escenarios críticos

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-003  
**Versión:** 1.0  
**Documentos relacionados:** SRS-AC-001 y SRS-AC-002  
**Estado:** Especificación de políticas comerciales y restricciones del negocio

---

# 1. Convenciones y políticas de interpretación

| ID | Convención |
|---|---|
| CON-01 | Todos los valores monetarios se expresan en pesos colombianos (COP). |
| CON-02 | Las fechas y horas de los ejemplos corresponden a la zona horaria America/Bogota. |
| CON-03 | Los importes monetarios finales se expresarán en pesos enteros. |
| CON-04 | Las operaciones comerciales deberán evaluarse utilizando una referencia temporal confiable del sistema, no la hora proporcionada por el dispositivo del cliente. |
| CON-05 | Los límites numéricos establecidos representan políticas comerciales del cliente ficticio y podrán modificarse mediante un cambio formal de requerimientos. |
| CON-06 | Los ejemplos son independientes entre sí, salvo que se indique expresamente lo contrario. |
| CON-07 | Las reglas que dependan de un punto pendiente de aclaración no deberán interpretarse como una resolución implícita de dicho punto. |
| CON-08 | Los requerimientos establecen resultados observables y restricciones obligatorias, no mecanismos de implementación. |

---

# 2. Reglas de negocio

## 2.1. Identidad, usuarios y autorizaciones

### RN-01. Unicidad de la identidad de usuario

**Referencia:** HU-01.

El correo electrónico será el identificador comercial único de una cuenta.

No podrán existir dos cuentas independientes que utilicen el mismo correo electrónico normalizado. Las diferencias de mayúsculas, minúsculas o espacios exteriores no constituirán identidades distintas.

La desactivación de una cuenta no liberará automáticamente su correo para crear otra identidad independiente.

**Ejemplo:**

Existen tres solicitudes de registro:

- `felipe@example.com`
- `FELIPE@example.com`
- ` felipe@example.com `

Si ninguna cuenta existía previamente, como máximo una de las tres solicitudes podrá crear una cuenta nueva.

**Resultado obligatorio:** una sola identidad registrada.

---

### RN-02. Verificación obligatoria de clientes

**Referencia:** HU-02, HU-03.

Un cliente que no haya verificado su correo electrónico no podrá realizar operaciones comerciales autenticadas.

La existencia de una cuenta registrada no implica que se encuentre habilitada para contratar servicios.

**Ejemplo:**

Se registran 100 clientes:

- 85 verificaron su correo.
- 15 continúan pendientes de verificación.

Suponiendo que todas las demás condiciones se cumplen, únicamente 85 podrán crear reservas.

---

### RN-03. Conservación de identidades históricas

**Referencia:** HU-08, HU-40.

La suspensión o desactivación de una cuenta no deberá eliminar su participación en operaciones históricas.

Los registros comerciales y financieros conservarán la asociación con sus responsables originales.

**Ejemplo:**

Daniela deja de trabajar en Arena Atalaya después de registrar:

- 120 reservas.
- 85 pagos.
- 12 cancelaciones.

Al desactivar su cuenta, los 217 registros deberán conservar la identificación histórica de Daniela.

---

### RN-04. Alcance de autorización por sede

**Referencia:** HU-15, HU-40, PER-G02.

Un empleado con responsabilidades limitadas a determinadas sedes no podrá ejecutar operaciones administrativas sobre otras instalaciones.

La autorización deberá evaluarse sobre el recurso concreto solicitado.

**Ejemplo:**

Daniela tiene autorización únicamente sobre SED-01, que contiene tres canchas.

La empresa posee ocho canchas en total.

Daniela podrá administrar operaciones correspondientes a sus tres canchas autorizadas, pero no a las otras cinco.

La consulta del catálogo público continuará permitida.

---

### RN-05. Separación de responsabilidades

**Referencia:** HU-27, HU-29, PER-38, PER-41.

El registro, la verificación y la aprobación de operaciones deberán respetar las responsabilidades asignadas a cada rol.

Ningún usuario podrá utilizar sus permisos para aprobar sus propios comprobantes de pago o sus propias solicitudes de devolución.

**Ejemplo:**

Daniela registra un comprobante por $70.000 y solicita una devolución por $30.000.

Podrá registrar las dos solicitudes dentro de sus atribuciones, pero no aprobar ninguna de ellas utilizando exclusivamente su rol de operador.

---

## 2.2. Horarios y disponibilidad

### RN-06. Horizonte máximo de contratación

**Referencia:** HU-13, HU-14.

Los clientes podrán contratar servicios hasta 30 días calendario posteriores a la fecha actual del negocio.

El límite se aplica a la fecha en la que comienza el servicio.

**Ejemplo:**

Fecha actual: 10 de enero de 2027.

- Reserva para el 9 de febrero de 2027: dentro del horizonte permitido.
- Reserva para el 10 de febrero de 2027: fuera del horizonte permitido.

Las reservas recurrentes o acuerdos especiales quedan sujetos a PA-03.

---

### RN-07. Anticipación mínima de reservas en línea

**Referencia:** HU-14, HU-15.

Una reserva realizada directamente por un cliente deberá solicitarse con una anticipación mínima de 30 minutos respecto al inicio del servicio.

Los operadores podrán registrar reservas presenciales con menor anticipación, siempre que el servicio todavía no haya comenzado y se cumplan las demás condiciones comerciales.

**Ejemplo:**

Hora actual: 17:00.

| Inicio solicitado | Cliente en línea | Operador autorizado |
|---|---|---|
| 17:15 | No permitido | Permitido |
| 17:29 | No permitido | Permitido |
| 17:30 | Permitido | Permitido |
| 18:00 | Permitido | Permitido |

---

### RN-08. Prohibición de reservas retroactivas

**Referencia:** HU-14, HU-15.

El procedimiento ordinario de contratación no permitirá crear reservas cuyo inicio se encuentre en el pasado.

Las correcciones administrativas de registros omitidos deberán definirse mediante PA-07.

**Ejemplo:**

Hora actual: 18:05.

Se solicita registrar una reserva de 18:00 a 19:00.

La creación ordinaria deberá rechazarse, aunque la cancha no posea reservas registradas.

---

### RN-09. Respeto del horario comercial

**Referencia:** HU-11, HU-13.

La totalidad del intervalo contratado deberá encontrarse dentro de los horarios de funcionamiento autorizados para la instalación.

**Ejemplo:**

CAN-07 opera de 07:00 a 22:00.

| Intervalo solicitado | Resultado |
|---|---|
| 07:00–08:00 | Permitido |
| 06:30–07:30 | Rechazado |
| 21:00–22:00 | Permitido |
| 21:30–22:30 | Rechazado |

Los ejemplos presuponen que las duraciones solicitadas se encuentran autorizadas.

---

### RN-10. Incompatibilidad temporal entre reservas

**Referencia:** HU-13, HU-14.

No podrán existir dos compromisos comerciales incompatibles sobre una misma cancha durante intervalos que coincidan total o parcialmente.

Para determinar el solapamiento temporal, el instante de finalización de un servicio no forma parte de su intervalo de ocupación.

**Ejemplo:**

CAN-01 posee una reserva confirmada de 18:00 a 19:00.

| Nueva solicitud | Solapamiento |
|---|---|
| 17:00–18:00 | No |
| 17:30–18:30 | Sí |
| 18:00–19:00 | Sí |
| 18:15–18:45 | Sí |
| 18:30–19:30 | Sí |
| 19:00–20:00 | No |

La ausencia de solapamiento no garantiza por sí sola la disponibilidad. Podrán existir restricciones adicionales de preparación entre servicios, pendientes de definición mediante PA-01.

---

### RN-11. Independencia de disponibilidad entre canchas

**Referencia:** HU-13.

La ocupación de una cancha no implicará automáticamente la ocupación de las demás instalaciones de la misma sede.

**Ejemplo:**

Arena Atalaya posee tres canchas.

Entre las 19:00 y las 20:00:

- CAN-01: reservada.
- CAN-02: disponible.
- CAN-03: disponible.

La sede mantiene dos instalaciones potencialmente contratables para ese intervalo.

---

### RN-12. Prioridad de restricciones operativas

**Referencia:** HU-12, HU-30, HU-31.

Una cancha no podrá recibir nuevos compromisos comerciales cuando se encuentre desactivada o afectada por un bloqueo operativo incompatible.

Un bloqueo de emergencia podrá afectar compromisos previamente confirmados, pero estos deberán conservarse e identificarse como afectados hasta resolver su situación.

**Ejemplo:**

CAN-06 presenta una avería entre las 16:00 y las 20:00.

Existen dos reservas confirmadas dentro de ese periodo y tres solicitudes nuevas.

El sistema deberá:

- Impedir las tres nuevas contrataciones incompatibles.
- Identificar las dos reservas previamente confirmadas.
- Conservar sus registros y obligaciones económicas.

---

### RN-13. Naturaleza informativa de la disponibilidad

**Referencia:** HU-13, HU-14.

Consultar un horario disponible no constituye una reserva ni otorga prioridad comercial sobre él.

La disponibilidad deberá comprobarse nuevamente al intentar establecer un compromiso.

**Ejemplo:**

A las 10:00, cinco clientes consultan CAN-01 para las 20:00.

A las 10:01, uno obtiene una retención válida.

Los otros cuatro clientes no podrán utilizar la consulta anterior como garantía de contratación.

---

## 2.3. Creación, retención y confirmación de reservas

### RN-14. Identificación única de reservas

**Referencia:** HU-14, HU-15.

Cada reserva deberá poseer una referencia comercial única e inmutable.

Una reprogramación no deberá generar una identidad comercial independiente para la misma contratación.

**Ejemplo:**

La empresa registra 10.000 reservas.

Deberán existir 10.000 referencias comerciales diferentes, aunque dos reservas correspondan al mismo cliente, cancha y precio en fechas distintas.

---

### RN-15. Retención temporal de disponibilidad

**Referencia:** HU-14, HU-17.

Una reserva pendiente podrá retener el intervalo solicitado durante un máximo de 15 minutos desde su creación.

Mientras la retención se encuentre vigente, no podrán establecerse otros compromisos incompatibles.

Consultar la reserva o renovar la sesión del usuario no extenderá su retención.

**Ejemplo:**

Felipe crea una reserva a las 14:00:00.

- A las 14:10:00: la retención continúa vigente.
- A las 14:14:59: todavía no ha vencido.
- A las 14:15:00: la retención pierde vigencia si no fue confirmada.

---

### RN-16. Anticipo mínimo de confirmación

**Referencia:** HU-16, HU-25, HU-27.

Para confirmar una reserva se requerirá haber reconocido pagos efectivos equivalentes, como mínimo, al 30% del precio contratado.

El anticipo mínimo se redondeará hacia arriba al siguiente peso entero cuando el cálculo produzca una fracción.

Un comprobante pendiente de verificación no satisface esta condición.

**Ejemplo:**

| Precio contratado | Anticipo mínimo |
|---|---:|
| $65.000 | $19.500 |
| $90.000 | $27.000 |
| $95.000 | $28.500 |
| $66.667 | $20.001 |

Una reserva de $90.000 con un pago efectivo de $26.999 no podrá confirmarse.

---

### RN-17. Condiciones de confirmación

**Referencia:** HU-16.

Una reserva podrá confirmarse únicamente cuando:

1. Su estado sea pendiente.
2. Su retención continúe vigente.
3. Cumpla el anticipo mínimo.
4. La instalación continúe autorizada comercialmente.
5. No exista una incompatibilidad operativa o comercial.
6. La identidad responsable se encuentre habilitada.

La confirmación podrá producirse como consecuencia del reconocimiento del pago o mediante una acción de un empleado autorizado que compruebe las condiciones exigidas.

El cumplimiento del anticipo no autoriza ignorar las demás restricciones.

**Ejemplo:**

Felipe reserva una cancha por $90.000 a las 14:00.

A las 14:08 se reconocen $30.000 de pago efectivo.

Si las demás condiciones se cumplen, la reserva puede confirmarse.

Si la cancha fue cerrada a las 14:05 por una avería, no podrá confirmarse por el solo hecho de haber recibido los $30.000.

---

### RN-18. Expiración irreversible mediante el procedimiento ordinario

**Referencia:** HU-17.

Una reserva pendiente cuya retención haya vencido no podrá convertirse directamente en confirmada mediante el procedimiento ordinario.

El vencimiento será efectivo aunque exista un retraso en el procesamiento administrativo de su estado.

**Ejemplo:**

Una reserva vence a las 15:15.

A las 15:17 todavía aparece registrada como pendiente debido a un retraso operativo.

El cliente presenta un pago suficiente.

La reserva anterior no deberá confirmarse ignorando su vencimiento.

---

### RN-19. Independencia de la sesión y la reserva

**Referencia:** HU-05, HU-14, HU-17.

La expiración o revocación de credenciales de autenticación no cancelará automáticamente una contratación válida.

Los estados de autenticación y los estados comerciales representan conceptos independientes.

**Ejemplo:**

Felipe posee tres reservas confirmadas por un importe acumulado de $225.000.

Cierra todas sus sesiones.

Las tres reservas y sus obligaciones económicas permanecen vigentes.

---

### RN-20. Reintentos de creación sin duplicidad

**Referencia:** HU-14, GL-35.

Las operaciones repetidas que correspondan a una misma solicitud de creación identificable deberán producir como máximo un compromiso comercial efectivo.

La identificación de una misma operación no permitirá reutilizarla para contratar un recurso diferente.

**Ejemplo:**

Felipe envía una solicitud para CAN-01 por $65.000.

La comunicación falla después de completarse el registro y el cliente realiza cuatro reintentos de la misma operación.

El resultado comercial deberá ser una reserva por $65.000, no cinco reservas por $325.000.

---

## 2.4. Tarifas y promociones

### RN-21. Determinación autorizada del precio

**Referencia:** HU-14, HU-22, HU-24.

El importe definitivo de una contratación deberá responder a las tarifas y promociones autorizadas por la empresa.

Los valores económicos proporcionados por el cliente no podrán sustituir unilateralmente las condiciones comerciales calculadas por el sistema.

**Ejemplo:**

CAN-02 tiene una tarifa aplicable de $90.000.

El cliente intenta contratarla proporcionando un importe de $25.000.

Sin una promoción autorizada que justifique la reducción, no podrá obtener una contratación válida por $25.000.

---

### RN-22. Precedencia entre tarifas

**Referencia:** HU-22.

Para determinar el precio se aplicará el siguiente orden comercial:

1. Tarifa especial por fecha específica.
2. Tarifa especial por día de la semana y franja horaria.
3. Tarifa base de la cancha.

No deberán coexistir condiciones tarifarias del mismo nivel que produzcan precios contradictorios sobre el mismo intervalo, salvo que exista una precedencia explícitamente autorizada.

**Ejemplo:**

CAN-01 posee:

- Tarifa base: $65.000.
- Tarifa de los viernes de 18:00 a 22:00: $85.000.
- Tarifa especial para el 15 de enero de 2027, de 19:00 a 21:00: $100.000.

Para una contratación el 15 de enero de 19:00 a 20:00, la tarifa aplicable será de $100.000.

---

### RN-23. Contrataciones que atraviesan franjas tarifarias

**Referencia:** HU-22, HU-24.

Cuando una duración comercialmente autorizada atraviese diferentes franjas de precios, el importe deberá corresponder proporcionalmente al tiempo transcurrido dentro de cada tarifa.

No se aplicará automáticamente la tarifa inicial a todo el intervalo.

**Ejemplo:**

CAN-01 posee:

- De 06:00 a 18:00: $60.000 por hora.
- De 18:00 a 23:00: $90.000 por hora.

Una contratación autorizada de 17:30 a 18:30 tendrá:

- 30 minutos a la primera tarifa: $30.000.
- 30 minutos a la segunda tarifa: $45.000.

**Total:** $75.000.

Este ejemplo no determina cuáles serán las duraciones permitidas, asunto pendiente de PA-01.

---

### RN-24. Redondeo monetario

**Referencia:** HU-22, HU-23, HU-24.

Los importes comerciales finales deberán redondearse al peso entero más cercano. Las fracciones iguales a medio peso se redondearán hacia arriba.

El cálculo no deberá depender del número de veces que se consulte la misma operación.

El anticipo mínimo constituye una excepción específica y seguirá RN-16.

**Ejemplo:**

Una tarifa de $65.000 recibe un descuento del 12,5%.

- Descuento exacto: $8.125.
- Importe final: $56.875.

Si otra operación genera un total exacto de $56.875,50, el importe final será $56.876.

---

### RN-25. Inmutabilidad del precio contratado

**Referencia:** HU-22, HU-23.

Una modificación posterior de tarifas o promociones no alterará automáticamente el valor de una reserva existente.

Las modificaciones comerciales autorizadas, como las reprogramaciones, deberán conservar evidencia de los importes anteriores y nuevos.

**Ejemplo:**

Felipe contrató CAN-01 por $65.000 el 10 de enero.

El 11 de enero, la tarifa aumenta a $80.000.

Felipe mantiene su importe de $65.000 mientras no se produzca una modificación comercial autorizada.

---

### RN-26. Vigencia informativa de cotizaciones

**Referencia:** HU-24.

Una cotización tendrá una vigencia informativa máxima de cinco minutos.

La cotización no bloqueará disponibilidad ni garantizará irrevocablemente el precio.

Si las condiciones económicas cambian antes de formalizar la contratación, el cliente deberá conocer y aceptar el nuevo importe.

**Ejemplo:**

A las 13:00, Felipe recibe una cotización de $65.000.

A las 13:02, una modificación comercial establece una tarifa de $70.000.

A las 13:03, Felipe intenta contratar utilizando la cotización anterior.

No deberá establecerse silenciosamente un compromiso por $70.000 sin informar y obtener la aceptación correspondiente.

---

### RN-27. No acumulación de promociones

**Referencia:** HU-23.

Una reserva podrá utilizar como máximo una promoción comercial.

Si el cliente resulta elegible para varias promociones, podrá seleccionar una de las autorizadas.

No podrá combinar descuentos sin una modificación formal de esta política.

**Ejemplo:**

Una reserva cuesta $100.000.

Existen dos promociones:

- PROM-01: 10% de descuento.
- PROM-02: 20% de descuento.

Los importes posibles son $90.000 y $80.000 respectivamente.

No será válido un importe de $70.000 obtenido acumulando ambos descuentos.

---

### RN-28. Límites de utilización de promociones

**Referencia:** HU-23.

Las promociones con cantidades limitadas deberán reservar provisionalmente su utilización durante la retención de la reserva.

La utilización se considerará consumida definitivamente cuando la reserva se confirme.

Si la reserva expira o se cancela antes de confirmarse, la utilización podrá liberarse.

Una cancelación posterior a la confirmación no restituirá automáticamente la utilización consumida.

**Ejemplo:**

Una promoción permite 20 utilizaciones.

Actualmente existen:

- 18 utilizaciones confirmadas.
- 1 utilización retenida por una reserva pendiente.

Queda una utilización disponible.

Si dos clientes solicitan simultáneamente esa última utilización, como máximo uno podrá obtenerla.

---

## 2.5. Pagos y obligaciones económicas

### RN-29. Importes positivos de movimientos

**Referencia:** HU-25, HU-26, HU-29.

Los pagos y las devoluciones deberán representar importes monetarios estrictamente positivos.

La naturaleza del movimiento determinará su efecto financiero.

Una devolución no deberá registrarse como un pago negativo ordinario.

**Ejemplo:**

| Operación | Importe | Resultado |
|---|---:|---|
| Pago | $40.000 | Válido |
| Pago | $0 | Inválido |
| Pago | -$40.000 | Inválido |
| Devolución | $20.000 | Potencialmente válida |
| Devolución | -$20.000 | Inválida |

---

### RN-30. Medios de pago autorizados

**Referencia:** HU-25, HU-26.

Inicialmente se admitirán tres medios de pago:

- Efectivo.
- Transferencia bancaria.
- Billetera digital.

Los pagos en efectivo podrán reconocerse mediante un operador autorizado que registre su recepción.

Las transferencias y billeteras digitales requerirán una referencia financiera verificable y la aprobación correspondiente.

**Ejemplo:**

Una reserva de $90.000 posee:

- $30.000 en efectivo reconocidos por Daniela.
- $20.000 por transferencia pendiente de aprobación.
- $10.000 por billetera digital pendiente de aprobación.

Hasta completar las verificaciones, únicamente $30.000 se reconocerán como dinero efectivo recibido.

---

### RN-31. Unicidad de movimientos financieros

**Referencia:** HU-25, HU-26, HU-27.

Una misma transacción externa no podrá reconocerse más de una vez como ingreso de la empresa.

La referencia de una transacción deberá interpretarse dentro de su contexto financiero de origen, evitando confundir referencias idénticas pertenecientes a proveedores independientes.

**Ejemplo:**

Un cliente presenta un comprobante bancario por $50.000 para su reserva.

Después intenta utilizar el mismo comprobante en otras dos reservas.

El total de dinero reconocido por esa transacción no podrá superar $50.000.

---

### RN-32. Separación de pagos pendientes y efectivos

**Referencia:** HU-26, HU-27, HU-28.

Los comprobantes pendientes o rechazados no reducirán el saldo exigible de una reserva ni se contabilizarán como dinero recibido.

**Ejemplo:**

Una reserva cuesta $100.000.

| Movimiento | Importe | Estado |
|---|---:|---|
| Pago en efectivo | $20.000 | Efectivo |
| Transferencia | $30.000 | Pendiente |
| Billetera digital | $10.000 | Rechazado |

**Dinero efectivamente recibido:** $20.000.

**Saldo pendiente:** $80.000.

**Importe pendiente de revisión:** $30.000.

---

### RN-33. Límite de pagos ordinarios

**Referencia:** HU-25, HU-27, HU-28.

No se deberán solicitar ni aceptar voluntariamente pagos ordinarios que excedan la obligación económica vigente de una reserva.

Si se demuestra que un tercero ya transfirió dinero en exceso, el sistema deberá reconocer la situación como una incidencia financiera y conservar evidencia del dinero recibido, sin ocultar el excedente.

**Ejemplo:**

Una reserva cuesta $90.000 y tiene pagos efectivos por $70.000.

- Nuevo pago ordinario por $20.000: permitido.
- Nuevo pago ordinario por $25.000: no permitido.

Si una transferencia externa de $25.000 ya fue realizada y verificada, deberán distinguirse los $20.000 aplicables a la obligación y los $5.000 excedentes pendientes de tratamiento financiero.

---

### RN-34. Pago total antes de comenzar el servicio

**Referencia:** HU-21, HU-28.

El cliente deberá satisfacer el importe total contratado antes de que se autorice el uso ordinario de la instalación.

La confirmación mediante anticipo garantiza el compromiso comercial, pero no implica que la obligación se encuentre completamente pagada.

**Ejemplo:**

Una reserva de $90.000 comienza a las 19:00.

El cliente anticipó $30.000.

Antes de que se autorice el uso de la cancha, deberá satisfacer los $60.000 restantes.

Una excepción comercial de crédito requeriría una ampliación formal del alcance.

---

### RN-35. Saldo financiero de una contratación vigente

**Referencia:** HU-28.

El saldo exigible deberá distinguir entre:

- Obligación económica vigente.
- Pagos efectivamente recibidos.
- Devoluciones efectivamente ejecutadas.
- Excedentes o importes pendientes de restitución.

No se deberá presentar una devolución pendiente como dinero ya restituido.

**Ejemplo:**

Una contratación mantiene una obligación de $90.000.

Se recibieron $100.000 debido a un pago excedente documentado y se ejecutó una devolución de $10.000.

- Dinero recibido: $100.000.
- Dinero devuelto: $10.000.
- Dinero neto recibido: $90.000.
- Saldo exigible: $0.
- Excedente restante: $0.

---

### RN-36. Tratamiento de pagos recibidos después del vencimiento

**Referencia:** HU-17, HU-27, HU-29.

El reconocimiento de dinero recibido después de que una reserva haya perdido su vigencia no reactivará automáticamente la contratación.

Cuando se verifique que el dinero fue realmente recibido, deberá conservarse el movimiento y gestionarse su restitución correspondiente.

Para una reserva expirada sin obligación comercial vigente, el importe efectivo recibido será susceptible de devolución total, sujeto a verificación y autorización financiera.

**Ejemplo:**

Una reserva de $65.000 expiró a las 14:15.

A las 14:20 se verifica una transferencia de $25.000 asociada a ella.

La reserva permanece expirada.

Los $25.000 deberán identificarse como dinero recibido pendiente de devolución, no como un anticipo que reactiva la contratación.

---

## 2.6. Cancelaciones y devoluciones

### RN-37. Política de cancelación voluntaria

**Referencia:** HU-19, HU-29.

Las cancelaciones voluntarias ordinarias de reservas confirmadas se regirán por la anticipación existente entre la solicitud válida de cancelación y el inicio contratado.

| Anticipación | Porcentaje de devolución sobre los pagos efectivos |
|---|---:|
| 24 horas o más | 100% |
| Desde 6 horas hasta menos de 24 horas | 50% |
| Menos de 6 horas y antes del inicio | 0% |

La política no se aplicará automáticamente a cierres atribuibles a la empresa ni a circunstancias climáticas pendientes de PA-04.

**Ejemplo:**

Felipe pagó $60.000 por una reserva.

| Momento de cancelación | Devolución correspondiente |
|---|---:|
| 30 horas antes | $60.000 |
| 24 horas antes | $60.000 |
| 12 horas antes | $30.000 |
| 6 horas antes | $30.000 |
| 5 horas y 59 minutos antes | $0 |

---

### RN-38. Extinción de obligaciones por cancelación ordinaria

**Referencia:** HU-19, HU-28, HU-29.

Una cancelación voluntaria ordinaria extinguirá la obligación de pagar el servicio no prestado.

La empresa podrá conservar únicamente la porción del dinero previamente recibido que corresponda a la penalización establecida.

El cliente no deberá pagar automáticamente el resto del precio original de la cancha después de una cancelación válida.

**Ejemplo:**

Reserva contratada: $90.000.

Pagos efectivos: $40.000.

Cancelación: 10 horas antes del servicio.

Resultado:

- Precio original: $90.000.
- Penalización retenida: $20.000.
- Devolución correspondiente: $20.000.
- Saldo exigible por el servicio cancelado: $0.

Los $50.000 que estaban pendientes antes de cancelar dejan de ser exigibles.

---

### RN-39. Cancelación de reservas pendientes

**Referencia:** HU-17, HU-19.

Una reserva que todavía no haya sido confirmada podrá cancelarse antes de su vencimiento.

La cancelación deberá liberar su retención y cualquier utilización promocional provisional.

El dinero efectivamente recibido para una reserva que nunca llegó a confirmarse será susceptible de restitución total.

**Ejemplo:**

Felipe solicita una reserva de $90.000 y realiza un pago efectivo de $15.000.

Como no alcanzó el anticipo mínimo de $27.000, la reserva sigue pendiente.

Si la cancela:

- Se libera el horario.
- Los $15.000 quedan sujetos al procedimiento de devolución.
- No se aplica la penalización ordinaria de una reserva confirmada.

---

### RN-40. Devoluciones por fallos atribuibles a la empresa

**Referencia:** HU-29, HU-31.

Cuando la empresa reconozca que no puede prestar el servicio debido a un fallo de sus instalaciones, el cliente podrá aceptar una reprogramación autorizada o solicitar la cancelación con devolución total del dinero recibido.

No se impondrá la penalización de cancelación voluntaria.

**Ejemplo:**

CAN-06 presenta una avería eléctrica 45 minutos antes del servicio.

Felipe había pagado $95.000.

Si no acepta la reprogramación y solicita cancelar, tendrá derecho comercial a una devolución de $95.000.

El tratamiento de eventos climáticos que no sean claramente atribuibles a la empresa continúa pendiente de PA-04.

---

### RN-41. Límite acumulado de devoluciones

**Referencia:** HU-29.

La suma de devoluciones ejecutadas y compromisos de devolución aprobados pendientes de ejecución no podrá superar el importe total efectivamente recibido que sea susceptible de restitución.

La aprobación deberá considerar devoluciones anteriores y otras solicitudes concurrentes.

**Ejemplo:**

Una reserva tiene pagos efectivos por $100.000.

Existen:

- $30.000 previamente devueltos.
- $40.000 aprobados y pendientes de ejecución.

El máximo importe adicional que podrá aprobarse, suponiendo que todo el dinero es susceptible de devolución, será de $30.000.

---

### RN-42. Plazo de gestión de devoluciones

**Referencia:** HU-29.

Una devolución autorizada deberá gestionarse dentro de un plazo operativo máximo de cinco días hábiles posteriores a su aprobación.

Para la evaluación inicial del proyecto se considerarán días hábiles de lunes a viernes, excluyendo las fechas no laborables configuradas por la empresa.

El vencimiento del plazo no eliminará la obligación financiera.

**Ejemplo:**

Una devolución de $60.000 es aprobada el lunes 11 de enero de 2027.

Si no existen festivos configurados durante el periodo posterior, deberá gestionarse a más tardar el lunes 18 de enero.

Si llega el 19 de enero sin ejecutarse, deberá identificarse como una devolución vencida por $60.000.

---

## 2.7. Reprogramaciones y asistencia

### RN-43. Condiciones de reprogramación ordinaria

**Referencia:** HU-20.

Un cliente podrá realizar una reprogramación ordinaria de su reserva confirmada cuando:

1. Falten al menos 24 horas para el inicio original.
2. No haya utilizado previamente una reprogramación ordinaria exitosa.
3. El nuevo horario cumpla las condiciones de disponibilidad.
4. Acepte las condiciones económicas resultantes.
5. Se satisfaga el anticipo mínimo correspondiente al nuevo importe.

Las modificaciones causadas por fallos empresariales no consumirán necesariamente este beneficio ordinario y deberán identificarse separadamente.

**Ejemplo:**

Una reserva comienza el 15 de enero a las 20:00.

- Solicitud el 14 de enero a las 19:59: temporalmente admisible.
- Solicitud el 14 de enero a las 20:00: temporalmente admisible.
- Solicitud el 14 de enero a las 20:01: no admisible por el procedimiento ordinario.

---

### RN-44. Conservación del compromiso durante la reprogramación

**Referencia:** HU-20.

Una reprogramación no deberá liberar definitivamente el horario original hasta que el nuevo compromiso haya sido aceptado válidamente.

Una operación fallida no consumirá el beneficio de reprogramación ordinaria.

**Ejemplo:**

Felipe tiene una reserva de CAN-01 de 18:00 a 19:00.

Solicita trasladarla a CAN-02 de 20:00 a 21:00.

Otro cliente obtiene primero el nuevo horario.

Felipe conserva su reserva original y su cantidad de reprogramaciones ordinarias exitosas permanece en cero.

---

### RN-45. Diferencias económicas por reprogramación

**Referencia:** HU-20, HU-24, HU-28.

El nuevo intervalo se valorará conforme a las condiciones comerciales vigentes para la modificación autorizada.

Los pagos efectivos existentes deberán considerarse al determinar el nuevo saldo.

Si no alcanzan el nuevo anticipo mínimo, la reprogramación ordinaria no se completará hasta satisfacerlo.

Si superan el nuevo importe, el excedente deberá identificarse para devolución.

**Ejemplo A: incremento de precio**

- Precio original: $65.000.
- Pagos efectivos: $25.000.
- Nuevo precio: $90.000.
- Nuevo anticipo mínimo: $27.000.

Faltan $2.000 para satisfacer la condición de anticipo del nuevo compromiso.

La reprogramación no deberá completarse ignorando esa diferencia.

**Ejemplo B: reducción de precio**

- Precio original: $90.000.
- Pagos efectivos: $90.000.
- Nuevo precio: $65.000.

El excedente de $25.000 deberá gestionarse financieramente.

---

### RN-46. Registro de asistencia

**Referencia:** HU-21.

La asistencia deberá registrarse exclusivamente sobre reservas confirmadas y mediante un empleado autorizado.

Para el control operativo, podrá registrarse la llegada del cliente desde 15 minutos antes del inicio del servicio y hasta antes de su finalización.

La asistencia anticipada no autoriza comenzar a utilizar la cancha antes del intervalo contratado.

**Ejemplo:**

Reserva de 19:00 a 20:00.

| Registro de llegada | Resultado |
|---|---|
| 18:30 | Fuera de la ventana autorizada |
| 18:45 | Permitido |
| 19:00 | Permitido |
| 19:25 | Permitido |
| 20:00 | Fuera de la ventana autorizada |

El tratamiento de extensiones por llegadas tardías continúa pendiente de PA-01.

---

### RN-47. Declaración definitiva de inasistencia

**Referencia:** HU-21.

Una reserva confirmada podrá declararse como inasistencia cuando el intervalo contratado haya finalizado y no exista evidencia válida de asistencia.

La falta de llegada anticipada no permitirá declarar automáticamente una inasistencia definitiva.

En una inasistencia ordinaria, la empresa conservará hasta el 30% del importe contratado con cargo al dinero recibido. Cualquier excedente efectivamente recibido sobre dicha penalización deberá gestionarse como devolución.

La parte no pagada del servicio no prestado dejará de ser exigible.

**Ejemplo:**

Reserva de $90.000 entre 19:00 y 20:00.

Pagos efectivos: $50.000.

El cliente no se presenta.

A partir de las 20:00 podrá registrarse la inasistencia definitiva.

- Penalización: $27.000.
- Importe susceptible de devolución: $23.000.
- Saldo exigible por el servicio no prestado: $0.

---

### RN-48. Finalización válida de un servicio

**Referencia:** HU-21.

Una reserva solo podrá identificarse como finalizada por el procedimiento ordinario cuando:

- Se encuentre confirmada.
- Exista evidencia de asistencia.
- Haya concluido el intervalo contratado.
- Se hayan satisfecho las condiciones financieras ordinarias.

**Ejemplo:**

Felipe posee una reserva de $90.000 de 18:00 a 19:00.

A las 18:30 ya pagó el importe total y su asistencia está registrada.

La reserva no podrá marcarse como finalizada a las 18:30 mediante el procedimiento ordinario.

---

## 2.8. Mantenimiento, auditoría y reportes

### RN-49. Conservación de restricciones operativas independientes

**Referencia:** HU-30, HU-32.

Finalizar una restricción operativa no deberá eliminar otras restricciones vigentes sobre la misma cancha.

La duración total bloqueada no deberá contabilizar varias veces los intervalos compartidos.

**Ejemplo:**

CAN-01 posee:

- Mantenimiento A: 08:00–12:00.
- Mantenimiento B: 10:00–14:00.

El tiempo total bloqueado corresponde a seis horas, no ocho.

Si el mantenimiento A finaliza anticipadamente a las 10:30, el mantenimiento B continúa vigente hasta las 14:00.

---

### RN-50. Capacidad comercializable real

**Referencia:** HU-35.

La capacidad temporal comercializable deberá corresponder a los horarios autorizados menos las restricciones operativas que afecten efectivamente dichos horarios.

Los bloqueos fuera del horario de funcionamiento no reducirán la capacidad comercializable.

**Ejemplo:**

CAN-01 opera de 06:00 a 23:00: 17 horas.

Presenta un mantenimiento de 04:00 a 08:00.

Únicamente dos horas de mantenimiento coinciden con su funcionamiento comercial.

**Capacidad comercializable:** 15 horas.

---

### RN-51. Separación entre ocupación comprometida y utilización efectiva

**Referencia:** HU-35, HU-37.

Los reportes deberán distinguir las horas comprometidas comercialmente de las horas efectivamente utilizadas.

No deberá clasificarse una inasistencia como utilización deportiva efectiva.

Las reservas afectadas por cierres pendientes de resolución deberán identificarse separadamente para no producir indicadores de ocupación engañosos.

**Ejemplo:**

Una cancha dispone de 10 horas comercializables.

Durante el periodo registra:

- 6 horas correspondientes a servicios finalizados.
- 2 horas de inasistencias.
- 2 horas sin reservas.

**Utilización efectiva:** 60%.

**Horas que estuvieron comprometidas:** 8.

---

### RN-52. Base temporal de reportes financieros

**Referencia:** HU-36, HU-38.

Los reportes de dinero recibido y devuelto deberán utilizar la fecha efectiva del movimiento financiero.

Los reportes de servicios contratados o prestados deberán utilizar la fecha correspondiente al servicio.

Ambos indicadores deberán distinguirse expresamente.

**Ejemplo:**

Felipe reserva un servicio por $90.000 para el 5 de febrero.

- Anticipo recibido el 28 de enero: $30.000.
- Pago restante recibido el 5 de febrero: $60.000.

El reporte de dinero recibido mostrará $30.000 en enero y $60.000 en febrero.

El reporte del valor del servicio prestado reconocerá los $90.000 en febrero, bajo el supuesto de que el servicio fue finalizado.

---

### RN-53. Integridad de agregaciones financieras

**Referencia:** HU-38.

Relacionar una reserva con múltiples pagos, comprobantes, notificaciones, devoluciones o eventos de auditoría no deberá multiplicar indebidamente los importes económicos.

**Ejemplo:**

Una reserva posee:

- Tres pagos de $20.000.
- Dos notificaciones.
- Cuatro eventos de auditoría.

El dinero recibido continúa siendo $60.000, independientemente de cuántos registros relacionados existan.

Un reporte de $480.000 o $1.440.000 para esa reserva será incorrecto.

---

### RN-54. Trazabilidad de operaciones críticas

**Referencia:** HU-39.

Toda operación crítica completada deberá conservar evidencia suficiente para identificar:

- Responsable.
- Momento.
- Recurso afectado.
- Naturaleza de la operación.
- Valores anteriores y posteriores pertinentes.
- Motivo cuando corresponda.
- Resultado.

Los registros ordinarios de auditoría no deberán contener secretos de autenticación.

**Ejemplo:**

Laura modifica una tarifa en tres ocasiones:

1. De $65.000 a $70.000.
2. De $70.000 a $80.000.
3. De $80.000 a $75.000.

Deberán poder identificarse los tres cambios, no únicamente el precio final.

---

### RN-55. Independencia de las notificaciones

**Referencia:** HU-33, HU-34.

Una notificación fallida no deberá revertir ni duplicar una operación comercial correctamente completada.

Una comunicación no deberá afirmar que ocurrió una operación cuando esta fue rechazada.

**Ejemplo:**

Se confirman diez reservas por $65.000 cada una.

Fallan cuatro notificaciones.

El resultado comercial continúa siendo:

- Diez reservas confirmadas.
- Valor contratado acumulado de $650.000.
- Seis notificaciones procesadas exitosamente.
- Cuatro fallos de comunicación identificables.

---

# 3. Ciclo de vida de las operaciones

## 3.1. Estados comerciales de una reserva

Los siguientes estados describen situaciones del negocio. No establecen la estructura de almacenamiento ni la organización interna de las entidades.

| ID | Estado | Condición comercial | ¿Impide nuevas contrataciones incompatibles? | ¿Estado terminal ordinario? |
|---|---|---|---|---|
| EST-R01 | Pendiente | Contratación todavía no confirmada. | Sí, mientras conserve su retención. | No |
| EST-R02 | Confirmada | Compromiso comercial válido. | Sí, durante su intervalo. | No |
| EST-R03 | Cancelada | Contratación anulada válidamente. | No | Sí |
| EST-R04 | Expirada | Retención vencida sin confirmación. | No | Sí |
| EST-R05 | Finalizada | Servicio prestado y concluido. | No sobre intervalos futuros. | Sí |
| EST-R06 | Inasistencia | Servicio no utilizado por ausencia del cliente. | No sobre intervalos futuros. | Sí |

La asistencia, la afectación por mantenimiento y la situación financiera deberán poder distinguirse del estado comercial.

Por ejemplo, una reserva puede estar confirmada, tener un pago parcial y encontrarse afectada por una avería. Estas tres condiciones no son equivalentes.

## 3.2. Transiciones comerciales permitidas

| ID | Estado inicial | Estado resultante | Evento autorizado | Regla aplicable |
|---|---|---|---|---|
| TR-01 | Sin reserva | Pendiente | Creación válida de una contratación. | RN-14, RN-15 |
| TR-02 | Pendiente | Confirmada | Cumplimiento de las condiciones de confirmación. | RN-16, RN-17 |
| TR-03 | Pendiente | Expirada | Vencimiento de la retención. | RN-18 |
| TR-04 | Pendiente | Cancelada | Cancelación válida antes de confirmar. | RN-39 |
| TR-05 | Confirmada | Cancelada | Cancelación comercial autorizada. | RN-37 a RN-40 |
| TR-06 | Confirmada | Confirmada | Reprogramación exitosa. | RN-43 a RN-45 |
| TR-07 | Confirmada | Finalizada | Conclusión válida del servicio. | RN-48 |
| TR-08 | Confirmada | Inasistencia | Declaración válida de ausencia. | RN-47 |
| TR-09 | Confirmada | Confirmada | Registro de afectación por cierre operativo. | RN-12 |
| TR-10 | Confirmada | Confirmada | Registro de asistencia. | RN-46 |

## 3.3. Transiciones prohibidas mediante operaciones ordinarias

| ID | Estado inicial | Estado solicitado | Motivo |
|---|---|---|---|
| TR-X01 | Expirada | Confirmada | El compromiso temporal perdió vigencia. |
| TR-X02 | Cancelada | Confirmada | La contratación fue anulada. |
| TR-X03 | Finalizada | Pendiente | El servicio ya concluyó. |
| TR-X04 | Inasistencia | Finalizada | Modificación contradictoria del resultado operativo. |
| TR-X05 | Pendiente | Finalizada | No existió confirmación comercial previa. |
| TR-X06 | Pendiente | Inasistencia | No existió un compromiso confirmado. |
| TR-X07 | Confirmada | Expirada | El vencimiento de una retención anterior no afecta una confirmación válida. |
| TR-X08 | Finalizada | Cancelada | La cancelación ordinaria no corresponde a un servicio ya prestado. |
| TR-X09 | Cancelada | Inasistencia | No existe obligación de asistir a una reserva cancelada. |
| TR-X10 | Expirada | Pendiente | No se podrá extender retrospectivamente una retención vencida. |

Las correcciones excepcionales permanecen sujetas a PA-07.

## 3.4. Estados de comprobantes financieros

| ID | Estado | Significado |
|---|---|---|
| EST-P01 | Pendiente de verificación | Existe evidencia presentada, pero el dinero todavía no se reconoce. |
| EST-P02 | Aprobado | La evidencia fue verificada y el importe se reconoce conforme a las reglas financieras. |
| EST-P03 | Rechazado | La evidencia no satisface las condiciones para reconocer el importe. |

### Transiciones

| ID | Origen | Destino | Condición |
|---|---|---|---|
| TR-P01 | Sin comprobante | Pendiente de verificación | Presentación válida de evidencia. |
| TR-P02 | Pendiente de verificación | Aprobado | Verificación financiera exitosa. |
| TR-P03 | Pendiente de verificación | Rechazado | Verificación financiera negativa. |

Una evidencia rechazada no podrá convertirse ordinariamente en aprobada sin un procedimiento de revisión autorizado. Tampoco se permitirá eliminar el historial de una aprobación previa.

## 3.5. Estados de devoluciones

| ID | Estado | Efecto comercial |
|---|---|---|
| EST-D01 | Solicitada | Existe una petición pendiente de decisión. |
| EST-D02 | Aprobada | Existe una obligación autorizada de restituir dinero. |
| EST-D03 | Rechazada | La petición no fue autorizada. |
| EST-D04 | Ejecutada | El dinero fue efectivamente devuelto según el entorno simulado. |

### Transiciones

| ID | Origen | Destino |
|---|---|---|
| TR-D01 | Sin devolución | Solicitada |
| TR-D02 | Solicitada | Aprobada |
| TR-D03 | Solicitada | Rechazada |
| TR-D04 | Aprobada | Ejecutada |

El vencimiento del plazo de devolución será una condición de seguimiento. No extinguirá la obligación de una devolución aprobada.

---

# 4. Casos borde y escenarios críticos

Los siguientes escenarios deberán evaluarse con evidencia reproducible.

Para los casos concurrentes no será suficiente ejecutar una solicitud y, después de que termine, ejecutar la siguiente.

---

## CB-01. Creación masiva sobre un mismo horario

**Categoría:** concurrencia.

**Referencias:** RN-10, RN-15, HU-14.

**Escenario:**

100 clientes autenticados intentan reservar CAN-01 para el 20 de enero de 2027, de 19:00 a 20:00.

Todas las solicitudes se envían aproximadamente al mismo tiempo y cumplen las condiciones comerciales.

**Resultado esperado:**

- Como máximo una solicitud obtiene una retención efectiva.
- Las demás no adquieren compromisos incompatibles.
- No existen 100 reservas pendientes bloqueando el mismo horario.
- La disponibilidad posterior refleja el compromiso adquirido.

**Pregunta de diseño:** ¿Cómo demostrarás que la restricción se cumple incluso cuando las solicitudes son atendidas por procesos independientes?

---

## CB-02. Solapamiento parcial concurrente

**Categoría:** concurrencia temporal.

**Referencias:** RN-10.

**Escenario:**

Tres clientes solicitan simultáneamente CAN-02:

| Cliente | Horario |
|---|---|
| Felipe | 18:00–19:00 |
| Camila | 18:30–19:30 |
| Santiago | 19:00–20:00 |

Se presupone que las duraciones solicitadas fueron autorizadas y no existe un intervalo adicional de preparación.

**Resultado esperado:**

Podrán existir diferentes resultados válidos:

- Felipe y Santiago obtienen sus reservas.
- Camila obtiene su reserva y las otras dos son rechazadas.
- Otro subconjunto que no presente solapamientos.

Lo inadmisible es aceptar compromisos incompatibles.

El sistema no está obligado a maximizar automáticamente la cantidad de reservas aceptadas.

---

## CB-03. Reserva que contiene completamente otra reserva

**Categoría:** validación temporal.

**Referencias:** RN-10.

**Escenario:**

Existe una reserva de 19:00 a 20:00.

Un usuario solicita un intervalo autorizado de 18:00 a 21:00.

**Resultado esperado:**

La nueva contratación se considera incompatible.

El conflicto deberá detectarse aunque ninguno de los extremos de la nueva solicitud se encuentre dentro de la reserva existente.

---

## CB-04. Reserva completamente contenida

**Categoría:** validación temporal.

**Referencias:** RN-10.

**Escenario:**

Existe una contratación de 18:00 a 20:00.

Otro cliente solicita un intervalo autorizado de 18:30 a 19:30.

**Resultado esperado:**

La nueva solicitud no obtiene un compromiso válido.

---

## CB-05. Intervalos consecutivos

**Categoría:** límite temporal.

**Referencias:** RN-10, PA-01.

**Escenario:**

Existe una reserva de 18:00 a 19:00.

Se solicita otra de 19:00 a 20:00.

**Resultado esperado:**

No existe solapamiento temporal.

La aceptación comercial dependerá de que no exista una restricción adicional de preparación entre servicios.

El desarrollador deberá separar ambos conceptos.

---

## CB-06. Disponibilidad desactualizada

**Categoría:** consistencia de consultas.

**Referencias:** RN-13.

**Escenario:**

Felipe consulta disponibilidad a las 10:00.

Camila obtiene una reserva incompatible a las 10:01.

Felipe intenta contratar a las 10:02 utilizando la información consultada anteriormente.

**Resultado esperado:**

Felipe no obtiene una contratación incompatible.

La información consultada anteriormente no prevalece sobre el compromiso vigente.

---

## CB-07. Confirmación exactamente en el vencimiento

**Categoría:** concurrencia y límites temporales.

**Referencias:** RN-15, RN-17, RN-18.

**Escenario:**

Una reserva pendiente vence a las 14:15:00.

Se evalúan tres escenarios independientes:

| Momento efectivo de evaluación | Resultado temporal |
|---|---|
| 14:14:59 | Retención vigente |
| 14:15:00 | Retención vencida |
| 14:15:01 | Retención vencida |

**Resultado esperado:**

La confirmación solo será temporalmente admisible en el primer escenario.

La hora de envío indicada por el cliente no determinará por sí sola la validez de la confirmación.

---

## CB-08. Procesamiento de expiraciones retrasado

**Categoría:** consistencia temporal.

**Referencias:** RN-18.

**Escenario:**

Una reserva vence a las 15:00.

Por un fallo operativo, su estado no se actualiza durante 20 minutos.

A las 15:05 otro cliente solicita el mismo horario.

**Resultado esperado:**

La retención vencida no deberá bloquear indebidamente la nueva contratación.

Tampoco podrá confirmarse la reserva anterior mientras se encuentra vencida.

---

## CB-09. Pago y expiración concurrentes

**Categoría:** concurrencia financiera.

**Referencias:** RN-16, RN-17, RN-36.

**Escenario:**

Una reserva de $90.000 vence a las 14:15.

Un analista financiero aprueba un comprobante de $30.000 mientras se procesa su expiración.

**Resultado esperado:**

- Si la confirmación reúne efectivamente sus condiciones antes del vencimiento, podrá quedar confirmada.
- Si la retención vence primero, la reserva no se reactiva.
- El dinero realmente recibido permanece registrado.
- En caso de expiración, deberá gestionarse la obligación de devolución correspondiente.

No se admite perder el dinero registrado para evitar una inconsistencia comercial.

---

## CB-10. Pérdida de respuesta después de crear una reserva

**Categoría:** idempotencia.

**Referencias:** RN-20.

**Escenario:**

Felipe solicita una reserva por $65.000.

La contratación se registra correctamente, pero la conexión se interrumpe antes de entregar la respuesta.

El cliente reenvía la misma operación cinco veces.

**Resultado esperado:**

Existe una única contratación comercial efectiva por $65.000.

Los reintentos no generan reservas adicionales ni amplían indebidamente el vencimiento.

---

## CB-11. Reutilización de una identificación de operación con información diferente

**Categoría:** abuso e idempotencia.

**Referencias:** RN-20.

**Escenario:**

Un cliente identifica una operación para reservar CAN-01 de 18:00 a 19:00.

Posteriormente reutiliza la misma identificación de operación para intentar contratar CAN-03 de 21:00 a 22:00.

**Resultado esperado:**

La segunda solicitud deberá identificarse como incompatible con la operación original.

No deberá recibir una reserva diferente ni modificar silenciosamente la primera contratación.

---

## CB-12. Fallo durante la creación de la reserva

**Categoría:** consistencia ante fallos.

**Referencias:** HU-14, CGA-07.

**Escenario:**

Una operación intenta crear una reserva de $90.000 utilizando una promoción de disponibilidad limitada.

Ocurre un fallo antes de establecer válidamente el compromiso comercial.

**Resultado esperado:**

- No existe una reserva parcial bloqueando el horario.
- No existe una utilización promocional consumida indebidamente.
- No existe un importe financiero reconocido sin justificación.
- No se emite una notificación de confirmación exitosa.

---

## CB-13. Confirmación y cancelación simultáneas

**Categoría:** concurrencia de estados.

**Referencias:** HU-16, HU-19.

**Escenario:**

Una reserva pendiente posee $30.000 efectivamente recibidos y cuesta $90.000.

Mientras un operador intenta confirmarla, el cliente solicita cancelarla.

**Resultado esperado:**

La secuencia efectiva de operaciones deberá producir un resultado comercial coherente.

Si la cancelación ocurre antes de la confirmación, se aplicará RN-39.

Si la confirmación se completa antes y posteriormente se acepta la cancelación, se aplicará la política correspondiente a reservas confirmadas.

No se admitirán consecuencias financieras de ambas ramas aplicadas simultáneamente.

---

## CB-14. Cancelación en el límite de 24 horas

**Categoría:** política comercial.

**Referencias:** RN-37.

**Escenario:**

Reserva programada para el 20 de enero a las 19:00.

Pagos efectivos: $60.000.

| Cancelación | Devolución esperada |
|---|---:|
| 19 de enero, 18:59:59 | $60.000 |
| 19 de enero, 19:00:00 | $60.000 |
| 19 de enero, 19:00:01 | $30.000 |

Cada fila representa un escenario independiente.

---

## CB-15. Cancelación en el límite de seis horas

**Categoría:** política comercial.

**Referencias:** RN-37.

**Escenario:**

Reserva para el 20 de enero a las 19:00.

Pagos efectivos: $60.000.

| Cancelación | Devolución esperada |
|---|---:|
| 13:00:00 | $30.000 |
| 13:00:01 | $0 |
| 18:59:59 | $0 |
| 19:00:00 | No procede cancelación voluntaria ordinaria |

El redondeo de horas o minutos no deberá modificar indebidamente el porcentaje aplicable.

---

## CB-16. Cancelación después de iniciar el servicio

**Categoría:** transición inválida.

**Referencias:** RN-37, RN-47.

**Escenario:**

Una reserva comienza a las 19:00.

A las 19:10, el cliente solicita una cancelación voluntaria ordinaria.

**Resultado esperado:**

La cancelación ordinaria será rechazada.

Si existen circunstancias excepcionales, deberán evaluarse mediante un procedimiento autorizado diferente.

---

## CB-17. Cancelación repetida con devolución

**Categoría:** duplicidad financiera.

**Referencias:** RN-37, RN-41.

**Escenario:**

Una reserva de $90.000 posee pagos por $60.000.

Felipe la cancela 30 horas antes del servicio.

Por problemas de comunicación envía la misma cancelación diez veces.

**Resultado esperado:**

- Una única cancelación efectiva.
- Una obligación total de devolución de $60.000.
- Ninguna multiplicación del importe por los diez intentos.

---

## CB-18. Reprogramación concurrente hacia la misma cancha

**Categoría:** concurrencia.

**Referencias:** RN-43, RN-44.

**Escenario:**

- Felipe posee CAN-01 de 18:00 a 19:00.
- Camila posee CAN-03 de 19:00 a 20:00.

Ambos solicitan trasladar sus reservas a CAN-02 de 20:00 a 21:00.

**Resultado esperado:**

Como máximo uno obtiene el nuevo horario.

Quien no consiga la reprogramación conserva su reserva original y su beneficio de reprogramación ordinaria.

---

## CB-19. Interrupción durante una reprogramación

**Categoría:** consistencia ante fallos.

**Referencias:** RN-44, RN-45.

**Escenario:**

Se intenta trasladar una reserva de $65.000 a otra de $90.000.

Se produce un fallo después de comenzar la operación de cambio, pero antes de finalizarla correctamente.

**Resultado esperado:**

Si la operación no fue completada:

- Se conserva el horario original.
- Se conserva el importe original de $65.000.
- El nuevo horario no queda bloqueado por un compromiso parcial.
- No se crea una obligación económica adicional injustificada de $25.000.

---

## CB-20. Consumo simultáneo de la última promoción

**Categoría:** concurrencia comercial.

**Referencias:** RN-28.

**Escenario:**

Una promoción del 20% admite 50 utilizaciones.

Existen 49 utilizaciones consumidas o retenidas.

Diez clientes intentan utilizar la última disponibilidad.

Cada reserva cuesta originalmente $100.000.

**Resultado esperado:**

Como máximo uno adquiere válidamente la utilización restante.

No podrán reconocerse diez descuentos adicionales de $20.000.

Los demás clientes podrán evaluar una contratación sin esa promoción, pero no se les cobrará automáticamente un nuevo importe sin su aceptación.

---

## CB-21. Promoción que vence durante una contratación

**Categoría:** vigencia comercial.

**Referencias:** RN-25, RN-26, RN-28.

**Escenario:**

Una promoción vence a las 18:00.

Felipe consulta una cotización a las 17:58.

Intenta crear la reserva a las 18:01.

**Resultado esperado:**

La cotización anterior no garantiza la promoción vencida.

Si, en cambio, Felipe hubiera establecido válidamente una reserva pendiente con la promoción a las 17:59, sus condiciones económicas deberán conservarse durante su retención vigente.

---

## CB-22. Superposición de tarifas contradictorias

**Categoría:** configuración inválida.

**Referencias:** RN-22.

**Escenario:**

Para CAN-01 se registran dos tarifas especiales del mismo nivel:

- Viernes, 18:00–21:00: $80.000.
- Viernes, 19:00–22:00: $100.000.

Se cotiza el horario de 19:00 a 20:00.

**Resultado esperado:**

La configuración incompatible deberá rechazarse o identificarse explícitamente como inválida antes de producir una contratación.

No deberá seleccionarse arbitrariamente un precio de $80.000 o $100.000.

---

## CB-23. Aprobación simultánea de un mismo comprobante

**Categoría:** concurrencia financiera.

**Referencias:** RN-31, RN-32.

**Escenario:**

Una reserva de $90.000 posee un comprobante pendiente de $30.000.

Dos analistas financieros intentan aprobarlo simultáneamente.

**Resultado esperado:**

- Dinero efectivamente recibido: $30.000.
- Saldo pendiente: $60.000.
- Una única aprobación efectiva.
- Ningún reconocimiento duplicado de $60.000.

---

## CB-24. Aprobación y rechazo simultáneos

**Categoría:** transición contradictoria.

**Referencias:** HU-27, TR-P02, TR-P03.

**Escenario:**

Miguel considera válido un comprobante de $50.000.

Otro analista intenta rechazarlo en el mismo momento.

**Resultado esperado:**

El comprobante termina con una única decisión válida.

Si queda aprobado, el importe se reconoce una sola vez.

Si queda rechazado, no se reconoce como dinero recibido.

La operación incompatible deberá rechazarse o derivarse a revisión según la autorización correspondiente.

---

## CB-25. Pago y devolución durante un fallo de comunicación

**Categoría:** duplicidad de movimientos.

**Referencias:** RN-31, RN-41.

**Escenario:**

Un pago efectivo de $40.000 fue registrado correctamente.

Más adelante se autoriza y ejecuta una devolución por $20.000.

La respuesta de ejecución no llega al analista, quien intenta repetirla cuatro veces.

**Resultado esperado:**

- Total recibido: $40.000.
- Total devuelto: $20.000.
- Movimiento neto: $20.000.

La devolución no podrá terminar contabilizada por $80.000 o $100.000.

---

## CB-26. Pagos concurrentes que superan el saldo

**Categoría:** concurrencia financiera.

**Referencias:** RN-33.

**Escenario:**

Una reserva de $100.000 posee pagos efectivos por $80.000.

Dos operadores intentan registrar simultáneamente pagos ordinarios de $20.000 cada uno.

**Resultado esperado:**

La obligación ordinaria no deberá recibir voluntariamente dos pagos adicionales que eleven su total a $120.000.

Si ambos importes fueron físicamente recibidos antes de que se detectara el conflicto, deberán conservarse las evidencias y reconocerse el excedente como incidencia financiera.

No se deberá ocultar dinero efectivamente recibido.

---

## CB-27. Devoluciones concurrentes que superan el límite

**Categoría:** concurrencia financiera.

**Referencias:** RN-41.

**Escenario:**

Una reserva posee:

- Pagos efectivos: $100.000.
- Devoluciones ejecutadas: $40.000.

Dos analistas intentan aprobar devoluciones adicionales de $60.000 cada uno.

**Resultado esperado:**

El máximo importe adicional comprometido será de $60.000.

No podrán aprobarse $120.000 adicionales ni generarse una devolución acumulada de $160.000.

---

## CB-28. Comprobante reutilizado entre diferentes usuarios

**Categoría:** fraude comercial simulado.

**Referencias:** RN-31.

**Escenario:**

Felipe presenta una referencia bancaria por $50.000.

Camila y Santiago presentan posteriormente la misma referencia correspondiente a la misma transacción.

**Resultado esperado:**

El dinero no se reconoce más de una vez.

La detección de duplicidad no deberá revelar información privada de la reserva del primer usuario a los demás clientes.

---

## CB-29. Mantenimiento concurrente con creación de una reserva

**Categoría:** concurrencia operativa.

**Referencias:** RN-12, HU-30.

**Escenario:**

Laura programa un mantenimiento preventivo de 10:00 a 12:00.

Felipe intenta reservar de 10:30 a 11:30 simultáneamente.

**Resultado esperado:**

No deberá existir un mantenimiento aceptado y una nueva contratación incompatible sin que el conflicto sea identificado y gestionado.

Si el compromiso comercial se establece primero, el mantenimiento preventivo deberá reconocer su existencia.

Si el bloqueo se establece primero, la reserva incompatible no deberá aceptarse.

---

## CB-30. Cierre de emergencia con múltiples reservas pagadas

**Categoría:** consistencia operativa y financiera.

**Referencias:** RN-12, RN-40.

**Escenario:**

CAN-06 presenta una avería.

Posee tres reservas futuras:

| Cliente | Precio | Pagos efectivos |
|---|---:|---:|
| Felipe | $95.000 | $95.000 |
| Camila | $95.000 | $30.000 |
| Santiago | $95.000 | $50.000 |

**Resultado esperado:**

Se identifican las tres reservas afectadas.

El dinero recibido acumulado de $175.000 permanece registrado.

Cada cliente podrá recibir una resolución independiente.

Si los tres cancelan debido a la avería, el importe total susceptible de devolución será de $175.000.

---

## CB-31. Cambio de horario de una sede con compromisos existentes

**Categoría:** inconsistencia administrativa.

**Referencias:** HU-11, RN-09.

**Escenario:**

Una sede funciona hasta las 23:00.

Posee cuatro reservas confirmadas entre las 21:00 y las 23:00, distribuidas entre sus canchas.

Laura modifica el horario de cierre a las 21:00.

**Resultado esperado:**

Las cuatro reservas deberán identificarse como compromisos afectados.

No podrán desaparecer del historial ni considerarse canceladas automáticamente sin el procedimiento autorizado correspondiente.

---

## CB-32. Mantenimientos superpuestos

**Categoría:** exactitud temporal.

**Referencias:** RN-49, RN-50.

**Escenario:**

Una cancha funciona de 06:00 a 23:00.

Posee tres bloqueos:

- 08:00–11:00.
- 09:00–12:00.
- 10:00–13:00.

**Resultado esperado:**

- Horas de funcionamiento: 17.
- Horas efectivamente bloqueadas: 5.
- Horas comercializables: 12.

No deberán descontarse nueve horas por sumar individualmente los tres bloqueos.

---

## CB-33. Fecha y hora manipuladas por el cliente

**Categoría:** seguridad temporal.

**Referencias:** CON-04, RN-07, RN-08.

**Escenario:**

La hora confiable del sistema es 18:30.

El cliente modifica la hora de su dispositivo para que indique 16:00.

Solicita una reserva para las 17:00.

**Resultado esperado:**

La modificación del reloj del dispositivo no permite contratar un servicio cuyo inicio ya transcurrió.

---

## CB-34. Intervalos inválidos

**Categoría:** validación de datos.

**Referencias:** HU-13.

| Entrada | Resultado esperado |
|---|---|
| 18:00–18:00 | Rechazo por duración nula. |
| 19:00–18:00, misma fecha | Rechazo por intervalo inverso. |
| 25:00–26:00 | Rechazo por hora inválida. |
| 29 de febrero de 2027 | Rechazo por fecha inexistente. |
| 31 de abril de 2027 | Rechazo por fecha inexistente. |
| Inicio sin fecha | Rechazo por información insuficiente. |

Ninguna entrada inválida deberá producir una contratación persistente.

---

## CB-35. Acceso directo a recursos ajenos

**Categoría:** autorización por objeto.

**Referencias:** RN-04, HU-18, HU-26.

**Escenario:**

Felipe posee cinco reservas.

Mediante solicitudes directas intenta consultar 100 referencias comerciales pertenecientes a otros usuarios.

**Resultado esperado:**

No obtiene información privada de ninguna reserva ajena.

Tampoco podrá conocer sus pagos, comprobantes, notificaciones ni datos personales asociados.

---

## CB-36. Cambio de permisos con credenciales existentes

**Categoría:** seguridad y autorización.

**Referencias:** HU-40.

**Escenario:**

Daniela posee acceso a dos sedes y tiene tres sesiones activas.

Sebastián elimina su autorización sobre SED-02.

Daniela intenta posteriormente consultar y modificar reservas de esa sede utilizando cada una de sus tres sesiones.

**Resultado esperado:**

Ninguna credencial previamente emitida deberá conservar permisos administrativos que ya fueron retirados.

---

## CB-37. Saturación del catálogo mediante solicitudes automatizadas

**Categoría:** abuso de la API.

**Referencias:** PR-09.

**Escenario:**

Un usuario automatizado realiza 10.000 consultas de disponibilidad en 60 segundos, utilizando combinaciones de fechas, deportes y sedes.

**Resultado esperado:**

- Se aplican los mecanismos de protección contra abuso definidos en la Parte 4.
- No se generan reservas por consultar disponibilidad.
- No se expone información interna.
- El comportamiento de protección es verificable.
- El servicio continúa atendiendo solicitudes legítimas dentro de los objetivos de rendimiento establecidos.

---

## CB-38. Acaparamiento comercial mediante múltiples reservas pendientes

**Categoría:** abuso del negocio.

**Referencias:** PR-09, PA-06.

**Escenario:**

Un cliente intenta crear 40 reservas pendientes de una hora para bloquear varios horarios de alta demanda durante el viernes.

No realiza ningún pago.

**Resultado esperado:**

El sistema deberá permitir identificar y controlar el patrón abusivo.

El límite exacto de reservas, los criterios de sanción y las excepciones comerciales permanecen pendientes de PA-06.

No se deberá declarar aprobado este caso hasta documentar la política correspondiente.

---

## CB-39. Inyección de contenido malicioso

**Categoría:** validación y seguridad.

**Referencias:** HU-08, HU-39.

**Escenario:**

Un usuario proporciona contenido especialmente manipulado en:

- Nombre.
- Motivo de cancelación.
- Referencia de pago.
- Observación de mantenimiento.
- Filtro de reportes.

**Resultado esperado:**

El contenido no deberá modificar el significado de las operaciones de consulta, ejecutar acciones no autorizadas ni exponer registros internos.

Una entrada inválida deberá tratarse como datos y no como instrucciones ejecutables.

---

## CB-40. Reporte con relaciones múltiples

**Categoría:** exactitud analítica.

**Referencias:** RN-53.

**Escenario:**

Una reserva posee:

- Precio contratado: $90.000.
- Tres pagos: $20.000, $30.000 y $40.000.
- Dos devoluciones: $5.000 y $10.000.
- Cuatro notificaciones.
- Seis eventos de auditoría.

**Resultado esperado:**

- Cantidad de reservas: 1.
- Total recibido: $90.000.
- Total devuelto: $15.000.
- Dinero neto: $75.000.

El número de relaciones existentes no deberá modificar estos resultados.

---

## CB-41. Reporte con denominador igual a cero

**Categoría:** exactitud matemática.

**Referencias:** HU-35, HU-36.

**Escenario A:**

Una cancha permanece cerrada durante las 17 horas de funcionamiento.

Su capacidad comercializable es cero.

**Resultado esperado:** la tasa de utilización respecto a capacidad comercializable deberá identificarse como no aplicable.

**Escenario B:**

Los ingresos del periodo anterior fueron $0.

Los ingresos del periodo actual fueron $500.000.

**Resultado esperado:** se informa un incremento absoluto de $500.000, pero no se presenta un porcentaje ordinario de crecimiento basado en división entre cero.

---

## CB-42. Fallo de notificación después de una operación exitosa

**Categoría:** tolerancia a fallos.

**Referencias:** RN-55.

**Escenario:**

Una reserva de $90.000 se confirma después de reconocer un anticipo de $30.000.

El procesamiento de su notificación falla.

**Resultado esperado:**

- La reserva sigue confirmada.
- El pago efectivo continúa siendo $30.000.
- El saldo continúa siendo $60.000.
- El fallo de comunicación queda identificado.
- Un nuevo procesamiento no genera una segunda reserva ni un segundo pago.

---

## CB-43. Operación crítica sin evidencia de auditoría

**Categoría:** trazabilidad ante fallos.

**Referencias:** RN-54, HU-39.

**Escenario:**

Un administrador intenta modificar una tarifa de $65.000 a $95.000.

Ocurre un fallo que impide conservar la evidencia de auditoría requerida.

**Resultado esperado:**

No deberá declararse exitosa una modificación que carezca de la evidencia obligatoria.

La información comercial final deberá permanecer consistente y permitir identificar el resultado efectivo de la operación.

---

## CB-44. Interrupción durante el procesamiento de un lote

**Categoría:** recuperación operativa.

**Referencias:** RN-18, RN-55.

**Escenario:**

Existen 200 reservas pendientes que deben evaluarse por vencimiento.

El procesamiento se interrumpe después de resolver 75 de ellas.

Posteriormente se repite la operación.

**Resultado esperado:**

- Las 75 reservas previamente resueltas no sufren efectos duplicados.
- Las restantes pueden evaluarse nuevamente.
- No se reactivan reservas expiradas.
- Ninguna retención vencida se considera vigente únicamente por el retraso del procesamiento.

---

# 5. Invariantes obligatorios del sistema

Los invariantes son condiciones que deberán permanecer verdaderas después de toda operación completada, incluidos los escenarios concurrentes y las recuperaciones ante fallos.

| ID | Invariante | Ejemplo de violación |
|---|---|---|
| INV-01 | Una identidad de correo no corresponde a varias cuentas independientes. | Tres cuentas con el mismo correo normalizado. |
| INV-02 | Una reserva posee una identidad comercial única. | Dos contrataciones independientes con la misma referencia. |
| INV-03 | Una cancha no posee compromisos comerciales temporalmente incompatibles. | Dos reservas confirmadas de 18:00 a 19:00. |
| INV-04 | Toda reserva corresponde a una instalación existente. | Una reserva asociada a una cancha inexistente. |
| INV-05 | Toda contratación posee un responsable identificable. | Una reserva sin titular comercial. |
| INV-06 | Una reserva expirada no conserva una retención vigente. | Un horario bloqueado indefinidamente después de vencer. |
| INV-07 | Una confirmación no puede ignorar su anticipo mínimo. | Confirmar $90.000 con un pago efectivo de $5.000. |
| INV-08 | Los importes monetarios de los movimientos son positivos. | Pago ordinario por -$40.000. |
| INV-09 | Una misma transacción externa no genera ingresos duplicados. | Reconocer dos veces una transferencia de $50.000. |
| INV-10 | Las devoluciones ejecutadas y comprometidas no superan el dinero susceptible de restitución. | Aprobar $120.000 cuando solo pueden devolverse $100.000. |
| INV-11 | Los comprobantes pendientes no se reconocen como dinero efectivo. | Reducir un saldo utilizando una evidencia no aprobada. |
| INV-12 | Los compromisos promocionales no superan los límites establecidos. | 21 utilizaciones para una promoción limitada a 20. |
| INV-13 | Los cambios de tarifa no alteran automáticamente precios históricos. | Cambiar 100 reservas de $65.000 a $80.000. |
| INV-14 | Una reserva no presenta resultados comerciales terminales contradictorios. | Estar simultáneamente cancelada y finalizada. |
| INV-15 | Una reserva no posee resultados operativos incompatibles. | Registrar asistencia válida e inasistencia definitiva sin revisión autorizada. |
| INV-16 | La eliminación de autorizaciones impide nuevas operaciones no permitidas. | Un operador conserva acceso a una sede retirada de sus asignaciones. |
| INV-17 | Los fallos de notificaciones no duplican ni revierten operaciones válidas. | Crear otro pago al reenviar un correo. |
| INV-18 | Los registros históricos financieros conservan su trazabilidad. | Eliminar un pago para corregir un saldo. |
| INV-19 | Los reportes no multiplican importes por relaciones múltiples. | Contabilizar $300.000 a partir de un pago real de $50.000. |
| INV-20 | Las operaciones críticas conservan evidencia obligatoria de auditoría. | Modificar una tarifa sin identificar la operación responsable. |
| INV-21 | Los indicadores temporales no descuentan varias veces el mismo intervalo bloqueado. | Descontar ocho horas cuando dos mantenimientos superpuestos cubren seis. |
| INV-22 | Una operación rechazada no modifica recursos ajenos o no autorizados. | Rechazar una cancelación después de haber liberado la cancha de otro cliente. |

---

# 6. Registro consolidado de ambigüedades intencionales

## 6.1. Puntos pendientes de la Parte 1

Se mantienen las referencias originales para evitar crear identificadores diferentes para una misma decisión comercial.

| ID | Asunto pendiente | Reglas o funcionalidades afectadas | Riesgo |
|---|---|---|---|
| PA-01 | Duraciones, intervalos de preparación y extensiones de reservas. | RN-09, RN-10, RN-23, RN-46 | Incompatibilidades temporales y cálculos incorrectos de precios. |
| PA-02 | Reservas para personas sin cuenta registrada. | HU-15, INV-05 | Identidades duplicadas y ausencia de titular comercial. |
| PA-03 | Reservas recurrentes y acuerdos de horarios periódicos. | RN-06, HU-14 | Acaparamiento de disponibilidad y contratación futura. |
| PA-04 | Cierres y cancelaciones por circunstancias climáticas. | RN-37, RN-40 | Reclamaciones y pérdidas económicas. |
| PA-05 | Transferencia de titularidad y asistencia de terceros. | HU-21, RN-46 | Conflictos de responsabilidad y acceso a datos. |
| PA-06 | Restricciones por abuso de reservas, cancelaciones e inasistencias. | CB-38, HU-37 | Acaparamiento comercial y sanciones injustificadas. |
| PA-07 | Correcciones administrativas de errores operativos o financieros. | RN-08, TR-X01 a TR-X10 | Alteración indebida del historial. |
| PA-08 | Contrataciones que incluyen varias canchas simultáneamente. | HU-14, RN-14 | Compromisos parciales e inconsistencias económicas. |

Todos los asuntos de esta tabla conservan la condición de **Punto a aclarar con el cliente**.

---

## PA-09. Horarios que atraviesan la medianoche

**Declaración del cliente:**

> Los viernes hay bastante movimiento. Estamos considerando dejar algunas canchas abiertas hasta la una de la mañana, especialmente durante diciembre.

**Punto a aclarar con el cliente:**

- ¿Una contratación podrá comenzar a las 23:30 y terminar a las 00:30?
- ¿A qué día comercial se asignará ese servicio?
- ¿Qué tarifa se aplicará si existe un precio diferente después de medianoche?
- ¿Cómo se contabilizará en los cierres diarios?

**Escenario pendiente:**

Una reserva de $90.000 comienza el viernes 22 de enero a las 23:30 y termina el sábado 23 de enero a las 00:30.

No se ha definido si deberá asignarse íntegramente al viernes, al sábado o distribuirse entre ambos días para los distintos reportes.

**Impacto:** RN-09, RN-22, RN-23, RN-50, RN-52.

---

## PA-10. Reglas de cancelación para reservas reprogramadas

**Declaración del cliente:**

> Un cliente podría cambiar su reserva para la próxima semana y después cancelarla para recuperar todo el dinero. No sé si deberíamos permitir eso.

**Punto a aclarar con el cliente:**

¿La anticipación para calcular una devolución posterior a una reprogramación deberá medirse respecto al horario original, al nuevo horario o mediante condiciones específicas para reservas modificadas?

**Escenario pendiente:**

Felipe contrata una reserva y paga $90.000.

La reprograma válidamente 25 horas antes del inicio original.

Luego solicita cancelar el nuevo horario, que todavía está a siete días de distancia.

La política definitiva deberá determinar el tratamiento financiero de este caso.

**Impacto:** RN-37, RN-43, RN-45.

---

## PA-11. Comprobantes pendientes próximos a vencer

**Declaración del cliente:**

> A veces el cliente envía la transferencia a tiempo, pero nuestro contador está ocupado y tarda en revisarla. No debería perder la cancha por culpa nuestra.

**Punto a aclarar con el cliente:**

- ¿Presentar un comprobante antes del vencimiento otorga algún periodo adicional de retención?
- ¿Qué duración tendría ese periodo?
- ¿Qué sucede si el comprobante es falso?
- ¿Cómo se evita que esta excepción sea utilizada para bloquear horarios?

**Escenario pendiente:**

La reserva vence a las 14:15.

Felipe presenta un comprobante por $30.000 a las 14:13.

El analista lo revisa a las 14:22 y determina que es válido.

La regla general vigente no permite confirmar una reserva expirada. Se debe decidir si existirá una excepción comercial formal.

**Impacto:** RN-15, RN-17, RN-18, RN-36.

---

## PA-12. Reutilización comercial de anticipos

**Declaración del cliente:**

> Cuando alguien cancela, algunas veces nos pide que le guardemos el dinero para jugar otro día en vez de devolverle la plata.

**Punto a aclarar con el cliente:**

¿Se permitirá mantener saldos a favor reutilizables entre reservas?

En caso afirmativo:

- ¿Tendrán vencimiento?
- ¿Se podrán transferir a otro cliente?
- ¿Será posible solicitar su devolución posteriormente?
- ¿Cómo afectarán los reportes financieros?

**Escenario pendiente:**

Felipe tiene derecho a una devolución de $60.000.

Solicita utilizar $40.000 para una reserva nueva y conservar los $20.000 restantes para otra ocasión.

La política ordinaria actual contempla devolución, no una billetera comercial reutilizable.

**Impacto:** RN-35, RN-38, RN-41.

---

## PA-13. Responsabilidad por contracargos o pagos revertidos

**Declaración del cliente:**

> Una vez nos apareció un dinero recibido y después el banco revirtió la transferencia. El cliente ya había jugado.

**Punto a aclarar con el cliente:**

¿Qué tratamiento comercial y financiero deberá darse a un pago previamente aprobado que posteriormente sea revertido por su proveedor?

**Escenario pendiente:**

Una reserva de $90.000 fue finalizada y pagada completamente.

Dos días después, se revierte una transferencia de $60.000.

No se ha definido si corresponde crear una obligación pendiente, restringir al cliente, registrar una pérdida o aplicar otro procedimiento financiero.

**Impacto:** RN-31, RN-35, RN-48, RN-52.

---

## PA-14. Excepciones para clientes empresariales

**Declaración del cliente:**

> Algunas empresas nos contratan varias horas y pagan al finalizar el mes. Nos interesa mantener esos acuerdos.

**Punto a aclarar con el cliente:**

- ¿Existirán clientes empresariales con crédito?
- ¿Quién podrá autorizarlos?
- ¿Qué límites económicos tendrán?
- ¿Qué ocurrirá si no pagan a tiempo?
- ¿Se modificará el anticipo mínimo para estos clientes?

**Escenario pendiente:**

Una empresa solicita diez servicios deportivos por un total de $950.000 sin entregar ningún anticipo y promete pagar en 30 días.

La política ordinaria actual exige un anticipo del 30% y pago total antes del servicio.

Cualquier excepción deberá aprobarse formalmente.

**Impacto:** RN-16, RN-17, RN-34.

---

## PA-15. Corrección de reportes de periodos cerrados

**Declaración del cliente:**

> Si ya cerramos enero y en febrero descubrimos un error de enero, debemos saber cómo reflejarlo sin dañar los reportes entregados.

**Punto a aclarar con el cliente:**

¿Una corrección financiera deberá modificar los indicadores históricos del periodo original o reconocerse como un ajuste del periodo actual?

**Escenario pendiente:**

El reporte de enero registra ingresos por $28.400.000.

El 10 de febrero se descubre que un movimiento de enero por $80.000 fue reconocido incorrectamente.

El cliente todavía no ha definido el procedimiento de corrección del reporte entregado.

**Impacto:** RN-52, RN-53, RN-54.

---

## PA-16. Roles múltiples y conflictos de responsabilidad

**Declaración del cliente:**

> En las sedes pequeñas, la misma persona puede trabajar en recepción y también encargarse de temas financieros.

**Punto a aclarar con el cliente:**

- ¿Una cuenta podrá poseer varios roles simultáneamente?
- ¿Qué permisos prevalecerán cuando existan responsabilidades contradictorias?
- ¿Podrá una persona registrar y aprobar operaciones de terceros?
- ¿Qué operaciones exigirán necesariamente dos personas diferentes?
- ¿Cómo se determinará el alcance por sede cuando existan varios roles?

**Escenario pendiente:**

Un empleado registra 20 pagos de clientes durante la mañana como operador.

Durante la tarde trabaja como analista financiero y solicita aprobar esos mismos 20 registros.

Debe definirse si existe una separación obligatoria entre la persona que registra y la persona que aprueba, incluso cuando posea ambos roles.

La prohibición de aprobar los propios pagos o solicitudes de devolución personales continúa vigente.

**Impacto:** RN-04, RN-05, HU-27, HU-40.

---

# 7. Clasificación de decisiones pendientes

| ID | Ambigüedad | Criticidad | Momento máximo recomendado de resolución |
|---|---|---|---|
| PA-01 | Duraciones y preparación | Crítica | Antes de SP-02 |
| PA-02 | Clientes sin cuenta | Alta | Antes de SP-01 |
| PA-03 | Recurrencia | Alta | Antes de SP-03 |
| PA-04 | Condiciones climáticas | Alta | Antes de SP-04 |
| PA-05 | Titularidad y asistencia | Media | Antes de SP-03 |
| PA-06 | Abuso comercial | Crítica | Antes de SP-03 |
| PA-07 | Correcciones administrativas | Crítica | Antes de SP-03 |
| PA-08 | Reservas de múltiples canchas | Crítica | Antes de SP-02 |
| PA-09 | Cruce de medianoche | Alta | Antes de SP-02 |
| PA-10 | Cancelaciones tras reprogramaciones | Alta | Antes de SP-03 |
| PA-11 | Comprobantes próximos al vencimiento | Crítica | Antes de SP-03 |
| PA-12 | Saldos a favor | Alta | Antes de SP-04 |
| PA-13 | Pagos revertidos | Alta | Antes de SP-04 |
| PA-14 | Crédito empresarial | Alta | Antes de SP-03 |
| PA-15 | Correcciones de periodos cerrados | Media | Antes de SP-05 |
| PA-16 | Roles múltiples | Crítica | Antes de SP-01 |

Las ampliaciones comerciales derivadas de PA-03, PA-08, PA-12 y PA-14 no se considerarán automáticamente incluidas en el producto inicial hasta que se apruebe su alcance.

---

# 8. Entrevista de levantamiento de requerimientos

El desarrollador deberá preparar una reunión de aclaración con el cliente ficticio antes de consolidar las decisiones que condicionen el diseño del sistema.

## 8.1. Ejercicio de análisis de requerimientos

| ID | Actividad requerida | Entregable |
|---|---|---|
| ACT-01 | Identificar cuáles ambigüedades modifican la estructura del dominio. | Matriz de impacto. |
| ACT-02 | Identificar cuáles decisiones pueden producir inconsistencias financieras. | Registro de riesgos financieros. |
| ACT-03 | Formular preguntas adicionales para cada punto crítico. | Cuestionario de levantamiento. |
| ACT-04 | Presentar al menos dos alternativas para cada decisión crítica. | Documento comparativo. |
| ACT-05 | Explicar las consecuencias comerciales de cada alternativa. | Registro de decisiones. |
| ACT-06 | Identificar las historias afectadas por cada respuesta. | Matriz de trazabilidad. |
| ACT-07 | Incorporar criterios de aceptación adicionales cuando corresponda. | Backlog actualizado. |
| ACT-08 | Documentar los cambios de alcance que sean aprobados. | Nueva versión del SRS. |

## 8.2. Preguntas que el desarrollador deberá justificar

Estas preguntas no deben responderse únicamente desde la perspectiva técnica.

| ID | Pregunta |
|---|---|
| AN-01 | ¿Qué diferencia existe entre una reserva pendiente y una reserva confirmada desde la perspectiva comercial? |
| AN-02 | ¿Es suficiente impedir reservas con exactamente la misma hora de inicio? |
| AN-03 | ¿Qué ocurre con el dinero recibido cuando una reserva pierde vigencia? |
| AN-04 | ¿Cómo distinguirás una solicitud repetida de una nueva contratación legítima? |
| AN-05 | ¿Qué consecuencias tiene permitir que el cliente modifique directamente un estado comercial? |
| AN-06 | ¿Qué información económica debe permanecer intacta después de modificar una tarifa? |
| AN-07 | ¿Cómo evitarás que una operación fallida de reprogramación perjudique al cliente? |
| AN-08 | ¿Qué diferencias existen entre dinero recibido, valor contratado y valor de servicios prestados? |
| AN-09 | ¿Cómo se distinguirá una retención vencida de una contratación todavía válida? |
| AN-10 | ¿Qué información histórica deberá mantenerse si un empleado abandona la empresa? |
| AN-11 | ¿Cuáles son las consecuencias de permitir devoluciones simultáneas? |
| AN-12 | ¿Por qué una notificación exitosa no demuestra necesariamente que una reserva fue confirmada? |
| AN-13 | ¿Puede una reserva estar confirmada y simultáneamente afectada por un mantenimiento? |
| AN-14 | ¿Qué diferencias existen entre la autorización para consultar una reserva y la autorización para modificarla? |
| AN-15 | ¿Qué decisiones requieren aprobación del cliente y cuáles corresponden exclusivamente al desarrollador? |

---

**FIN DE LA PARTE 3 DE 8**