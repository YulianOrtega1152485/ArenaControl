# Parte 6 de 8
# SRS — Reportes empresariales, ejercicios SQL y datos de prueba

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-006  
**Versión:** 1.0  
**Documentos relacionados:** SRS-AC-001 a SRS-AC-005  
**Motor de base de datos:** PostgreSQL  
**Estado:** Especificación analítica y banco de ejercicios de evaluación

---

# 1. Objetivo del módulo analítico

Arena Norte necesita convertir sus registros operativos en información que permita tomar decisiones comerciales, identificar irregularidades financieras y evaluar el aprovechamiento de sus instalaciones.

El módulo analítico deberá demostrar que el desarrollador domina consultas relacionales más allá de las operaciones CRUD habituales.

## 1.1. Competencias técnicas que deberán evaluarse

| ID | Competencia |
|---|---|
| COM-SQL-01 | Filtrado de registros mediante condiciones simples y compuestas. |
| COM-SQL-02 | Ordenamiento determinista. |
| COM-SQL-03 | Manejo de valores nulos. |
| COM-SQL-04 | Relaciones mediante INNER JOIN. |
| COM-SQL-05 | Relaciones mediante LEFT JOIN. |
| COM-SQL-06 | Agrupaciones y funciones de agregación. |
| COM-SQL-07 | Filtrado de resultados agrupados. |
| COM-SQL-08 | Agregaciones condicionales. |
| COM-SQL-09 | Subconsultas escalares. |
| COM-SQL-10 | Subconsultas correlacionadas. |
| COM-SQL-11 | Comprobación de existencia e inexistencia de registros relacionados. |
| COM-SQL-12 | Expresiones de tabla comunes — CTE. |
| COM-SQL-13 | Funciones de ventana. |
| COM-SQL-14 | Rankings y resolución de empates. |
| COM-SQL-15 | Acumulaciones y comparaciones temporales. |
| COM-SQL-16 | Operaciones sobre fechas e intervalos. |
| COM-SQL-17 | Identificación y consolidación de intervalos superpuestos. |
| COM-SQL-18 | Prevención de multiplicación de registros en consultas relacionales. |
| COM-SQL-19 | Análisis de planes de ejecución. |
| COM-SQL-20 | Evaluación de rendimiento mediante volúmenes representativos. |

No se proporcionarán consultas SQL resueltas, expresiones del ORM, vistas materializadas ni diseños físicos de tablas.

---

# 2. Convenciones analíticas

## 2.1. Reglas de interpretación

| ID | Convención |
|---|---|
| ANA-01 | Los periodos se interpretarán en America/Bogota. |
| ANA-02 | Las fechas calendario de inicio y finalización de un periodo se consideran incluidas. |
| ANA-03 | Los resultados monetarios se expresarán en COP. |
| ANA-04 | Los porcentajes visibles se redondearán a dos decimales. |
| ANA-05 | Los cálculos intermedios conservarán precisión suficiente. |
| ANA-06 | Los denominadores iguales a cero producirán indicadores no aplicables, no porcentajes ficticios. |
| ANA-07 | Los pagos pendientes y rechazados no se contabilizarán como dinero recibido. |
| ANA-08 | Las devoluciones solicitadas y aprobadas no se contabilizarán como dinero devuelto hasta su ejecución. |
| ANA-09 | Los reportes deberán respetar la autorización por sede y recurso. |
| ANA-10 | Los resultados esperados de este documento se calcularán exclusivamente sobre el conjunto de datos principal de la sección 5. |
| ANA-11 | Los escenarios adversariales de la sección 7 son independientes y no deberán incorporarse simultáneamente al conjunto principal. |
| ANA-12 | Los reportes históricos utilizarán la información disponible al corte solicitado, conforme a las políticas de reconstrucción histórica aprobadas. |
| ANA-13 | Las horas efectivamente utilizadas se medirán inicialmente mediante la duración contratada de servicios finalizados, no mediante sensores de presencia. |
| ANA-14 | Los resultados monetarios no deberán depender de cuántas notificaciones, comprobantes o eventos de auditoría tenga una reserva. |
| ANA-15 | Los rankings deberán indicar el criterio utilizado y resolver los empates mediante un orden documentado. |

## 2.2. Definición de indicadores

| ID | Indicador | Definición |
|---|---|---|
| KPI-01 | Valor contratado | Suma de los precios finales de las reservas incluidas en el conjunto evaluado. |
| KPI-02 | Dinero recibido | Suma de pagos efectivos reconocidos según la fecha efectiva del movimiento. |
| KPI-03 | Dinero devuelto | Suma de devoluciones efectivamente ejecutadas. |
| KPI-04 | Flujo neto de dinero | Dinero recibido menos dinero devuelto. |
| KPI-05 | Valor de servicios prestados | Suma de precios contratados de reservas finalizadas. |
| KPI-06 | Saldo por cobrar | Obligaciones económicas vigentes todavía no satisfechas. |
| KPI-07 | Devoluciones pendientes aprobadas | Importe autorizado que todavía no fue efectivamente restituido. |
| KPI-08 | Penalizaciones | Importes que la empresa puede conservar conforme a las políticas comerciales aplicadas. |
| KPI-09 | Capacidad operativa | Duración total de los horarios autorizados de funcionamiento. |
| KPI-10 | Tiempo bloqueado | Duración efectiva de la unión de restricciones operativas dentro del horario comercial. |
| KPI-11 | Capacidad comercializable | Capacidad operativa menos tiempo efectivamente bloqueado. |
| KPI-12 | Utilización efectiva | Horas correspondientes a servicios finalizados divididas entre horas comercializables, multiplicadas por 100. |
| KPI-13 | Ocupación comprometida histórica | Duración de servicios finalizados, inasistencias y reservas todavía confirmadas compatibles con la capacidad comercializable, dividida entre dicha capacidad. |
| KPI-14 | Tasa de cancelación | Reservas canceladas divididas entre reservas registradas del conjunto, multiplicadas por 100. |
| KPI-15 | Tasa de inasistencia | Inasistencias divididas entre servicios finalizados más inasistencias, multiplicadas por 100. |
| KPI-16 | Ticket promedio | Valor de servicios prestados dividido entre cantidad de servicios finalizados. |
| KPI-17 | Variación absoluta | Valor del periodo nuevo menos valor del periodo anterior. |
| KPI-18 | Variación porcentual | Variación absoluta dividida entre valor del periodo anterior, multiplicada por 100. |
| KPI-19 | Cliente recurrente | Cliente con dos o más servicios finalizados dentro del periodo evaluado, para efectos de estos reportes. |
| KPI-20 | Tiempo promedio de verificación | Promedio del tiempo transcurrido entre presentación y resolución de comprobantes financieros. |

### ANA-16. Diferencia entre flujo de dinero e ingresos por servicios

La empresa no deberá utilizar indistintamente el dinero recibido, el valor contratado y el valor de servicios prestados.

Una reserva de $90.000 para febrero, con un anticipo de $30.000 recibido en enero, representa:

- $90.000 de valor contratado.
- $30.000 de dinero recibido durante enero.
- $60.000 de saldo pendiente.
- $0 de servicios prestados durante enero.

El módulo no constituye un sistema de contabilidad general ni deberá presentar automáticamente estos indicadores como utilidad empresarial.

---

# 3. Reportes empresariales obligatorios

---

## REP-01. Ocupación y utilización por instalación

**Solicitante:** Laura Ramírez, administradora de operaciones.

**Pregunta empresarial:** ¿Qué instalaciones presentan menor aprovechamiento de su capacidad disponible?

**Trazabilidad:** HU-35, RN-49, RN-50, RN-51, EP-67.

### Filtros

- Fecha inicial y final.
- Sede.
- Cancha.
- Tipo de deporte.
- Agrupación por día, cancha o sede.

### Información requerida

| Campo | Descripción |
|---|---|
| Sede | Establecimiento correspondiente. |
| Cancha | Instalación evaluada. |
| Horas operativas | Horario total autorizado. |
| Horas bloqueadas | Tiempo efectivamente no comercializable. |
| Horas comercializables | Capacidad disponible para contratación. |
| Horas comprometidas | Horas de compromisos válidos según KPI-13. |
| Horas utilizadas | Horas correspondientes a servicios finalizados. |
| Tasa de ocupación | Porcentaje de ocupación comprometida. |
| Tasa de utilización | Porcentaje de utilización efectiva. |

### Complejidad exigida

- Relaciones entre instalaciones, horarios, reservas y mantenimientos.
- Agregaciones temporales.
- Consolidación de bloqueos superpuestos.
- Inclusión de instalaciones sin reservas.
- Manejo de capacidad igual a cero.

### Resultado esperado con los datos principales

Durante enero de 2027:

| Sede | Horas operativas | Bloqueadas | Comercializables | Comprometidas | Utilizadas | Utilización |
|---|---:|---:|---:|---:|---:|---:|
| SED-01 | 1.581 | 4 | 1.577 | 8 | 7 | 0,44% |
| SED-02 | 1.581 | 23 | 1.558 | 5 | 5 | 0,32% |
| SED-03 | 930 | 16 | 914 | 5 | 4 | 0,44% |
| **Total** | **4.092** | **43** | **4.049** | **18** | **16** | **0,40%** |

La baja utilización se debe a que el conjunto de prueba es deliberadamente pequeño.

---

## REP-02. Flujo financiero por sede

**Solicitante:** Miguel Contreras, analista financiero.

**Pregunta empresarial:** ¿Cuánto dinero recibió y devolvió realmente cada establecimiento durante el periodo?

**Trazabilidad:** HU-36, RN-52, RN-53, EP-68.

### Filtros

- Periodo financiero.
- Sede.
- Cancha.
- Medio de pago.

### Información requerida

- Cantidad de pagos efectivos.
- Total recibido.
- Cantidad de devoluciones ejecutadas.
- Total devuelto.
- Flujo neto.
- Participación porcentual sobre el flujo empresarial.

### Restricciones

Los movimientos se asignarán al periodo de su fecha efectiva.

Los pagos anticipados para servicios de febrero podrán formar parte del flujo financiero de enero.

### Resultado esperado — enero de 2027

| Sede | Recibido | Devuelto | Flujo neto |
|---|---:|---:|---:|
| SED-01 | $693.000 | $19.000 | $674.000 |
| SED-02 | $540.000 | $125.000 | $415.000 |
| SED-03 | $340.000 | $0 | $340.000 |
| **Total** | **$1.573.000** | **$144.000** | **$1.429.000** |

---

## REP-03. Desempeño comercial por cancha

**Solicitante:** Carlos Mendoza, gerente general.

**Pregunta empresarial:** ¿Cuáles instalaciones generan mayor movimiento económico y cuáles presentan menor utilización?

### Información requerida

- Cantidad de reservas.
- Servicios finalizados.
- Cancelaciones.
- Inasistencias.
- Valor de servicios prestados.
- Ticket promedio.
- Dinero recibido.
- Dinero devuelto.
- Flujo neto.
- Utilización efectiva.

### Complejidad exigida

El reporte deberá combinar indicadores que utilizan bases temporales diferentes.

La fecha del servicio y la fecha de recepción del dinero deberán poder distinguirse.

### Resultado esperado — enero de 2027

| Cancha | Servicios finalizados | Valor prestado | Recibido | Devuelto | Flujo neto |
|---|---:|---:|---:|---:|---:|
| CAN-01 | 3 | $230.000 | $280.000 | $0 | $280.000 |
| CAN-02 | 2 | $180.000 | $240.000 | $0 | $240.000 |
| CAN-03 | 2 | $133.000 | $173.000 | $19.000 | $154.000 |
| CAN-04 | 2 | $110.000 | $130.000 | $0 | $130.000 |
| CAN-05 | 2 | $130.000 | $160.000 | $30.000 | $130.000 |
| CAN-06 | 1 | $95.000 | $250.000 | $95.000 | $155.000 |
| CAN-07 | 1 | $50.000 | $65.000 | $0 | $65.000 |
| CAN-08 | 3 | $225.000 | $275.000 | $0 | $275.000 |
| **Total** | **16** | **$1.153.000** | **$1.573.000** | **$144.000** | **$1.429.000** |

---

## REP-04. Cuentas por cobrar

**Solicitante:** Miguel Contreras.

**Pregunta empresarial:** ¿Qué reservas mantienen obligaciones económicas pendientes?

**Trazabilidad:** HU-28, HU-38, EP-69.

### Filtros

- Fecha de corte.
- Sede.
- Cliente.
- Estado comercial.
- Importe mínimo pendiente.

### Información requerida

- Referencia de reserva.
- Cliente.
- Fecha del servicio.
- Precio contratado.
- Pagos efectivos.
- Saldo exigible.
- Estado comercial.

### Resultado esperado al 31 de enero de 2027

| Reserva | Cliente | Precio | Recibido | Pendiente | Estado |
|---|---|---:|---:|---:|---|
| RES-023 | Felipe | $65.000 | $20.000 | $45.000 | Confirmada |
| RES-024 | Camila | $90.000 | $30.000 | $60.000 | Confirmada |
| RES-025 | Elena | $55.000 | $0 | $55.000 | Pendiente |
| RES-030 | Camila | $95.000 | $30.000 | $65.000 | Confirmada |

### Totales

- Saldo de reservas confirmadas: $170.000.
- Importe pendiente de una retención todavía no confirmada: $55.000.
- Importe pendiente total de ambas categorías: $225.000.

Las reservas pendientes no deberán presentarse como cuentas por cobrar firmes equivalentes a obligaciones de reservas confirmadas.

RES-026 está confirmada, pero totalmente pagada. Por tanto, no deberá incluirse entre las reservas con saldo pendiente.

---

## REP-05. Devoluciones y obligaciones de restitución

**Solicitante:** Miguel Contreras.

**Pregunta empresarial:** ¿Cuánto dinero debe restituir Arena Norte y qué devoluciones superaron su plazo?

### Información requerida

- Reserva relacionada.
- Importe susceptible de restitución.
- Importe solicitado.
- Importe aprobado.
- Importe ejecutado.
- Fecha límite.
- Días hábiles de retraso.
- Responsable de aprobación.

### Resultado esperado al cierre de enero

| Concepto | Cantidad | Importe |
|---|---:|---:|
| Devoluciones ejecutadas | 3 | $144.000 |
| Aprobadas pendientes de ejecución | 2 | $35.000 |
| Solicitadas pendientes de aprobación | 1 | $30.000 |
| Aprobadas vencidas | 1 | $15.000 |
| Total de restituciones pendientes | 3 | $65.000 |

