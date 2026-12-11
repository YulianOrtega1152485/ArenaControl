# Parte 5 de 8
# SRS — Entidades del negocio y contrato de la API REST

**Proyecto:** ArenaControl API  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Identificador:** SRS-AC-005  
**Versión:** 1.0  
**Documentos relacionados:** SRS-AC-001, SRS-AC-002, SRS-AC-003 y SRS-AC-004  
**Estado:** Especificación del contrato funcional de la API  
**Arquitectura de comunicación:** REST sobre HTTP  
**Formato principal de intercambio:** JSON  
**Versión inicial de la API:** v1

---

# 1. Propósito y restricciones de este documento

Este documento establece qué información deberá administrar ArenaControl y qué operaciones deberán estar disponibles para sus consumidores.

No establece cómo deberá implementarse la persistencia, la lógica comercial ni la arquitectura interna.

## 1.1. Decisiones reservadas al desarrollador

| ID | Decisión |
|---|---|
| DIS-01 | Cantidad de aplicaciones Django y distribución de responsabilidades. |
| DIS-02 | Diseño físico de las tablas de PostgreSQL. |
| DIS-03 | Selección de claves primarias internas. |
| DIS-04 | Implementación de relaciones mediante el ORM. |
| DIS-05 | Normalización y eventual desnormalización de datos. |
| DIS-06 | Restricciones específicas de base de datos. |
| DIS-07 | Estrategia de control de concurrencia. |
| DIS-08 | Mecanismos de transacciones y aislamiento. |
| DIS-09 | Implementación de serializers, views y permisos. |
| DIS-10 | Organización de servicios y componentes internos. |
| DIS-11 | Almacenamiento de credenciales invalidadas. |
| DIS-12 | Estrategia de procesamiento de tareas diferidas. |
| DIS-13 | Implementación de idempotencia. |
| DIS-14 | Estrategia de almacenamiento de comprobantes. |
| DIS-15 | Selección de índices físicos. |

Las entidades descritas a continuación son conceptos del dominio. No deberá asumirse que cada concepto corresponde necesariamente a un modelo Django o a una tabla independiente.

---

# 2. Entidades conceptuales del negocio

## ENT-01. Usuario

Representa una identidad registrada que puede interactuar con el sistema.

### Información que el negocio necesita conocer

- Identidad comercial.
- Nombre y apellido.
- Correo electrónico.
- Teléfono.
- Condición de verificación.
- Estado de cuenta.
- Fecha de registro.
- Responsabilidades autorizadas.
- Información necesaria para autenticar al usuario.

### Relaciones conceptuales

- Un usuario puede iniciar cero o muchas sesiones.
- Un cliente puede ser responsable de cero o muchas reservas.
- Un empleado puede intervenir en cero o muchas operaciones administrativas.
- Un usuario puede recibir cero o muchas notificaciones.

### Restricciones relacionadas

RN-01, RN-02, RN-03, SEG-26 a SEG-40.

**Decisión pendiente:** determinar si clientes y empleados requieren estructuras independientes o pueden representarse mediante una identidad común con diferentes responsabilidades.

---

## ENT-02. Rol

Representa un conjunto de responsabilidades autorizadas.

### Información relevante

- Identificación del rol.
- Nombre.
- Descripción.
- Acciones autorizadas.
- Restricciones aplicables.

### Relaciones conceptuales

- Un rol puede corresponder a múltiples usuarios.
- Un usuario autenticable deberá disponer de responsabilidades autorizadas.
- La posibilidad de asignar varios roles simultáneos permanece pendiente de PA-16.

El visitante representa una condición de acceso público. No necesita constituir una identidad registrada.

---

## ENT-03. Permiso

Representa la autorización para ejecutar una acción determinada.

### Información relevante

- Acción autorizada.
- Recurso afectado.
- Condiciones de autorización.
- Restricciones de alcance.
- Posibilidad de consulta o modificación.

### Relaciones conceptuales

- Un rol puede incluir múltiples permisos.
- Un permiso puede formar parte de diferentes responsabilidades.

No se exige almacenar cada permiso como una entidad independiente.

---

## ENT-04. Asignación de empleado a sede

Representa el alcance operativo de un empleado.

### Información relevante

- Empleado autorizado.
- Establecimiento asignado.
- Momento de asignación.
- Vigencia de la autorización.
- Responsable administrativo de la asignación.

### Relaciones conceptuales

- Un empleado puede estar asignado a cero o muchas sedes.
- Una sede puede contar con cero o muchos empleados autorizados.
- Una asignación corresponde a un empleado y una sede determinados.

### Restricciones

RN-04, SEG-06, SEG-52.

---

## ENT-05. Sesión autenticada

Representa la continuidad de un inicio de sesión independiente.

### Información relevante

- Identificación de sesión.
- Usuario titular.
- Momento de establecimiento.
- Última renovación.
- Vencimiento absoluto.
- Estado actual.
- Contexto técnico disponible.
- Momento y motivo de revocación.

### Relaciones conceptuales

- Una sesión pertenece a un único usuario.
- Un usuario puede mantener múltiples sesiones.
- Una sesión puede generar múltiples credenciales durante su ciclo de vida.

### Restricciones

JWT-P01 a JWT-P15, SEG-10, SEG-11, SEG-17, SEG-20.

---

## ENT-06. Credencial de autenticación

Representa información asociada a credenciales JWT emitidas, consumidas o revocadas.

### Información relevante

- Identificación inequívoca de la credencial.
- Tipo de credencial.
- Sesión asociada.
- Momento de emisión.
- Vencimiento.
- Condición de utilización.
- Relación con renovaciones anteriores y posteriores, cuando corresponda.

### Relaciones conceptuales

- Cada JWT emitido corresponde a una sesión.
- Una sesión puede tener múltiples access tokens y refresh tokens a lo largo del tiempo.
- Un refresh token consumido puede relacionarse con la renovación que produjo.

No se exige almacenar todos los JWT completos. Deberá conservarse únicamente la información necesaria para satisfacer los requisitos de seguridad.

---

## ENT-07. Solicitud de verificación o recuperación

Representa una autorización temporal para verificar un correo o restablecer una contraseña.

### Información relevante

- Usuario asociado.
- Propósito.
- Momento de creación.
- Vencimiento.
- Condición de utilización.
- Condición de reemplazo o invalidación.

### Relaciones conceptuales

- Una solicitud pertenece a una identidad determinada.
- Una identidad puede generar múltiples solicitudes históricas.
- Cada solicitud solamente puede producir su efecto autorizado una vez.

### Restricciones

SEG-12, SEG-41 a SEG-45.

---

## ENT-08. Sede deportiva

Representa un establecimiento físico administrado por la empresa.

### Información relevante

- Referencia comercial.
- Nombre.
- Dirección.
- Sector.
- Información pública de contacto.
- Condición operativa.
- Horarios autorizados.

### Relaciones conceptuales

- Una sede puede contener cero o muchas canchas.
- Una sede puede contar con múltiples empleados.
- Una sede puede disponer de múltiples configuraciones temporales de funcionamiento.

---

## ENT-09. Tipo de deporte

Representa una clasificación deportiva utilizada en el catálogo.

### Clasificaciones iniciales

| Referencia | Nombre |
|---|---|
| DEP-01 | Fútbol 5 |
| DEP-02 | Fútbol 7 |
| DEP-03 | Pádel |
| DEP-04 | Baloncesto |

### Relaciones conceptuales

- Una clasificación deportiva puede corresponder a múltiples canchas.
- Inicialmente cada cancha tendrá una clasificación deportiva principal.

La incorporación de canchas polivalentes requeriría definir cómo se comercializa una misma instalación bajo diferentes modalidades deportivas.

---

## ENT-10. Cancha

Representa una instalación individual susceptible de contratación.

### Información relevante

- Referencia comercial.
- Nombre.
- Establecimiento al que pertenece.
- Clasificación deportiva.
- Capacidad.
- Características.
- Condición comercial.
- Información tarifaria aplicable.

### Relaciones conceptuales

- Una cancha pertenece a una sede.
- Una cancha posee una clasificación deportiva principal.
- Una cancha puede tener múltiples reservas.
- Una cancha puede tener múltiples configuraciones tarifarias.
- Una cancha puede verse afectada por múltiples restricciones operativas.

### Restricción fundamental

Su disponibilidad representa un recurso temporal cuya contratación debe preservar INV-03.

---

## ENT-11. Configuración de horario

Representa las condiciones temporales bajo las cuales una instalación puede comercializarse.

### Información relevante

- Recurso al que aplica.
- Día de la semana o fecha específica.
- Inicio de funcionamiento.
- Finalización.
- Periodo de vigencia.
- Condiciones excepcionales.

### Relaciones conceptuales

- Una sede puede disponer de múltiples configuraciones horarias.
- Una cancha puede requerir condiciones particulares de funcionamiento.
- Un recurso puede tener horarios ordinarios y excepcionales.

La forma de representar horarios recurrentes, excepciones y vigencias será responsabilidad del desarrollador.

---

## ENT-12. Tarifa

Representa una condición económica de alquiler.

### Información relevante

- Cancha a la que aplica.
- Precio por hora.
- Nivel de precedencia.
- Días o fechas aplicables.
- Franja temporal.
- Vigencia comercial.
- Condición de utilización.

### Relaciones conceptuales

- Una cancha puede poseer múltiples tarifas históricas y vigentes.
- Una contratación puede resultar de una o varias condiciones tarifarias cuando atraviesa diferentes franjas.

### Restricciones

RN-21 a RN-25.

---

## ENT-13. Promoción

Representa un beneficio comercial autorizado.

### Información relevante

- Referencia promocional.
- Nombre.
- Condiciones de elegibilidad.
- Porcentaje o importe de descuento.
- Vigencia.
- Instalaciones autorizadas.
- Límite de utilización, cuando corresponda.
- Condición comercial.

### Relaciones conceptuales

- Una promoción puede aplicar a múltiples canchas.
- Una cancha puede resultar elegible para múltiples promociones.
- Una promoción puede utilizarse en múltiples reservas.
- Una reserva podrá utilizar como máximo una promoción, conforme a RN-27.

---

## ENT-14. Utilización promocional

Representa el compromiso provisional o definitivo de una utilización de promoción.

### Información relevante

- Promoción aplicada.
- Contratación relacionada.
- Momento de retención.
- Condición provisional o definitiva.
- Momento de liberación, cuando corresponda.

### Relaciones conceptuales

- Una promoción puede acumular múltiples utilizaciones.
- Una reserva puede poseer como máximo una utilización promocional activa bajo la política inicial.
- Una utilización corresponde a una contratación identificable.

### Restricciones

RN-28, INV-12.

---

## ENT-15. Cotización

Representa una propuesta económica informativa anterior a una contratación.

### Información relevante

- Cancha.
- Intervalo solicitado.
- Condiciones tarifarias consideradas.
- Descuentos aplicables.
- Importe informado.
- Momento de cálculo.
- Vigencia informativa.

### Relaciones conceptuales

- Una cotización corresponde a un intervalo comercial solicitado.
- Una cotización puede incluir varias condiciones tarifarias.
- Una cotización puede considerar una promoción.
- Una cotización no constituye por sí misma una reserva.

No se exige persistir permanentemente todas las cotizaciones.

El desarrollador deberá determinar cómo se comprueba que el importe aceptado por el cliente corresponde a una propuesta auténtica y aplicable.

---

## ENT-16. Reserva

Representa el compromiso comercial asociado a la contratación de una instalación deportiva.

### Información relevante

- Referencia comercial única.
- Titular.
- Instalación contratada.
- Intervalo.
- Momento de creación.
- Canal de contratación.
- Responsable del registro.
- Estado comercial.
- Vencimiento de retención, cuando corresponda.
- Condiciones económicas contratadas.
- Situación operativa.
- Historial de modificaciones.

### Relaciones conceptuales

- Una reserva posee un titular comercial identificable.
- En el flujo individual ordinario, una reserva corresponde a una cancha.
- Una cancha puede acumular múltiples reservas históricas.
- Una reserva puede tener múltiples movimientos financieros.
- Una reserva puede recibir múltiples notificaciones.
- Una reserva puede sufrir múltiples modificaciones autorizadas.

### Decisiones pendientes

- PA-02: titulares sin cuenta.
- PA-03: contratación recurrente.
- PA-08: contratación de varias canchas.

No deberá consolidarse el diseño físico sin evaluar estas decisiones.

---

## ENT-17. Condiciones económicas contratadas

Representa la evidencia de las condiciones comerciales aceptadas para una reserva.

### Información relevante

- Precio aplicable.
- Duración valorada.
- Descuentos.
- Precio final.
- Anticipo mínimo.
- Condiciones comerciales utilizadas.
- Momento de aceptación.
- Modificaciones posteriores autorizadas.

### Relaciones conceptuales

- Una reserva deberá disponer de condiciones económicas identificables.
- Una reprogramación puede originar nuevas condiciones económicas sin destruir las anteriores.

El negocio exige conservar los importes históricos, pero no establece si esta información deberá almacenarse mediante registros separados o como parte de otras estructuras.

---

## ENT-18. Historial de modificaciones de reserva

Representa cambios comerciales autorizados.

### Información relevante

- Reserva afectada.
- Naturaleza del cambio.
- Condiciones anteriores.
- Condiciones posteriores.
- Responsable.
- Fecha y hora.
- Motivo.

### Relaciones conceptuales

- Una reserva puede tener cero o muchas modificaciones.
- Cada modificación corresponde a una reserva identificable.

---

## ENT-19. Registro de asistencia

Representa la evidencia operativa de llegada y resultado del servicio.

### Información relevante

- Reserva correspondiente.
- Momento de llegada.
- Responsable del registro.
- Resultado operativo.
- Momento de finalización o declaración de inasistencia.
- Observaciones pertinentes.

### Relaciones conceptuales

- Una reserva tendrá como máximo un resultado operativo definitivo válido.
- Una reserva puede acumular eventos históricos de seguimiento.

La representación concreta deberá respetar INV-15 y las correcciones pendientes de PA-07.

---

## ENT-20. Pago

Representa una operación económica recibida por la empresa.

### Información relevante

- Referencia financiera interna.
- Reserva asociada.
- Medio de pago.
- Importe.
- Momento de recepción.
- Momento de reconocimiento efectivo.
- Responsable.
- Referencia externa, cuando corresponda.
- Condición financiera.

### Relaciones conceptuales

- Una reserva puede disponer de cero o múltiples pagos.
- Un pago ordinario corresponde a una contratación determinada.
- Un pago puede estar respaldado por un comprobante.

### Restricciones

RN-29 a RN-36.

La reasignación de anticipos entre reservas permanece pendiente de PA-12.

---

## ENT-21. Comprobante financiero

Representa evidencia presentada para justificar una transacción.

### Información relevante

- Referencia externa.
- Proveedor financiero.
- Medio de pago.
- Importe declarado.
- Fecha declarada de transacción.
- Archivo presentado, cuando corresponda.
- Identidad de quien lo presentó.
- Estado de revisión.
- Responsable de la decisión.
- Motivo de rechazo.

### Relaciones conceptuales

- Un comprobante se presenta respecto a una contratación.
- Una transacción externa no puede reconocerse más de una vez.
- Un comprobante aprobado puede originar el reconocimiento de un pago.

La distinción entre comprobantes y pagos efectivos deberá conservarse semánticamente, independientemente del diseño físico seleccionado.

---

## ENT-22. Devolución

Representa una solicitud u operación de restitución de dinero.

### Información relevante

- Reserva asociada.
- Importe solicitado.
- Importe aprobado.
- Importe ejecutado.
- Motivo.
- Estado.
- Solicitante.
- Responsable de aprobación.
- Responsable de ejecución.
- Fecha límite de gestión.
- Referencia de ejecución.

### Relaciones conceptuales

- Una reserva puede tener cero o múltiples devoluciones.
- Una devolución corresponde a una obligación financiera identificable.
- La devolución puede relacionarse con uno o varios pagos anteriores según las necesidades de conciliación.

### Restricción fundamental