Las devoluciones vencidas forman parte de las aprobadas pendientes; no deberán sumarse nuevamente.

---

## REP-06. Cancelaciones, inasistencias y penalizaciones

**Solicitante:** Laura Ramírez.

**Pregunta empresarial:** ¿Qué proporción de contrataciones no termina en un servicio prestado y qué consecuencias económicas genera?

### Información requerida

- Reservas registradas para el periodo.
- Cantidad por estado.
- Cancelaciones por categoría.
- Inasistencias.
- Penalizaciones reconocidas.
- Devoluciones correspondientes.
- Tasas de cancelación e inasistencia.

### Resultado esperado — servicios programados en enero

| Estado | Cantidad |
|---|---:|
| Finalizadas | 16 |
| Canceladas | 5 |
| Inasistencias | 2 |
| Expiradas | 1 |
| **Total** | **24** |

Indicadores:

- Tasa de cancelación: 20,83%.
- Tasa de inasistencia: 11,11%.
- Penalizaciones por cancelación: $45.000.
- Penalizaciones por inasistencia: $36.000.
- Penalizaciones totales: $81.000.

### Restricción

El reporte no deberá interpretar toda reserva cancelada como un cliente que actuó incorrectamente.

Las cancelaciones atribuibles a la empresa deberán distinguirse de las voluntarias.

---

## REP-07. Ranking de clientes

**Solicitante:** Carlos Mendoza.

**Pregunta empresarial:** ¿Qué clientes utilizan con mayor frecuencia los establecimientos?

### Métricas solicitadas

- Reservas registradas.
- Servicios finalizados.
- Cancelaciones.
- Inasistencias.
- Valor de servicios prestados.
- Frecuencia de utilización.
- Última fecha de servicio.

### Resultado esperado — enero de 2027

Ordenado por servicios finalizados y, en caso de empate, por identificador de cliente.

| Cliente | Reservas | Finalizadas | Valor prestado |
|---|---:|---:|---:|
| Santiago | 6 | 4 | $275.000 |
| Elena | 4 | 4 | $288.000 |
| Felipe | 5 | 3 | $230.000 |
| Diego | 4 | 3 | $180.000 |
| Camila | 5 | 2 | $180.000 |
| Valentina | 0 | 0 | $0 |

### Restricciones

- Valentina deberá aparecer cuando se solicite el reporte incluyendo clientes sin actividad.
- Los criterios de ranking deberán poder cambiarse entre cantidad de servicios y valor contratado.
- Este reporte no constituye una decisión automática de sanción.

---

## REP-08. Demanda por día de la semana y franja horaria

**Solicitante:** Laura Ramírez.

**Pregunta empresarial:** ¿En qué momentos conviene ajustar tarifas o lanzar promociones?

### Franjas analíticas iniciales

| ID | Franja | Intervalo |
|---|---|---|
| FR-01 | Mañana | 06:00–12:00 |
| FR-02 | Tarde | 12:00–18:00 |
| FR-03 | Noche | 18:00–23:00 |

Estas franjas son agrupaciones analíticas y no sustituyen las franjas tarifarias.

### Información requerida

- Día de la semana.
- Franja.
- Sede.
- Cantidad de servicios finalizados.
- Horas utilizadas.
- Horas comercializables.
- Utilización porcentual.
- Ticket promedio.

### Resultado esperado — enero

| Franja | Servicios finalizados | Valor prestado |
|---|---:|---:|
| Mañana | 2 | $125.000 |
| Tarde | 0 | $0 |
| Noche | 14 | $1.028.000 |

Cuando una reserva atraviese varias franjas, los minutos deberán atribuirse proporcionalmente para los indicadores temporales.

La forma de atribuir cantidades de reservas será documentada para no duplicar la cantidad total de contrataciones.

---

## REP-09. Impacto operativo del mantenimiento

**Solicitante:** Andrés Villamizar, coordinador deportivo.

**Pregunta empresarial:** ¿Cuánto tiempo comercial pierde la empresa debido a restricciones operativas?

### Información requerida

- Cantidad de mantenimientos.
- Duración programada.
- Duración efectiva.
- Tiempo dentro del horario comercial.
- Tiempo bloqueado sin duplicaciones.
- Reservas afectadas.
- Estimación económica de capacidad no comercializable.

### Resultado esperado

| Cancha | Tiempo bloqueado comercial |
|---|---:|
| CAN-01 | 4 horas |
| CAN-04 | 17 horas |
| CAN-05 | 2 horas |
| CAN-06 | 4 horas |
| CAN-07 | 1 hora |
| CAN-08 | 15 horas |
| **Total** | **43 horas** |

### Estimación económica

Utilizando exclusivamente las tarifas base:

| Cancha | Horas | Tarifa base | Valor potencial |
|---|---:|---:|---:|
| CAN-01 | 4 | $65.000 | $260.000 |
| CAN-04 | 17 | $55.000 | $935.000 |
| CAN-05 | 2 | $65.000 | $130.000 |
| CAN-06 | 4 | $95.000 | $380.000 |
| CAN-07 | 1 | $50.000 | $50.000 |
| CAN-08 | 15 | $75.000 | $1.125.000 |
| **Total** | **43** | | **$2.880.000** |

Los $2.880.000 representan capacidad potencial valorada a tarifa base.

No deberán presentarse como pérdidas reales demostradas, pues no existe evidencia de que todas esas horas hubieran sido contratadas.

---

## REP-10. Conciliación de medios de pago

**Solicitante:** Miguel Contreras.

**Pregunta empresarial:** ¿Qué proporción de dinero ingresa mediante efectivo, transferencias y billeteras digitales?

### Información requerida

- Medio de pago.
- Cantidad de movimientos.
- Importe efectivo.
- Comprobantes pendientes.
- Comprobantes rechazados.
- Referencias financieras duplicadas detectadas.
- Participación sobre el dinero recibido.

### Resultado esperado — enero

| Medio | Pagos efectivos | Dinero recibido |
|---|---:|---:|
| Efectivo | 24 | $1.323.000 |
| Transferencia bancaria | 7 | $200.000 |
| Billetera digital | 2 | $50.000 |
| **Total** | **33** | **$1.573.000** |

El pago bancario adicional de $25.000 registrado el 31 de diciembre no forma parte del periodo de enero.

---

## REP-11. Comparación financiera entre periodos

**Solicitante:** Carlos Mendoza.

**Pregunta empresarial:** ¿Cómo cambia el movimiento financiero entre periodos?

### Información requerida

- Periodo anterior.
- Periodo actual.
- Valor de cada periodo.
- Variación absoluta.
- Variación porcentual.
- Indicador de comparabilidad.

### Resultado esperado

Comparando diciembre de 2026 con enero de 2027, exclusivamente sobre el conjunto principal:

| Indicador | Diciembre | Enero |
|---|---:|---:|
| Dinero recibido | $25.000 | $1.573.000 |
| Dinero devuelto | $0 | $144.000 |
| Flujo neto | $25.000 | $1.429.000 |

Variación del flujo neto:

- Diferencia absoluta: $1.404.000.
- Variación porcentual: 5.616%.

Este crecimiento no representa una tendencia empresarial real, debido a que diciembre solamente contiene un movimiento en los datos de prueba.

El desarrollador deberá distinguir el resultado matemático de su interpretación comercial.

---

## REP-12. Rendimiento del proceso de verificación financiera

**Solicitante:** Laura Ramírez y Miguel Contreras.

**Pregunta empresarial:** ¿Cuánto tiempo tarda la empresa en resolver los comprobantes presentados?

### Información requerida

- Cantidad de comprobantes presentados.
- Cantidad aprobada.
- Cantidad rechazada.
- Cantidad pendiente.
- Importe declarado por estado.
- Tiempo promedio de resolución.
- Comprobantes pendientes asociados a reservas vencidas.
- Verificaciones que ocurrieron después del vencimiento de una retención.

### Resultado esperado sobre todo el conjunto principal

| Estado | Cantidad | Importe declarado |
|---|---:|---:|
| Aprobado | 10 | $275.000 |
| Rechazado | 2 | $35.000 |
| Pendiente | 2 | $40.000 |
| **Total** | **14** | **$350.000** |

El importe aprobado corresponde al total reconocido mediante medios externos desde diciembre hasta el corte de enero.

---

## REP-13. Auditoría de operaciones sensibles

**Solicitante:** Sebastián Duarte.

**Pregunta empresarial:** ¿Quién ejecutó las operaciones críticas y qué cambios produjo?

### Filtros

- Actor.
- Tipo de operación.
- Recurso.
- Fecha.
- Resultado.
- Sede autorizada.

### Información requerida

- Identificador del evento.
- Actor.
- Recurso afectado.
- Valores relevantes anteriores y posteriores.
- Resultado.
- Fecha de ejecución.
- Identificador de seguimiento.

### Complejidad exigida

El reporte deberá permitir reconstruir cronológicamente una operación comercial sin depender exclusivamente del estado actual del recurso.

### Escenario esperado

Una tarifa cambia de $65.000 a $70.000 y después a $80.000.

Deberá ser posible identificar ambos cambios, incluso cuando el valor vigente sea únicamente $80.000.

La consulta ordinaria no deberá exponer secretos ni información financiera ajena al alcance del investigador.

---

## REP-14. Resumen ejecutivo empresarial

**Solicitante:** Carlos Mendoza.

**Pregunta empresarial:** ¿Cuál es el estado general de la empresa durante el periodo seleccionado?

Este reporte combina indicadores de los anteriores sin duplicar operaciones.

### Resultado esperado — enero de 2027

| Indicador | Resultado |
|---|---:|
| Reservas con servicio programado en enero | 24 |
| Servicios finalizados | 16 |
| Cancelaciones | 5 |
| Inasistencias | 2 |
| Expiraciones | 1 |
| Valor contratado de reservas con servicio en enero | $1.738.000 |
| Valor de servicios prestados | $1.153.000 |
| Dinero recibido durante enero | $1.573.000 |
| Dinero devuelto durante enero | $144.000 |
| Flujo neto de dinero | $1.429.000 |
| Penalizaciones | $81.000 |
| Ticket promedio de servicios finalizados | $72.062,50 |
| Tasa de cancelación | 20,83% |
| Tasa de inasistencia | 11,11% |
| Horas comercializables | 4.049 |
| Horas utilizadas | 16 |
| Utilización efectiva | 0,40% |
| Cuentas por cobrar de reservas confirmadas al cierre | $170.000 |
| Devoluciones aprobadas pendientes | $35.000 |
| Devoluciones aprobadas vencidas | $15.000 |

---

# 4. Requisitos técnicos de los reportes

| ID | Requisito |
|---|---|
| REP-R01 | Los filtros deberán aplicarse de manera consistente a resultados y totales. |
| REP-R02 | Los recursos fuera del alcance autorizado no deberán intervenir en los cálculos visibles. |
| REP-R03 | Los reportes deberán incluir instalaciones sin actividad cuando corresponda al propósito del indicador. |
| REP-R04 | Los valores nulos deberán distinguirse de los valores iguales a cero. |
| REP-R05 | Los rankings deberán conservar resultados deterministas ante empates. |
| REP-R06 | La combinación de pagos y devoluciones no deberá multiplicar importes. |
| REP-R07 | Los bloqueos superpuestos no deberán descontarse varias veces. |
| REP-R08 | Los indicadores temporales deberán utilizar la zona horaria del negocio. |
| REP-R09 | Los resultados deberán permitir identificar el periodo y momento de generación. |
| REP-R10 | Los reportes deberán indicar la unidad de cada indicador. |
| REP-R11 | Los resultados exportados deberán ser consistentes con los resultados consultados, si no existen cambios intermedios. |
| REP-R12 | Las consultas complejas deberán contar con evidencia de planes de ejecución. |
| REP-R13 | Los reportes no deberán depender de recorrer individualmente cada registro desde la aplicación cuando ello produzca procesamiento injustificado. |
| REP-R14 | La ausencia de operaciones deberá producir resultados válidos. |
| REP-R15 | Las estimaciones deberán distinguirse de movimientos económicos reales. |
| REP-R16 | Los porcentajes deberán calcularse a partir de valores sin redondeos intermedios innecesarios. |
| REP-R17 | Los totales empresariales no se obtendrán promediando porcentajes individuales sin considerar sus denominadores. |
| REP-R18 | Las exportaciones deberán respetar los límites establecidos en QRY-05. |
| REP-R19 | Los informes históricos deberán identificar las políticas comerciales utilizadas cuando sean relevantes para interpretar sus resultados. |
| REP-R20 | Las consultas realizadas sobre información cambiante deberán conservar coherencia suficiente para no presentar totales contradictorios dentro de una misma respuesta. |

---

# 5. Conjunto principal de datos de prueba

## 5.1. Condiciones de ejecución

**Identificador del conjunto:** DATASET-AC-01.

**Fecha y hora de corte:** 31 de enero de 2027, 23:59:59.

**Zona horaria:** America/Bogota.

**Estado:** datos sintéticos válidos destinados a pruebas funcionales y ejercicios SQL.

### Convenciones especiales

| ID | Convención |
|---|---|
| DP-C01 | Todas las fechas sin año explícito corresponden a 2027, salvo indicación contraria. |
| DP-C02 | Los importes de las tablas de datos se expresan en miles de COP para facilitar su lectura. |
| DP-C03 | Un valor monetario de 65 representa $65.000 COP. |
| DP-C04 | Todos los servicios del conjunto principal tienen una duración de 60 minutos. |
| DP-C05 | Esta selección de duraciones no resuelve PA-01. |
| DP-C06 | Las tres sedes se encuentran activas durante todo enero. |
| DP-C07 | Las ocho canchas conservan sus tarifas base originales durante enero, salvo las condiciones tarifarias especiales expresamente indicadas. |
| DP-C08 | No existen horarios excepcionales durante enero, excepto los bloqueos de mantenimiento especificados. |
| DP-C09 | Los estados indicados corresponden al momento de corte. |
| DP-C10 | Los registros históricos deberán interpretarse como datos previamente generados por operaciones válidas. No se deberán introducir mediante endpoints públicos que prohíban operaciones retroactivas. |
| DP-C11 | Los ejemplos no resuelven políticas sobre recurrencia, múltiples canchas, crédito empresarial o clientes sin cuenta. |
| DP-C12 | El conjunto principal es independiente de los ejemplos utilizados en las Partes 2 a 5. Los identificadores reutilizados no implican que se trate de las mismas operaciones. |