INV-10 deberá cumplirse considerando las devoluciones ejecutadas y los importes ya comprometidos.

---

## ENT-23. Incidencia financiera

Representa una situación económica que requiere investigación o tratamiento adicional.

### Ejemplos

- Pago excedente.
- Transferencia recibida después de expirar una reserva.
- Diferencia entre una referencia bancaria y el importe declarado.
- Duplicidad sospechosa.
- Devolución fuera de plazo.

### Relaciones conceptuales

- Una reserva puede presentar múltiples incidencias.
- Una incidencia puede relacionarse con un pago, comprobante o devolución.
- Una incidencia puede requerir la intervención de empleados autorizados.

No se exige un módulo independiente de gestión de incidencias en la primera versión, pero estas situaciones deberán ser identificables.

---

## ENT-24. Mantenimiento o bloqueo operativo

Representa una restricción temporal que afecta la comercialización de una instalación.

### Información relevante

- Instalación afectada.
- Tipo de intervención.
- Motivo.
- Intervalo programado.
- Intervalo efectivo.
- Responsable.
- Condición operativa.
- Fecha de finalización.

### Relaciones conceptuales

- Una cancha puede sufrir múltiples mantenimientos o bloqueos.
- Una intervención puede afectar múltiples reservas.
- Una reserva puede verse afectada por más de una incidencia operativa.

### Restricciones

RN-12, RN-49, RN-50.

---

## ENT-25. Notificación

Representa una comunicación originada por un evento comercial o de seguridad.

### Información relevante

- Destinatario.
- Tipo de evento.
- Recurso relacionado.
- Momento de generación.
- Canal.
- Estado de procesamiento.
- Intentos realizados.
- Información segura de diagnóstico.

### Relaciones conceptuales

- Un usuario puede recibir múltiples notificaciones.
- Una reserva puede generar múltiples notificaciones.
- No todas las notificaciones necesitan estar asociadas a una reserva.
- Una notificación puede registrar múltiples intentos de procesamiento.

---

## ENT-26. Evento de auditoría

Representa evidencia histórica de una operación relevante.

### Información relevante

La información requerida se encuentra definida mediante AUD-C01 a AUD-C12.

### Relaciones conceptuales

- Un usuario puede originar múltiples eventos.
- Un recurso puede presentar múltiples eventos de auditoría.
- Determinados eventos pueden originarse mediante procesos automatizados.

Los eventos de auditoría no deberán depender de que el recurso original permanezca comercialmente activo.

---

## ENT-27. Evento de seguridad

Representa un acontecimiento relevante para la protección de cuentas, sesiones o infraestructura.

### Ejemplos

- Intento de autenticación fallido.
- Reutilización de refresh token.
- Revocación administrativa.
- Intento de acceso no autorizado.
- Exceso de solicitudes sensibles.

### Relaciones conceptuales

- Un evento puede estar asociado a un usuario identificado.
- Un evento puede estar asociado a una sesión.
- Un evento puede ocurrir sin que exista una identidad autenticada.

---

## ENT-28. Identidad de operación idempotente

Representa la información necesaria para distinguir una operación nueva de un reintento.

### Información relevante

- Identificación de la operación.
- Actor autorizado.
- Tipo de operación.
- Datos relevantes de la solicitud original.
- Resultado reconocido.
- Recurso generado o afectado.
- Momento de procesamiento.

### Relaciones conceptuales

- Un actor puede originar múltiples operaciones identificables.
- Una operación puede relacionarse con un recurso comercial o financiero.
- Múltiples solicitudes HTTP pueden corresponder a una misma operación comercial.

No se establece una estructura de almacenamiento obligatoria.

---

## ENT-29. Configuración comercial

Representa políticas administrables de funcionamiento del negocio.

### Ejemplos

- Anticipo mínimo.
- Horizonte de contratación.
- Condiciones de cancelación.
- Calendario de días no laborables.
- Parámetros operativos autorizados.

### Relaciones conceptuales

- Una política puede afectar múltiples operaciones.
- Una operación histórica deberá conservar las condiciones que resulten necesarias para justificar su resultado.

No se exige construir un motor genérico de reglas de negocio.

---

## ENT-30. Reporte

Representa el resultado de una consulta analítica.

### Información relevante

- Tipo de reporte.
- Periodo.
- Alcance.
- Filtros.
- Indicadores.
- Momento de generación.
- Responsable de la consulta, cuando corresponda.

Un reporte puede combinar información de múltiples conceptos del dominio.

No se exige almacenar permanentemente todos los reportes ni crear tablas específicas para cada indicador.

---

# 3. Ejercicios de diseño conceptual pendientes

Antes de construir el diagrama entidad-relación, el desarrollador deberá responder las siguientes preguntas.

| ID | Problema de diseño |
|---|---|
| MD-01 | ¿Qué conceptos representan entidades independientes y cuáles son atributos, relaciones o resultados derivados? |
| MD-02 | ¿Cómo representarás usuarios y responsabilidades sin duplicar innecesariamente información personal? |
| MD-03 | ¿Qué efecto tendría PA-16 sobre las relaciones entre usuarios y roles? |
| MD-04 | ¿Cómo representarás horarios semanales y excepciones por fecha? |
| MD-05 | ¿Cómo se distinguirá una cancha desactivada de una temporalmente bloqueada? |
| MD-06 | ¿Qué información debe conservarse después de modificar una tarifa? |
| MD-07 | ¿Cómo se representarán reservas que atraviesen varias franjas tarifarias? |
| MD-08 | ¿Cómo se conservará el historial después de una reprogramación? |
| MD-09 | ¿Qué diferencias existen entre el estado comercial y el financiero de una reserva? |
| MD-10 | ¿Qué importes deben persistirse y cuáles pueden derivarse? |
| MD-11 | ¿Cómo se distinguirá un comprobante de un pago efectivo? |
| MD-12 | ¿Cómo se identificará una transacción externa de manera inequívoca? |
| MD-13 | ¿Cómo representarás obligaciones de devolución todavía no ejecutadas? |
| MD-14 | ¿Qué consecuencias tendría permitir transferir anticipos entre reservas? |
| MD-15 | ¿Qué información necesita conservarse para revocar una sesión completa? |
| MD-16 | ¿Qué relaciones deben mantenerse cuando un usuario es desactivado? |
| MD-17 | ¿Cómo se reconstruirán los cambios de una operación crítica? |
| MD-18 | ¿Qué restricciones deben garantizarse incluso si existe un error en la lógica de aplicación? |
| MD-19 | ¿Qué información debe conservarse para reconocer reintentos de operaciones? |
| MD-20 | ¿Cómo se identificarán los intervalos realmente bloqueados cuando existan mantenimientos superpuestos? |

El desarrollador deberá entregar su propio modelo conceptual, lógico y físico como parte de la implementación.

---

# 4. Convenciones generales del contrato REST

## 4.1. URL base

URL de referencia ficticia:

`https://api.arenacontrol.example.com/api/v1`

Ambiente local:

`http://localhost:8000/api/v1`

Todas las rutas de los endpoints descritos posteriormente son relativas a esta URL base.

## 4.2. Métodos HTTP

| ID | Método | Propósito |
|---|---|---|
| API-M01 | GET | Consultar recursos o resultados. |
| API-M02 | POST | Crear recursos o solicitar acciones comerciales. |
| API-M03 | PATCH | Modificar parcialmente información autorizada. |
| API-M04 | PUT | Sustituir una configuración autorizada en su totalidad. |
| API-M05 | DELETE | No se utilizará para eliminar registros comerciales o financieros históricos. |

No se deberá permitir modificar estados críticos mediante una actualización genérica cuando exista una operación comercial específica para esa transición.

Por ejemplo, cancelar una reserva y actualizar el nombre de una cancha representan operaciones semánticamente diferentes.

## 4.3. Perfiles de encabezados

Para evitar repetir encabezados idénticos en todos los endpoints, cada operación hará referencia a uno de los siguientes perfiles.

### HDR-01. Consulta pública

```http
Accept: application/json
```

### HDR-02. Escritura pública JSON

```http
Accept: application/json
Content-Type: application/json
```

### HDR-03. Consulta autenticada

```http
Accept: application/json
Authorization: Bearer <access_token>
```

### HDR-04. Escritura autenticada JSON

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>
```

### HDR-05. Escritura autenticada idempotente

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>
Idempotency-Key: 9ea7cd54-2ed9-4eed-8c7d-5c613ae2c814
```

### HDR-06. Carga autenticada de archivos

```http
Accept: application/json
Authorization: Bearer <access_token>
Content-Type: multipart/form-data; boundary=<boundary>
Idempotency-Key: 5c205fba-f2ef-4451-b1e8-0749c5dc6a13
```

El consumidor HTTP deberá generar correctamente el límite multipart correspondiente.

### HDR-07. Descarga autenticada

```http
Authorization: Bearer <access_token>
Accept: application/pdf, image/jpeg, image/png
```

### HDR-08. Exportación autenticada

```http
Authorization: Bearer <access_token>
Accept: text/csv
```

### HDR-09. Consulta pública con autenticación opcional

```http
Accept: application/json
Authorization: Bearer <access_token>
```

Authorization podrá omitirse.

Si se proporciona una credencial inválida, no deberá ignorarse silenciosamente para ejecutar la operación como visitante.

### HDR-10. Cotización con autenticación opcional

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>
```

Authorization podrá omitirse.

Las promociones que dependan de la identidad del usuario deberán comprobar su elegibilidad mediante una autenticación válida.

## 4.4. Encabezados de respuesta

| ID | Encabezado | Condición |
|---|---|---|
| HDR-R01 | Content-Type | Según la representación devuelta. |
| HDR-R02 | X-Request-ID | Identificación de seguimiento de la solicitud. |
| HDR-R03 | Retry-After | Obligatorio cuando se aplique una limitación temporal mediante HTTP 429. |
| HDR-R04 | WWW-Authenticate | Cuando corresponda a un error de autenticación HTTP. |
| HDR-R05 | Cache-Control | Deberá impedir almacenamiento compartido inseguro de información privada. |
| HDR-R06 | Location | Podrá identificar un recurso recién creado. |
| HDR-R07 | Content-Disposition | En descargas de comprobantes y exportaciones. |

---

# 5. Convenciones de representación

## 5.1. Identificadores públicos

| Recurso | Ejemplo |
|---|---|
| Usuario | USR-001 |
| Sesión | SES-001 |
| Sede | SED-01 |
| Cancha | CAN-01 |
| Deporte | DEP-01 |
| Reserva | RES-001 |
| Tarifa | TAR-001 |
| Promoción | PROM-01 |
| Cotización | COT-001 |
| Pago | PAY-001 |
| Comprobante | CMP-001 |
| Devolución | DEV-001 |
| Mantenimiento | MAN-001 |
| Notificación | NOT-001 |
| Evento de auditoría | AUD-EVT-001 |

Los identificadores anteriores son ejemplos del contrato.

El formato físico, longitud y mecanismo de generación de identificadores internos no quedan determinados por esta nomenclatura.

Conocer un identificador no constituye autorización sobre el recurso.

## 5.2. Fechas y horas

| ID | Concepto | Ejemplo |
|---|---|---|
| FMT-01 | Fecha calendario | `2027-01-20` |
| FMT-02 | Hora comercial | `19:00:00` |
| FMT-03 | Instante con desplazamiento horario | `2027-01-20T19:00:00-05:00` |
| FMT-04 | Instante UTC | `2027-01-21T00:00:00Z` |
| FMT-05 | Zona comercial | `America/Bogota` |

Los consumidores deberán proporcionar instantes inequívocos para operaciones que dependan de un momento exacto.

No deberán enviarse fechas ambiguas como `01/02/27`.

## 5.3. Valores monetarios

Los importes expresados en COP se representarán mediante enteros.

Ejemplo:

```json
{
  "currency": "COP",
  "subtotal": 90000,
  "discount": 18000,
  "total": 72000
}
```

No serán válidos:

- Importes monetarios negativos cuando se prohíban.
- Cadenas con separadores de miles.
- Símbolos monetarios incorporados al valor.
- Valores booleanos utilizados como importes.
- Fracciones de peso en los importes finales.

Los porcentajes deberán representarse con precisión suficiente para reproducir las condiciones comerciales.

## 5.4. Enumeraciones públicas

### Estados de reserva

| Valor | Significado |
|---|---|
| pending | Pendiente |
| confirmed | Confirmada |
| cancelled | Cancelada |
| expired | Expirada |
| completed | Finalizada |
| no_show | Inasistencia |

### Estados de cuenta

| Valor | Significado |
|---|---|
| pending_verification | Pendiente de verificación |
| active | Activa |
| suspended | Suspendida |
| inactive | Desactivada |

### Roles

| Valor | Rol relacionado |
|---|---|
| customer | ROL-01 |
| operator | ROL-02 |
| operations_admin | ROL-03 |
| finance_analyst | ROL-04 |
| system_admin | ROL-05 |

### Estados de comprobante

| Valor | Significado |
|---|---|
| pending_review | Pendiente de revisión |
| approved | Aprobado |
| rejected | Rechazado |

### Estados de devolución

| Valor | Significado |
|---|---|
| requested | Solicitada |
| approved | Aprobada |
| rejected | Rechazada |
| executed | Ejecutada |

### Medios de pago

| Valor | Significado |
|---|---|
| cash | Efectivo |
| bank_transfer | Transferencia bancaria |
| digital_wallet | Billetera digital |

### Canales de reserva

| Valor | Significado |
|---|---|
| online | Realizada directamente por el cliente |
| in_person | Registrada presencialmente por un empleado |
| phone | Registrada por un empleado a partir de una solicitud telefónica |

### Estados de sesión

| Valor | Significado |
|---|---|
| active | Activa |
| revoked | Revocada |
| expired | Expirada |

---

# 6. Estructuras comunes de respuesta

## 6.1. Recurso individual

Ejemplo de respuesta exitosa:

```json
{
  "data": {
    "id": "CAN-01",
    "name": "La Bombonera",
    "active": true
  }
}
```

## 6.2. Colección paginada

```json
{
  "count": 42,
  "page": 1,
  "page_size": 20,
  "next": "/api/v1/reservations?page=2&page_size=20",
  "previous": null,
  "results": [
    {
      "id": "RES-001",
      "status": "confirmed"
    }
  ]
}
```

En este ejemplo se muestra un solo elemento para ilustrar la estructura.

Una respuesta real deberá contener la cantidad de elementos correspondiente a la página solicitada.

### Política definitiva de paginación

| ID | Parámetro | Condición |
|---|---|---|
| API-P01 | page | Entero mayor o igual a 1. |
| API-P02 | page_size | Entero entre 1 y 100. |
| API-P03 | Valor predeterminado | 20 registros. |
| API-P04 | Página inexistente | HTTP 404, salvo la primera página de una colección vacía. |
| API-P05 | page_size superior a 100 | HTTP 400. |
| API-P06 | Parámetro inválido | HTTP 400. |
| API-P07 | count | Cantidad de elementos del conjunto autorizado y filtrado. |

## 6.3. Error de validación

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "La solicitud contiene datos inválidos.",
    "details": {
      "email": [
        "El formato del correo electrónico no es válido."
      ]
    },
    "request_id": "req-000123"
  }
}
```

## 6.4. Error de conflicto comercial

```json
{
  "error": {
    "code": "RESERVATION_CONFLICT",
    "message": "El intervalo solicitado ya no está disponible.",
    "details": {},
    "request_id": "req-000124"
  }
}
```

## 6.5. Error de autenticación

```json
{
  "error": {
    "code": "TOKEN_EXPIRED",
    "message": "La credencial de acceso ha expirado.",
    "details": {},
    "request_id": "req-000125"
  }
}
```

## 6.6. Error de frecuencia

**HTTP 429**

Encabezado:

```http
Retry-After: 45
```

Cuerpo:

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Se superó el límite de solicitudes permitido.",
    "details": {
      "retry_after_seconds": 45
    },
    "request_id": "req-000126"
  }
}
```

## 6.7. Error de recurso privado

La siguiente respuesta deberá utilizarse tanto para recursos inexistentes como para recursos privados fuera del alcance autorizado.

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "El recurso solicitado no está disponible.",
    "details": {},
    "request_id": "req-000127"
  }
}
```