---

# 5.2. Usuarios

## DP-01. Clientes

| ID | Nombre | Apellido | Correo | Estado | Verificado |
|---|---|---|---|---|---|
| USR-001 | Felipe | Hernández | felipe@example.com | active | Sí |
| USR-002 | Camila | Torres | camila@example.com | active | Sí |
| USR-003 | Santiago | Pérez | santiago@example.com | active | Sí |
| USR-004 | Diego | Ramírez | diego@example.com | active | Sí |
| USR-005 | Elena | Martínez | elena@example.com | active | Sí |
| USR-006 | Valentina | García | valentina@example.com | active | Sí |
| USR-007 | Nicolás | Rojas | nicolas@example.com | pending_verification | No |
| USR-008 | Mariana | Suárez | mariana@example.com | suspended | Sí |
| USR-009 | Juan | Contreras | juan@example.com | inactive | Sí |

### Observaciones

- Todos los clientes del USR-001 al USR-005 poseen actividad comercial.
- Valentina es una cliente activa sin reservas.
- Nicolás permite probar cuentas pendientes de verificación.
- Mariana permite probar suspensión.
- Juan permite probar desactivación.
- Las cuentas se consideran creadas antes del 31 de diciembre de 2026.

## DP-02. Empleados

| ID | Nombre | Rol | Alcance | Estado |
|---|---|---|---|---|
| USR-010 | Daniela Rojas | operator | SED-01 | active |
| USR-011 | Andrés Villamizar | operator | SED-02 | active |
| USR-012 | Natalia Gómez | operator | SED-03 | active |
| USR-013 | Kevin Duarte | operator | SED-01 y SED-02 | active |
| USR-014 | Laura Ramírez | operations_admin | SED-01, SED-02 y SED-03 | active |
| USR-020 | Miguel Contreras | finance_analyst | Empresarial | active |
| USR-021 | Paula Mendoza | finance_analyst | Empresarial | active |
| USR-030 | Sebastián Duarte | system_admin | Técnico empresarial | active |
| USR-031 | Ricardo Mora | operator | SED-01 | inactive |

Total de usuarios del conjunto: 18.

Total de clientes: 9.

Total de empleados: 9.

Los teléfonos y credenciales de acceso deberán generarse como datos ficticios válidos conforme a las políticas de seguridad.

---

# 5.3. Infraestructura deportiva

## DP-03. Sedes

| ID | Nombre | Horario diario |
|---|---|---|
| SED-01 | Arena Atalaya | 06:00–23:00 |
| SED-02 | Arena Guaimaral | 06:00–23:00 |
| SED-03 | Arena Caobos | 07:00–22:00 |

Los horarios anteriores se aplican los siete días de la semana durante el periodo evaluado.

## DP-04. Canchas

| ID | Sede | Nombre | Deporte | Capacidad | Tarifa base |
|---|---|---|---|---:|---:|
| CAN-01 | SED-01 | La Bombonera | Fútbol 5 | 10 | 65 |
| CAN-02 | SED-01 | El Monumental | Fútbol 7 | 14 | 90 |
| CAN-03 | SED-01 | Wembley | Fútbol 5 | 10 | 70 |
| CAN-04 | SED-02 | Central Pádel | Pádel | 4 | 55 |
| CAN-05 | SED-02 | Premier Pádel | Pádel | 4 | 65 |
| CAN-06 | SED-02 | Maracaná | Fútbol 7 | 14 | 95 |
| CAN-07 | SED-03 | Madison Square | Baloncesto | 10 | 50 |
| CAN-08 | SED-03 | Camp Nou | Fútbol 5 | 10 | 75 |

---

# 5.4. Tarifas y promociones

## DP-05. Tarifas base

Se utilizará una tarifa base por cada cancha, correspondiente al importe indicado en DP-04.

Todas estarán vigentes desde el 1 de diciembre de 2026 y no tendrán fecha de finalización dentro del conjunto principal.

## DP-06. Tarifas especiales

| ID | Cancha | Tipo | Condición | Precio/hora |
|---|---|---|---|---:|
| TAR-009 | CAN-01 | weekly | Viernes, 18:00–22:00, vigente durante enero | 85 |
| TAR-010 | CAN-01 | specific_date | 15 de enero, 19:00–21:00 | 100 |

El 15 de enero de 2027 corresponde a viernes.

Por tanto, una reserva de CAN-01 entre las 19:00 y las 20:00 de ese día deberá utilizar TAR-010.

## DP-07. Promociones

| ID | Código | Descuento | Canchas | Vigencia | Límite |
|---|---|---:|---|---|---:|
| PROM-01 | ENERO10 | 10% | CAN-03 | Enero completo | 20 |
| PROM-02 | PADEL20 | 20% | CAN-04 y CAN-05 | Febrero completo | 50 |

### Utilizaciones

| ID | Promoción | Reserva | Estado |
|---|---|---|---|
| RED-001 | PROM-01 | RES-014 | Consumida |

Al corte de enero:

- PROM-01 posee una utilización definitiva.
- PROM-01 posee cero utilizaciones retenidas.
- PROM-01 conserva 19 utilizaciones disponibles antes de considerar su vencimiento.
- PROM-02 todavía no ha iniciado su vigencia.
- PROM-02 posee cero utilizaciones.

---

# 5.5. Reservas

## DP-08. Registro principal

Los siguientes importes se expresan en miles de COP.

| Reserva | Cliente | Cancha | Fecha del servicio | Hora | Estado | Precio final |
|---|---|---|---|---|---|---:|
| RES-001 | USR-001 | CAN-01 | 05-ene | 18:00–19:00 | completed | 65 |
| RES-002 | USR-002 | CAN-02 | 05-ene | 19:00–20:00 | completed | 90 |
| RES-003 | USR-003 | CAN-04 | 06-ene | 18:00–19:00 | completed | 55 |
| RES-004 | USR-001 | CAN-05 | 07-ene | 19:00–20:00 | cancelled | 65 |
| RES-005 | USR-002 | CAN-03 | 08-ene | 18:00–19:00 | no_show | 70 |
| RES-006 | USR-003 | CAN-06 | 09-ene | 20:00–21:00 | completed | 95 |
| RES-007 | USR-004 | CAN-07 | 10-ene | 10:00–11:00 | completed | 50 |
| RES-008 | USR-005 | CAN-08 | 10-ene | 11:00–12:00 | completed | 75 |
| RES-009 | USR-001 | CAN-01 | 11-ene | 18:00–19:00 | cancelled | 65 |
| RES-010 | USR-002 | CAN-02 | 12-ene | 19:00–20:00 | cancelled | 90 |
| RES-011 | USR-003 | CAN-04 | 13-ene | 18:00–19:00 | expired | 55 |
| RES-012 | USR-004 | CAN-05 | 14-ene | 18:00–19:00 | completed | 65 |
| RES-013 | USR-001 | CAN-01 | 15-ene | 19:00–20:00 | completed | 100 |
| RES-014 | USR-005 | CAN-03 | 15-ene | 20:00–21:00 | completed | 63 |
| RES-015 | USR-002 | CAN-06 | 16-ene | 18:00–19:00 | cancelled | 95 |
| RES-016 | USR-003 | CAN-06 | 16-ene | 19:00–20:00 | cancelled | 95 |
| RES-017 | USR-004 | CAN-07 | 17-ene | 10:00–11:00 | no_show | 50 |
| RES-018 | USR-005 | CAN-08 | 18-ene | 18:00–19:00 | completed | 75 |
| RES-019 | USR-001 | CAN-01 | 20-ene | 18:00–19:00 | completed | 65 |
| RES-020 | USR-002 | CAN-02 | 20-ene | 19:00–20:00 | completed | 90 |
| RES-021 | USR-003 | CAN-04 | 21-ene | 18:00–19:00 | completed | 55 |
| RES-022 | USR-004 | CAN-05 | 22-ene | 18:00–19:00 | completed | 65 |
| RES-023 | USR-001 | CAN-01 | 02-feb | 19:00–20:00 | confirmed | 65 |
| RES-024 | USR-002 | CAN-02 | 03-feb | 19:00–20:00 | confirmed | 90 |
| RES-025 | USR-005 | CAN-04 | 04-feb | 18:00–19:00 | pending | 55 |
| RES-026 | USR-004 | CAN-08 | 05-feb | 18:00–19:00 | confirmed | 75 |
| RES-027 | USR-005 | CAN-08 | 04-ene | 18:00–19:00 | completed | 75 |
| RES-028 | USR-003 | CAN-03 | 20-ene | 18:00–19:00 | completed | 70 |
| RES-029 | USR-001 | CAN-05 | 06-feb | 19:00–20:00 | expired | 65 |
| RES-030 | USR-002 | CAN-06 | 07-feb | 19:00–20:00 | confirmed | 95 |

## DP-09. Fechas de creación

| Reserva | Creación |
|---|---|
| RES-001 | 04-ene, 10:00 |
| RES-002 | 04-ene, 10:00 |
| RES-003 | 05-ene, 10:00 |
| RES-004 | 05-ene, 10:00 |
| RES-005 | 07-ene, 10:00 |
| RES-006 | 08-ene, 10:00 |
| RES-007 | 09-ene, 10:00 |
| RES-008 | 09-ene, 10:00 |
| RES-009 | 09-ene, 10:00 |
| RES-010 | 10-ene, 10:00 |
| RES-011 | 12-ene, 10:00 |
| RES-012 | 13-ene, 10:00 |
| RES-013 | 14-ene, 10:00 |
| RES-014 | 14-ene, 10:00 |
| RES-015 | 14-ene, 10:00 |
| RES-016 | 14-ene, 10:00 |
| RES-017 | 16-ene, 10:00 |
| RES-018 | 17-ene, 10:00 |
| RES-019 | 19-ene, 10:00 |
| RES-020 | 19-ene, 10:00 |
| RES-021 | 20-ene, 10:00 |
| RES-022 | 21-ene, 10:00 |
| RES-023 | 28-ene, 10:00 |
| RES-024 | 29-ene, 10:00 |
| RES-025 | 31-ene, 23:50 |
| RES-026 | 30-ene, 10:00 |
| RES-027 | 31-dic-2026, 10:00 |
| RES-028 | 19-ene, 10:00 |
| RES-029 | 30-ene, 10:00 |
| RES-030 | 31-ene, 10:00 |

### Reglas de generación de información complementaria

- Todas las retenciones iniciales vencen 15 minutos después de la creación.
- Las reservas con anticipo suficiente antes del vencimiento se consideran confirmadas al reconocerse dicho anticipo.
- RES-011 expira el 12 de enero a las 10:15.
- RES-029 expira el 30 de enero a las 10:15.
- RES-025 vence el 1 de febrero a las 00:05 y todavía se encuentra pendiente al momento del corte.
- Las reservas iniciadas mediante un primer pago bancario o billetera digital se consideran realizadas en línea.
- RES-025 y RES-029 también se consideran realizadas en línea.
- Las restantes se consideran registradas presencialmente por el operador principal de su sede.

## DP-10. Resumen comercial

| Estado | Cantidad total |
|---|---:|
| completed | 16 |
| cancelled | 5 |
| no_show | 2 |
| expired | 2 |
| confirmed | 4 |
| pending | 1 |
| **Total** | **30** |

Valor contratado acumulado de las 30 reservas: $2.183.000.

Valor contratado de las 24 reservas con servicio programado durante enero: $1.738.000.

---

# 5.6. Pagos efectivos

## DP-11. Registro de movimientos

Todos los importes están expresados en miles de COP.

| ID | Reserva | Medio | Fecha efectiva | Hora | Importe |
|---|---|---|---|---|---:|
| PAY-001 | RES-001 | bank_transfer | 04-ene | 10:04 | 20 |
| PAY-002 | RES-001 | cash | 05-ene | 16:00 | 45 |
| PAY-003 | RES-002 | bank_transfer | 04-ene | 10:04 | 30 |
| PAY-004 | RES-002 | cash | 05-ene | 16:00 | 60 |
| PAY-005 | RES-003 | cash | 05-ene | 10:05 | 55 |
| PAY-006 | RES-004 | cash | 05-ene | 10:05 | 30 |
| PAY-007 | RES-005 | bank_transfer | 07-ene | 10:04 | 40 |
| PAY-008 | RES-006 | cash | 08-ene | 10:05 | 95 |
| PAY-009 | RES-007 | cash | 09-ene | 10:05 | 50 |
| PAY-010 | RES-008 | cash | 09-ene | 10:05 | 75 |
| PAY-011 | RES-009 | cash | 09-ene | 10:05 | 30 |
| PAY-012 | RES-010 | cash | 10-ene | 10:05 | 30 |
| PAY-013 | RES-011 | bank_transfer | 13-ene | 11:00 | 20 |
| PAY-014 | RES-012 | cash | 13-ene | 10:05 | 65 |
| PAY-015 | RES-013 | bank_transfer | 14-ene | 10:04 | 30 |
| PAY-016 | RES-013 | cash | 15-ene | 16:00 | 40 |
| PAY-017 | RES-013 | cash | 15-ene | 17:00 | 30 |
| PAY-018 | RES-014 | cash | 14-ene | 10:05 | 63 |
| PAY-019 | RES-015 | cash | 14-ene | 10:05 | 95 |
| PAY-020 | RES-016 | cash | 14-ene | 10:05 | 30 |
| PAY-021 | RES-017 | cash | 16-ene | 10:05 | 15 |
| PAY-022 | RES-018 | cash | 17-ene | 10:05 | 75 |
| PAY-023 | RES-019 | cash | 19-ene | 10:05 | 65 |
| PAY-024 | RES-020 | digital_wallet | 19-ene | 10:04 | 30 |
| PAY-025 | RES-020 | cash | 20-ene | 16:00 | 60 |
| PAY-026 | RES-021 | cash | 20-ene | 10:05 | 55 |
| PAY-027 | RES-022 | cash | 21-ene | 10:05 | 65 |
| PAY-028 | RES-023 | digital_wallet | 28-ene | 10:04 | 20 |
| PAY-029 | RES-024 | bank_transfer | 29-ene | 10:04 | 30 |
| PAY-030 | RES-026 | cash | 30-ene | 10:05 | 75 |
| PAY-031 | RES-027 | bank_transfer | 31-dic-2026 | 10:04 | 25 |
| PAY-032 | RES-027 | cash | 04-ene | 16:00 | 50 |
| PAY-033 | RES-028 | cash | 19-ene | 10:05 | 70 |
| PAY-034 | RES-030 | bank_transfer | 31-ene | 10:04 | 30 |