## 6.8. Errores transversales

Los siguientes errores se consideran aplicables a todos los endpoints según su naturaleza, aunque no se repitan individualmente.

| HTTP | Condición |
|---|---|
| 400 | Parámetros, encabezados o cuerpos inválidos. |
| 401 | Autenticación obligatoria ausente o inválida. |
| 403 | Rol o acción no autorizada. |
| 404 | Recurso inexistente o fuera del alcance privado. |
| 405 | Método HTTP no permitido. |
| 413 | Tamaño de solicitud excedido. |
| 415 | Formato de contenido incompatible. |
| 429 | Frecuencia excedida. |
| 500 | Error interno inesperado. |
| 503 | Dependencia crítica temporalmente indisponible. |

Cada endpoint especificará adicionalmente sus errores funcionales más relevantes.

---

# 7. Contrato de idempotencia

## IDEM-01. Operaciones obligatorias

Deberá utilizarse una identificación de operación idempotente en:

- Creación de reservas.
- Creación de reservas presenciales.
- Confirmaciones manuales.
- Cancelaciones.
- Reprogramaciones.
- Registro de pagos.
- Presentación de comprobantes.
- Decisiones sobre comprobantes.
- Solicitudes de devolución.
- Aprobación de devoluciones.
- Ejecución de devoluciones.
- Creación de bloqueos operativos.

## IDEM-02. Identificación de solicitudes

Las operaciones que utilicen HDR-05 o HDR-06 deberán proporcionar Idempotency-Key.

La clave tendrá una longitud entre 16 y 128 caracteres.

Su unicidad se interpretará dentro del contexto del actor, el tipo de operación y el recurso correspondiente.

## IDEM-03. Repetición compatible

Una solicitud repetida con:

- La misma clave.
- El mismo actor autorizado.
- La misma operación.
- Los mismos datos comercialmente relevantes.

No deberá producir un efecto adicional.

Si la operación original fue completada, podrá recuperarse su resultado original.

La respuesta recuperada representa el resultado de aquella operación, no necesariamente el estado actual del recurso.

## IDEM-04. Repetición incompatible

Reutilizar una clave con información comercialmente diferente deberá producir:

**HTTP 409 — IDEMPOTENCY_CONFLICT**

## IDEM-05. Autorización

La existencia de una operación idempotente anterior no permitirá recuperar información privada después de perder la autorización sobre el recurso.

El consumidor deberá continuar autenticado y autorizado.

## IDEM-06. Operación concurrente en procesamiento

Si otra solicitud con la misma identificación todavía está siendo procesada, podrá producirse una respuesta temporal:

**HTTP 409 — OPERATION_IN_PROGRESS**

El reintento no deberá duplicar el efecto comercial.

## IDEM-07. Fallos internos

Una operación fallida no deberá considerarse automáticamente completada.

La política de recuperación deberá distinguir entre:

- Fallo anterior a la ejecución efectiva.
- Operación completada cuya respuesta se perdió.
- Operación cuyo resultado todavía requiere comprobación.

## IDEM-08. Conservación de evidencia

La eliminación de información utilizada para reconocer reintentos no deberá permitir repetir indebidamente operaciones económicas históricas.

El periodo y mecanismo de conservación deberán justificarse considerando el riesgo de cada operación.

## IDEM-09. Renovación JWT

La renovación de refresh tokens no utilizará el mecanismo comercial ordinario de idempotencia para devolver nuevamente credenciales secretas.

Se aplicará la política estricta de SEG-17, SEG-18 y PA-20.

---

# 8. Endpoints — Autenticación y sesiones

---

## EP-01. Registro de cliente

**Método:** POST  
**Ruta:** `/auth/register`  
**Rol:** visitante.  
**Headers:** HDR-02.  
**Trazabilidad:** HU-01, RN-01, FL-AUT-01.  
**Límite:** RL-03.

### Solicitud

```json
{
  "first_name": "Felipe",
  "last_name": "Hernández",
  "email": "felipe@example.com",
  "phone": "+573000000001",
  "password": "Nube cobre jardín 73"
}
```

### Respuesta exitosa — HTTP 202

```json
{
  "data": {
    "message": "Si la solicitud es procedente, recibirás instrucciones en el correo proporcionado."
  }
}
```

### Validaciones

- Correo normalizado y con formato válido.
- Nombre, apellido y teléfono conforme a VAL-01 a VAL-04.
- Contraseña conforme a SEG-26 a SEG-35.
- No se admiten campos de rol, permisos o estado de cuenta.
- No se permite crear una identidad duplicada.
- La respuesta pública no revela la existencia previa del correo.

### Errores específicos

| HTTP | Código | Condición |
|---|---|---|
| 400 | VALIDATION_ERROR | Datos inválidos o campos administrativos. |
| 429 | RATE_LIMIT_EXCEEDED | Límite de registros alcanzado. |
| 503 | SERVICE_UNAVAILABLE | No es posible procesar el registro de forma segura. |

---

## EP-02. Verificación de correo

**Método:** POST  
**Ruta:** `/auth/verify-email`  
**Rol:** público, mediante credencial de verificación.  
**Headers:** HDR-02.  
**Trazabilidad:** HU-02, FL-AUT-02.

### Solicitud

```json
{
  "token": "<verification_token>"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "email_verified": true,
    "message": "La verificación se completó correctamente."
  }
}
```

### Validaciones

- Credencial auténtica.
- Propósito de verificación.
- Vigencia máxima de 24 horas.
- No utilizada ni reemplazada.
- La operación no elimina suspensiones administrativas.

### Errores específicos

| HTTP | Código | Condición |
|---|---|---|
| 400 | VERIFICATION_TOKEN_INVALID | Credencial inválida, expirada o consumida. |
| 429 | RATE_LIMIT_EXCEEDED | Exceso de solicitudes. |

---

## EP-03. Reenvío de verificación

**Método:** POST  
**Ruta:** `/auth/resend-verification`  
**Rol:** visitante.  
**Headers:** HDR-02.  
**Trazabilidad:** HU-02, SEG-12.  
**Límites:** RL-04, RL-05.

### Solicitud

```json
{
  "email": "felipe@example.com"
}
```

### Respuesta exitosa — HTTP 202

```json
{
  "data": {
    "message": "Si existe una cuenta elegible, recibirás nuevas instrucciones de verificación."
  }
}
```

### Validaciones

- Formato de correo válido.
- Invalidar solicitudes anteriores cuando proceda.
- No revelar existencia ni estado de cuenta.
- No reactivar cuentas suspendidas.

### Errores específicos

- 400 — VALIDATION_ERROR: correo inválido.
- 429 — RATE_LIMIT_EXCEEDED: límite alcanzado.

---

## EP-04. Inicio de sesión JWT

**Método:** POST  
**Ruta:** `/auth/login`  
**Rol:** todos los usuarios registrados.  
**Headers:** HDR-02.  
**Trazabilidad:** HU-03, FL-AUT-03.  
**Límites:** RL-01, RL-02.

### Solicitud

```json
{
  "email": "felipe@example.com",
  "password": "Nube cobre jardín 73"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "access": "<access_token>",
    "refresh": "<refresh_token>",
    "token_type": "Bearer",
    "access_expires_in": 300,
    "refresh_expires_in": 604800,
    "session": {
      "id": "SES-001",
      "created_at": "2027-01-10T10:00:00-05:00",
      "absolute_expires_at": "2027-02-09T10:00:00-05:00"
    },
    "user": {
      "id": "USR-001",
      "first_name": "Felipe",
      "role": "customer"
    }
  }
}
```

### Validaciones

- Credenciales correctas.
- Cuenta activa y habilitada.
- Correo verificado.
- Nueva sesión independiente.
- Cumplimiento de límites de autenticación.

### Errores específicos

| HTTP | Código | Condición |
|---|---|---|
| 400 | VALIDATION_ERROR | Solicitud incompleta. |
| 401 | AUTH_INVALID | Autenticación no exitosa. |
| 429 | RATE_LIMIT_EXCEEDED | Intentos excesivos. |
| 503 | SERVICE_UNAVAILABLE | No puede establecerse una sesión segura. |

AUTH_INVALID deberá ser uniforme para credenciales incorrectas, cuentas inexistentes y estados de cuenta no habilitados.

---

## EP-05. Renovación de JWT

**Método:** POST  
**Ruta:** `/auth/refresh`  
**Rol:** titular de una sesión renovable.  
**Headers:** HDR-02.  
**Trazabilidad:** HU-04, FL-AUT-06, FL-AUT-07.  
**Límites:** RL-09, RL-10.

### Solicitud

```json
{
  "refresh": "<current_refresh_token>"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "access": "<new_access_token>",
    "refresh": "<new_refresh_token>",
    "token_type": "Bearer",
    "access_expires_in": 300,
    "refresh_expires_in": 604800,
    "session_id": "SES-001",
    "rotated_at": "2027-01-10T10:06:00-05:00"
  }
}
```

### Validaciones

- Autenticidad y tipo del token.
- Refresh no expirado.
- Sesión vigente.
- Usuario habilitado.
- Duración absoluta no alcanzada.
- Rotación obligatoria.
- Invalidación del refresh anterior.
- Detección de reutilización concurrente.

Los tiempos de vigencia devueltos deberán ajustarse al límite absoluto restante de la sesión.

### Errores específicos

| HTTP | Código | Condición |
|---|---|---|
| 401 | TOKEN_INVALID | Credencial manipulada o de tipo incorrecto. |
| 401 | TOKEN_EXPIRED | Refresh expirado. |
| 401 | TOKEN_REUSED | Credencial auténtica reutilizada; se revoca la sesión correspondiente. |
| 401 | SESSION_REVOKED | Sesión invalidada. |
| 401 | SESSION_EXPIRED | Duración máxima alcanzada. |
| 429 | RATE_LIMIT_EXCEEDED | Exceso de renovaciones. |

---

## EP-06. Logout

**Método:** POST  
**Ruta:** `/auth/logout`  
**Rol:** titular de la sesión.  
**Headers:** HDR-02 y Authorization cuando se utilice access token.  
**Trazabilidad:** HU-05, SEG-20.

### Solicitud mediante access token

```json
{}
```

Se deberá presentar el access token mediante Authorization.

### Solicitud alternativa mediante refresh token

```json
{
  "refresh": "<current_refresh_token>"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "session_id": "SES-001",
    "status": "revoked",
    "message": "La sesión fue cerrada correctamente."
  }
}
```

### Validaciones

- Identificar inequívocamente la sesión autorizada.
- Si se presentan ambas credenciales, deben corresponder a la misma sesión.
- Invalidar la capacidad de renovación.
- Impedir nuevas solicitudes con sus access tokens.
- No afectar sesiones independientes.
- No modificar reservas.

### Errores específicos

- 400 — VALIDATION_ERROR: credenciales incompatibles.
- 401 — TOKEN_INVALID: no existe una credencial válida para autorizar el cierre.
- 401 — SESSION_REVOKED: sesión previamente revocada sin otra prueba de autorización válida.
- 503 — SERVICE_UNAVAILABLE: no puede completarse la revocación.

Un reintento no deberá generar efectos adicionales, aunque ya no pueda autenticarse mediante la sesión cerrada.

---

## EP-07. Listado de sesiones propias

**Método:** GET  
**Ruta:** `/auth/sessions`  
**Rol:** usuarios autenticados.  
**Headers:** HDR-03.  
**Trazabilidad:** HU-05, SEG-22.

### Parámetros

`?status=active&page=1&page_size=20`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "SES-001",
      "status": "active",
      "created_at": "2027-01-10T10:00:00-05:00",
      "last_refresh_at": "2027-01-10T10:06:00-05:00",
      "absolute_expires_at": "2027-02-09T10:00:00-05:00",
      "device": "Linux - Firefox",
      "current_session": true
    }
  ]
}
```

### Validaciones

- Solo sesiones propias.
- Filtros de estado válidos.
- No exponer credenciales completas.
- Aplicar paginación.

### Errores específicos

- 400 — VALIDATION_ERROR: filtro inválido.
- 401 — AUTH_REQUIRED: falta autenticación.

---

## EP-08. Revocación de una sesión propia

**Método:** POST  
**Ruta:** `/auth/sessions/{session_id}/revoke`  
**Rol:** titular autenticado.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "reason": "No reconozco este dispositivo."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "SES-002",
    "status": "revoked",
    "revoked_at": "2027-01-10T11:00:00-05:00"
  }
}
```

### Validaciones

- La sesión objetivo debe pertenecer al usuario autenticado.
- No deberán revocarse otras sesiones.
- Una revocación previa no podrá revertirse mediante esta operación.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND: sesión ajena o inexistente.
- 401 — TOKEN_INVALID: autenticación inválida.

---

## EP-09. Revocación de todas las sesiones propias

**Método:** POST  
**Ruta:** `/auth/sessions/revoke-all`  
**Rol:** usuario autenticado.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "current_password": "<current_password>"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "revoked_sessions": 3,
    "message": "Todas las sesiones fueron revocadas."
  }
}
```

### Validaciones

- Comprobación de contraseña actual.
- Incluir la sesión utilizada para efectuar la operación.
- No afectar otros usuarios.

### Errores específicos

- 400 — VALIDATION_ERROR: contraseña ausente.
- 401 — AUTH_INVALID: contraseña incorrecta.
- 429 — RATE_LIMIT_EXCEEDED: intentos excesivos.

Se aplicarán RL-22 y RL-20.

---

## EP-10. Cambio de contraseña

**Método:** POST  
**Ruta:** `/auth/password/change`  
**Rol:** usuario autenticado.  
**Headers:** HDR-04.  
**Trazabilidad:** HU-06, FL-AUT-10.

### Solicitud

```json
{
  "current_password": "<current_password>",
  "new_password": "<new_password>"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "password_changed": true,
    "sessions_revoked": 3,
    "login_required": true
  }
}
```

### Validaciones

- Contraseña actual correcta.
- Nueva contraseña válida y diferente.
- Revocar todas las sesiones.
- Invalidar recuperaciones anteriores.
- No registrar contraseñas originales.

### Errores específicos

- 400 — VALIDATION_ERROR: nueva contraseña inválida.
- 401 — AUTH_INVALID: contraseña actual incorrecta.
- 429 — RATE_LIMIT_EXCEEDED: RL-22 excedido.

---

## EP-11. Solicitud de recuperación de contraseña

**Método:** POST  
**Ruta:** `/auth/password/forgot`  
**Rol:** público.  
**Headers:** HDR-02.  
**Trazabilidad:** HU-07, FL-AUT-11.

### Solicitud

```json
{
  "email": "felipe@example.com"
}
```

### Respuesta exitosa — HTTP 202

```json
{
  "data": {
    "message": "Si existe una cuenta elegible asociada al correo proporcionado, recibirás instrucciones para recuperar tu contraseña."
  }
}
```

### Validaciones

- Correo válido.
- Respuesta genérica.
- Límites RL-06 y RL-07.
- Invalidación de solicitudes anteriores cuando proceda.

### Errores específicos

- 400 — VALIDATION_ERROR: correo mal formado.
- 429 — RATE_LIMIT_EXCEEDED: frecuencia excedida.

---

## EP-12. Restablecimiento de contraseña

**Método:** POST  
**Ruta:** `/auth/password/reset`  
**Rol:** público mediante credencial de recuperación.  
**Headers:** HDR-02.

### Solicitud

```json
{
  "token": "<password_reset_token>",
  "new_password": "<new_password>"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "password_reset": true,
    "login_required": true
  }
}
```

### Validaciones

- Credencial auténtica de recuperación.
- Vigencia máxima de 20 minutos.
- Uso único.
- Nueva contraseña válida.
- Revocación de sesiones existentes.
- No emitir JWT automáticamente.

### Errores específicos

- 400 — RESET_TOKEN_INVALID: credencial expirada, consumida o inválida.
- 400 — VALIDATION_ERROR: contraseña inválida.
- 429 — RATE_LIMIT_EXCEEDED: frecuencia excedida.

---

# 9. Endpoints — Perfiles, empleados y autorizaciones

---

## EP-13. Consulta de perfil propio

**Método:** GET  
**Ruta:** `/users/me`  
**Rol:** usuarios autenticados.  
**Headers:** HDR-03.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "USR-001",
    "first_name": "Felipe",
    "last_name": "Hernández",
    "email": "felipe@example.com",
    "phone": "+573000000001",
    "role": "customer",
    "email_verified": true,
    "status": "active",
    "created_at": "2027-01-05T09:00:00-05:00"
  }
}
```

### Validaciones

- Identificar al usuario mediante su sesión.
- No aceptar un usuario alternativo mediante parámetros.
- Excluir hashes y secretos.

### Errores específicos

- 401 — AUTH_REQUIRED.
- 401 — SESSION_REVOKED.

---

## EP-14. Actualización de perfil propio

**Método:** PATCH  
**Ruta:** `/users/me`  
**Rol:** usuarios autenticados.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "first_name": "Felipe Andrés",
  "phone": "+573000000002"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "USR-001",
    "first_name": "Felipe Andrés",
    "last_name": "Hernández",
    "email": "felipe@example.com",
    "phone": "+573000000002",
    "role": "customer"
  }
}
```

### Validaciones

- Solo campos personales autorizados.
- Actualización parcial.
- Prohibir modificación directa de correo, rol, estado y verificación.

### Errores específicos

- 400 — VALIDATION_ERROR: datos inválidos o campos protegidos.
- 401 — TOKEN_INVALID: autenticación inválida.

---

## EP-15. Listado administrativo de usuarios

**Método:** GET  
**Ruta:** `/users`  
**Rol:** administrador del sistema y personal con acceso limitado autorizado.  
**Headers:** HDR-03.

### Parámetros

`?role=customer&status=active&search=Felipe&page=1`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "USR-001",
      "full_name": "Felipe Hernández",
      "role": "customer",
      "status": "active"
    }
  ]
}
```

### Validaciones

- Limitar resultados según el propósito autorizado.
- Los operadores no podrán enumerar indiscriminadamente todos los clientes.
- El acceso operativo a clientes se limitará a búsquedas necesarias para reservas autorizadas.
- Aplicar restricciones sobre campos y paginación.

### Errores específicos

- 400 — VALIDATION_ERROR: filtros inválidos.
- 403 — PERMISSION_DENIED: listado no autorizado.

---

## EP-16. Creación de cuenta de empleado

**Método:** POST  
**Ruta:** `/employees`  
**Rol:** administrador del sistema.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "first_name": "Daniela",
  "last_name": "Rojas",
  "email": "daniela@example.com",
  "phone": "+573000000010",
  "role": "operator",
  "site_ids": [
    "SED-01"
  ]
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "USR-010",
    "email": "daniela@example.com",
    "role": "operator",
    "status": "pending_verification",
    "site_ids": [
      "SED-01"
    ],
    "activation_required": true
  }
}
```

### Validaciones

- Correo único.
- Rol permitido para el administrador responsable.
- Sedes existentes.
- Procedimiento seguro de establecimiento inicial de contraseña.
- No entregar contraseñas compartidas.
- Generar evidencia de auditoría.

### Errores específicos

- 400 — VALIDATION_ERROR: datos o asignaciones inválidas.
- 403 — PERMISSION_DENIED: privilegios no autorizados.
- 409 — ACCOUNT_ALREADY_EXISTS: identidad existente.

El procedimiento de activación deberá satisfacer los requisitos de credenciales temporales y verificación. No exige emitir JWT antes del establecimiento de una contraseña.

---

## EP-17. Modificación de autorizaciones de empleado

**Método:** PUT  
**Ruta:** `/employees/{employee_id}/authorization`  
**Rol:** administrador del sistema con autorización suficiente.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "role": "operations_admin",
  "site_ids": [
    "SED-01",
    "SED-02"
  ],
  "reason": "Ascenso a coordinación regional."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "USR-010",
    "role": "operations_admin",
    "site_ids": [
      "SED-01",
      "SED-02"
    ],
    "updated_at": "2027-01-11T08:00:00-05:00"
  }
}
```

### Validaciones

- Usuario objetivo existente.
- Rol autorizado.
- Sedes válidas.
- Motivo obligatorio.
- Aplicar nuevos permisos a las sesiones existentes.
- No permitir escalamiento administrativo no autorizado.

### Errores específicos

- 400 — VALIDATION_ERROR: rol o sedes inválidas.
- 403 — PERMISSION_DENIED: asignación no autorizada.
- 404 — RESOURCE_NOT_FOUND: empleado inexistente.

**Dependencia:** PA-16. El ejemplo representa una asignación individual de rol, no una decisión definitiva sobre roles múltiples.

---

## EP-18. Modificación del estado de cuenta

**Método:** POST  
**Ruta:** `/users/{user_id}/change-status`  
**Rol:** administrador del sistema autorizado.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "status": "suspended",
  "reason": "Suspensión administrativa temporal."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "USR-010",
    "previous_status": "active",
    "status": "suspended",
    "revoked_sessions": 2
  }
}
```

### Validaciones

- Transición de cuenta autorizada.
- Motivo obligatorio.
- No eliminar identidad histórica.
- Revocar sesiones cuando corresponda.
- No sustituir el procedimiento de verificación de correo.

### Errores específicos

- 403 — PERMISSION_DENIED: transición no autorizada.
- 404 — RESOURCE_NOT_FOUND: cuenta inexistente.
- 409 — INVALID_STATE_TRANSITION: estado incompatible.

---

## EP-19. Revocación administrativa de sesiones

**Método:** POST  
**Ruta:** `/users/{user_id}/sessions/revoke`  
**Rol:** administrador del sistema autorizado.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "scope": "all",
  "reason": "Investigación de un incidente de seguridad."
}
```

Para una revocación selectiva, scope será `selected` y deberá proporcionarse una lista de identificadores de sesiones.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "user_id": "USR-010",
    "revoked_sessions": 2
  }
}
```

### Validaciones

- Motivo obligatorio.
- Todas las sesiones seleccionadas deben pertenecer al usuario objetivo.
- No conceder acceso al administrador en nombre del usuario.
- Registrar auditoría.

### Errores específicos

- 400 — VALIDATION_ERROR: selección inválida.
- 403 — PERMISSION_DENIED.
- 404 — RESOURCE_NOT_FOUND.

---

# 10. Endpoints — Sedes, canchas y horarios

---

## EP-20. Listado de sedes

**Método:** GET  
**Ruta:** `/sites`  
**Rol:** público.  
**Headers:** HDR-09.

### Parámetros

`?search=Atalaya`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "SED-01",
      "name": "Arena Atalaya",
      "district": "Atalaya",
      "active_courts": 3
    }
  ]
}
```

### Validaciones

- Mostrar información comercial pública.
- No incluir sedes desactivadas en el catálogo ordinario.
- Las consultas administrativas podrán incluir otros estados únicamente dentro de su alcance.

### Errores específicos

- 400 — VALIDATION_ERROR: filtros inválidos.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-21. Creación de sede

**Método:** POST  
**Ruta:** `/sites`  
**Rol:** administrador de operaciones con autorización específica.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "name": "Arena Los Patios",
  "district": "Los Patios",
  "address": "Dirección ficticia de prueba 01",
  "phone": "+573000000020"
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "SED-04",
    "name": "Arena Los Patios",
    "active": true,
    "active_courts": 0
  }
}
```

### Validaciones

- Permiso específico PER-26.
- Información comercial válida.
- No incorporar automáticamente canchas ni horarios ficticios.
- La sede no deberá ofrecer disponibilidad hasta contar con condiciones operativas suficientes.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.

---

## EP-22. Actualización de sede

**Método:** PATCH  
**Ruta:** `/sites/{site_id}`  
**Rol:** administrador de operaciones de la sede.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "name": "Arena Atalaya Norte",
  "phone": "+573000000021"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "SED-01",
    "name": "Arena Atalaya Norte",
    "phone": "+573000000021",
    "district": "Atalaya"
  }
}
```

### Validaciones

- Autorización sobre la sede.
- Solo campos descriptivos autorizados.
- Conservar relaciones históricas.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.

---

## EP-23. Listado de canchas

**Método:** GET  
**Ruta:** `/courts`  
**Rol:** público.  
**Headers:** HDR-09.

### Parámetros

`?site_id=SED-02&sport_id=DEP-03`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 2,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "CAN-04",
      "name": "Central Pádel",
      "site_id": "SED-02",
      "sport": "Pádel",
      "capacity": 4,
      "base_hourly_price": 55000
    },
    {
      "id": "CAN-05",
      "name": "Premier Pádel",
      "site_id": "SED-02",
      "sport": "Pádel",
      "capacity": 4,
      "base_hourly_price": 65000
    }
  ]
}
```

### Validaciones

- Filtros autorizados.
- Mostrar instalaciones comercialmente activas.
- Distinguir precio base de precio definitivo.
- No exponer información interna.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-24. Consulta de cancha individual

**Método:** GET  
**Ruta:** `/courts/{court_id}`  
**Rol:** público.  
**Headers:** HDR-09.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "CAN-01",
    "name": "La Bombonera",
    "site": {
      "id": "SED-01",
      "name": "Arena Atalaya"
    },
    "sport_id": "DEP-01",
    "sport": "Fútbol 5",
    "capacity": 10,
    "active": true,
    "base_hourly_price": 65000,
    "currency": "COP"
  }
}
```

### Validaciones

- Una instalación desactivada no deberá presentarse como contratable.
- Acceso histórico limitado a personal autorizado.
- No incluir clientes ni reservas privadas.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND: cancha inexistente o no visible.

---

## EP-25. Creación de cancha

**Método:** POST  
**Ruta:** `/courts`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "site_id": "SED-01",
  "name": "Arena Sintética 4",
  "sport_id": "DEP-01",
  "capacity": 10,
  "description": "Cancha sintética con iluminación."
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "CAN-09",
    "site_id": "SED-01",
    "name": "Arena Sintética 4",
    "sport_id": "DEP-01",
    "capacity": 10,
    "active": false
  }
}
```

### Validaciones

- Sede autorizada.
- Tipo de deporte válido.
- Capacidad positiva.
- Configuración comercial y operativa antes de activar la cancha.

### Errores específicos

- 400 — VALIDATION_ERROR: capacidad o clasificación inválida.
- 404 — RESOURCE_NOT_FOUND: sede fuera de alcance.

---

## EP-26. Actualización de cancha

**Método:** PATCH  
**Ruta:** `/courts/{court_id}`  
**Rol:** administrador de operaciones de la sede.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "name": "La Bombonera Norte",
  "description": "Cancha sintética con iluminación LED."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "CAN-01",
    "name": "La Bombonera Norte",
    "description": "Cancha sintética con iluminación LED.",
    "site_id": "SED-01"
  }
}
```

### Validaciones

- No permitir reasignaciones arbitrarias de sede.
- No permitir modificar tarifas mediante este endpoint.
- Conservar historial.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.

---

## EP-27. Activación o desactivación de cancha

**Método:** POST  
**Ruta:** `/courts/{court_id}/change-status`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "active": false,
  "reason": "Retiro temporal de la operación."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "CAN-08",
    "active": false,
    "affected_reservations": 0
  }
}
```

### Validaciones

- Motivo obligatorio.
- Autorización por sede.
- Identificar compromisos futuros.
- No eliminar reservas anteriores.
- La reactivación requiere una configuración operativa válida.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — FUTURE_RESERVATIONS_EXIST: compromisos futuros sin resolución autorizada.
- 409 — INVALID_OPERATIONAL_CONFIGURATION: faltan condiciones necesarias para activar.

---

## EP-28. Consulta de horarios

**Método:** GET  
**Ruta:** `/sites/{site_id}/schedules`  
**Rol:** público para horarios comerciales; personal autorizado para información histórica.  
**Headers:** HDR-09.

### Parámetros

`?date=2027-01-20`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "site_id": "SED-01",
    "date": "2027-01-20",
    "timezone": "America/Bogota",
    "open": true,
    "intervals": [
      {
        "start_time": "06:00:00",
        "end_time": "23:00:00"
      }
    ]
  }
}
```

### Validaciones

- Fecha válida.
- Considerar excepciones autorizadas.
- Una sede cerrada deberá devolver `open: false` y una colección de intervalos vacía.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.

---

## EP-29. Configuración de horarios

**Método:** PUT  
**Ruta:** `/sites/{site_id}/schedules`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "effective_from": "2027-02-01",
  "weekly_schedule": [
    {
      "days": [
        "monday",
        "tuesday",
        "wednesday",
        "thursday",
        "friday",
        "saturday"
      ],
      "intervals": [
        {
          "start_time": "06:00:00",
          "end_time": "23:00:00"
        }
      ]
    },
    {
      "days": [
        "sunday"
      ],
      "intervals": [
        {
          "start_time": "08:00:00",
          "end_time": "18:00:00"
        }
      ]
    }
  ],
  "reason": "Actualización del horario comercial."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "site_id": "SED-01",
    "effective_from": "2027-02-01",
    "affected_reservations": 0,
    "updated": true
  }
}
```

### Validaciones

- No aceptar horas inexistentes.
- No admitir intervalos contradictorios.
- Identificar reservas afectadas.
- Conservar configuración histórica necesaria.
- Aplicar las condiciones pendientes de PA-09 para horarios nocturnos.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — SCHEDULE_CONFLICT: compromisos futuros incompatibles.

---

## EP-30. Configuración de horario excepcional

**Método:** POST  
**Ruta:** `/sites/{site_id}/schedule-exceptions`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "date": "2027-02-15",
  "closed": true,
  "intervals": [],
  "reason": "Cierre general por mantenimiento eléctrico."
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "SCH-EX-001",
    "site_id": "SED-01",
    "date": "2027-02-15",
    "closed": true,
    "affected_reservations": 0
  }
}
```

### Validaciones

- No permitir intervalos comerciales cuando se indica cierre completo.
- Identificar compromisos afectados.
- No eliminar ni cancelar reservas automáticamente.
- Aplicar precedencia sobre el horario habitual.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — SCHEDULE_CONFLICT.

Un cierre de emergencia con compromisos existentes se gestionará mediante el flujo operativo de mantenimiento o cierres, no mediante una modificación silenciosa del horario.

---

# 11. Endpoints — Disponibilidad, tarifas y promociones

---

## EP-31. Consulta de disponibilidad

**Método:** GET  
**Ruta:** `/availability`  
**Rol:** público.  
**Headers:** HDR-09.  
**Trazabilidad:** HU-13, RN-06 a RN-13.

### Parámetros

`?court_id=CAN-01&date=2027-01-20`

También podrá filtrarse por sede y deporte.

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "date": "2027-01-20",
    "timezone": "America/Bogota",
    "courts": [
      {
        "court_id": "CAN-01",
        "available_intervals": [
          {
            "starts_at": "2027-01-20T06:00:00-05:00",
            "ends_at": "2027-01-20T18:00:00-05:00"
          },
          {
            "starts_at": "2027-01-20T19:00:00-05:00",
            "ends_at": "2027-01-20T23:00:00-05:00"
          }
        ]
      }
    ],
    "generated_at": "2027-01-10T10:00:00-05:00"
  }
}
```

### Validaciones

- Máximo siete días por solicitud.
- Fechas dentro del horizonte consultable.
- Considerar compromisos vigentes, vencimientos y bloqueos.
- No exponer titulares de reservas.
- Los intervalos libres no implican que cualquier duración dentro de ellos sea comercialmente autorizada.

### Errores específicos

- 400 — VALIDATION_ERROR: fechas o filtros inválidos.
- 404 — RESOURCE_NOT_FOUND: instalación específica no disponible.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-32. Listado de tarifas

**Método:** GET  
**Ruta:** `/courts/{court_id}/rates`  
**Rol:** administrador de operaciones y personal autorizado para consulta económica.  
**Headers:** HDR-03.

### Parámetros

`?active=true&page=1`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "TAR-001",
      "court_id": "CAN-01",
      "type": "base",
      "hourly_price": 65000,
      "currency": "COP",
      "valid_from": "2027-01-01",
      "valid_until": null
    }
  ]
}
```