### Información complementaria

- Todos los pagos de esta tabla han sido efectivamente reconocidos.
- Los pagos en efectivo son registrados por el operador principal de la sede correspondiente.
- Las transferencias y billeteras digitales son reconocidas después de verificar sus comprobantes.
- Los pagos externos ordinarios son reconocidos a las 10:05 de su fecha efectiva.
- PAY-013 constituye una excepción: se reconoce a las 11:10 del 13 de enero.
- PAY-013 no reactiva RES-011, porque dicha reserva expiró el día anterior.
- PAY-031 pertenece financieramente a diciembre de 2026.

## DP-12. Totales de control

| Concepto | Resultado |
|---|---:|
| Pagos efectivos totales | 34 |
| Dinero recibido acumulado | $1.598.000 |
| Pagos efectivos de enero | 33 |
| Dinero recibido en enero | $1.573.000 |
| Pagos efectivos de diciembre | 1 |
| Dinero recibido en diciembre | $25.000 |

---

# 5.7. Comprobantes financieros

## DP-13. Comprobantes aprobados

| ID | Reserva | Pago generado | Proveedor | Referencia | Importe |
|---|---|---|---|---|---:|
| CMP-001 | RES-001 | PAY-001 | BANCO_DEMO | TRX-001 | 20 |
| CMP-002 | RES-002 | PAY-003 | BANCO_DEMO | TRX-002 | 30 |
| CMP-003 | RES-005 | PAY-007 | BANCO_DEMO | TRX-003 | 40 |
| CMP-004 | RES-011 | PAY-013 | BANCO_DEMO | TRX-004 | 20 |
| CMP-005 | RES-013 | PAY-015 | BANCO_DEMO | TRX-005 | 30 |
| CMP-006 | RES-020 | PAY-024 | WALLET_DEMO | WAL-001 | 30 |
| CMP-007 | RES-023 | PAY-028 | WALLET_DEMO | WAL-002 | 20 |
| CMP-008 | RES-024 | PAY-029 | BANCO_DEMO | TRX-006 | 30 |
| CMP-009 | RES-027 | PAY-031 | BANCO_DEMO | TRX-007 | 25 |
| CMP-010 | RES-030 | PAY-034 | BANCO_DEMO | TRX-008 | 30 |

### Tiempos de verificación

- CMP-001 a CMP-010, excepto CMP-004: presentados a las 10:04:30 y aprobados a las 10:05:00 de la fecha efectiva del pago.
- CMP-004: presentado el 13 de enero a las 11:02 y aprobado a las 11:10.
- Todos son aprobados por USR-020.
- Cada comprobante posee una referencia financiera y un archivo de prueba ficticio.

## DP-14. Comprobantes no reconocidos

| ID | Reserva | Estado | Importe | Presentación | Resolución |
|---|---|---|---:|---|---|
| CMP-011 | RES-024 | pending_review | 20 | 31-ene, 17:00 | Sin resolver |
| CMP-012 | RES-025 | pending_review | 20 | 31-ene, 23:55 | Sin resolver |
| CMP-013 | RES-028 | rejected | 10 | 19-ene, 10:02 | 19-ene, 10:04 |
| CMP-014 | RES-026 | rejected | 25 | 30-ene, 10:02 | 30-ene, 10:04 |

CMP-013 y CMP-014 son rechazados por USR-021 debido a referencias que no corresponden a transferencias verificadas.

No deberán generarse pagos efectivos a partir de estos cuatro comprobantes.

## DP-15. Totales de control

- 14 comprobantes.
- 10 aprobados.
- 2 rechazados.
- 2 pendientes.
- $350.000 declarados.
- $275.000 aprobados.
- $35.000 rechazados.
- $40.000 pendientes.

Tiempo total de resolución de los doce comprobantes resueltos: 990 segundos.

Tiempo promedio de resolución: 82,5 segundos.

---

# 5.8. Cancelaciones e inasistencias

## DP-16. Cancelaciones

| Reserva | Cancelación | Categoría | Pagado | Penalización | Restitución |
|---|---|---|---:|---:|---:|
| RES-004 | 06-ene, 10:00 | Voluntaria anticipada | 30 | 0 | 30 |
| RES-009 | 11-ene, 08:00 | Voluntaria intermedia | 30 | 15 | 15 |
| RES-010 | 12-ene, 16:00 | Voluntaria tardía | 30 | 30 | 0 |
| RES-015 | 16-ene, 17:00 | Fallo empresarial | 95 | 0 | 95 |
| RES-016 | 16-ene, 17:00 | Fallo empresarial | 30 | 0 | 30 |

### Verificación de reglas

RES-004:

- Anticipación: 33 horas.
- Devolución: 100% del dinero recibido.

RES-009:

- Anticipación: 10 horas.
- Devolución: 50% del dinero recibido.

RES-010:

- Anticipación: 3 horas.
- Devolución: 0%.

RES-015 y RES-016:

- Cancelaciones causadas por una avería eléctrica.
- Aplicación de RN-40.
- Devolución total de los pagos efectivos.

## DP-17. Inasistencias

| Reserva | Declaración | Precio | Pagado | Penalización | Restitución |
|---|---|---:|---:|---:|---:|
| RES-005 | 08-ene, 19:05 | 70 | 40 | 21 | 19 |
| RES-017 | 17-ene, 11:05 | 50 | 15 | 15 | 0 |

Los importes pendientes del servicio no prestado dejan de ser exigibles conforme a RN-47.

---

# 5.9. Devoluciones

## DP-18. Registro de solicitudes

| ID | Reserva | Solicitado | Aprobado | Ejecutado | Estado |
|---|---|---:|---:|---:|---|
| DEV-001 | RES-004 | 30 | 30 | 30 | executed |
| DEV-002 | RES-005 | 19 | 19 | 19 | executed |
| DEV-003 | RES-009 | 15 | 15 | 0 | approved |
| DEV-004 | RES-011 | 20 | 20 | 0 | approved |
| DEV-005 | RES-015 | 95 | 95 | 95 | executed |
| DEV-006 | RES-016 | 30 | — | 0 | requested |

## DP-19. Cronología de devoluciones

| ID | Solicitud | Aprobación | Fecha límite | Ejecución |
|---|---|---|---|---|
| DEV-001 | 06-ene | 06-ene | 13-ene | 07-ene |
| DEV-002 | 08-ene | 08-ene | 15-ene | 11-ene |
| DEV-003 | 11-ene | 11-ene | 18-ene | — |
| DEV-004 | 13-ene | 28-ene | 04-feb | — |
| DEV-005 | 16-ene | 18-ene | 25-ene | 19-ene |
| DEV-006 | 16-ene | — | — | — |

### Calendario de evaluación

Para este conjunto se consideran hábiles los días de lunes a viernes, sin fechas adicionales no laborables configuradas.

Esta condición es una simplificación de los datos de prueba y no pretende representar el calendario oficial de festivos colombianos.

Las devoluciones aprobadas son autorizadas por USR-020 y las ejecutadas son registradas por USR-021.

## DP-20. Totales de devoluciones

| Concepto | Importe |
|---|---:|
| Total solicitado | $209.000 |
| Total aprobado, incluyendo ejecutadas | $179.000 |
| Total efectivamente ejecutado | $144.000 |
| Aprobado pendiente de ejecución | $35.000 |
| Solicitado pendiente de aprobación | $30.000 |
| Pendiente de restitución total | $65.000 |

---

# 5.10. Mantenimientos y bloqueos

## DP-21. Intervenciones operativas

| ID | Cancha | Fecha | Inicio | Finalización | Tipo |
|---|---|---|---|---|---|
| MAN-001 | CAN-06 | 16-ene | 17:00 | 21:00 | emergency_closure |
| MAN-002 | CAN-01 | 20-ene | 08:00 | 11:00 | preventive |
| MAN-003 | CAN-01 | 20-ene | 10:00 | 12:00 | corrective |
| MAN-004 | CAN-07 | 10-ene | 05:00 | 08:00 | corrective |
| MAN-005 | CAN-05 | 25-ene | 08:00 | 10:00 | preventive |
| MAN-006 | CAN-08 | 26-ene | 07:00 | 22:00 | corrective |
| MAN-007 | CAN-04 | 24-ene | 06:00 | 23:00 | preventive |

Todas las intervenciones se consideran finalizadas al momento del corte.

Para estos datos, la finalización efectiva coincide con la programada.

### Resultados temporales

- Duración bruta de los siete mantenimientos: 46 horas.
- Tiempo duplicado por superposición: 1 hora.
- Tiempo fuera del horario comercial: 2 horas.
- Tiempo comercial efectivamente bloqueado: 43 horas.

## DP-22. Reservas afectadas

| Mantenimiento | Reserva | Resolución |
|---|---|---|
| MAN-001 | RES-015 | Cancelación empresarial y devolución total |
| MAN-001 | RES-016 | Cancelación empresarial y devolución solicitada |

Los otros mantenimientos no afectan reservas previamente confirmadas del conjunto principal.

---

# 5.11. Asistencia

## DP-23. Registros de asistencia

Para cada una de las 16 reservas finalizadas deberá existir evidencia válida de asistencia.

Se utilizarán las siguientes convenciones:

- Hora de llegada: diez minutos antes del inicio contratado.
- Hora de finalización registrada: cinco minutos después del fin contratado.
- Responsable: operador principal de la sede.
- Resultado definitivo: servicio finalizado.

Las dos reservas con inasistencia deberán contar con su declaración correspondiente según DP-17.

No deberán existir registros válidos de asistencia para reservas canceladas, expiradas o pendientes.

---

# 5.12. Notificaciones

## DP-24. Notificaciones de prueba

Este conjunto complementario de notificaciones está destinado a ejercicios sobre relaciones múltiples y diagnóstico.

| ID | Reserva | Destinatario | Tipo | Estado de procesamiento | Leída |
|---|---|---|---|---|---|
| NOT-001 | RES-001 | USR-001 | reservation_confirmed | sent | Sí |
| NOT-002 | RES-001 | USR-001 | reservation_reminder | sent | Sí |
| NOT-003 | RES-002 | USR-002 | reservation_confirmed | sent | Sí |
| NOT-004 | RES-002 | USR-002 | reservation_reminder | sent | No |
| NOT-005 | RES-004 | USR-001 | reservation_cancelled | sent | Sí |
| NOT-006 | RES-005 | USR-002 | refund_requested | sent | No |
| NOT-007 | RES-013 | USR-001 | reservation_confirmed | sent | Sí |
| NOT-008 | RES-013 | USR-001 | reservation_reminder | sent | No |
| NOT-009 | RES-015 | USR-002 | maintenance_affected | sent | Sí |
| NOT-010 | RES-016 | USR-003 | maintenance_affected | failed | No |
| NOT-011 | RES-023 | USR-001 | reservation_confirmed | sent | No |
| NOT-012 | RES-024 | USR-002 | reservation_confirmed | failed | No |
| NOT-013 | RES-026 | USR-004 | reservation_confirmed | sent | No |
| NOT-014 | RES-030 | USR-002 | reservation_confirmed | queued | No |

Las notificaciones de este apartado constituyen una muestra controlada, no el historial completo de comunicaciones que habría generado el sistema durante todo el mes.

Para las pruebas integrales de RN-55 deberán generarse todos los eventos correspondientes.

### Totales de control

- Notificaciones: 14.
- Procesadas exitosamente: 11.
- Fallidas: 2.
- Pendientes de procesamiento: 1.
- Leídas: 6.
- No leídas: 8.

---

# 5.13. Sesiones y seguridad

## DP-25. Sesiones de prueba

| Sesión | Usuario | Creación | Última renovación | Estado al corte |
|---|---|---|---|---|
| SES-001 | USR-001 | 27-ene, 10:00 | 30-ene, 11:00 | active |
| SES-002 | USR-001 | 28-ene, 14:00 | 29-ene, 15:00 | revoked |
| SES-003 | USR-002 | 29-ene, 09:00 | 31-ene, 09:00 | active |
| SES-004 | USR-010 | 30-ene, 08:00 | 31-ene, 08:00 | active |
| SES-005 | USR-020 | 30-ene, 08:00 | 31-ene, 10:00 | active |
| SES-006 | USR-030 | 31-ene, 08:00 | 31-ene, 12:00 | active |
| SES-007 | USR-003 | 05-ene, 10:00 | — | expired |
| SES-008 | USR-008 | 20-ene, 10:00 | 21-ene, 08:00 | revoked |
| SES-009 | USR-001 | 31-ene, 20:00 | — | active |

SES-002 fue revocada por reutilización de refresh token.

SES-008 fue revocada como consecuencia de la suspensión de la cuenta.

SES-007 expiró al perder la capacidad de renovación, aunque todavía no hubiese alcanzado necesariamente su límite absoluto de 30 días.

No se proporcionan JWT utilizables. El desarrollador deberá generarlos mediante su propia implementación para las pruebas de autenticación.

## DP-26. Totales de sesiones

| Estado | Cantidad |
|---|---:|
| active | 6 |
| revoked | 2 |
| expired | 1 |
| **Total** | **9** |

---

# 6. Banco de 50 ejercicios SQL

## 6.1. Condiciones de evaluación

| ID | Condición |
|---|---|
| SQL-EV-01 | Cada ejercicio deberá resolverse utilizando PostgreSQL. |
| SQL-EV-02 | El desarrollador utilizará su propio diseño físico de datos. |
| SQL-EV-03 | Los nombres de tablas y columnas no se proporcionan. |
| SQL-EV-04 | El resultado deberá coincidir con el conjunto principal de datos. |
| SQL-EV-05 | Los resultados de cada ejercicio deberán verificarse mediante consultas ejecutables. |
| SQL-EV-06 | No será suficiente introducir manualmente los valores esperados en una respuesta. |
| SQL-EV-07 | Los resultados monetarios deberán expresarse en COP completos, no en miles. |
| SQL-EV-08 | Los ejercicios analíticos deberán preservar la exactitud ante nuevas filas relacionadas. |
| SQL-EV-09 | Las técnicas indicadas representan las competencias evaluadas, no consultas resueltas. |
| SQL-EV-10 | Cuando existan varias soluciones válidas, el desarrollador deberá justificar la seleccionada. |