### Validaciones

- Alcance autorizado.
- Filtrado por vigencia y tipo.
- Preservar información histórica.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 404 — RESOURCE_NOT_FOUND.

---

## EP-33. Creación de tarifa

**Método:** POST  
**Ruta:** `/courts/{court_id}/rates`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "type": "weekly",
  "days": [
    "friday"
  ],
  "start_time": "18:00:00",
  "end_time": "22:00:00",
  "hourly_price": 85000,
  "valid_from": "2027-02-01",
  "valid_until": null
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "TAR-002",
    "court_id": "CAN-01",
    "type": "weekly",
    "hourly_price": 85000,
    "valid_from": "2027-02-01"
  }
}
```

### Validaciones

- Importe comercial válido.
- Tipo permitido: `base`, `weekly` o `specific_date`.
- Condiciones temporales coherentes con el tipo.
- Precedencia RN-22.
- No aceptar configuraciones contradictorias del mismo nivel.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — RATE_CONFLICT: superposición tarifaria incompatible.

---

## EP-34. Finalización de vigencia de tarifa

**Método:** POST  
**Ruta:** `/rates/{rate_id}/end-validity`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "valid_until": "2027-02-28",
  "reason": "Finalización de temporada comercial."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "TAR-002",
    "valid_until": "2027-02-28"
  }
}
```

### Validaciones

- Fecha coherente con la vigencia inicial.
- No eliminar historial.
- No alterar reservas ya contratadas.
- No dejar instalaciones comercializables sin una tarifa aplicable.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — RATE_CONFIGURATION_CONFLICT.

---

## EP-35. Listado de promociones

**Método:** GET  
**Ruta:** `/promotions`  
**Rol:** público para promociones publicadas; administradores para información interna autorizada.  
**Headers:** HDR-09.

### Parámetros

`?court_id=CAN-01&active=true`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "PROM-01",
      "code": "ENERO10",
      "name": "Promoción de enero",
      "discount_type": "percentage",
      "discount_value": 10,
      "valid_from": "2027-01-01T00:00:00-05:00",
      "valid_until": "2027-02-01T00:00:00-05:00"
    }
  ]
}
```

### Validaciones

- Mostrar promociones comercialmente publicadas.
- No exponer estadísticas privadas de utilización a visitantes.
- La aparición de una promoción no garantiza elegibilidad.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-36. Creación de promoción

**Método:** POST  
**Ruta:** `/promotions`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "code": "PADEL20",
  "name": "Descuento de pádel",
  "discount_type": "percentage",
  "discount_value": 20,
  "court_ids": [
    "CAN-04",
    "CAN-05"
  ],
  "valid_from": "2027-02-01T00:00:00-05:00",
  "valid_until": "2027-03-01T00:00:00-05:00",
  "max_redemptions": 50
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "PROM-02",
    "code": "PADEL20",
    "discount_value": 20,
    "max_redemptions": 50,
    "confirmed_redemptions": 0,
    "held_redemptions": 0,
    "active": true
  }
}
```

### Validaciones

- Código comercial único.
- Descuento válido.
- Canchas dentro del alcance autorizado.
- Vigencia coherente.
- Límite de utilización positivo cuando exista.
- El precio final no podrá ser negativo.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 409 — PROMOTION_CODE_EXISTS.

---

## EP-37. Modificación de promoción

**Método:** PATCH  
**Ruta:** `/promotions/{promotion_id}`  
**Rol:** administrador de operaciones autorizado sobre todas las instalaciones afectadas.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "active": false,
  "reason": "Finalización anticipada de la campaña."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "PROM-02",
    "active": false,
    "confirmed_redemptions": 15,
    "held_redemptions": 2
  }
}
```

### Validaciones

- Conservar utilizaciones históricas.
- No reducir el límite por debajo de compromisos existentes.
- No modificar descuentos ya contratados.
- Las retenciones válidas conservarán sus condiciones económicas.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — PROMOTION_LIMIT_CONFLICT.

---

## EP-38. Cotización de reserva

**Método:** POST  
**Ruta:** `/quotes`  
**Rol:** público, con autenticación opcional.  
**Headers:** HDR-10.  
**Trazabilidad:** HU-24, RN-21 a RN-28.

### Solicitud

```json
{
  "court_id": "CAN-01",
  "starts_at": "2027-01-20T19:00:00-05:00",
  "ends_at": "2027-01-20T20:00:00-05:00",
  "promotion_code": "ENERO10"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "quote_id": "COT-001",
    "court_id": "CAN-01",
    "starts_at": "2027-01-20T19:00:00-05:00",
    "ends_at": "2027-01-20T20:00:00-05:00",
    "duration_minutes": 60,
    "pricing": {
      "currency": "COP",
      "subtotal": 65000,
      "discount": 6500,
      "total": 58500,
      "minimum_deposit": 17550,
      "segments": [
        {
          "minutes": 60,
          "hourly_price": 65000,
          "subtotal": 65000
        }
      ]
    },
    "available_at_quote_time": true,
    "valid_until": "2027-01-10T10:05:00-05:00"
  }
}
```

### Validaciones

- Intervalo autorizado.
- Tarifas vigentes para el servicio solicitado.
- Promoción aplicable.
- Anticipo según RN-16.
- Vigencia informativa de cinco minutos.
- No bloquear disponibilidad.
- No consumir una promoción.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — PROMOTION_UNAVAILABLE.
- 409 — RATE_CONFLICT.

Una cotización con precio válido podrá informar que el intervalo ya no está disponible, sin crear compromiso alguno.

---

# 12. Endpoints — Reservas y operaciones comerciales

---

## EP-39. Creación de reserva en línea

**Método:** POST  
**Ruta:** `/reservations`  
**Rol:** cliente autenticado.  
**Headers:** HDR-05.  
**Trazabilidad:** HU-14, RN-06 a RN-20.

### Solicitud

```json
{
  "court_id": "CAN-01",
  "starts_at": "2027-01-20T19:00:00-05:00",
  "ends_at": "2027-01-20T20:00:00-05:00",
  "quote_id": "COT-001",
  "promotion_code": "ENERO10",
  "accepted_total": 58500
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "RES-001",
    "customer_id": "USR-001",
    "court_id": "CAN-01",
    "status": "pending",
    "channel": "online",
    "starts_at": "2027-01-20T19:00:00-05:00",
    "ends_at": "2027-01-20T20:00:00-05:00",
    "created_at": "2027-01-10T10:02:00-05:00",
    "hold_expires_at": "2027-01-10T10:17:00-05:00",
    "pricing": {
      "currency": "COP",
      "subtotal": 65000,
      "discount": 6500,
      "total": 58500,
      "minimum_deposit": 17550
    },
    "financial": {
      "received": 0,
      "refunded": 0,
      "outstanding": 58500
    }
  }
}
```

### Validaciones

- Cliente habilitado y verificado.
- Titular determinado mediante autenticación.
- Horizonte máximo de 30 días.
- Anticipación mínima de 30 minutos.
- Intervalo compatible con horario y bloqueos.
- Ausencia de compromisos incompatibles.
- Precio aceptado coincidente con condiciones vigentes.
- Promoción disponible.
- Idempotencia.
- Control concurrente.

### Errores específicos

| HTTP | Código | Condición |
|---|---|---|
| 400 | VALIDATION_ERROR | Intervalo o datos inválidos. |
| 404 | RESOURCE_NOT_FOUND | Cancha no disponible comercialmente. |
| 409 | RESERVATION_CONFLICT | Intervalo incompatible. |
| 409 | PRICE_CHANGED | Precio comercial diferente. |
| 409 | QUOTE_EXPIRED | Cotización fuera de vigencia. |
| 409 | PROMOTION_UNAVAILABLE | Promoción no aplicable. |
| 409 | IDEMPOTENCY_CONFLICT | Reintento incompatible. |
| 429 | RATE_LIMIT_EXCEEDED | Límite de solicitudes. |

Los límites comerciales adicionales quedan pendientes de PA-06.

---

## EP-40. Registro de reserva presencial o telefónica

**Método:** POST  
**Ruta:** `/staff/reservations`  
**Rol:** operador o administrador de operaciones.  
**Headers:** HDR-05.  
**Trazabilidad:** HU-15.

### Solicitud

```json
{
  "customer_id": "USR-001",
  "court_id": "CAN-02",
  "starts_at": "2027-01-21T20:00:00-05:00",
  "ends_at": "2027-01-21T21:00:00-05:00",
  "channel": "in_person",
  "quote_id": "COT-002",
  "accepted_total": 90000
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "RES-002",
    "customer_id": "USR-001",
    "court_id": "CAN-02",
    "created_by": "USR-010",
    "channel": "in_person",
    "status": "pending",
    "starts_at": "2027-01-21T20:00:00-05:00",
    "ends_at": "2027-01-21T21:00:00-05:00",
    "total": 90000,
    "minimum_deposit": 27000
  }
}
```

### Validaciones

- Empleado autorizado sobre la sede.
- Titular comercial válido.
- Canal permitido.
- No aplicar la anticipación mínima de 30 minutos del canal en línea.
- Prohibir reservas retroactivas.
- Aplicar restricciones de concurrencia y precio.
- Registrar al empleado responsable.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND: cliente o cancha no disponible dentro del alcance.
- 409 — RESERVATION_CONFLICT.
- 409 — PRICE_CHANGED.
- 409 — IDEMPOTENCY_CONFLICT.

**Dependencia:** PA-02.

---

## EP-41. Listado de reservas

**Método:** GET  
**Ruta:** `/reservations`  
**Rol:** cliente y personal autorizado.  
**Headers:** HDR-03.

### Parámetros

`?status=confirmed&date_from=2027-01-01&date_to=2027-01-31&page=1&page_size=20&ordering=-starts_at`

Otros filtros autorizados:

- site_id.
- court_id.
- customer_id, únicamente para personal autorizado.
- channel.
- status.

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "RES-001",
      "court_id": "CAN-01",
      "site_id": "SED-01",
      "starts_at": "2027-01-20T19:00:00-05:00",
      "ends_at": "2027-01-20T20:00:00-05:00",
      "status": "confirmed",
      "total": 58500,
      "outstanding": 38500
    }
  ]
}
```

### Validaciones

- Cliente: únicamente sus reservas.
- Operador y administrador: sedes autorizadas.
- Financiero y administrador técnico: información limitada.
- Filtros y ordenamientos autorizados.
- Paginación obligatoria.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED: filtro administrativo no autorizado.
- 401 — TOKEN_INVALID.

---

## EP-42. Detalle de reserva

**Método:** GET  
**Ruta:** `/reservations/{reservation_id}`  
**Rol:** cliente titular y personal autorizado.  
**Headers:** HDR-03.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "RES-001",
    "customer_id": "USR-001",
    "court": {
      "id": "CAN-01",
      "name": "La Bombonera",
      "site_id": "SED-01"
    },
    "status": "confirmed",
    "channel": "online",
    "starts_at": "2027-01-20T19:00:00-05:00",
    "ends_at": "2027-01-20T20:00:00-05:00",
    "pricing": {
      "currency": "COP",
      "subtotal": 65000,
      "discount": 6500,
      "total": 58500,
      "minimum_deposit": 17550
    },
    "financial": {
      "received": 20000,
      "refunded": 0,
      "refund_pending": 0,
      "outstanding": 38500
    },
    "attendance": null,
    "affected_by_maintenance": false,
    "ordinary_reschedules_used": 0
  }
}
```

### Validaciones

- Autorización por objeto.
- Estado comercial coherente.
- Importes calculados según movimientos efectivos.
- Proyección de campos adecuada al rol.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 401 — TOKEN_INVALID.

---

## EP-43. Confirmación manual de reserva

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/confirm`  
**Rol:** operador o administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "reason": "Anticipo verificado."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "RES-002",
    "status": "confirmed",
    "confirmed_at": "2027-01-10T11:05:00-05:00",
    "total": 90000,
    "received": 30000,
    "outstanding": 60000
  }
}
```

### Validaciones

- Reserva pendiente con retención vigente.
- Anticipo mínimo satisfecho.
- Cancha habilitada.
- Ausencia de incompatibilidades.
- Titular habilitado.
- Transición única.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — RESERVATION_EXPIRED.
- 409 — INSUFFICIENT_PAYMENT.
- 409 — RESERVATION_CONFLICT.
- 409 — INVALID_STATE_TRANSITION.

La confirmación automática derivada de un pago deberá respetar exactamente las mismas condiciones.

---

## EP-44. Cancelación de reserva

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/cancel`  
**Rol:** cliente titular, operador y administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "reason": "El equipo no podrá asistir.",
  "category": "voluntary"
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "RES-002",
    "status": "cancelled",
    "cancelled_at": "2027-01-20T10:00:00-05:00",
    "financial_resolution": {
      "original_total": 90000,
      "received": 30000,
      "penalty": 0,
      "refund_due": 30000,
      "outstanding": 0
    },
    "refund_id": "DEV-001"
  }
}
```

La respuesta presupone que faltan más de 24 horas para el servicio.

### Validaciones

- Autorización sobre la reserva.
- Transición válida.
- Determinar anticipación mediante tiempo confiable.
- Aplicar RN-37 a RN-40.
- Liberar retención cuando corresponda.
- No duplicar obligaciones de devolución.
- Las categorías excepcionales deberán ser autorizadas por el personal correspondiente.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 403 — PERMISSION_DENIED: categoría excepcional no autorizada.
- 409 — INVALID_STATE_TRANSITION.
- 409 — CANCELLATION_NOT_ALLOWED.
- 409 — IDEMPOTENCY_CONFLICT.

Una devolución generada por cancelación podrá quedar solicitada, pero no ejecutada ni aprobada automáticamente por el cliente.

---

## EP-45. Reprogramación de reserva

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/reschedule`  
**Rol:** titular, operador o administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "new_court_id": "CAN-03",
  "new_starts_at": "2027-01-25T20:00:00-05:00",
  "new_ends_at": "2027-01-25T21:00:00-05:00",
  "quote_id": "COT-003",
  "accepted_total": 70000,
  "reason": "Cambio de disponibilidad del equipo."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "RES-001",
    "status": "confirmed",
    "previous": {
      "court_id": "CAN-01",
      "starts_at": "2027-01-20T19:00:00-05:00",
      "ends_at": "2027-01-20T20:00:00-05:00",
      "total": 58500
    },
    "current": {
      "court_id": "CAN-03",
      "starts_at": "2027-01-25T20:00:00-05:00",
      "ends_at": "2027-01-25T21:00:00-05:00",
      "total": 70000
    },
    "ordinary_reschedules_used": 1,
    "financial": {
      "received": 25000,
      "minimum_deposit": 21000,
      "outstanding": 45000
    }
  }
}
```

### Validaciones

- Reserva confirmada.
- Anticipación mínima de 24 horas.
- Reprogramación ordinaria no utilizada.
- Nuevo intervalo disponible.
- Precio nuevo aceptado.
- Anticipo suficiente.
- Autorización sobre instalación original y nueva para empleados.
- Preservar contratación original ante cualquier fallo.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — RESCHEDULE_LIMIT_REACHED.
- 409 — RESCHEDULE_NOT_ALLOWED.
- 409 — RESERVATION_CONFLICT.
- 409 — INSUFFICIENT_PAYMENT.
- 409 — PRICE_CHANGED.

La interacción entre promociones anteriores y nuevas condiciones económicas deberá quedar documentada mediante decisión comercial antes de implementar el caso correspondiente.

---

## EP-46. Registro de asistencia

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/attendance`  
**Rol:** operador o administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "notes": "El equipo se presentó en recepción."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "RES-001",
    "status": "confirmed",
    "attendance": {
      "present": true,
      "registered_at": "2027-01-20T18:50:00-05:00",
      "registered_by": "USR-010"
    },
    "outstanding": 0,
    "service_access_authorized": true
  }
}
```

### Validaciones

- Reserva confirmada.
- Empleado autorizado.
- Ventana de asistencia conforme a RN-46.
- No duplicar registros.
- Distinguir llegada física de autorización para utilizar la instalación.
- El acceso al servicio requiere pago completo y condiciones operativas válidas.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — ATTENDANCE_WINDOW_INVALID.
- 409 — INVALID_STATE_TRANSITION.

Una llegada podrá registrarse aunque exista saldo pendiente. En ese caso, la autorización de utilización será falsa hasta satisfacer las condiciones comerciales.

---

## EP-47. Finalización de reserva

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/complete`  
**Rol:** operador o administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "notes": "Servicio deportivo prestado correctamente."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "RES-001",
    "status": "completed",
    "completed_at": "2027-01-20T20:05:00-05:00",
    "outstanding": 0
  }
}
```

### Validaciones

- Reserva confirmada.
- Asistencia registrada.
- Intervalo finalizado.
- Obligación financiera satisfecha.
- Ausencia de resultado operativo contradictorio.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — SERVICE_NOT_FINISHED.
- 409 — INSUFFICIENT_PAYMENT.
- 409 — INVALID_STATE_TRANSITION.

---

## EP-48. Declaración de inasistencia

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/no-show`  
**Rol:** operador o administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "reason": "El cliente no se presentó durante el intervalo contratado."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "RES-003",
    "status": "no_show",
    "financial_resolution": {
      "original_total": 90000,
      "received": 50000,
      "penalty": 27000,
      "refund_due": 23000,
      "outstanding": 0
    }
  }
}
```

### Validaciones

- Reserva confirmada.
- Intervalo finalizado.
- Ausencia de asistencia válida.
- Aplicar RN-47.
- Registrar responsable.
- No duplicar penalizaciones ni devoluciones.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — SERVICE_NOT_FINISHED.
- 409 — ATTENDANCE_ALREADY_REGISTERED.
- 409 — INVALID_STATE_TRANSITION.

---

# 13. Endpoints — Pagos y comprobantes

---

## EP-49. Listado de pagos de una reserva

**Método:** GET  
**Ruta:** `/reservations/{reservation_id}/payments`  
**Rol:** titular y personal autorizado.  
**Headers:** HDR-03.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 2,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "PAY-001",
      "amount": 30000,
      "method": "cash",
      "received_at": "2027-01-10T11:05:00-05:00"
    },
    {
      "id": "PAY-002",
      "amount": 60000,
      "method": "bank_transfer",
      "received_at": "2027-01-21T18:00:00-05:00"
    }
  ]
}
```