## 6.2. Distribución por dificultad

| Nivel | Ejercicios | Cantidad |
|---|---|---:|
| 1 — Básico | SQL-01 a SQL-10 | 10 |
| 2 — Relaciones y agregaciones | SQL-11 a SQL-20 | 10 |
| 3 — Subconsultas y análisis relacional | SQL-21 a SQL-30 | 10 |
| 4 — Consultas avanzadas | SQL-31 a SQL-40 | 10 |
| 5 — Consultas empresariales complejas | SQL-41 a SQL-50 | 10 |

---

# Nivel 1 — Consultas fundamentales

## SQL-01. Clientes habilitados

**Dificultad:** básica.

**Enunciado:**

Obtener los clientes que se encuentren activos y tengan su correo verificado.

Mostrar identificador, nombre completo y correo electrónico.

**Competencia:** filtrado mediante condiciones compuestas.

**Resultado esperado:**

USR-001, USR-002, USR-003, USR-004, USR-005 y USR-006.

Total: seis clientes.

---

## SQL-02. Canchas de fútbol 5

**Enunciado:**

Consultar las canchas clasificadas como fútbol 5, ordenadas por tarifa base ascendente.

**Competencia:** filtrado y ordenamiento.

**Resultado esperado:**

| Cancha | Tarifa |
|---|---:|
| CAN-01 | $65.000 |
| CAN-03 | $70.000 |
| CAN-08 | $75.000 |

---

## SQL-03. Instalaciones económicas

**Enunciado:**

Consultar las canchas cuya tarifa base sea inferior a $70.000.

Ordenar por tarifa ascendente y después por identificador.

**Resultado esperado:**

| Cancha | Tarifa |
|---|---:|
| CAN-07 | $50.000 |
| CAN-04 | $55.000 |
| CAN-01 | $65.000 |
| CAN-05 | $65.000 |

---

## SQL-04. Reservas confirmadas

**Enunciado:**

Obtener las reservas que permanecen confirmadas al corte del conjunto principal.

Mostrar fecha del servicio y precio.

**Resultado esperado:**

RES-023, RES-024, RES-026 y RES-030.

Cantidad: cuatro.

---

## SQL-05. Reservas programadas para enero

**Enunciado:**

Consultar todas las reservas cuya fecha de prestación corresponda a enero de 2027.

No filtrar por estado.

**Resultado esperado:**

24 reservas.

Identificadores:

RES-001 a RES-022, RES-027 y RES-028.

---

## SQL-06. Reservas de importe elevado

**Enunciado:**

Obtener las reservas cuyo precio contratado sea mayor o igual a $90.000.

Ordenar por precio descendente e identificador ascendente.

**Resultado esperado:**

| Precio | Reservas |
|---|---|
| $100.000 | RES-013 |
| $95.000 | RES-006, RES-015, RES-016, RES-030 |
| $90.000 | RES-002, RES-010, RES-020, RES-024 |

Total: nueve reservas.

---

## SQL-07. Pagos en efectivo de enero

**Enunciado:**

Obtener los pagos cuyo medio sea efectivo y cuya fecha efectiva pertenezca a enero.

**Resultado esperado:**

24 movimientos por un total de $1.323.000.

---

## SQL-08. Devoluciones pendientes de ejecución

**Enunciado:**

Consultar las devoluciones que fueron aprobadas, pero todavía no ejecutadas.

**Resultado esperado:**

| Devolución | Importe |
|---|---:|
| DEV-003 | $15.000 |
| DEV-004 | $20.000 |

Total: $35.000.

---

## SQL-09. Comprobantes pendientes

**Enunciado:**

Obtener los comprobantes que todavía esperan una decisión financiera.

Ordenar por fecha de presentación ascendente.

**Resultado esperado:**

CMP-011 y CMP-012.

Importe acumulado declarado: $40.000.

---

## SQL-10. Notificaciones fallidas

**Enunciado:**

Consultar las notificaciones cuyo procesamiento terminó con un fallo.

**Resultado esperado:**

| Notificación | Reserva |
|---|---|
| NOT-010 | RES-016 |
| NOT-012 | RES-024 |

---

# Nivel 2 — Relaciones y agregaciones

## SQL-11. Catálogo con información de sede

**Enunciado:**

Obtener todas las canchas mostrando:

- Nombre de cancha.
- Nombre de sede.
- Deporte.
- Tarifa base.

Ordenar por sede e identificador de cancha.

**Competencia:** relaciones entre conceptos del dominio.

**Resultado esperado:**

Ocho registros:

- Arena Atalaya: tres.
- Arena Guaimaral: tres.
- Arena Caobos: dos.

---

## SQL-12. Cantidad de canchas por sede

**Enunciado:**

Contabilizar las canchas pertenecientes a cada sede.

**Resultado esperado:**

| Sede | Canchas |
|---|---:|
| SED-01 | 3 |
| SED-02 | 3 |
| SED-03 | 2 |

---

## SQL-13. Cantidad de reservas por cliente

**Enunciado:**

Contabilizar todas las reservas históricas de los cinco clientes con actividad.

**Resultado esperado:**

| Cliente | Reservas |
|---|---:|
| Felipe | 7 |
| Camila | 7 |
| Santiago | 6 |
| Diego | 5 |
| Elena | 5 |

Total: 30 reservas.

---

## SQL-14. Clientes incluyendo quienes nunca reservaron

**Enunciado:**

Consultar todos los clientes registrados y contabilizar sus reservas, incluyendo aquellos sin actividad.

**Competencia:** relaciones externas y manejo de ausencia de registros relacionados.

**Resultado esperado:**

| Cliente | Reservas |
|---|---:|
| Felipe | 7 |
| Camila | 7 |
| Santiago | 6 |
| Diego | 5 |
| Elena | 5 |
| Valentina | 0 |
| Nicolás | 0 |
| Mariana | 0 |
| Juan | 0 |

Deberán aparecer nueve clientes, no solamente cinco.

---

## SQL-15. Agrupación de reservas por estado

**Enunciado:**

Contabilizar las 30 reservas agrupadas por estado comercial.

**Resultado esperado:**

| Estado | Cantidad |
|---|---:|
| completed | 16 |
| cancelled | 5 |
| confirmed | 4 |
| no_show | 2 |
| expired | 2 |
| pending | 1 |

---

## SQL-16. Tarifa base promedio por sede

**Enunciado:**

Calcular la tarifa base promedio de las canchas de cada sede.

**Resultado esperado:**

| Sede | Tarifa promedio |
|---|---:|
| SED-01 | $75.000 |
| SED-02 | $71.666,67 |
| SED-03 | $62.500 |

---

## SQL-17. Total pagado por reserva

**Enunciado:**

Mostrar las 30 reservas y el dinero efectivamente recibido para cada una.

Las reservas sin pagos deberán aparecer con cero.

**Resultado de control:**

| Reserva | Pagado |
|---|---:|
| RES-001 | $65.000 |
| RES-013 | $100.000 |
| RES-023 | $20.000 |
| RES-024 | $30.000 |
| RES-025 | $0 |
| RES-029 | $0 |

Suma de todos los resultados: $1.598.000.

Cantidad de filas: 30.

---

## SQL-18. Reservas con múltiples pagos

**Enunciado:**

Identificar las reservas que poseen más de un pago efectivo.

Mostrar cantidad de pagos e importe acumulado.

**Resultado esperado:**

| Reserva | Pagos | Total |
|---|---:|---:|
| RES-001 | 2 | $65.000 |
| RES-002 | 2 | $90.000 |
| RES-013 | 3 | $100.000 |
| RES-020 | 2 | $90.000 |
| RES-027 | 2 | $75.000 |

---

## SQL-19. Valor de servicios prestados por sede

**Enunciado:**

Calcular la cantidad de servicios finalizados durante enero y su importe contratado, agrupados por sede.

**Resultado esperado:**

| Sede | Servicios | Valor |
|---|---:|---:|
| SED-01 | 7 | $543.000 |
| SED-02 | 5 | $335.000 |
| SED-03 | 4 | $275.000 |

Total: 16 servicios por $1.153.000.

---

## SQL-20. Clientes con al menos tres servicios finalizados

**Enunciado:**

Identificar los clientes que completaron tres o más servicios durante enero.

**Competencia:** filtrado posterior a agrupaciones.

**Resultado esperado:**

| Cliente | Finalizadas |
|---|---:|
| Santiago | 4 |
| Elena | 4 |
| Felipe | 3 |
| Diego | 3 |

Camila no deberá aparecer, pues solamente finalizó dos servicios.

---

# Nivel 3 — Subconsultas y análisis relacional

## SQL-21. Canchas por encima de la tarifa promedio empresarial

**Enunciado:**

Calcular la tarifa base promedio de las ocho instalaciones y obtener aquellas cuya tarifa supere dicho valor.

**Competencia:** subconsulta escalar.

**Resultado esperado:**

Tarifa promedio empresarial: $70.625.

Canchas:

- CAN-02: $90.000.
- CAN-06: $95.000.
- CAN-08: $75.000.

---

## SQL-22. Servicios con precio superior al ticket promedio

**Enunciado:**

Obtener los servicios finalizados de enero cuyo precio contratado sea superior al ticket promedio de servicios finalizados del mismo periodo.

**Resultado esperado:**

Ticket promedio: $72.062,50.

Reservas:

RES-002, RES-006, RES-008, RES-013, RES-018, RES-020 y RES-027.

---

## SQL-23. Clientes activos sin reservas

**Enunciado:**

Identificar clientes activos y verificados que nunca hayan registrado una reserva.

**Competencia:** comprobación de inexistencia de registros relacionados.

**Resultado esperado:**

USR-006 — Valentina García.

---

## SQL-24. Reservas sin pagos efectivos

**Enunciado:**

Identificar todas las reservas que no poseen ningún pago efectivamente reconocido.

No deberán considerarse comprobantes pendientes como pagos.

**Resultado esperado:**

- RES-025: pendiente, $55.000.
- RES-029: expirada, $65.000.

---

## SQL-25. Reservas canceladas con restitución pendiente

**Enunciado:**

Identificar reservas canceladas que todavía tienen importes pendientes de devolución.

Excluir devoluciones completamente ejecutadas.

**Resultado esperado:**

| Reserva | Restitución pendiente |
|---|---:|
| RES-009 | $15.000 |
| RES-016 | $30.000 |

Total: $45.000.

RES-011 no deberá aparecer porque su estado comercial es expirado, no cancelado.

---

## SQL-26. Clientes que nunca cancelaron

**Enunciado:**

Identificar los clientes que poseen al menos una reserva, pero ninguna reserva cancelada.

**Resultado esperado:**

- USR-004 — Diego Ramírez.
- USR-005 — Elena Martínez.

El ejercicio no deberá incluir clientes sin ninguna contratación.

---

## SQL-27. Clientes con actividad en todas las sedes

**Enunciado:**

Identificar los clientes que hayan contratado al menos una reserva en cada una de las tres sedes.

Se considerarán todos los estados comerciales.

**Competencia:** división relacional o comprobaciones equivalentes de existencia.

**Resultado esperado:**

USR-004 — Diego Ramírez no cumple la condición porque no posee reservas en SED-01.

USR-001, USR-002 y USR-003 tampoco cumplen porque carecen de actividad en SED-03.

USR-005 — Elena Martínez sí posee actividad en las tres sedes.

**Resultado final:** USR-005.

---

## SQL-28. Último servicio finalizado de cada cliente

**Enunciado:**

Obtener la reserva finalizada más reciente de cada cliente con actividad.

**Competencia:** subconsultas correlacionadas o mecanismos equivalentes.

**Resultado esperado:**

| Cliente | Reserva | Fecha |
|---|---|---|
| Felipe | RES-019 | 20-ene |
| Camila | RES-020 | 20-ene |
| Santiago | RES-021 | 21-ene |
| Diego | RES-022 | 22-ene |
| Elena | RES-018 | 18-ene |

---

## SQL-29. Canchas con servicios superiores al promedio de su sede

**Enunciado:**

Identificar las canchas que tengan una tarifa base superior a la tarifa promedio de las instalaciones pertenecientes a su propia sede.

**Resultado esperado:**

| Cancha | Tarifa | Promedio de sede |
|---|---:|---:|
| CAN-02 | $90.000 | $75.000 |
| CAN-06 | $95.000 | $71.666,67 |
| CAN-08 | $75.000 | $62.500 |

---

## SQL-30. Reservas confirmadas con saldo pendiente

**Enunciado:**

Obtener las reservas confirmadas cuyo dinero efectivamente recibido todavía no cubre el precio contratado.

**Resultado esperado:**

| Reserva | Precio | Recibido | Saldo |
|---|---:|---:|---:|
| RES-023 | $65.000 | $20.000 | $45.000 |
| RES-024 | $90.000 | $30.000 | $60.000 |
| RES-030 | $95.000 | $30.000 | $65.000 |

Total pendiente: $170.000.

---

# Nivel 4 — Consultas avanzadas y funciones de ventana

## SQL-31. Ranking empresarial de clientes por cantidad de reservas

**Enunciado:**

Asignar posiciones a los clientes con actividad, ordenados por cantidad total de reservas.

Los empates deberán compartir posición y la posición siguiente no tendrá saltos.

**Competencia:** funciones de ranking.

**Resultado esperado:**

| Posición | Cliente | Reservas |
|---|---|---:|
| 1 | Felipe | 7 |
| 1 | Camila | 7 |
| 2 | Santiago | 6 |
| 3 | Diego | 5 |
| 3 | Elena | 5 |

---

## SQL-32. Ranking de canchas dentro de cada sede

**Enunciado:**

Clasificar las canchas según su tarifa base descendente dentro de cada sede.

**Competencia:** funciones de ventana con particiones.

**Resultado esperado:**

| Sede | Posición | Cancha |
|---|---:|---|
| SED-01 | 1 | CAN-02 |
| SED-01 | 2 | CAN-03 |
| SED-01 | 3 | CAN-01 |
| SED-02 | 1 | CAN-06 |
| SED-02 | 2 | CAN-05 |
| SED-02 | 3 | CAN-04 |
| SED-03 | 1 | CAN-08 |
| SED-03 | 2 | CAN-07 |

---

## SQL-33. Dos clientes principales por valor de servicios prestados

**Enunciado:**

Calcular el valor total de servicios finalizados por cliente durante enero.

Obtener los dos clientes con mayor importe.