### Validaciones

- Autorización sobre la reserva.
- Diferenciar pagos efectivos de comprobantes.
- No exponer referencias privadas innecesarias.
- Aplicar paginación.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 400 — VALIDATION_ERROR.

---

## EP-50. Registro de pago en efectivo

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/payments`  
**Rol:** operador o administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "method": "cash",
  "amount": 30000,
  "notes": "Anticipo recibido en recepción."
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "PAY-001",
    "reservation_id": "RES-002",
    "amount": 30000,
    "method": "cash",
    "status": "effective",
    "received_at": "2027-01-10T11:05:00-05:00",
    "financial": {
      "received": 30000,
      "outstanding": 60000
    },
    "reservation_status": "confirmed"
  }
}
```

El ejemplo presupone que todas las condiciones de confirmación automática se satisfacen.

### Validaciones

- Importe entero positivo.
- Saldo suficiente para aceptar el pago ordinario.
- Reserva autorizada.
- Medio de pago efectivo.
- Idempotencia.
- Reconocimiento único.
- Evaluación de condiciones de confirmación.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — PAYMENT_EXCEEDS_BALANCE.
- 409 — INVALID_STATE_TRANSITION.
- 409 — IDEMPOTENCY_CONFLICT.

---

## EP-51. Presentación de comprobante

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/payment-proofs`  
**Rol:** cliente titular, operador o administrador autorizado.  
**Headers:** HDR-06.

### Solicitud

La operación será multipart. La siguiente representación JSON describe los campos de información que deberá contener, sin sustituir el archivo binario.

```json
{
  "method": "bank_transfer",
  "provider": "BANCO_DEMO",
  "external_reference": "TRX-20270110-0001",
  "amount": 40000,
  "transaction_at": "2027-01-10T13:55:00-05:00",
  "file": "comprobante-demo.pdf"
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "CMP-001",
    "reservation_id": "RES-004",
    "amount": 40000,
    "method": "bank_transfer",
    "status": "pending_review",
    "submitted_at": "2027-01-10T14:00:00-05:00"
  }
}
```

### Validaciones

- Titularidad o alcance autorizado.
- Importe positivo.
- Referencia y proveedor válidos.
- Archivo permitido.
- Máximo 5 MiB.
- No reconocer dinero antes de verificar.
- No duplicar una transacción.

### Errores específicos

| HTTP | Código | Condición |
|---|---|---|
| 400 | VALIDATION_ERROR | Datos financieros inválidos. |
| 404 | RESOURCE_NOT_FOUND | Reserva no autorizada. |
| 409 | PAYMENT_DUPLICATE | Transacción previamente reconocida. |
| 413 | FILE_TOO_LARGE | Archivo superior a 5 MiB. |
| 415 | UNSUPPORTED_MEDIA_TYPE | Archivo no permitido. |
| 429 | RATE_LIMIT_EXCEEDED | RL-17 excedido. |

---

## EP-52. Listado de comprobantes

**Método:** GET  
**Ruta:** `/payment-proofs`  
**Rol:** analista financiero y demás usuarios dentro de su alcance autorizado.  
**Headers:** HDR-03.

### Parámetros

`?status=pending_review&reservation_id=RES-004&page=1`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "CMP-001",
      "reservation_id": "RES-004",
      "amount": 40000,
      "method": "bank_transfer",
      "status": "pending_review",
      "submitted_at": "2027-01-10T14:00:00-05:00"
    }
  ]
}
```

### Validaciones

- Cliente: solamente comprobantes propios.
- Operador: comprobantes de sedes asignadas.
- Financiero: alcance empresarial.
- Proteger archivos y referencias privadas.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.

---

## EP-53. Descarga privada de comprobante

**Método:** GET  
**Ruta:** `/payment-proofs/{proof_id}/file`  
**Rol:** titular o empleado expresamente autorizado.  
**Headers:** HDR-07.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

Este endpoint devuelve el archivo binario correspondiente, no JSON.

Ejemplo de encabezados:

```http
Content-Type: application/pdf
Content-Disposition: attachment; filename="comprobante-CMP-001.pdf"
Cache-Control: private, no-store
```

### Validaciones

- Autorización sobre el comprobante.
- Archivo perteneciente al recurso solicitado.
- No permitir seleccionar rutas arbitrarias.
- No exponer ubicaciones internas de almacenamiento.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 401 — TOKEN_INVALID.
- 503 — SERVICE_UNAVAILABLE: archivo temporalmente inaccesible.

---

## EP-54. Aprobación o rechazo de comprobante

**Método:** POST  
**Ruta:** `/payment-proofs/{proof_id}/review`  
**Rol:** analista financiero.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "decision": "approved",
  "verified_amount": 40000,
  "verified_received_at": "2027-01-10T13:55:00-05:00",
  "notes": "Transacción verificada en el entorno financiero simulado."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "CMP-001",
    "status": "approved",
    "reviewed_by": "USR-020",
    "reviewed_at": "2027-01-10T14:05:00-05:00",
    "payment": {
      "id": "PAY-003",
      "amount": 40000,
      "status": "effective"
    },
    "reservation_status": "confirmed"
  }
}
```

### Solicitud alternativa de rechazo

```json
{
  "decision": "rejected",
  "notes": "La referencia no corresponde a una transacción verificada."
}
```

Para un rechazo exitoso, la respuesta deberá indicar `status: rejected` y `payment: null`.

### Validaciones

- Comprobante pendiente.
- Decisión autorizada.
- Motivo obligatorio en rechazo.
- No reconocer doblemente una transacción.
- Registrar importe y fecha efectivamente verificados.
- Si existe un importe diferente al declarado, conservar evidencia de la discrepancia.
- Si la reserva expiró, no reactivarla.
- Si existe un excedente real, conservar la incidencia financiera.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 404 — RESOURCE_NOT_FOUND.
- 409 — INVALID_STATE_TRANSITION.
- 409 — PAYMENT_DUPLICATE.
- 409 — IDEMPOTENCY_CONFLICT.

---

# 14. Endpoints — Devoluciones

---

## EP-55. Listado de devoluciones

**Método:** GET  
**Ruta:** `/refunds`  
**Rol:** titular y empleados autorizados.  
**Headers:** HDR-03.

### Parámetros

`?status=approved&reservation_id=RES-002&page=1`

Otros filtros autorizados:

- date_from.
- date_to.
- site_id.
- overdue.

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "DEV-001",
      "reservation_id": "RES-002",
      "requested_amount": 30000,
      "approved_amount": 30000,
      "status": "approved",
      "due_date": "2027-01-27"
    }
  ]
}
```

### Validaciones

- Respetar titularidad y sede.
- Filtrar devoluciones vencidas correctamente.
- Distinguir solicitadas, aprobadas y ejecutadas.
- No tratar aprobación como ejecución.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.

---

## EP-56. Solicitud de devolución

**Método:** POST  
**Ruta:** `/reservations/{reservation_id}/refunds`  
**Rol:** titular, operador o administrador autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "amount": 30000,
  "reason": "Devolución correspondiente a una cancelación autorizada."
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "DEV-002",
    "reservation_id": "RES-005",
    "requested_amount": 30000,
    "approved_amount": null,
    "status": "requested"
  }
}
```

### Validaciones

- Existencia de dinero susceptible de devolución.
- Importe positivo.
- Motivo obligatorio.
- Política comercial aplicable.
- No duplicar una solicitud que ya representa la misma obligación.
- El solicitante no adquiere facultad de aprobación.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — REFUND_NOT_ALLOWED.
- 409 — REFUND_LIMIT_EXCEEDED.
- 409 — IDEMPOTENCY_CONFLICT.

---

## EP-57. Aprobación o rechazo de devolución

**Método:** POST  
**Ruta:** `/refunds/{refund_id}/review`  
**Rol:** analista financiero.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "decision": "approved",
  "approved_amount": 30000,
  "notes": "Importe autorizado conforme a la política comercial."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "DEV-001",
    "status": "approved",
    "approved_amount": 30000,
    "approved_at": "2027-01-20T11:00:00-05:00",
    "due_date": "2027-01-27",
    "approved_by": "USR-020"
  }
}
```

### Validaciones

- Devolución solicitada.
- Importe aprobado positivo y no superior al solicitado.
- No superar dinero susceptible de restitución.
- Considerar otras devoluciones aprobadas.
- Separación de responsabilidades.
- Aplicar plazo RN-42.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 404 — RESOURCE_NOT_FOUND.
- 409 — REFUND_LIMIT_EXCEEDED.
- 409 — INVALID_STATE_TRANSITION.

Para rechazar deberá indicarse `decision: rejected` y un motivo obligatorio. No se reconocerá una obligación aprobada por esa solicitud.

---

## EP-58. Ejecución simulada de devolución

**Método:** POST  
**Ruta:** `/refunds/{refund_id}/execute`  
**Rol:** analista financiero autorizado.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "method": "bank_transfer",
  "external_reference": "REFUND-DEMO-0001",
  "executed_amount": 30000
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "DEV-001",
    "status": "executed",
    "executed_amount": 30000,
    "executed_at": "2027-01-21T10:00:00-05:00",
    "executed_by": "USR-020",
    "reservation_id": "RES-002"
  }
}
```

### Validaciones

- Devolución aprobada.
- Importe coincidente con la autorización.
- No ejecutar dos veces.
- No superar límites acumulados.
- Referencia financiera no duplicada.
- Registrar operación simulada.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — INVALID_STATE_TRANSITION.
- 409 — REFUND_LIMIT_EXCEEDED.
- 409 — REFUND_ALREADY_EXECUTED.
- 409 — IDEMPOTENCY_CONFLICT.

Una restitución parcial podrá gestionarse mediante solicitudes independientes autorizadas. No se establece en esta versión una ejecución fraccionada de una misma devolución aprobada.

---

# 15. Endpoints — Mantenimiento y cierres

---

## EP-59. Listado de mantenimientos

**Método:** GET  
**Ruta:** `/maintenance`  
**Rol:** operador, administrador de operaciones y personal autorizado.  
**Headers:** HDR-03.

### Parámetros

`?site_id=SED-01&status=scheduled&date_from=2027-01-01&date_to=2027-01-31`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "MAN-001",
      "court_id": "CAN-01",
      "type": "preventive",
      "starts_at": "2027-01-25T08:00:00-05:00",
      "ends_at": "2027-01-25T12:00:00-05:00",
      "status": "scheduled"
    }
  ]
}
```

### Validaciones

- Alcance por sede.
- Filtros temporales válidos.
- Proteger observaciones internas.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.

---

## EP-60. Creación de mantenimiento o cierre

**Método:** POST  
**Ruta:** `/maintenance`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "court_id": "CAN-01",
  "type": "preventive",
  "starts_at": "2027-01-25T08:00:00-05:00",
  "ends_at": "2027-01-25T12:00:00-05:00",
  "reason": "Revisión de superficie sintética."
}
```

### Respuesta exitosa — HTTP 201

```json
{
  "data": {
    "id": "MAN-001",
    "court_id": "CAN-01",
    "type": "preventive",
    "status": "scheduled",
    "blocked_minutes": 240,
    "affected_reservations": []
  }
}
```

### Valores permitidos de type

- `preventive`.
- `corrective`.
- `emergency_closure`.

### Validaciones

- Cancha autorizada.
- Intervalo válido.
- Motivo obligatorio.
- Control de concurrencia con nuevas reservas.
- Identificar compromisos afectados.
- Un mantenimiento preventivo incompatible deberá rechazarse hasta gestionar los compromisos.
- Un cierre de emergencia podrá establecerse identificando expresamente las reservas afectadas.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.
- 409 — MAINTENANCE_CONFLICT.
- 409 — FUTURE_RESERVATIONS_EXIST.
- 409 — IDEMPOTENCY_CONFLICT.

---

## EP-61. Consulta de mantenimiento y reservas afectadas

**Método:** GET  
**Ruta:** `/maintenance/{maintenance_id}`  
**Rol:** administrador de operaciones y personal autorizado.  
**Headers:** HDR-03.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "MAN-002",
    "court_id": "CAN-06",
    "type": "emergency_closure",
    "reason": "Falla de iluminación.",
    "starts_at": "2027-01-20T18:00:00-05:00",
    "ends_at": "2027-01-20T23:00:00-05:00",
    "status": "active",
    "affected_reservations": [
      {
        "id": "RES-010",
        "status": "confirmed",
        "resolution_pending": true
      },
      {
        "id": "RES-011",
        "status": "confirmed",
        "resolution_pending": true
      }
    ]
  }
}
```

### Validaciones

- Alcance autorizado.
- Identificar compromisos afectados.
- No confundir afectación con cancelación.
- Cuando existan más resultados que el límite ordinario, ofrecer una consulta paginada del conjunto afectado.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 403 — PERMISSION_DENIED.

---

## EP-62. Finalización de mantenimiento

**Método:** POST  
**Ruta:** `/maintenance/{maintenance_id}/complete`  
**Rol:** administrador de operaciones.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "notes": "La reparación concluyó satisfactoriamente."
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "MAN-001",
    "status": "completed",
    "scheduled_end": "2027-01-25T12:00:00-05:00",
    "actual_end": "2027-01-25T10:30:00-05:00",
    "court_reopened": true
  }
}
```

### Validaciones

- Mantenimiento vigente susceptible de finalización.
- Registrar momento efectivo.
- Conservar otros bloqueos.
- No reactivar instalaciones desactivadas.
- No reactivar reservas previamente canceladas.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — INVALID_STATE_TRANSITION.
- 409 — IDEMPOTENCY_CONFLICT.

---

# 16. Endpoints — Notificaciones

---

## EP-63. Listado de notificaciones propias

**Método:** GET  
**Ruta:** `/notifications`  
**Rol:** usuarios autenticados.  
**Headers:** HDR-03.

### Parámetros

`?read=false&page=1`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "NOT-001",
      "type": "reservation_confirmed",
      "title": "Reserva confirmada",
      "message": "Tu reserva RES-001 está confirmada.",
      "reservation_id": "RES-001",
      "read": false,
      "created_at": "2027-01-10T10:08:00-05:00"
    }
  ]
}
```

### Validaciones

- Exclusivamente notificaciones propias.
- No exponer secretos enviados mediante comunicaciones de recuperación.
- Paginación.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 401 — AUTH_REQUIRED.

---

## EP-64. Marcar notificación como leída

**Método:** PATCH  
**Ruta:** `/notifications/{notification_id}`  
**Rol:** titular autenticado.  
**Headers:** HDR-04.

### Solicitud

```json
{
  "read": true
}
```

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "id": "NOT-001",
    "read": true
  }
}
```

### Validaciones

- Titularidad.
- Solo campo de lectura autorizado.
- No modificar contenido ni evento original.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 404 — RESOURCE_NOT_FOUND.

---

## EP-65. Seguimiento técnico de notificaciones

**Método:** GET  
**Ruta:** `/admin/notifications`  
**Rol:** administrador del sistema.  
**Headers:** HDR-03.

### Parámetros

`?status=failed&page=1`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "NOT-002",
      "type": "reservation_confirmed",
      "status": "failed",
      "attempts": 2,
      "last_error_code": "DELIVERY_UNAVAILABLE",
      "created_at": "2027-01-10T10:08:00-05:00"
    }
  ]
}
```

### Validaciones

- Acceso técnico autorizado.
- No incluir credenciales temporales.
- No incluir cuerpos de comunicaciones sensibles.
- Aplicar filtros y paginación.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.

---

## EP-66. Reprocesamiento autorizado de notificación

**Método:** POST  
**Ruta:** `/admin/notifications/{notification_id}/retry`  
**Rol:** administrador del sistema.  
**Headers:** HDR-05.

### Solicitud

```json
{
  "reason": "Servicio de comunicaciones restablecido."
}
```

### Respuesta exitosa — HTTP 202

```json
{
  "data": {
    "id": "NOT-002",
    "status": "queued"
  }
}
```

### Validaciones

- Notificación fallida recuperable.
- Evento original todavía aplicable.
- Política de reintentos vigente.
- No duplicar efectos comerciales.
- No reenviar credenciales expiradas o invalidadas.

### Errores específicos

- 404 — RESOURCE_NOT_FOUND.
- 409 — NOTIFICATION_NOT_RETRYABLE.
- 409 — INVALID_STATE_TRANSITION.

---

# 17. Endpoints — Reportes empresariales

Los siguientes contratos describen resultados agregados.

La definición exhaustiva de los indicadores, conjuntos de datos de prueba y ejercicios SQL corresponderá a la Parte 6.

---

## EP-67. Reporte de ocupación

**Método:** GET  
**Ruta:** `/reports/occupancy`  
**Rol:** operador, administrador de operaciones y analista financiero.  
**Headers:** HDR-03.

### Parámetros

`?site_id=SED-01&date_from=2027-01-01&date_to=2027-01-31&group_by=court`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "date_from": "2027-01-01",
    "date_to": "2027-01-31",
    "group_by": "court",
    "results": [
      {
        "court_id": "CAN-01",
        "operating_minutes": 31620,
        "blocked_minutes": 1620,
        "commercial_minutes": 30000,
        "committed_minutes": 21000,
        "used_minutes": 18000,
        "occupancy_rate": 70,
        "utilization_rate": 60
      }
    ]
  }
}
```

### Validaciones

- Agrupación autorizada: sede, cancha o franja.
- Periodo máximo de 366 días.
- Alcance autorizado.
- No contar dos veces bloqueos superpuestos.
- Diferenciar utilización y compromiso.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 429 — RATE_LIMIT_EXCEEDED.

Cuando el tiempo comercializable sea cero, la tasa correspondiente deberá devolverse como `null`.

---

## EP-68. Reporte financiero

**Método:** GET  
**Ruta:** `/reports/revenue`  
**Rol:** administrador de operaciones y analista financiero.  
**Headers:** HDR-03.

### Parámetros

`?date_from=2027-01-01&date_to=2027-01-31&group_by=site`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "currency": "COP",
    "date_from": "2027-01-01",
    "date_to": "2027-01-31",
    "totals": {
      "received": 28400000,
      "refunded": 1200000,
      "net_cash": 27200000
    },
    "results": [
      {
        "site_id": "SED-01",
        "received": 12000000,
        "refunded": 500000,
        "net_cash": 11500000
      },
      {
        "site_id": "SED-02",
        "received": 10000000,
        "refunded": 400000,
        "net_cash": 9600000
      },
      {
        "site_id": "SED-03",
        "received": 6400000,
        "refunded": 300000,
        "net_cash": 6100000
      }
    ]
  }
}
```

### Validaciones

- Fecha efectiva del movimiento financiero.
- Excluir importes pendientes de aprobación.
- Agrupación por sede o cancha.
- No duplicar importes por relaciones múltiples.
- Los totales solo incluyen recursos autorizados.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-69. Reporte de obligaciones pendientes

**Método:** GET  
**Ruta:** `/reports/outstanding-balances`  
**Rol:** administrador de operaciones y analista financiero.  
**Headers:** HDR-03.

### Parámetros

`?site_id=SED-01&as_of=2027-01-31&group_by=site`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "as_of": "2027-01-31",
    "currency": "COP",
    "results": [
      {
        "site_id": "SED-01",
        "reservations_with_balance": 3,
        "outstanding_total": 130000,
        "approved_refunds_pending": 40000,
        "overdue_refunds": 20000
      }
    ]
  }
}
```

### Validaciones

- Distinguir cuentas por cobrar de obligaciones de restitución.
- Excluir obligaciones extinguidas.
- Considerar el estado económico al corte solicitado.
- No utilizar pagos posteriores al corte para alterar retrospectivamente el resultado sin aplicar la política histórica correspondiente.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 429 — RATE_LIMIT_EXCEEDED.

**Dependencia:** PA-15.

---

## EP-70. Reporte de cancelaciones e inasistencias

**Método:** GET  
**Ruta:** `/reports/reservation-outcomes`  
**Rol:** operador, administrador de operaciones y analista financiero.  
**Headers:** HDR-03.

### Parámetros

`?site_id=SED-01&date_from=2027-01-01&date_to=2027-01-31`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "site_id": "SED-01",
    "total_reservations": 120,
    "completed": 90,
    "cancelled": 20,
    "no_show": 10,
    "cancellation_rate": 16.67,
    "no_show_rate": 10
  }
}
```

### Validaciones

- Diferenciar denominadores de cancelación e inasistencia.
- Cancelación sobre reservas registradas del conjunto.
- Inasistencia sobre servicios con resultado definitivo de prestación o ausencia.
- Identificar indicadores no aplicables mediante `null`.
- Restricción por sede.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-71. Ranking de clientes

**Método:** GET  
**Ruta:** `/reports/customers`  
**Rol:** administrador de operaciones y analista financiero con información limitada.  
**Headers:** HDR-03.

### Parámetros

`?date_from=2027-01-01&date_to=2027-01-31&ordering=-completed_reservations&limit=10`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "results": [
      {
        "customer_id": "USR-001",
        "customer_name": "Felipe Hernández",
        "total_reservations": 12,
        "completed_reservations": 10,
        "cancelled_reservations": 1,
        "no_show_reservations": 1
      },
      {
        "customer_id": "USR-002",
        "customer_name": "Camila Torres",
        "total_reservations": 9,
        "completed_reservations": 8,
        "cancelled_reservations": 1,
        "no_show_reservations": 0
      }
    ]
  }
}
```

### Validaciones

- Límite de resultados entre 1 y 100.
- Ordenamiento autorizado.
- Empates resueltos de manera estable.
- Alcance autorizado.
- No aplicar sanciones automáticas a partir del ranking.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-72. Reporte comparativo entre periodos

**Método:** GET  
**Ruta:** `/reports/comparison`  
**Rol:** administrador de operaciones y analista financiero.  
**Headers:** HDR-03.

### Parámetros

`?metric=net_cash&period_a_from=2027-01-01&period_a_to=2027-01-31&period_b_from=2027-02-01&period_b_to=2027-02-28`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "data": {
    "metric": "net_cash",
    "currency": "COP",
    "period_a": {
      "from": "2027-01-01",
      "to": "2027-01-31",
      "value": 2000000
    },
    "period_b": {
      "from": "2027-02-01",
      "to": "2027-02-28",
      "value": 2500000
    },
    "absolute_change": 500000,
    "percentage_change": 25
  }
}
```

### Validaciones

- Métrica incluida en una lista autorizada.
- Periodos válidos.
- Igual alcance para ambos periodos.
- No dividir entre cero.
- No presentar unidades incompatibles como comparables.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 429 — RATE_LIMIT_EXCEEDED.

---

## EP-73. Exportación de reporte

**Método:** GET  
**Ruta:** `/reports/{report_type}/export`  
**Rol:** administrador de operaciones y analista financiero.  
**Headers:** HDR-08.

### Parámetros

`?format=csv&date_from=2027-01-01&date_to=2027-01-31&site_id=SED-01`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

Contenido CSV, no JSON.

```csv
site_id,received,refunded,net_cash,currency
SED-01,12000000,500000,11500000,COP
```

Encabezados:

```http
Content-Type: text/csv; charset=utf-8
Content-Disposition: attachment; filename="revenue-2027-01.csv"
```

### Validaciones

- Tipo de reporte autorizado.
- Máximo 50.000 registros exportables.
- Mismos criterios de cálculo que el reporte consultable.
- Protección de información privada.
- Evitar que datos textuales se interpreten como fórmulas peligrosas al abrir el CSV en una hoja de cálculo.
- Registrar auditoría de exportación.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.
- 409 — EXPORT_LIMIT_EXCEEDED.
- 429 — RATE_LIMIT_EXCEEDED.
- 503 — SERVICE_UNAVAILABLE.

El PDF no será un formato obligatorio en esta versión.

---

# 18. Endpoints — Auditoría, seguridad y operación técnica

---

## EP-74. Consulta de auditoría

**Método:** GET  
**Ruta:** `/audit/events`  
**Rol:** administrador de operaciones, analista financiero y administrador del sistema según alcance.  
**Headers:** HDR-03.

### Parámetros

`?resource_type=reservation&resource_id=RES-001&date_from=2027-01-01&date_to=2027-01-31&page=1`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "AUD-EVT-001",
      "event_type": "reservation_confirmed",
      "actor_id": "USR-010",
      "resource_type": "reservation",
      "resource_id": "RES-001",
      "occurred_at": "2027-01-10T10:08:00-05:00",
      "before": {
        "status": "pending"
      },
      "after": {
        "status": "confirmed"
      },
      "result": "success",
      "request_id": "req-001000"
    }
  ]
}
```

### Validaciones

- Alcance autorizado.
- Filtros pertinentes.
- Excluir secretos.
- No permitir operaciones de modificación sobre eventos.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.

---

## EP-75. Consulta de eventos de seguridad

**Método:** GET  
**Ruta:** `/security/events`  
**Rol:** administrador del sistema.  
**Headers:** HDR-03.

### Parámetros

`?event_type=refresh_token_reuse&date_from=2027-01-01&date_to=2027-01-31`

**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "count": 1,
  "page": 1,
  "page_size": 20,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "SEC-EVT-001",
      "event_type": "refresh_token_reuse",
      "user_id": "USR-001",
      "session_id": "SES-001",
      "occurred_at": "2027-01-10T10:15:00-05:00",
      "severity": "high",
      "action_taken": "session_revoked"
    }
  ]
}
```

### Validaciones

- Rol técnico autorizado.
- No exponer el refresh token reutilizado.
- No mostrar contraseñas intentadas.
- Aplicar paginación y filtros.

### Errores específicos

- 400 — VALIDATION_ERROR.
- 403 — PERMISSION_DENIED.

---

## EP-76. Comprobación de disponibilidad básica