**Resultado esperado:**

| Posición | Cliente | Valor |
|---|---|---:|
| 1 | Elena | $288.000 |
| 2 | Santiago | $275.000 |

---

## SQL-34. Acumulado progresivo de pagos

**Enunciado:**

Mostrar cada pago efectivo de RES-013 ordenado cronológicamente junto con el importe acumulado recibido hasta ese momento.

**Competencia:** agregaciones mediante ventanas.

**Resultado esperado:**

| Pago | Importe | Acumulado |
|---|---:|---:|
| PAY-015 | $30.000 | $30.000 |
| PAY-016 | $40.000 | $70.000 |
| PAY-017 | $30.000 | $100.000 |

---

## SQL-35. Comparación con el servicio anterior

**Enunciado:**

Para Felipe, consultar sus servicios finalizados ordenados por fecha.

Mostrar precio del servicio, precio del servicio anterior y diferencia.

**Competencia:** desplazamiento entre filas de una ventana.

**Resultado esperado:**

| Reserva | Precio | Precio anterior | Diferencia |
|---|---:|---:|---:|
| RES-001 | $65.000 | — | — |
| RES-013 | $100.000 | $65.000 | $35.000 |
| RES-019 | $65.000 | $100.000 | -$35.000 |

---

## SQL-36. Tiempo entre servicios de un cliente

**Enunciado:**

Calcular los días calendario transcurridos entre servicios finalizados consecutivos de Elena.

**Resultado esperado:**

| Reserva | Fecha | Días desde el servicio anterior |
|---|---|---:|
| RES-027 | 04-ene | — |
| RES-008 | 10-ene | 6 |
| RES-014 | 15-ene | 5 |
| RES-018 | 18-ene | 3 |

---

## SQL-37. Participación de cada sede en el flujo neto

**Enunciado:**

Calcular el flujo neto de dinero de enero de cada sede y su participación porcentual respecto al total empresarial.

**Competencia:** agregaciones y cálculos sobre resultados globales.

**Resultado esperado:**

| Sede | Flujo neto | Participación |
|---|---:|---:|
| SED-01 | $674.000 | 47,17% |
| SED-02 | $415.000 | 29,04% |
| SED-03 | $340.000 | 23,79% |

Total empresarial: $1.429.000.

---

## SQL-38. Calendario diario de servicios finalizados

**Enunciado:**

Generar un reporte con los 31 días de enero, incluyendo aquellos en los que no se prestó ningún servicio.

Mostrar la cantidad diaria de servicios finalizados.

**Competencia:** generación de series temporales y relaciones externas.

**Resultado esperado:**

| Día | Finalizadas |
|---|---:|
| 04-ene | 1 |
| 05-ene | 2 |
| 06-ene | 1 |
| 09-ene | 1 |
| 10-ene | 2 |
| 14-ene | 1 |
| 15-ene | 2 |
| 18-ene | 1 |
| 20-ene | 3 |
| 21-ene | 1 |
| 22-ene | 1 |

Los otros 20 días deberán aparecer con cero.

Cantidad de filas: 31.

Suma: 16 servicios.

---

## SQL-39. Días de mayor actividad

**Enunciado:**

Obtener las fechas de enero que tengan la máxima cantidad diaria de servicios finalizados.

El resultado deberá admitir empates si se incorporan nuevos datos.

**Resultado esperado:**

20 de enero de 2027.

Cantidad de servicios: 3.

---

## SQL-40. Promedio de verificación de comprobantes

**Enunciado:**

Calcular el tiempo promedio, en segundos, transcurrido entre presentación y resolución de los comprobantes.

Excluir aquellos que todavía no han sido resueltos.

Mostrar además el tiempo promedio separado por estado final.

**Resultado esperado:**

| Estado | Comprobantes | Promedio |
|---|---:|---:|
| approved | 10 | 75 segundos |
| rejected | 2 | 120 segundos |
| Total | 12 | 82,5 segundos |

---

# Nivel 5 — Consultas empresariales complejas

## SQL-41. Reporte financiero sin multiplicación de relaciones

**Enunciado:**

Generar un reporte por reserva incluyendo:

- Cantidad de pagos efectivos.
- Total recibido.
- Cantidad de devoluciones ejecutadas.
- Total devuelto.
- Cantidad de notificaciones.
- Flujo neto de dinero.

El reporte deberá incluir las 30 reservas.

**Competencia:** combinación de múltiples relaciones con agregaciones independientes.

**Resultados de control:**

| Reserva | Pagos | Recibido | Devuelto | Notificaciones | Neto |
|---|---:|---:|---:|---:|---:|
| RES-001 | 2 | $65.000 | $0 | 2 | $65.000 |
| RES-005 | 1 | $40.000 | $19.000 | 1 | $21.000 |
| RES-013 | 3 | $100.000 | $0 | 2 | $100.000 |
| RES-015 | 1 | $95.000 | $95.000 | 1 | $0 |
| RES-025 | 0 | $0 | $0 | 0 | $0 |

Totales obligatorios:

- Recibido: $1.598.000.
- Devuelto: $144.000.
- Neto: $1.454.000.

**Condición de aprobación:** incorporar diez notificaciones adicionales a RES-013 no deberá modificar sus importes financieros.

---

## SQL-42. Detección de intervalos incompatibles

**Enunciado:**

Construir una consulta capaz de identificar pares de reservas comercialmente incompatibles que correspondan a la misma cancha y posean intervalos superpuestos.

No considerar una retención expirada como compromiso activo.

No devolver el mismo par dos veces en orden inverso.

**Competencia:** relaciones de un conjunto consigo mismo y comparaciones temporales.

**Resultado esperado sobre el conjunto principal:**

Cero pares incompatibles.

### Prueba adicional aislada

Introducir temporalmente los siguientes compromisos inválidos en un entorno de diagnóstico independiente:

| Reserva | Cancha | Inicio | Fin |
|---|---|---|---|
| RES-X01 | CAN-01 | 02-feb, 19:15 | 02-feb, 19:45 |
| RES-X02 | CAN-01 | 02-feb, 20:00 | 02-feb, 21:00 |

RES-023 ya ocupa CAN-01 de 19:00 a 20:00.

Resultado esperado:

- RES-023 y RES-X01 presentan conflicto.
- RES-023 y RES-X02 no presentan solapamiento.

Si las restricciones de integridad impiden introducir RES-X01, deberá probarse la consulta sobre un conjunto de diagnóstico aislado, sin desactivar protecciones de la base de datos operativa.

---

## SQL-43. Consolidación de mantenimientos superpuestos

**Enunciado:**

Calcular la duración efectiva de los bloqueos comerciales por cancha, evitando contar varias veces los periodos compartidos y excluyendo tiempo fuera del funcionamiento autorizado.

**Competencia:** análisis de intervalos temporales.

**Resultado esperado:**

| Cancha | Horas bloqueadas |
|---|---:|
| CAN-01 | 4 |
| CAN-02 | 0 |
| CAN-03 | 0 |
| CAN-04 | 17 |
| CAN-05 | 2 |
| CAN-06 | 4 |
| CAN-07 | 1 |
| CAN-08 | 15 |

Total: 43 horas.

---

## SQL-44. Disponibilidad de una cancha para una fecha futura

**Enunciado:**

Determinar los intervalos libres de CAN-01 para el 2 de febrero de 2027, considerando horarios y compromisos vigentes al corte.

**Competencia:** cálculo de intervalos disponibles a partir de restricciones temporales.

**Resultado esperado:**

Horario operativo: 06:00–23:00.

Intervalo comprometido: 19:00–20:00.

Intervalos libres:

| Inicio | Finalización | Duración |
|---|---|---:|
| 06:00 | 19:00 | 13 horas |
| 20:00 | 23:00 | 3 horas |

Disponibilidad temporal total: 16 horas.

Esto no significa que el cliente pueda contratar cualquier duración arbitraria dentro de los intervalos disponibles.

---

## SQL-45. Utilización diaria por instalación

**Enunciado:**

Obtener los indicadores de CAN-01 para el 20 de enero de 2027.

Considerar sus dos mantenimientos superpuestos y el servicio finalizado de ese día.

**Resultado esperado:**

| Indicador | Valor |
|---|---:|
| Horas operativas | 17 |
| Horas bloqueadas | 4 |
| Horas comercializables | 13 |
| Horas utilizadas | 1 |
| Horas comercializables no utilizadas | 12 |
| Utilización | 7,69% |

---

## SQL-46. Ocupación con capacidad comercializable igual a cero

**Enunciado:**

Calcular los indicadores de CAN-04 durante el 24 de enero de 2027.

**Resultado esperado:**

| Indicador | Valor |
|---|---:|
| Horas operativas | 17 |
| Horas bloqueadas | 17 |
| Horas comercializables | 0 |
| Horas utilizadas | 0 |
| Tasa de utilización | No aplicable |

No deberá devolverse una tasa ficticia de 0% ni producirse un error por división entre cero.

---

## SQL-47. Devoluciones vencidas al corte

**Enunciado:**

Identificar devoluciones aprobadas que no han sido ejecutadas y cuya fecha límite es anterior al 31 de enero de 2027.

Mostrar los días hábiles de retraso.

**Resultado esperado:**

| Devolución | Fecha límite | Importe | Días hábiles de retraso |
|---|---|---:|---:|
| DEV-003 | 18-ene | $15.000 | 9 |

DEV-004 no se encuentra vencida porque su fecha límite corresponde al 4 de febrero.

DEV-006 todavía no ha sido aprobada y no posee una fecha límite de ejecución.

---

## SQL-48. Conciliación comercial completa por reserva

**Enunciado:**

Construir un resultado que permita explicar el destino económico del dinero efectivamente recibido para cada reserva.

Deberá distinguir:

- Importe recibido.
- Importe restituido.
- Valor de servicios finalizados.
- Penalizaciones.
- Anticipos de servicios futuros.
- Restituciones pendientes.

El resultado deberá demostrar la coherencia del dinero recibido acumulado sin confundir las diferentes categorías.

**Resultado esperado sobre el conjunto completo:**

| Concepto | Importe |
|---|---:|
| Dinero recibido | $1.598.000 |
| Dinero devuelto | $144.000 |
| Dinero neto conservado | $1.454.000 |

Descomposición del dinero neto:

| Concepto | Importe |
|---|---:|
| Servicios finalizados | $1.153.000 |
| Penalizaciones | $81.000 |
| Anticipos de reservas confirmadas futuras | $155.000 |
| Restituciones todavía pendientes | $65.000 |
| **Total** | **$1.454.000** |

Este resultado solo constituye una conciliación operativa del conjunto de prueba, no un estado financiero contable completo.

---

## SQL-49. Evaluación del cumplimiento de anticipos

**Enunciado:**

Calcular el anticipo mínimo requerido para cada reserva conforme a RN-16.

Identificar las reservas confirmadas cuyo anticipo efectivo sea insuficiente.

No clasificar como incumplimientos las reservas que todavía permanecen pendientes dentro de su retención válida.

**Resultados de control:**

| Reserva | Precio | Anticipo mínimo | Recibido | Resultado |
|---|---:|---:|---:|---|
| RES-023 | $65.000 | $19.500 | $20.000 | Satisfecho |
| RES-024 | $90.000 | $27.000 | $30.000 | Satisfecho |
| RES-026 | $75.000 | $22.500 | $75.000 | Satisfecho |
| RES-030 | $95.000 | $28.500 | $30.000 | Satisfecho |

Cantidad de reservas confirmadas con anticipo insuficiente: cero.

### Prueba aislada adicional

Evaluar una contratación hipotética de $66.667.

Anticipo mínimo esperado: $20.001.

---

## SQL-50. Reporte ejecutivo integral por sede

**Dificultad:** alta.

**Enunciado:**

Generar una única consulta o conjunto coordinado de consultas que produzca una fila por sede y permita evaluar simultáneamente su desempeño comercial, financiero y operativo.

El resultado deberá incluir sedes sin actividad y conservar exactitud ante relaciones múltiples.

### Información requerida

1. Cantidad de canchas.
2. Reservas programadas para enero.
3. Servicios finalizados.
4. Cancelaciones.
5. Inasistencias.
6. Expiraciones.
7. Valor de servicios prestados.
8. Dinero recibido durante enero.
9. Dinero devuelto durante enero.
10. Flujo neto de dinero.
11. Ticket promedio.
12. Horas operativas.
13. Horas bloqueadas.
14. Horas comercializables.
15. Horas utilizadas.
16. Tasa de utilización.
17. Tasa de cancelación.
18. Tasa de inasistencia.
19. Cuentas por cobrar confirmadas al cierre.
20. Devoluciones aprobadas pendientes.

### Resultado esperado — indicadores operativos

| Indicador | SED-01 | SED-02 | SED-03 |
|---|---:|---:|---:|
| Canchas | 3 | 3 | 2 |
| Reservas de enero | 10 | 9 | 5 |
| Finalizadas | 7 | 5 | 4 |
| Canceladas | 2 | 3 | 0 |
| Inasistencias | 1 | 0 | 1 |
| Expiradas | 0 | 1 | 0 |
| Horas operativas | 1.581 | 1.581 | 930 |
| Horas bloqueadas | 4 | 23 | 16 |
| Horas comercializables | 1.577 | 1.558 | 914 |
| Horas utilizadas | 7 | 5 | 4 |
| Utilización | 0,44% | 0,32% | 0,44% |
| Cancelación | 20% | 33,33% | 0% |
| Inasistencia | 12,50% | 0% | 20% |

### Resultado esperado — indicadores financieros

| Indicador | SED-01 | SED-02 | SED-03 |
|---|---:|---:|---:|
| Valor prestado | $543.000 | $335.000 | $275.000 |
| Recibido | $693.000 | $540.000 | $340.000 |
| Devuelto | $19.000 | $125.000 | $0 |
| Flujo neto | $674.000 | $415.000 | $340.000 |
| Ticket promedio | $77.571,43 | $67.000 | $68.750 |
| Cuentas por cobrar confirmadas | $105.000 | $65.000 | $0 |
| Devoluciones aprobadas pendientes | $15.000 | $20.000 | $0 |

### Condiciones adicionales de evaluación

- Demostrar que el reporte no duplica importes por pagos, comprobantes, devoluciones o notificaciones.
- Demostrar que los porcentajes utilizan los denominadores correctos.
- Presentar evidencia del plan de ejecución.
- Medir el rendimiento antes y después de las optimizaciones justificadas.
- Ejecutar el reporte sobre el conjunto ampliado de datos.
- Verificar que los resultados empresariales coinciden con los reportes individuales.
- Aplicar restricciones de alcance cuando el solicitante no posea acceso empresarial completo.