**Método:** GET  
**Ruta:** `/health/live`  
**Rol:** público.  
**Headers:** HDR-01.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "status": "ok"
}
```

### Validaciones

- Confirmar únicamente la disponibilidad básica del proceso.
- No exponer detalles técnicos privados.
- No realizar operaciones comerciales.

### Errores específicos

- 503 — SERVICE_UNAVAILABLE: el servicio no puede responder adecuadamente.

Si el proceso está completamente detenido, puede no existir una respuesta HTTP generada por la aplicación.

---

## EP-77. Comprobación de preparación operativa

**Método:** GET  
**Ruta:** `/health/ready`  
**Rol:** público con información mínima.  
**Headers:** HDR-01.  
**Body:** ninguno.

### Respuesta exitosa — HTTP 200

```json
{
  "status": "ready"
}
```

### Respuesta de dependencia crítica indisponible — HTTP 503

```json
{
  "status": "not_ready"
}
```

### Validaciones

- Comprobar disponibilidad de dependencias críticas.
- No revelar credenciales, direcciones internas ni configuraciones.
- No indicar preparación operativa cuando la base de datos no permite ejecutar operaciones esenciales.

### Errores específicos

- 503 — SERVICE_UNAVAILABLE.

---

# 19. Resumen del catálogo de endpoints

| Módulo | Endpoints | Cantidad |
|---|---|---:|
| Autenticación y sesiones | EP-01 a EP-12 | 12 |
| Perfiles y empleados | EP-13 a EP-19 | 7 |
| Infraestructura deportiva | EP-20 a EP-30 | 11 |
| Disponibilidad y precios | EP-31 a EP-38 | 8 |
| Reservas | EP-39 a EP-48 | 10 |
| Pagos y comprobantes | EP-49 a EP-54 | 6 |
| Devoluciones | EP-55 a EP-58 | 4 |
| Mantenimiento | EP-59 a EP-62 | 4 |
| Notificaciones | EP-63 a EP-66 | 4 |
| Reportes | EP-67 a EP-73 | 7 |
| Auditoría y operación técnica | EP-74 a EP-77 | 4 |
| **Total** | | **77** |

---

# 20. Matriz de trazabilidad entre historias y endpoints

| Historia | Endpoints principales |
|---|---|
| HU-01 | EP-01 |
| HU-02 | EP-02, EP-03 |
| HU-03 | EP-04 |
| HU-04 | EP-05 |
| HU-05 | EP-06, EP-07, EP-08, EP-09 |
| HU-06 | EP-10 |
| HU-07 | EP-11, EP-12 |
| HU-08 | EP-13, EP-14 |
| HU-09 | EP-20, EP-23, EP-24 |
| HU-10 | EP-21, EP-22, EP-25, EP-26 |
| HU-11 | EP-28, EP-29, EP-30 |
| HU-12 | EP-27 |
| HU-13 | EP-31 |
| HU-14 | EP-38, EP-39 |
| HU-15 | EP-40 |
| HU-16 | EP-43, EP-50, EP-54 |
| HU-17 | Procesamiento interno, EP-31, EP-39, EP-42, EP-43 |
| HU-18 | EP-41, EP-42 |
| HU-19 | EP-44 |
| HU-20 | EP-45 |
| HU-21 | EP-46, EP-47, EP-48 |
| HU-22 | EP-32, EP-33, EP-34 |
| HU-23 | EP-35, EP-36, EP-37 |
| HU-24 | EP-38 |
| HU-25 | EP-50 |
| HU-26 | EP-51, EP-52, EP-53 |
| HU-27 | EP-54 |
| HU-28 | EP-42, EP-49, EP-52, EP-55 |
| HU-29 | EP-55, EP-56, EP-57, EP-58 |
| HU-30 | EP-60 |
| HU-31 | EP-60, EP-61 |
| HU-32 | EP-62 |
| HU-33 | Procesamiento interno, EP-63 |
| HU-34 | EP-63, EP-64, EP-65, EP-66 |
| HU-35 | EP-67 |
| HU-36 | EP-68, EP-72 |
| HU-37 | EP-70, EP-71 |
| HU-38 | EP-69, EP-72, EP-73 |
| HU-39 | EP-74, EP-75 |
| HU-40 | EP-15 a EP-19 |

No todas las historias requieren un endpoint independiente.

Los procesos automáticos deben poder verificarse mediante su comportamiento observable y las pruebas correspondientes.

---

# 21. Procesos internos que no deberán exponerse indiscriminadamente

| ID | Proceso | Requisito relacionado |
|---|---|---|
| PROC-01 | Expiración de reservas pendientes. | RN-18, RNF-32 |
| PROC-02 | Liberación de utilizaciones promocionales provisionales. | RN-28 |
| PROC-03 | Confirmación automática tras reconocimiento de pago. | RN-17 |
| PROC-04 | Generación de notificaciones comerciales. | RN-55 |
| PROC-05 | Generación de recordatorios. | RNF-35 |
| PROC-06 | Reintento controlado de comunicaciones. | RNF-36 |
| PROC-07 | Identificación de devoluciones vencidas. | RNF-37 |
| PROC-08 | Limpieza segura de credenciales históricas. | RET-07 |
| PROC-09 | Detección de incidencias financieras. | RN-33, RN-36 |
| PROC-10 | Generación de copias de seguridad. | RNF-48 a RNF-55 |
| PROC-11 | Limpieza de archivos temporales. | SEG-71 |
| PROC-12 | Conservación y limpieza de registros técnicos. | RET-01 a RET-07 |

No deberá existir una operación pública que permita a un cliente ejecutar libremente tareas administrativas, expirar reservas ajenas o iniciar procesos técnicos masivos.

---

# 22. Flujos integrados de consumo de la API

Los siguientes recorridos permiten comprobar que los endpoints pueden utilizarse conjuntamente sin depender de una interfaz gráfica.

## API-F01. Cliente nuevo que realiza una reserva

| Paso | Endpoint | Resultado requerido |
|---|---|---|
| 1 | EP-01 | Cuenta registrada. |
| 2 | EP-02 | Correo verificado. |
| 3 | EP-04 | Sesión JWT establecida. |
| 4 | EP-20 | Sede localizada. |
| 5 | EP-23 | Cancha seleccionada. |
| 6 | EP-31 | Intervalo consultado. |
| 7 | EP-38 | Precio cotizado. |
| 8 | EP-39 | Reserva pendiente creada. |
| 9 | EP-51 | Comprobante presentado. |
| 10 | EP-54 | Pago aprobado por financiero. |
| 11 | EP-42 | Reserva confirmada consultable. |
| 12 | EP-63 | Notificación consultable. |

---

## API-F02. Sesión JWT comprometida

| Paso | Endpoint | Resultado requerido |
|---|---|---|
| 1 | EP-04 | Emisión de ACCESS-A y REFRESH-A. |
| 2 | EP-05 | Rotación hacia ACCESS-B y REFRESH-B. |
| 3 | EP-05 | Reutilización de REFRESH-A. |
| 4 | EP-13 | ACCESS-B rechazado por revocación de sesión. |
| 5 | EP-05 | REFRESH-B rechazado. |
| 6 | EP-75 | Evento de reutilización identificable. |
| 7 | EP-04 | Nueva sesión independiente establecida. |

---

## API-F03. Reserva presencial con pago completo

| Paso | Endpoint | Resultado requerido |
|---|---|---|
| 1 | EP-04 | Operador autenticado. |
| 2 | EP-15 | Cliente identificado. |
| 3 | EP-31 | Disponibilidad comprobada. |
| 4 | EP-38 | Precio establecido. |
| 5 | EP-40 | Reserva registrada. |
| 6 | EP-50 | Pago efectivo reconocido. |
| 7 | EP-43 | Confirmación manual, únicamente si todavía procede. |
| 8 | EP-46 | Asistencia registrada. |
| 9 | EP-47 | Servicio finalizado. |
| 10 | EP-74 | Operaciones críticas consultables. |

---

## API-F04. Cancelación con devolución

| Paso | Endpoint | Resultado requerido |
|---|---|---|
| 1 | EP-42 | Reserva y pagos consultados. |
| 2 | EP-44 | Cancelación aceptada. |
| 3 | EP-55 | Obligación de restitución identificada. |
| 4 | EP-57 | Devolución aprobada. |
| 5 | EP-58 | Devolución ejecutada. |
| 6 | EP-42 | Situación económica actualizada. |
| 7 | EP-68 | Movimiento financiero reflejado. |

---

## API-F05. Cierre inesperado de instalación

| Paso | Endpoint | Resultado requerido |
|---|---|---|
| 1 | EP-60 | Cierre registrado. |
| 2 | EP-61 | Reservas afectadas identificadas. |
| 3 | EP-31 | Nuevas contrataciones incompatibles bloqueadas. |
| 4 | EP-45 | Reprogramación de clientes que acepten el cambio. |
| 5 | EP-44 | Cancelación excepcional de otros clientes. |
| 6 | EP-57 | Devoluciones autorizadas. |
| 7 | EP-62 | Instalación reabierta cuando corresponda. |

---

## API-F06. Retirada de permisos de empleado

| Paso | Endpoint | Resultado requerido |
|---|---|---|
| 1 | EP-04 | Empleado inicia sesión. |
| 2 | EP-41 | Accede a una sede inicialmente autorizada. |
| 3 | EP-17 | Administrador retira la autorización. |
| 4 | EP-41 | El conjunto de reservas ya no incluye dicha sede. |
| 5 | EP-42 | Acceso directo a reserva de esa sede rechazado. |
| 6 | EP-50 | Registro de pago no autorizado rechazado. |
| 7 | EP-74 | Cambio administrativo identificable. |

---

# 23. Requisitos de documentación del contrato

## DOC-API-01. Documentación OpenAPI

El proyecto deberá disponer de documentación del contrato de la API mediante una especificación OpenAPI.

No se impone una biblioteca concreta para generarla.

La documentación deberá identificar:

- Método.
- Ruta.
- Descripción funcional.
- Requisitos de autenticación.
- Parámetros de ruta.
- Parámetros de consulta.
- Encabezados.
- Campos de entrada.
- Campos obligatorios.
- Tipos de datos.
- Enumeraciones.
- Respuestas exitosas.
- Errores.
- Ejemplos.
- Restricciones relevantes.

## DOC-API-02. Documentación interactiva

Deberá existir un mecanismo que permita explorar y probar el contrato documentado en un ambiente de desarrollo o evaluación.

## DOC-API-03. Colección de pruebas HTTP

El desarrollador deberá entregar una colección reutilizable de solicitudes para probar:

1. Registro.
2. Verificación.
3. Login.
4. Refresh.
5. Logout.
6. Administración de empleados.
7. Consulta de disponibilidad.
8. Creación de reservas.
9. Cancelaciones.
10. Reprogramaciones.
11. Pagos.
12. Devoluciones.
13. Reportes.

Se aceptarán herramientas equivalentes a Postman, Bruno o Insomnia.

No deberán incluirse credenciales reales ni tokens productivos.

## DOC-API-04. Consistencia documental

La documentación deberá coincidir con el comportamiento implementado.

No será válido documentar HTTP 409 para un conflicto de reserva si la implementación devuelve sistemáticamente HTTP 500.

## DOC-API-05. Versionado

Las modificaciones incompatibles del contrato deberán documentarse.

La incorporación de nuevos endpoints no deberá alterar silenciosamente el significado de campos existentes.

---

# 24. Puntos adicionales a aclarar con el cliente

## PA-21. Promociones durante reprogramaciones

**Declaración del cliente:**

> Si alguien reservó con un descuento de enero y después cambia para febrero, no sabemos si debería conservar ese descuento.

**Punto a aclarar con el cliente:**

¿La promoción original deberá conservarse durante una reprogramación, reevaluarse según el nuevo intervalo o perderse?

**Ejemplo pendiente:**

- Precio original: $100.000.
- Descuento aplicado: 20%.
- Precio contratado: $80.000.
- Nueva fecha sin promoción.
- Nueva tarifa ordinaria: $100.000.

No se ha determinado si el nuevo precio será $80.000 o $100.000 ni cómo se gestionará la utilización promocional original.

**Impacto:** EP-45, RN-25, RN-28, RN-45.

---

## PA-22. Precio contratado igual a cero

**Declaración del cliente:**

> Para inauguraciones y eventos especiales podríamos regalar una hora completa a algunos clientes.

**Punto a aclarar con el cliente:**

¿Se admitirán reservas gratuitas mediante promociones del 100%? En caso afirmativo, ¿se confirmarán automáticamente sin un movimiento financiero o requerirán autorización adicional?

**Ejemplo pendiente:**

- Tarifa: $65.000.
- Descuento: 100%.
- Precio final: $0.
- Anticipo calculado: $0.

No deberá crearse un pago ficticio de cero pesos para confirmar una reserva gratuita.

**Impacto:** EP-36, EP-39, EP-43, RN-16, RN-29.

---

## PA-23. Reprogramación que requiere dinero adicional

**Declaración del cliente:**

> Si alguien quiere cambiar de una cancha barata a una más cara, deberíamos darle unos minutos para completar el anticipo.

**Punto a aclarar con el cliente:**

¿Se permitirá retener provisionalmente el nuevo horario mientras el cliente completa la diferencia del anticipo?

**Ejemplo pendiente:**

- Reserva original: $65.000.
- Pagos existentes: $20.000.
- Nueva contratación: $90.000.
- Anticipo nuevo: $27.000.
- Diferencia necesaria: $7.000.

La política ordinaria actual no permite completar la reprogramación hasta satisfacer el anticipo.

No se ha definido si podrá mantenerse provisionalmente el nuevo horario ni cómo se evitaría bloquear dos instalaciones mediante una misma contratación.

**Impacto:** EP-45, RN-44, RN-45.

---

## PA-24. Configuraciones específicas por cancha

**Declaración del cliente:**

> Hay sedes que abren a las seis, pero algunas canchas solo se pueden usar desde las ocho por temas de iluminación o ruido.

**Punto a aclarar con el cliente:**

¿Las canchas podrán tener horarios particulares que reduzcan o amplíen el horario general del establecimiento?

**Ejemplo pendiente:**

Arena Atalaya opera de 06:00 a 23:00.

CAN-01 podría funcionar de 08:00 a 21:00.

No se ha determinado si una cancha también podría disponer de un horario que exceda el horario general de su sede.

**Impacto:** ENT-11, EP-28, EP-29, EP-31, RN-09.

---

# 25. Precisiones de alcance y decisiones de esta versión

| ID | Precisión |
|---|---|
| PRE-01 | El contrato utiliza nombres de campos y rutas en inglés para mantener consistencia profesional. Los mensajes públicos se expresan en español. |
| PRE-02 | El contrato adopta paginación con página y tamaño. La estrategia física de consulta sigue siendo una decisión técnica. |
| PRE-03 | La API utiliza operaciones específicas para transiciones comerciales críticas, en lugar de permitir modificaciones arbitrarias de estados. |
| PRE-04 | Se exige CSV como formato inicial de exportación. PDF y Excel podrán añadirse posteriormente. |
| PRE-05 | Los ejemplos financieros y temporales son independientes entre endpoints, salvo cuando se describen como un flujo integrado. |
| PRE-06 | Los ejemplos utilizan marcadores de credenciales y valores ficticios; no son JWT utilizables ni comprobantes reales. |
| PRE-07 | Las ampliaciones relacionadas con reservas recurrentes, múltiples canchas, créditos empresariales y saldos reutilizables no están resueltas. |
| PRE-08 | La revocación completa de sesiones debe cumplir la política estricta definida en la Parte 4. |
| PRE-09 | Los contratos de horarios específicos por cancha y los flujos especiales de activación de empleados deberán completarse según las decisiones pendientes y el procedimiento seguro adoptado. |
| PRE-10 | No se exige crear endpoints CRUD para todos los conceptos del dominio. La existencia de una entidad conceptual no implica que deba exponerse directamente. |
| PRE-11 | Las clasificaciones deportivas iniciales podrán proporcionarse como datos de configuración del proyecto; su administración mediante API queda fuera del contrato obligatorio inicial. |
| PRE-12 | Las funciones de lectura de notificaciones y revocación masiva de sesiones propias complementan el alcance de las historias correspondientes. |

---

# 26. Ejercicios de revisión del contrato para el desarrollador

| ID | Pregunta o ejercicio |
|---|---|
| API-REV-01 | Identifica los endpoints que requieren autorización por objeto y explica sus diferencias. |
| API-REV-02 | Determina cuáles operaciones pueden producir conflictos por concurrencia. |
| API-REV-03 | Clasifica los endpoints que necesitan idempotencia y justifica sus alcances. |
| API-REV-04 | Explica por qué EP-39 no permite que el cliente indique arbitrariamente customer_id. |
| API-REV-05 | Explica por qué una cotización utiliza POST aunque no constituya una contratación. |
| API-REV-06 | Identifica cuándo corresponde responder HTTP 400 y cuándo HTTP 409. |
| API-REV-07 | Justifica cuándo utilizar HTTP 403 y cuándo HTTP 404. |
| API-REV-08 | Explica por qué no existe una actualización genérica del estado de reserva. |
| API-REV-09 | Determina qué operaciones deben conservar evidencia conjunta de auditoría. |
| API-REV-10 | Identifica los endpoints que necesitan resultados derivados de múltiples relaciones. |
| API-REV-11 | Explica cómo evitarías devolver información financiera innecesaria según el rol. |
| API-REV-12 | Analiza qué endpoints seguirían funcionando después de revocar una sesión. |
| API-REV-13 | Identifica qué contratos se modificarían si se aprueba PA-08. |
| API-REV-14 | Identifica qué contratos se modificarían si se aprueba PA-16. |
| API-REV-15 | Explica qué ocurre cuando una consulta de disponibilidad exitosa es seguida por un conflicto al reservar. |
| API-REV-16 | Determina cómo probarías EP-05 cuando diez solicitudes compiten por el mismo refresh token. |
| API-REV-17 | Explica por qué una devolución aprobada y una ejecutada representan resultados económicos diferentes. |
| API-REV-18 | Identifica qué campos de las respuestas corresponden a información derivada. |
| API-REV-19 | Analiza cómo conservarías compatibilidad cuando se incorporen nuevos estados comerciales. |
| API-REV-20 | Determina qué información necesitarías para reproducir un reporte histórico entregado meses atrás. |

---

# 27. Entregables exigidos antes de aprobar la API

| ID | Entregable | Condición de aceptación |
|---|---|---|
| API-ENT-01 | Modelo conceptual propio. | Representa correctamente el negocio. |
| API-ENT-02 | Diagrama entidad-relación propio. | Cardinalidades y restricciones justificadas. |
| API-ENT-03 | Modelo lógico de datos. | Coherente con reglas e invariantes. |
| API-ENT-04 | Diccionario de datos. | Campos, significado, restricciones y tratamiento de información sensible. |
| API-ENT-05 | Registro de decisiones de arquitectura. | Justificación de las decisiones DIS-01 a DIS-15. |
| API-ENT-06 | Especificación OpenAPI. | Contrato coherente con los endpoints implementados. |
| API-ENT-07 | Colección de solicitudes HTTP. | Ejecución reproducible de los flujos principales. |
| API-ENT-08 | Matriz de autorización. | Evidencia de permisos por rol y recurso. |
| API-ENT-09 | Pruebas de integración. | Cobertura de los flujos comerciales. |
| API-ENT-10 | Pruebas de concurrencia. | Ausencia de violaciones de invariantes. |
| API-ENT-11 | Evidencia de idempotencia. | Reintentos sin efectos duplicados. |
| API-ENT-12 | Registro de ambigüedades. | Decisiones comerciales aprobadas y trazables. |

---

**FIN DE LA PARTE 5 DE 8**