Este ejercicio representa la evaluación principal del módulo de consultas avanzadas.

---

# 7. Banco independiente de datos adversariales

**Identificador:** DATASET-AC-02.

Los siguientes escenarios no constituyen registros válidos para cargar simultáneamente en la base de datos principal.

Cada escenario deberá ejecutarse de manera aislada, utilizando un estado inicial controlado.

## DP-ADV-01. Colisión de reservas idénticas

| Solicitud | Cliente | Cancha | Fecha | Intervalo |
|---|---|---|---|---|
| A | Felipe | CAN-01 | 10-feb | 19:00–20:00 |
| B | Camila | CAN-01 | 10-feb | 19:00–20:00 |

**Condición:** ambas solicitudes concurrentes.

**Resultado:** una única retención efectiva.

---

## DP-ADV-02. Solapamientos parciales

Reserva inicial: CAN-01 de 18:00 a 19:00.

| Solicitud | Resultado temporal |
|---|---|
| 17:30–18:30 | Incompatible |
| 18:30–19:30 | Incompatible |
| 18:15–18:45 | Incompatible |
| 17:00–20:00 | Incompatible |
| 17:00–18:00 | Sin solapamiento |
| 19:00–20:00 | Sin solapamiento |

Las duraciones se consideran autorizadas exclusivamente para evaluar la detección temporal.

---

## DP-ADV-03. Retención exactamente vencida

- Creación: 10:00:00.
- Vencimiento: 10:15:00.
- Precio: $90.000.
- Pago efectivo: $30.000.

| Momento de comprobación | Resultado temporal |
|---|---|
| 10:14:59 | Confirmación temporalmente admisible |
| 10:15:00 | Confirmación rechazada |
| 10:15:01 | Confirmación rechazada |

---

## DP-ADV-04. Anticipo insuficiente por un peso

| Precio | Anticipo requerido | Pago | Resultado |
|---|---:|---:|---|
| $90.000 | $27.000 | $26.999 | Insuficiente |
| $90.000 | $27.000 | $27.000 | Suficiente |
| $66.667 | $20.001 | $20.000 | Insuficiente |
| $66.667 | $20.001 | $20.001 | Suficiente |

---

## DP-ADV-05. Pagos monetariamente inválidos

| Entrada | Resultado |
|---|---|
| -50000 | Rechazada |
| 0 | Rechazada |
| 50000,75 | Rechazada |
| Valor booleano verdadero | Rechazada |
| Texto no numérico | Rechazada |
| 50000 | Potencialmente válida |

La última entrada deberá superar también las demás validaciones comerciales.

---

## DP-ADV-06. Pago duplicado

| Solicitud | Proveedor | Referencia | Importe |
|---|---|---|---:|
| A | BANCO_DEMO | DUP-001 | $40.000 |
| B | BANCO_DEMO | DUP-001 | $40.000 |
| C | BANCO_ALTERNO | DUP-001 | $40.000 |

A y B representan una misma transacción y no podrán generar dos reconocimientos.

C corresponde a un contexto financiero diferente y deberá evaluarse según la validez de su propia transacción.

---

## DP-ADV-07. Pagos concurrentes sobre saldo restante

Reserva: $90.000.

Pagos efectivos previos: $70.000.

Dos operadores intentan registrar concurrentemente $20.000 cada uno.

**Resultado ordinario esperado:** no se aceptan voluntariamente ambos pagos como si cada uno dispusiera independientemente del saldo completo.

Los importes efectivamente recibidos por canales externos deberán tratarse conforme a RN-33.

---

## DP-ADV-08. Devoluciones sobre fondos comprometidos

- Dinero recibido: $100.000.
- Devuelto: $30.000.
- Aprobado pendiente: $40.000.

| Nueva devolución | Resultado |
|---|---|
| $30.000 | Potencialmente aprobable |
| $30.001 | No aprobable |
| $60.000 | No aprobable |

---

## DP-ADV-09. Última utilización promocional

- Promoción: 20%.
- Límite: 50.
- Consumidas: 48.
- Retenidas: 1.
- Disponibles: 1.

Diez clientes intentan utilizar la promoción simultáneamente.

**Resultado:** como máximo una nueva utilización retenida válida.

---

## DP-ADV-10. Cambio de precio después de cotizar

| Evento | Importe |
|---|---:|
| Cotización inicial | $65.000 |
| Tarifa modificada | $75.000 |
| Precio aceptado por cliente | $65.000 |

**Resultado:** conflicto de precio; no establecer un compromiso por $75.000 sin aceptación.

---

## DP-ADV-11. Reprogramación sin anticipo suficiente

- Precio original: $65.000.
- Pagado: $20.000.
- Precio nuevo: $90.000.
- Anticipo nuevo: $27.000.

**Resultado:** faltan $7.000.

El compromiso original deberá conservarse si la reprogramación no puede completarse.

La posibilidad de retener el nuevo horario continúa pendiente de PA-23.

---

## DP-ADV-12. Cancelación tardía

Reserva: 20 de febrero a las 19:00.

Pago efectivo: $60.000.

| Solicitud | Devolución |
|---|---:|
| 19-feb, 19:00 | $60.000 |
| 19-feb, 19:00:01 | $30.000 |
| 20-feb, 13:00 | $30.000 |
| 20-feb, 13:00:01 | $0 |

---

## DP-ADV-13. Bloqueos completamente contenidos

Horario comercial: 06:00–23:00.

Bloqueos:

- 08:00–14:00.
- 09:00–10:00.
- 11:00–13:00.

**Resultado:**

- Bloqueo efectivo: 6 horas.
- Capacidad comercializable: 11 horas.

---

## DP-ADV-14. Bloqueos fuera del horario

Horario comercial: 07:00–22:00.

Bloqueos:

- 02:00–05:00.
- 05:00–08:00.
- 21:00–23:00.

**Resultado:**

- Capacidad operativa: 15 horas.
- Tiempo bloqueado comercial: 2 horas.
- Capacidad comercializable: 13 horas.

---

## DP-ADV-15. Instalación sin actividad

Agregar temporalmente una novena cancha:

- Identificador: CAN-X01.
- Sede: SED-01.
- Tarifa: $80.000.
- Horario operativo: 06:00–23:00.
- Sin reservas.
- Sin mantenimientos.

**Resultado durante enero:**

- Horas comercializables: 527.
- Horas utilizadas: 0.
- Utilización: 0%.
- Dinero recibido: $0.

La instalación deberá aparecer en los reportes que evalúen todas las canchas.

---

## DP-ADV-16. Multiplicación de importes por relaciones

Reserva hipotética:

- Tres pagos: $20.000, $30.000 y $40.000.
- Dos devoluciones ejecutadas: $5.000 y $10.000.
- Cuatro notificaciones.
- Seis eventos de auditoría.

**Resultado obligatorio:**

| Indicador | Importe |
|---|---:|
| Dinero recibido | $90.000 |
| Dinero devuelto | $15.000 |
| Dinero neto | $75.000 |

Añadir nuevos eventos de auditoría no deberá cambiar estos valores.

---

## DP-ADV-17. Usuario suspendido con sesiones existentes

Usuario: Mariana Suárez.

- Dos sesiones previamente activas.
- Access tokens todavía vigentes.
- Refresh tokens todavía vigentes.

Se suspende la cuenta.

**Resultado:** ninguna de las credenciales deberá permitir nuevas operaciones protegidas o renovación.

---

## DP-ADV-18. Rotación concurrente de JWT

Una sesión dispone de REFRESH-A.

Diez solicitudes concurrentes presentan esa credencial.

**Resultado:**

- Como máximo una rotación exitosa.
- Ningún segundo sucesor válido independiente.
- Revocación de la sesión si se detecta reutilización conforme a SEG-17.

---

## DP-ADV-19. Autorización por objeto

Felipe consulta RES-002, perteneciente a Camila.

**Resultado:** HTTP 404.

Daniela consulta una reserva interna de CAN-06, ubicada en SED-02.

**Resultado:** HTTP 404.

Felipe solicita el reporte empresarial de ingresos.

**Resultado:** HTTP 403.

---

## DP-ADV-20. Cambio administrativo de privilegios

Kevin posee inicialmente acceso a SED-01 y SED-02.

Se elimina su asignación a SED-02.

Utiliza un access token emitido dos minutos antes.

**Resultado:** ninguna operación posterior no autorizada sobre SED-02 deberá completarse.

---

## DP-ADV-21. Correo duplicado normalizado

| Solicitud | Correo |
|---|---|
| A | prueba@example.com |
| B | PRUEBA@example.com |
| C | ` prueba@example.com ` |

Las tres solicitudes son concurrentes.

**Resultado:** una única identidad nueva como máximo.

---

## DP-ADV-22. Fallo en el procesamiento de notificaciones

Una reserva se confirma correctamente por $90.000.

Se reconoce un anticipo de $30.000.

La comunicación posterior falla tres veces.

**Resultado:**

- Una reserva confirmada.
- Un pago de $30.000.
- Saldo de $60.000.
- Fallo de notificación identificable.

---

## DP-ADV-23. Fallo de auditoría crítica

Se intenta cambiar una tarifa de $65.000 a $100.000.

Se induce un fallo que impide conservar la evidencia obligatoria.

**Resultado:** la operación no deberá declararse exitosamente completada sin la trazabilidad requerida.

---

## DP-ADV-24. Restauración de credenciales revocadas

Se genera una copia de seguridad.

Después de la copia se revoca una sesión todavía vigente.

Posteriormente se restaura el punto anterior.

**Resultado:** la restauración no deberá permitir reutilizar indebidamente las credenciales previamente revocadas.

---

## DP-ADV-25. Consulta de reporte sin movimientos

Periodo consultado: marzo de 2027.

No existen pagos efectivos dentro del periodo.

**Resultado:**

- Dinero recibido: $0.
- Dinero devuelto: $0.
- Flujo neto: $0.
- Sin divisiones inválidas ni datos ficticios.

---

# 8. Conjunto ampliado para pruebas de rendimiento

**Identificador:** DATASET-AC-03.

El conjunto principal permite verificar exactitud, pero no permite evaluar adecuadamente el comportamiento de PostgreSQL bajo volúmenes altos.

El desarrollador deberá generar un conjunto sintético ampliado.

## 8.1. Volúmenes requeridos

| ID | Concepto | Registros mínimos |
|---|---|---:|
| DP-VOL-01 | Sedes | 10 |
| DP-VOL-02 | Canchas | 50 |
| DP-VOL-03 | Clientes | 50.000 |
| DP-VOL-04 | Empleados | 150 |
| DP-VOL-05 | Reservas | 200.000 |
| DP-VOL-06 | Movimientos financieros | 400.000 |
| DP-VOL-07 | Devoluciones | 30.000 |
| DP-VOL-08 | Tarifas históricas | 10.000 |
| DP-VOL-09 | Mantenimientos | 15.000 |
| DP-VOL-10 | Notificaciones | 600.000 |
| DP-VOL-11 | Auditoría | 1.000.000 |
| DP-VOL-12 | Metadatos de sesiones | 100.000 |

## 8.2. Distribución de reservas

Se utilizará un horizonte histórico suficientemente amplio para garantizar que los compromisos sean temporalmente compatibles.

La distribución objetivo de estados será:

| Estado | Proporción objetivo | Cantidad objetivo |
|---|---:|---:|
| completed | 70% | 140.000 |
| cancelled | 15% | 30.000 |
| no_show | 5% | 10.000 |
| expired | 5% | 10.000 |
| confirmed | 4,9% | 9.800 |
| pending | 0,1% | 200 |
| **Total** | **100%** | **200.000** |

Las reservas confirmadas deberán encontrarse dentro de su horizonte comercial autorizado.

Las 200 reservas pendientes deberán poseer retenciones compatibles y vigentes al corte establecido.

Si las condiciones temporales u operativas impiden alcanzar exactamente una distribución objetivo, el desarrollador deberá documentar la diferencia y mantener las restricciones del negocio.

## 8.3. Distribución comercial de instalaciones

| Tipo de deporte | Canchas objetivo |
|---|---:|
| Fútbol 5 | 20 |
| Fútbol 7 | 10 |
| Pádel | 15 |
| Baloncesto | 5 |
| **Total** | **50** |

## 8.4. Distribución de medios de pago

Distribución orientativa por cantidad de movimientos efectivos:

| Medio | Proporción |
|---|---:|
| Efectivo | 50% |
| Transferencia bancaria | 35% |
| Billetera digital | 15% |

La generación deberá respetar las condiciones de saldos, anticipos, devoluciones e identificación de transacciones externas.

## 8.5. Distribución no uniforme

El conjunto ampliado deberá contener:

- Clientes que nunca reservaron.
- Clientes frecuentes.
- Clientes con una sola contratación.
- Clientes con más de 100 reservas históricas.
- Instalaciones con alta utilización.
- Instalaciones con baja utilización.
- Sedes sin actividad durante determinados meses.
- Reservas con múltiples pagos.
- Reservas completamente pagadas.
- Reservas con anticipos.
- Comprobantes rechazados.
- Devoluciones vencidas.
- Mantenimientos superpuestos.
- Historiales extensos de auditoría.
- Periodos con demanda diferenciada.

No se aceptará un conjunto donde todos los clientes posean exactamente la misma cantidad de reservas o todas las instalaciones tengan idéntico comportamiento comercial.

## 8.6. Reproducibilidad

### DP-GEN-01. Generación determinista

Deberá existir un procedimiento reproducible para generar los datos.

Se utilizará inicialmente una semilla de referencia con valor `20270131`.

La misma configuración deberá permitir obtener un conjunto funcionalmente equivalente.

### DP-GEN-02. Independencia de datos reales

No deberán utilizarse bases de datos reales ni información personal obtenida de terceros.

### DP-GEN-03. Integridad

La generación masiva no autoriza introducir:

- Reservas incompatibles.
- Pagos negativos.
- Devoluciones superiores a los fondos disponibles.
- Referencias financieras duplicadas.
- Recursos huérfanos.
- Estados comerciales contradictorios.
- Credenciales utilizables de ambientes reales.

### DP-GEN-04. Totales de verificación

Después de generar el conjunto deberá obtenerse un informe que contenga:

- Cantidad efectiva de registros.
- Distribución por estado.
- Importe total recibido.
- Importe total devuelto.
- Cantidad de reservas incompatibles detectadas.
- Cantidad de inconsistencias financieras.
- Cantidad de referencias duplicadas.
- Duración de generación.

Los totales monetarios del conjunto ampliado dependerán de la generación realizada y no se fijan como cifras exactas en este documento.

---

# 9. Evaluación de rendimiento de consultas

## 9.1. Consultas obligatorias de medición

| ID | Consulta | Referencia |
|---|---|---|
| PERF-SQL-01 | Identificación de usuario por correo normalizado. | IDX-01 |
| PERF-SQL-02 | Historial paginado de un cliente frecuente. | SQL-13 |
| PERF-SQL-03 | Detección de reservas incompatibles. | SQL-42 |
| PERF-SQL-04 | Cálculo de disponibilidad futura. | SQL-44 |
| PERF-SQL-05 | Consolidación de mantenimientos. | SQL-43 |
| PERF-SQL-06 | Flujo financiero por sede. | REP-02 |
| PERF-SQL-07 | Ranking de clientes. | SQL-31 |
| PERF-SQL-08 | Consulta de devoluciones vencidas. | SQL-47 |
| PERF-SQL-09 | Conciliación comercial completa. | SQL-48 |
| PERF-SQL-10 | Resumen ejecutivo empresarial. | SQL-50 |

## 9.2. Formato del informe de medición

| Campo | Información requerida |
|---|---|
| Identificador | PERF-SQL-XX |
| Descripción | Finalidad empresarial de la consulta. |
| Volumen de datos | Cantidades de registros involucrados. |
| Tiempo inicial | Medición anterior a cambios de optimización. |
| Plan inicial | Evidencia del comportamiento de PostgreSQL. |
| Problema detectado | Cuello de botella identificado. |
| Decisión técnica | Alternativa seleccionada por el desarrollador. |
| Tiempo posterior | Nueva medición. |
| Mejora | Diferencia absoluta y porcentual. |
| Impacto adicional | Efecto sobre almacenamiento, escrituras o mantenimiento. |
| Limitaciones | Aspectos que todavía requieren evaluación. |

## 9.3. Ejemplo de evidencia esperada

Los siguientes valores son ilustrativos y no representan mediciones realizadas.

| Indicador | Antes | Después |
|---|---:|---:|
| Tiempo de consulta | 1.800 ms | 420 ms |
| Mejora absoluta | — | 1.380 ms |
| Reducción porcentual | — | 76,67% |

El desarrollador deberá aportar sus propias mediciones.

No se calificará positivamente una optimización que mejore el tiempo de respuesta a costa de devolver resultados incorrectos.

---

# 10. Criterios de aprobación del módulo SQL

| ID | Criterio | Condición |
|---|---|---|
| ACE-SQL-01 | Exactitud básica | Los ejercicios SQL-01 a SQL-10 producen los resultados establecidos. |
| ACE-SQL-02 | Dominio relacional | Los ejercicios SQL-11 a SQL-20 incluyen correctamente relaciones y agregaciones. |
| ACE-SQL-03 | Subconsultas | Los ejercicios SQL-21 a SQL-30 se resuelven correctamente. |
| ACE-SQL-04 | Consultas avanzadas | Los ejercicios SQL-31 a SQL-40 demuestran dominio de análisis relacional y temporal. |
| ACE-SQL-05 | Consultas empresariales | Los ejercicios SQL-41 a SQL-50 mantienen exactitud financiera y operativa. |
| ACE-SQL-06 | Ausencia de duplicidades | Los importes permanecen correctos ante relaciones múltiples. |
| ACE-SQL-07 | Tratamiento temporal | Los intervalos incompatibles y bloqueos superpuestos se evalúan correctamente. |
| ACE-SQL-08 | Casos sin actividad | Las consultas incluyen recursos sin actividad cuando corresponde. |
| ACE-SQL-09 | Seguridad | Los reportes respetan el alcance autorizado. |
| ACE-SQL-10 | Rendimiento | Existe evidencia reproducible de mediciones con datos ampliados. |
| ACE-SQL-11 | Justificación | El desarrollador puede explicar cómo funciona cada consulta. |
| ACE-SQL-12 | Reproducibilidad | Los conjuntos de datos y resultados pueden reconstruirse en un ambiente independiente. |

---

# 11. Entregables analíticos

| ID | Entregable | Contenido |
|---|---|---|
| ENT-SQL-01 | Banco de consultas SQL | Solución propia de los 50 ejercicios. |
| ENT-SQL-02 | Datos de prueba principales | Representación del conjunto DATASET-AC-01 adaptada al modelo propio. |
| ENT-SQL-03 | Escenarios adversariales | Pruebas reproducibles de DATASET-AC-02. |
| ENT-SQL-04 | Generador de datos ampliados | Procedimiento de generación de DATASET-AC-03. |
| ENT-SQL-05 | Reportes empresariales | Implementación de REP-01 a REP-14. |
| ENT-SQL-06 | Informe de rendimiento | Comparación de consultas y planes de ejecución. |
| ENT-SQL-07 | Evidencia de exactitud | Resultados obtenidos frente a resultados esperados. |
| ENT-SQL-08 | Documentación de indicadores | Definiciones, filtros, unidades y restricciones. |
| ENT-SQL-09 | Evidencia de autorización | Pruebas de reportes para diferentes roles y sedes. |
| ENT-SQL-10 | Informe de decisiones analíticas | Justificación de estrategias de consulta y tratamiento histórico. |

---

# 12. Preguntas de revisión para el desarrollador

El desarrollador deberá poder defender sus consultas sin depender exclusivamente de herramientas de inteligencia artificial.

| ID | Pregunta |
|---|---|
| REV-SQL-01 | ¿Por qué una relación interna puede excluir clientes sin reservas? |
| REV-SQL-02 | ¿Qué diferencia existe entre contar filas y contar recursos relacionados existentes? |
| REV-SQL-03 | ¿Por qué una reserva con tres pagos y cuatro notificaciones puede producir doce filas intermedias? |
| REV-SQL-04 | ¿Es correcto eliminar duplicados indiscriminadamente para solucionar sumas incorrectas? |
| REV-SQL-05 | ¿Qué diferencia existe entre filtrar registros antes de agrupar y filtrar grupos? |
| REV-SQL-06 | ¿Cuándo resulta útil una subconsulta correlacionada? |
| REV-SQL-07 | ¿Cómo identificarías clientes que no poseen registros relacionados? |
| REV-SQL-08 | ¿Qué diferencia existe entre una agregación tradicional y una función de ventana? |
| REV-SQL-09 | ¿Cómo se gestionan empates en un ranking? |
| REV-SQL-10 | ¿Cómo obtendrías días sin actividad dentro de un reporte mensual? |
| REV-SQL-11 | ¿Por qué sumar duraciones de mantenimientos puede producir resultados incorrectos? |
| REV-SQL-12 | ¿Cómo distinguirías una hora bloqueada de una hora fuera del horario comercial? |
| REV-SQL-13 | ¿Por qué no es correcto promediar directamente los porcentajes de ocupación de varias sedes? |
| REV-SQL-14 | ¿Qué diferencia existe entre valor contratado y flujo neto de dinero? |
| REV-SQL-15 | ¿Cómo influye la fecha de recepción de un anticipo en el reporte financiero? |
| REV-SQL-16 | ¿Por qué un comprobante aprobado y un pago no deben sumarse como si fueran ingresos independientes? |
| REV-SQL-17 | ¿Cómo identificarías una consulta que realiza trabajo innecesario? |
| REV-SQL-18 | ¿Qué información aporta un plan de ejecución? |
| REV-SQL-19 | ¿Por qué un índice puede beneficiar lecturas y perjudicar escrituras? |
| REV-SQL-20 | ¿Cómo comprobarías que una optimización conserva el resultado original? |
| REV-SQL-21 | ¿Cómo afectarían las modificaciones concurrentes a un reporte compuesto por varias consultas? |
| REV-SQL-22 | ¿Qué información necesitas para reconstruir un saldo histórico? |
| REV-SQL-23 | ¿Cuándo resulta razonable persistir un resultado derivado? |
| REV-SQL-24 | ¿Qué diferencias existen entre los filtros de negocio y los filtros de autorización? |
| REV-SQL-25 | ¿Cómo explicarías la complejidad de SQL-50 durante una entrevista técnica? |

---

# 13. Ambigüedades analíticas adicionales

## PA-25. Rentabilidad real de las instalaciones

**Declaración del cliente:**

> Quiero saber cuál cancha es más rentable. No solamente cuál recibe más dinero.

**Punto a aclarar con el cliente:**

¿Qué costos deberán considerarse para calcular la rentabilidad?

- Consumo eléctrico.
- Mantenimiento.
- Nómina.
- Arrendamiento.
- Depreciación.
- Gastos administrativos compartidos.

**Ejemplo pendiente:**

CAN-01 genera $15.000.000 mensuales y CAN-06 genera $12.000.000.

Sin conocer sus costos respectivos, no se puede determinar cuál es más rentable.

El sistema actual permite evaluar ingresos y utilización, pero no establece una contabilidad de costos completa.

---

## PA-26. Medición de utilización real

**Declaración del cliente:**

> Hay grupos que pagan dos horas, pero solamente juegan una hora y media. Quiero saber cuánto tiempo se usa realmente la cancha.

**Punto a aclarar con el cliente:**

¿La utilización deberá calcularse utilizando duración contratada, tiempo real de ingreso y salida o registros de presencia proporcionados por los empleados?

**Ejemplo pendiente:**

Reserva contratada: 18:00–20:00.

Uso observado: 18:20–19:40.

- Duración contratada: 120 minutos.
- Uso observado: 80 minutos.

El indicador inicial utiliza duración de servicios finalizados como aproximación. No se ha aprobado un procedimiento de medición física.

---

## PA-27. Clasificación de clientes frecuentes

**Declaración del cliente:**

> Quiero premiar a los mejores clientes, pero no sé si deberíamos considerar quién juega más o quién gasta más.

**Punto a aclarar con el cliente:**

¿La clasificación comercial definitiva deberá basarse en frecuencia, dinero recibido, antigüedad, cumplimiento o una combinación de indicadores?

**Ejemplo pendiente:**

- Felipe completa diez reservas de $50.000: $500.000.
- Camila completa seis reservas de $100.000: $600.000.

Felipe posee mayor frecuencia y Camila mayor valor comercial.

El criterio analítico inicial de KPI-19 no constituye una política definitiva de fidelización.

---

## PA-28. Reportes históricos y clientes desactivados

**Declaración del cliente:**

> Cuando desactivamos una cuenta, no queremos que desaparezca de las estadísticas, pero tampoco queremos mostrar información personal innecesaria.

**Punto a aclarar con el cliente:**

¿Cómo deberán presentarse las identidades históricas en reportes administrativos después de una eventual anonimización o eliminación autorizada de datos personales?

**Ejemplo pendiente:**

Un cliente desactivado posee 120 servicios finalizados por $8.400.000.

Los indicadores comerciales deberán conservar su exactitud, pero todavía debe determinarse si se mostrará su nombre, una identidad anonimizada o únicamente información agregada.

**Impacto:** PA-19, REP-07, REP-13.

---

# 14. Totales maestros de verificación

Estos valores deberán utilizarse para comprobar que el conjunto principal fue construido correctamente antes de comenzar los ejercicios.

| ID | Concepto | Resultado esperado |
|---|---|---:|
| CTRL-01 | Usuarios | 18 |
| CTRL-02 | Clientes | 9 |
| CTRL-03 | Empleados | 9 |
| CTRL-04 | Clientes activos y verificados | 6 |
| CTRL-05 | Clientes con reservas | 5 |
| CTRL-06 | Sedes | 3 |
| CTRL-07 | Canchas | 8 |
| CTRL-08 | Tarifas base | 8 |
| CTRL-09 | Tarifas especiales | 2 |
| CTRL-10 | Promociones | 2 |
| CTRL-11 | Utilizaciones promocionales | 1 |
| CTRL-12 | Reservas | 30 |
| CTRL-13 | Reservas con servicio en enero | 24 |
| CTRL-14 | Reservas con servicio en febrero | 6 |
| CTRL-15 | Servicios finalizados | 16 |
| CTRL-16 | Cancelaciones | 5 |
| CTRL-17 | Inasistencias | 2 |
| CTRL-18 | Expiraciones | 2 |
| CTRL-19 | Reservas confirmadas | 4 |
| CTRL-20 | Reservas pendientes | 1 |
| CTRL-21 | Valor contratado acumulado | $2.183.000 |
| CTRL-22 | Valor contratado para enero | $1.738.000 |
| CTRL-23 | Valor de servicios prestados | $1.153.000 |
| CTRL-24 | Pagos efectivos | 34 |
| CTRL-25 | Dinero recibido acumulado | $1.598.000 |
| CTRL-26 | Dinero recibido en enero | $1.573.000 |
| CTRL-27 | Dinero recibido en diciembre | $25.000 |
| CTRL-28 | Comprobantes | 14 |
| CTRL-29 | Comprobantes aprobados | 10 |
| CTRL-30 | Comprobantes pendientes | 2 |
| CTRL-31 | Comprobantes rechazados | 2 |
| CTRL-32 | Devoluciones | 6 |
| CTRL-33 | Devoluciones ejecutadas | 3 |
| CTRL-34 | Dinero devuelto | $144.000 |
| CTRL-35 | Flujo neto acumulado | $1.454.000 |
| CTRL-36 | Flujo neto de enero | $1.429.000 |
| CTRL-37 | Penalizaciones | $81.000 |
| CTRL-38 | Restituciones pendientes | $65.000 |
| CTRL-39 | Cuentas por cobrar confirmadas | $170.000 |
| CTRL-40 | Mantenimientos | 7 |
| CTRL-41 | Horas bloqueadas comerciales | 43 |
| CTRL-42 | Horas comercializables de enero | 4.049 |
| CTRL-43 | Horas utilizadas | 16 |
| CTRL-44 | Notificaciones de muestra | 14 |
| CTRL-45 | Sesiones de muestra | 9 |
| CTRL-46 | Compromisos temporales incompatibles | 0 |

Si alguno de estos valores no coincide, deberá revisarse primero la preparación de los datos antes de considerar incorrecta una consulta SQL.

---

**FIN DE LA PARTE 6 DE 8**