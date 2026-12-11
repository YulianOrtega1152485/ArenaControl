# Parte 1 de 8
# SRS — Sistema de Gestión y Reservas de Canchas Deportivas

**Proyecto:** ArenaControl API  
**Documento:** Software Requirements Specification (SRS)  
**Identificador:** SRS-AC-001  
**Versión:** 1.0  
**Estado:** Especificación inicial de requerimientos  
**Cliente:** Arena Norte Deportiva S.A.S.  
**Ubicación:** Cúcuta, Norte de Santander, Colombia  
**Tipo de proyecto:** Backend empresarial mediante API REST  
**Dificultad:** Alta  
**Moneda:** COP — pesos colombianos  
**Zona horaria del negocio:** America/Bogota  

> La empresa, los nombres, las cifras y las condiciones comerciales de este documento pertenecen a un escenario empresarial ficticio diseñado para reproducir las exigencias de un proyecto real de desarrollo de software.

---

# 1. Contexto del negocio

## 1.1. Identificación del cliente

Arena Norte Deportiva S.A.S. es una empresa dedicada al alquiler de instalaciones deportivas por horas. Actualmente administra tres establecimientos deportivos en Cúcuta y cuenta con 14 empleados.

Sus principales clientes son estudiantes universitarios, grupos de amigos, equipos deportivos aficionados, entrenadores independientes y empresas que organizan actividades recreativas.

La empresa obtiene sus ingresos principalmente del alquiler de canchas de fútbol, pádel y baloncesto.

### 1.1.1. Interesados del proyecto

| ID | Nombre | Cargo | Interés en el sistema |
|---|---|---|---|
| ST-01 | Carlos Mendoza | Gerente general | Rentabilidad y expansión del negocio. |
| ST-02 | Laura Ramírez | Administradora de operaciones | Control de reservas, horarios y tarifas. |
| ST-03 | Andrés Villamizar | Coordinador deportivo | Disponibilidad y mantenimiento de canchas. |
| ST-04 | Daniela Rojas | Recepcionista | Registro de reservas y pagos presenciales. |
| ST-05 | Miguel Contreras | Contador | Consulta de ingresos, devoluciones y deudas. |
| ST-06 | Sebastián Duarte | Responsable de tecnología | Seguridad, disponibilidad y mantenimiento del sistema. |
| ST-07 | Felipe Hernández | Cliente frecuente | Reservar canchas sin desplazamientos ni llamadas. |

## 1.2. Infraestructura actual

### 1.2.1. Sedes deportivas

| ID | Sede | Sector | Canchas | Horario habitual |
|---|---|---|---:|---|
| SED-01 | Arena Atalaya | Atalaya | 3 | 06:00–23:00 |
| SED-02 | Arena Guaimaral | Guaimaral | 3 | 06:00–23:00 |
| SED-03 | Arena Caobos | Caobos | 2 | 07:00–22:00 |
| | **Total** | | **8** | |

### 1.2.2. Inventario de canchas

Las siguientes tarifas son valores comerciales iniciales de referencia. No representan necesariamente el precio definitivo de una reserva.

| ID | Sede | Nombre | Tipo | Capacidad deportiva | Tarifa base/hora |
|---|---|---|---|---:|---:|
| CAN-01 | Atalaya | La Bombonera | Fútbol 5 | 10 | $65.000 |
| CAN-02 | Atalaya | El Monumental | Fútbol 7 | 14 | $90.000 |
| CAN-03 | Atalaya | Wembley | Fútbol 5 | 10 | $70.000 |
| CAN-04 | Guaimaral | Central Pádel | Pádel | 4 | $55.000 |
| CAN-05 | Guaimaral | Premier Pádel | Pádel | 4 | $65.000 |
| CAN-06 | Guaimaral | Maracaná | Fútbol 7 | 14 | $95.000 |
| CAN-07 | Caobos | Madison Square | Baloncesto | 10 | $50.000 |
| CAN-08 | Caobos | Camp Nou | Fútbol 5 | 10 | $75.000 |

La empresa contempla abrir dos sedes adicionales durante los próximos 18 meses. El sistema no deberá limitarse a las ocho canchas existentes ni requerir modificaciones del software para incorporar nuevas sedes.

## 1.3. Situación actual

La gestión de reservas se realiza mediante WhatsApp Business, llamadas telefónicas, hojas de cálculo y agendas físicas.

Cada sede administra su propia información. No existe una fuente centralizada que permita conocer en tiempo real la disponibilidad de todas las instalaciones.

### 1.3.1. Indicadores operativos actuales

Los siguientes indicadores corresponden a un mes representativo de operación del escenario empresarial.

| Indicador | Valor mensual |
|---|---:|
| Reservas registradas | 420 |
| Reservas atendidas | 367 |
| Reservas canceladas | 35 |
| Reservas con inasistencia | 18 |
| Incidentes de doble reserva detectados | 14 |
| Solicitudes de información por WhatsApp | 1.850 |
| Clientes recurrentes registrados informalmente | 310 |
| Ingresos registrados por servicios deportivos | $28.400.000 |
| Diferencias detectadas en conciliación de pagos | $780.000 |
| Tiempo promedio de respuesta a una solicitud | 18 minutos |
| Tiempo dedicado a consolidar reportes | 6 horas semanales |

Los incidentes de doble reserva se contabilizan independientemente de los estados finales de las reservas.

## 1.4. Problemas identificados

### PR-01. Duplicidad de reservas

El 14 de noviembre, dos recepcionistas registraron la misma cancha para el horario de 19:00 a 20:00.

Ambos clientes realizaron un abono de $30.000. La empresa tuvo que devolver uno de los pagos y ofrecer una compensación comercial.

La empresa necesita impedir que dos solicitudes incompatibles obtengan una reserva válida, incluso cuando sean procesadas simultáneamente.

### PR-02. Inconsistencia financiera

Un cliente reservó una cancha por $90.000 y realizó un abono de $40.000.

Al llegar al establecimiento, otro recepcionista le cobró nuevamente los $90.000 porque el abono no estaba registrado en la agenda física.

No existe un mecanismo centralizado que permita consultar el valor contratado, los pagos registrados, las devoluciones y el saldo pendiente.

### PR-03. Falta de trazabilidad

Los empleados pueden eliminar o modificar registros de las hojas de cálculo sin conservar información sobre:

- Quién realizó la modificación.
- Cuándo se realizó.
- Cuál era el valor anterior.
- Qué información fue modificada.
- Qué motivo justificó la operación.

Esto dificulta resolver reclamaciones de clientes y detectar irregularidades internas.

### PR-04. Gestión deficiente de cancelaciones

Actualmente, cada recepcionista aplica criterios diferentes para aceptar cancelaciones, devolver dinero o conservar abonos.

Dos clientes con circunstancias equivalentes pueden recibir tratamientos comerciales distintos.

### PR-05. Ausencia de control de acceso

Las hojas de cálculo contienen información de clientes de todas las sedes y pueden ser consultadas por empleados que no necesitan acceder a ella.

La empresa requiere separar las responsabilidades administrativas, operativas, financieras y técnicas.

### PR-06. Dificultad para generar reportes

La gerencia no puede determinar fácilmente:

- Qué cancha genera mayores ingresos.
- Qué horarios presentan mayor ocupación.
- Qué clientes cancelan con mayor frecuencia.
- Qué sedes tienen más pagos pendientes.
- Cuánto dinero se ha devuelto.
- Qué empleados registran más cancelaciones.
- Cuántas horas comercializables se pierden por mantenimiento.

### PR-07. Pérdida de ingresos por inasistencia

Durante el último mes, 18 clientes no se presentaron a sus reservas.

La empresa estima que estas inasistencias representaron oportunidades de ingresos no aprovechadas por aproximadamente $1.350.000.

### PR-08. Dependencia de atención humana

Los clientes únicamente pueden conocer la disponibilidad solicitando información a un empleado.

Una persona que desea reservar a las 23:30 debe esperar hasta el siguiente día para obtener una respuesta.

### PR-09. Uso abusivo del servicio

La gerencia teme que algunos usuarios puedan reservar múltiples horarios sin intención de utilizarlos, impedir que otros clientes accedan a las canchas o realizar solicitudes automatizadas para saturar el servicio.

El sistema deberá incorporar mecanismos que permitan controlar comportamientos abusivos sin impedir el uso legítimo del servicio.

---

# 2. Objetivos del proyecto

## 2.1. Objetivo general

Desarrollar un sistema centralizado de gestión de reservas deportivas, accesible mediante una API REST, que permita administrar la disponibilidad de canchas, usuarios, reservas, pagos, tarifas, mantenimiento y reportes empresariales, garantizando la seguridad, integridad y consistencia de la información.

## 2.2. Objetivos específicos

| ID | Objetivo | Indicador de éxito |
|---|---|---|
| OBJ-01 | Eliminar las dobles reservas confirmadas. | 0 reservas confirmadas incompatibles para una misma cancha. |
| OBJ-02 | Automatizar la consulta de disponibilidad. | Información disponible sin intervención de empleados. |
| OBJ-03 | Reducir el tiempo necesario para reservar. | Menos de 2 minutos en condiciones normales de uso. |
| OBJ-04 | Centralizar la información financiera. | 100% de los pagos y devoluciones registrados asociados a operaciones identificables. |
| OBJ-05 | Mejorar la trazabilidad. | 100% de las operaciones críticas auditables. |
| OBJ-06 | Proteger los datos personales y administrativos. | Ningún acceso exitoso en las pruebas de acceso no autorizado definidas. |
| OBJ-07 | Automatizar la generación de reportes. | Reducción del trabajo manual de 6 horas a menos de 30 minutos semanales. |
| OBJ-08 | Facilitar la expansión empresarial. | Incorporación de nuevas sedes y canchas sin modificar el código fuente. |
| OBJ-09 | Disminuir las inasistencias. | Reducir su proporción a menos del 2% de las reservas durante los primeros seis meses de operación real. |
| OBJ-10 | Garantizar la consistencia de las operaciones. | Ninguna inconsistencia persistente en los escenarios críticos de fallo contemplados en las pruebas. |

Los objetivos comerciales que requieren operación real, como la reducción de inasistencias, no se considerarán demostrados únicamente mediante pruebas de software.

---

# 3. Alcance del proyecto

## 3.1. Alcance funcional

El producto principal será una API REST capaz de soportar posteriormente aplicaciones web y móviles.

No se exige desarrollar una interfaz gráfica.

### MOD-01. Autenticación y gestión de usuarios

El sistema deberá permitir:

- Registro de clientes.
- Verificación de correo electrónico.
- Inicio de sesión mediante credenciales.
- Autenticación mediante JWT.
- Gestión de tokens de acceso y renovación.
- Cierre de sesión e invalidación de tokens de renovación.
- Recuperación y cambio de contraseña.
- Administración del perfil personal.
- Activación, suspensión y desactivación de cuentas.
- Administración de roles y permisos.
- Gestión de sesiones conforme a las políticas de seguridad.

### MOD-02. Administración de sedes y canchas

El sistema deberá permitir:

- Registrar y modificar sedes deportivas.
- Registrar y modificar canchas.
- Clasificar canchas por tipo de deporte.
- Administrar capacidades.
- Configurar horarios de funcionamiento.
- Gestionar la disponibilidad operativa.
- Consultar instalaciones por características.
- Desactivar instalaciones sin destruir su información histórica.

### MOD-03. Disponibilidad y reservas

Este módulo constituye el núcleo del negocio.

Deberá permitir:

- Consultar disponibilidad por fecha, sede y deporte.
- Consultar disponibilidad por intervalos horarios.
- Crear reservas.
- Registrar reservas realizadas presencialmente.
- Consultar reservas propias.
- Confirmar reservas.
- Solicitar y gestionar reprogramaciones.
- Cancelar reservas.
- Registrar asistencia e inasistencia.
- Gestionar reservas pendientes de confirmación.
- Controlar solicitudes simultáneas.
- Evitar reservas sobre horarios bloqueados.
- Conservar el historial de cambios.
- Controlar el uso abusivo de las reservas.

### MOD-04. Tarifas y descuentos

El sistema deberá permitir:

- Configurar tarifas por cancha.
- Establecer precios diferenciados por días de la semana.
- Establecer precios diferenciados por franjas horarias.
- Configurar periodos de vigencia de tarifas.
- Administrar descuentos y promociones.
- Consultar el precio de una reserva antes de solicitarla.
- Conservar las condiciones económicas aplicadas a reservas históricas.

### MOD-05. Pagos, saldos y devoluciones

El sistema deberá permitir:

- Registrar abonos.
- Registrar pagos completos.
- Registrar pagos mediante diferentes medios.
- Consultar saldos pendientes.
- Gestionar comprobantes o referencias de pago.
- Aprobar registros de pagos cuando corresponda.
- Registrar devoluciones parciales o totales.
- Consultar el historial financiero de una reserva.
- Detectar registros duplicados o inconsistentes.
- Consultar los movimientos financieros según los permisos asignados.

Los pagos se gestionarán mediante registros administrativos y operaciones simuladas. No se procesará dinero real mediante una pasarela de pagos.

### MOD-06. Mantenimiento y bloqueos

El sistema deberá permitir:

- Programar mantenimientos preventivos.
- Registrar mantenimientos correctivos.
- Bloquear intervalos específicos de disponibilidad.
- Gestionar cierres temporales de instalaciones.
- Identificar reservas afectadas por cierres.
- Registrar la causa de cada bloqueo.
- Consultar el historial de mantenimiento.
- Restablecer la disponibilidad de una instalación.

### MOD-07. Notificaciones

El sistema deberá generar notificaciones asociadas a:

- Creación de una reserva.
- Confirmación.
- Cancelación.
- Reprogramación.
- Recordatorios previos al servicio.
- Registro de pagos.
- Cambios relevantes de disponibilidad.
- Verificación de correo electrónico.
- Recuperación de contraseña.

Deberá ser posible comprobar si una notificación fue procesada exitosamente o presentó un fallo.

Un fallo de notificación no deberá producir información contradictoria sobre la operación comercial que la originó.

### MOD-08. Reportes e inteligencia operativa

El sistema deberá proporcionar información consolidada sobre:

- Ingresos por sede.
- Ingresos por cancha.
- Ocupación de instalaciones.
- Horarios de mayor demanda.
- Clientes frecuentes.
- Cancelaciones e inasistencias.
- Pagos pendientes.
- Devoluciones.
- Rendimiento operativo de las sedes.
- Comparaciones entre periodos.
- Horas no comercializables por mantenimiento.

Los reportes deberán admitir filtros pertinentes y respetar los permisos y el alcance de información de quien los solicita.

### MOD-09. Auditoría y administración

El sistema deberá permitir:

- Consultar el historial de operaciones críticas.
- Identificar al responsable de una modificación.
- Consultar eventos de seguridad.
- Investigar inconsistencias.
- Administrar cuentas de empleados.
- Asignar empleados a establecimientos.
- Administrar configuraciones generales autorizadas.
- Conservar información histórica necesaria para auditorías.

## 3.2. Fuera del alcance

| ID | Funcionalidad excluida | Motivo |
|---|---|---|
| EX-01 | Aplicación móvil nativa. | El producto principal es el backend. |
| EX-02 | Frontend mediante React, Angular u otro framework. | No forma parte de los entregables obligatorios. |
| EX-03 | Pasarelas de pago reales. | Se utilizarán operaciones financieras simuladas. |
| EX-04 | Facturación electrónica ante la DIAN. | Requiere integración y cumplimiento fiscal adicional. |
| EX-05 | Gestión de nómina de empleados. | No pertenece al proceso de reservas. |
| EX-06 | Inventario de bebidas y productos deportivos. | Corresponde a otro dominio empresarial. |
| EX-07 | Organización de torneos deportivos. | Amplía considerablemente el alcance. |
| EX-08 | Clasificación y estadísticas de jugadores. | No es una necesidad comercial prioritaria. |
| EX-09 | Autenticación mediante Google o Facebook. | Se prioriza el dominio de autenticación propia mediante JWT. |
| EX-10 | Integración con WhatsApp Business. | Requiere servicios externos adicionales. |
| EX-11 | Control físico de acceso mediante dispositivos IoT. | Requiere infraestructura especializada. |
| EX-12 | Arquitectura obligatoria de microservicios. | No constituye una exigencia del negocio. |
| EX-13 | Predicción de demanda mediante inteligencia artificial. | No es necesaria para el producto inicial. |
| EX-14 | Gestión de contabilidad general. | El sistema únicamente administra movimientos relacionados con reservas. |
| EX-15 | Almacenamiento de números de tarjetas bancarias. | El sistema no procesará directamente tarjetas de crédito o débito. |

---

# 4. Roles de usuario

## ROL-00. Visitante

Usuario que no ha iniciado sesión.

Puede consultar información comercial pública, explorar instalaciones, consultar disponibilidad y registrarse como cliente.

No puede crear reservas ni consultar información personal o administrativa.

## ROL-01. Cliente

Persona registrada que utiliza las instalaciones deportivas.

**Responsabilidades:**

- Mantener actualizada su información personal.
- Realizar reservas.
- Cumplir las condiciones comerciales.
- Consultar sus pagos.
- Gestionar sus propias reservas.
- Presentarse en los horarios contratados.

**Restricciones:**

- No puede acceder a reservas de otros clientes.
- No puede establecer el precio definitivo de una reserva.
- No puede aprobar sus propios comprobantes.
- No puede modificar directamente el estado financiero de sus reservas.

## ROL-02. Operador de sede

Empleado encargado de la atención al público.

Ejemplo: Daniela Rojas, recepcionista de Arena Atalaya.

**Responsabilidades:**

- Registrar reservas presenciales.
- Consultar reservas de las sedes asignadas.
- Registrar pagos recibidos.
- Verificar la llegada de clientes.
- Gestionar cancelaciones autorizadas.
- Consultar la disponibilidad operativa.
- Registrar incidencias.

**Restricciones:**

- No puede modificar tarifas.
- No puede eliminar movimientos financieros.
- No puede asignarse nuevos permisos.
- No puede acceder a operaciones de sedes no asignadas.
- No puede aprobar devoluciones.

## ROL-03. Administrador de operaciones

Responsable de controlar el funcionamiento comercial y operativo de las instalaciones asignadas.

**Responsabilidades:**

- Administrar canchas.
- Configurar horarios.
- Gestionar bloqueos y mantenimientos.
- Configurar tarifas.
- Administrar promociones.
- Gestionar incidencias operativas.
- Autorizar determinadas operaciones comerciales.
- Consultar reportes operativos.
- Solicitar devoluciones justificadas.

**Restricciones:**

- No puede modificar registros históricos de auditoría.
- No puede otorgarse privilegios técnicos.
- No puede ejecutar operaciones fuera de las sedes bajo su responsabilidad.
- No puede aprobar sus propias solicitudes de devolución.

## ROL-04. Analista financiero

Empleado responsable de supervisar los movimientos económicos de la empresa.

**Responsabilidades:**

- Consultar pagos.
- Verificar comprobantes.
- Aprobar registros financieros sujetos a validación.
- Conciliar movimientos.
- Aprobar y registrar devoluciones autorizadas.
- Consultar reportes financieros consolidados.
- Detectar inconsistencias económicas.

**Restricciones:**

- No puede crear reservas para clientes.
- No puede cambiar tarifas comerciales.
- No puede modificar horarios de funcionamiento.
- No puede eliminar pagos históricos.
- No puede administrar roles.

## ROL-05. Administrador del sistema

Responsable técnico de la plataforma.

**Responsabilidades:**

- Administrar cuentas de empleados.
- Asignar roles y permisos.
- Asignar empleados a sedes.
- Gestionar suspensiones de cuentas.
- Consultar eventos de seguridad.
- Consultar registros de auditoría.
- Administrar configuraciones técnicas autorizadas.
- Supervisar el funcionamiento general del sistema.

**Restricciones:**

- Su condición de administrador técnico no le concede automáticamente facultades comerciales o financieras.
- No puede consultar contraseñas en texto plano.
- No puede consultar secretos de autenticación de otros usuarios.
- No puede modificar registros históricos de auditoría.
- No puede eliminar información financiera mediante operaciones administrativas ordinarias.

---

# 5. Matriz de permisos

## 5.1. Convenciones

| Símbolo | Significado |
|---|---|
| ✓ | Acción permitida dentro del alcance del rol. |
| P | Permitido únicamente sobre recursos propios. |
| S | Permitido únicamente en sedes asignadas. |
| C | Permitido bajo condiciones adicionales. |
| L | Acceso limitado a información necesaria para la función. |
| — | Acción no permitida. |

## 5.2. Autenticación y usuarios

| ID | Acción | Visitante | Cliente | Operador | Adm. operaciones | Financiero | Adm. sistema |
|---|---|---|---|---|---|---|---|
| PER-01 | Registrarse como cliente | ✓ | — | — | — | — | — |
| PER-02 | Iniciar sesión | C | ✓ | ✓ | ✓ | ✓ | ✓ |
| PER-03 | Solicitar recuperación de contraseña | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PER-04 | Renovar sesión | — | P | P | P | P | P |
| PER-05 | Cerrar sesión | — | P | P | P | P | P |
| PER-06 | Modificar perfil propio | — | P | P | P | P | P |
| PER-07 | Cambiar contraseña propia | — | P | P | P | P | P |
| PER-08 | Consultar información de clientes | — | P | L/S | L/S | L | L |
| PER-09 | Crear cuentas de empleados | — | — | — | — | — | ✓ |
| PER-10 | Suspender cuentas | — | — | — | — | — | C |
| PER-11 | Asignar roles | — | — | — | — | — | C |
| PER-12 | Asignar empleados a sedes | — | — | — | — | — | ✓ |

## 5.3. Instalaciones y reservas

| ID | Acción | Visitante | Cliente | Operador | Adm. operaciones | Financiero | Adm. sistema |
|---|---|---|---|---|---|---|---|
| PER-13 | Consultar sedes públicas | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PER-14 | Consultar canchas públicas | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PER-15 | Consultar disponibilidad | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PER-16 | Crear reserva propia | — | P | — | — | — | — |
| PER-17 | Crear reserva para un cliente | — | — | S | S | — | — |
| PER-18 | Consultar reservas | — | P | S | S | L | L |
| PER-19 | Confirmar reservas manualmente | — | — | C/S | C/S | — | — |
| PER-20 | Solicitar cancelación | — | P | S | S | — | — |
| PER-21 | Autorizar cancelación excepcional | — | — | — | C/S | — | — |
| PER-22 | Solicitar reprogramación | — | P | S | S | — | — |
| PER-23 | Autorizar reprogramación excepcional | — | — | — | C/S | — | — |
| PER-24 | Registrar asistencia | — | — | S | S | — | — |
| PER-25 | Registrar inasistencia | — | — | C/S | C/S | — | — |
| PER-26 | Registrar nueva sede | — | — | — | C | — | — |
| PER-27 | Modificar información de sede | — | — | — | S | — | — |
| PER-28 | Registrar cancha | — | — | — | S | — | — |
| PER-29 | Desactivar cancha | — | — | — | C/S | — | — |
| PER-30 | Modificar horarios | — | — | — | S | — | — |
| PER-31 | Programar mantenimiento | — | — | — | S | — | — |
| PER-32 | Bloquear disponibilidad | — | — | — | C/S | — | — |
| PER-33 | Administrar tarifas | — | — | — | S | — | — |
| PER-34 | Administrar descuentos | — | — | — | S | — | — |

## 5.4. Pagos y devoluciones

| ID | Acción | Visitante | Cliente | Operador | Adm. operaciones | Financiero | Adm. sistema |
|---|---|---|---|---|---|---|---|
| PER-35 | Consultar pagos | — | P | S | S | ✓ | L |
| PER-36 | Presentar comprobante de pago | — | P | S | S | — | — |
| PER-37 | Registrar pago presencial | — | — | S | S | — | — |
| PER-38 | Aprobar comprobante sujeto a validación | — | — | — | — | C | — |
| PER-39 | Rechazar comprobante sujeto a validación | — | — | — | — | C | — |
| PER-40 | Solicitar devolución | — | P | S | S | — | — |
| PER-41 | Aprobar devolución | — | — | — | — | C | — |
| PER-42 | Registrar devolución ejecutada | — | — | — | — | C | — |
| PER-43 | Consultar saldos pendientes | — | P | S | S | ✓ | L |
| PER-44 | Conciliar movimientos financieros | — | — | — | — | ✓ | — |
| PER-45 | Eliminar pagos históricos | — | — | — | — | — | — |

## 5.5. Reportes, auditoría y seguridad

| ID | Acción | Visitante | Cliente | Operador | Adm. operaciones | Financiero | Adm. sistema |
|---|---|---|---|---|---|---|---|
| PER-46 | Consultar historial personal | — | P | P | P | P | P |
| PER-47 | Consultar notificaciones propias | — | P | P | P | P | P |
| PER-48 | Consultar reporte de ocupación | — | — | S | S | ✓ | — |
| PER-49 | Consultar reporte de ingresos | — | — | — | S | ✓ | — |
| PER-50 | Consultar reporte de cancelaciones | — | — | S | S | ✓ | — |
| PER-51 | Consultar ranking de clientes | — | — | — | S | L | — |
| PER-52 | Exportar reportes autorizados | — | — | — | S | ✓ | — |
| PER-53 | Consultar auditoría operativa | — | — | — | S | L | ✓ |
| PER-54 | Consultar eventos de seguridad | — | — | — | — | — | ✓ |
| PER-55 | Modificar registros de auditoría | — | — | — | — | — | — |
| PER-56 | Revocar sesiones propias | — | P | P | P | P | P |
| PER-57 | Revocar sesiones de otros usuarios | — | — | — | — | — | C |
| PER-58 | Administrar configuración de seguridad | — | — | — | — | — | C |

## 5.6. Criterios de interpretación de permisos

- **PER-G01:** Una autorización por rol no implica automáticamente autorización sobre todos los recursos existentes.
- **PER-G02:** Los empleados deberán operar exclusivamente sobre los establecimientos autorizados, salvo aquellos roles con alcance empresarial explícito.
- **PER-G03:** La consulta de información limitada deberá excluir datos innecesarios para la función del usuario.
- **PER-G04:** Ningún usuario podrá obtener privilegios adicionales mediante la modificación de sus datos personales.
- **PER-G05:** Los permisos condicionados requerirán el cumplimiento de las reglas de negocio correspondientes.
- **PER-G06:** La creación inicial de una sede requerirá una autorización empresarial específica. No todos los administradores de operaciones podrán realizarla.
- **PER-G07:** El acceso administrativo técnico a información comercial estará limitado a tareas justificadas de diagnóstico y auditoría.

---

# 6. Flujos operativos de referencia

Los siguientes escenarios describen las necesidades del cliente desde una perspectiva comercial. No establecen una implementación técnica.

## FL-01. Reserva realizada por un cliente

1. El cliente consulta las canchas disponibles.
2. Selecciona una cancha, fecha e intervalo horario.
3. Consulta el precio aplicable.
4. Se autentica si todavía no lo ha hecho.
5. Solicita la reserva.
6. El sistema determina si la solicitud puede ser aceptada.
7. El cliente cumple las condiciones de pago aplicables.
8. La reserva se confirma cuando satisface las condiciones comerciales.
9. El cliente recibe la notificación correspondiente.
10. El establecimiento registra la prestación del servicio.

## FL-02. Reserva presencial

1. Un operador inicia sesión.
2. Consulta la disponibilidad de su establecimiento.
3. Identifica al cliente responsable.
4. Registra la solicitud de reserva.
5. Consulta las condiciones económicas aplicables.
6. Registra el pago recibido, cuando corresponda.
7. Entrega al cliente la referencia de su reserva.

Las reservas presenciales estarán sujetas a las mismas restricciones de disponibilidad que las reservas realizadas directamente por los clientes.

## FL-03. Cancelación con devolución

1. El cliente solicita cancelar su reserva.
2. Se determina si la cancelación es admisible.
3. Se determina si corresponde una devolución.
4. La solicitud financiera se remite al responsable autorizado.
5. El responsable aprueba o rechaza la devolución.
6. Si procede, se registra su ejecución.
7. Se conserva el historial comercial y financiero.
8. El cliente recibe información sobre el resultado.

## FL-04. Cierre inesperado de una cancha

1. Un empleado informa una incidencia.
2. El administrador de operaciones evalúa la situación.
3. Se registra el cierre o bloqueo de disponibilidad.
4. Se identifican las reservas afectadas.
5. Se gestionan las reprogramaciones, cancelaciones o devoluciones correspondientes.
6. Se informa a los clientes afectados.
7. Se restablece la disponibilidad cuando la instalación vuelve a estar operativa.

## FL-05. Cierre financiero mensual

1. El analista financiero selecciona el periodo de consulta.
2. Consulta los movimientos económicos registrados.
3. Identifica pagos pendientes de verificación.
4. Consulta devoluciones y saldos pendientes.
5. Compara los resultados entre establecimientos.
6. Identifica inconsistencias.
7. Genera el reporte consolidado para la gerencia.

---

# 7. Restricciones generales del proyecto

| ID | Restricción |
|---|---|
| RES-01 | El lenguaje de programación principal será Python. |
| RES-02 | El framework de desarrollo será Django. |
| RES-03 | La API se desarrollará utilizando Django REST Framework. |
| RES-04 | El sistema utilizará PostgreSQL como base de datos principal. |
| RES-05 | La autenticación de la API utilizará JWT con tokens de acceso y renovación. |
| RES-06 | El sistema deberá poder ejecutarse y evaluarse sin contratar servicios externos de pago. |
| RES-07 | Las operaciones monetarias utilizarán COP. |
| RES-08 | Los horarios comerciales se interpretarán según la zona horaria America/Bogota. |
| RES-09 | La API deberá contar con documentación técnica reproducible. |
| RES-10 | El proyecto deberá utilizar control de versiones mediante Git. |
| RES-11 | Los datos utilizados para las pruebas serán ficticios. |
| RES-12 | Las restricciones críticas deberán cumplirse aunque las solicitudes se realicen directamente contra la API. |
| RES-13 | El proyecto deberá contar con pruebas automatizadas. |
| RES-14 | Las credenciales y secretos no deberán formar parte del repositorio público. |
| RES-15 | Las decisiones técnicas relevantes deberán estar justificadas documentalmente por el desarrollador. |

---

# 8. Glosario del negocio

| ID | Término | Definición |
|---|---|---|
| GL-01 | Sede | Establecimiento físico que contiene una o varias instalaciones deportivas. |
| GL-02 | Cancha | Instalación deportiva individual susceptible de ser reservada. |
| GL-03 | Cliente | Usuario responsable de contratar un servicio deportivo. |
| GL-04 | Reserva | Registro de una solicitud o contratación de una cancha para un intervalo temporal determinado. |
| GL-05 | Franja horaria | Intervalo temporal utilizado para organizar disponibilidad o condiciones comerciales. |
| GL-06 | Disponibilidad | Posibilidad de contratar una cancha durante un intervalo específico bajo las condiciones vigentes. |
| GL-07 | Solapamiento | Coincidencia temporal total o parcial entre dos intervalos. |
| GL-08 | Doble reserva | Existencia de dos reservas incompatibles que comprometen una misma instalación durante intervalos coincidentes. |
| GL-09 | Retención temporal | Periodo durante el cual una solicitud puede impedir provisionalmente que otros clientes contraten el mismo intervalo. |
| GL-10 | Reserva pendiente | Reserva que todavía no cumple todas las condiciones requeridas para su confirmación. |
| GL-11 | Reserva confirmada | Reserva que satisface las condiciones comerciales necesarias para comprometer la prestación del servicio. |
| GL-12 | Reserva cancelada | Reserva cuya prestación ha sido anulada. |
| GL-13 | Reserva expirada | Reserva que pierde su vigencia por incumplimiento de una condición temporal. |
| GL-14 | Reserva finalizada | Reserva cuya prestación del servicio ha concluido y ha sido registrada como tal. |
| GL-15 | Inasistencia | Incumplimiento de la obligación de presentarse al servicio reservado. |
| GL-16 | Reprogramación | Modificación de la fecha, horario o instalación asignada a una reserva. |
| GL-17 | Tarifa base | Precio comercial inicial asociado al alquiler de una cancha. |
| GL-18 | Tarifa especial | Precio aplicable bajo determinadas condiciones temporales o comerciales. |
| GL-19 | Descuento | Reducción autorizada del importe correspondiente a una operación comercial. |
| GL-20 | Abono | Pago parcial efectuado respecto al valor contratado. |
| GL-21 | Anticipo | Pago realizado antes de la prestación del servicio. |
| GL-22 | Saldo pendiente | Importe que todavía debe ser satisfecho según las obligaciones económicas vigentes. |
| GL-23 | Comprobante | Evidencia documental o referencia aportada para respaldar un pago. |
| GL-24 | Devolución | Restitución total o parcial de dinero previamente recibido. |
| GL-25 | Penalización | Consecuencia económica o administrativa derivada del incumplimiento de una condición comercial. |
| GL-26 | Conciliación | Proceso de verificación de correspondencia entre movimientos financieros y sus evidencias. |
| GL-27 | Bloqueo | Restricción temporal que impide comercializar una instalación. |
| GL-28 | Mantenimiento preventivo | Intervención programada para conservar una instalación en condiciones operativas. |
| GL-29 | Mantenimiento correctivo | Intervención requerida para solucionar una avería o incidencia. |
| GL-30 | Ocupación | Medida del aprovechamiento de la capacidad temporal de una instalación. |
| GL-31 | Hora comercializable | Tiempo durante el cual una cancha puede ofrecerse al público según las condiciones operativas. |
| GL-32 | Auditoría | Registro y revisión de eventos relevantes para determinar responsabilidades y cambios realizados. |
| GL-33 | Operación crítica | Acción cuyo fallo o ejecución indebida puede afectar la disponibilidad, el dinero, la seguridad o la integridad de los datos. |
| GL-34 | Concurrencia | Procesamiento simultáneo de operaciones que pueden involucrar recursos compartidos. |
| GL-35 | Idempotencia | Propiedad por la cual repetir una misma operación bajo las condiciones definidas no genera efectos adicionales indebidos. |
| GL-36 | Consistencia de datos | Propiedad que garantiza que la información respete las restricciones y relaciones establecidas por el negocio. |
| GL-37 | Alcance de acceso | Conjunto de recursos sobre los cuales un usuario posee autorización efectiva. |
| GL-38 | Movimiento financiero | Registro de una operación económica relacionada con una reserva. |
| GL-39 | Ingreso neto | Magnitud económica obtenida después de aplicar las deducciones pertinentes según la política financiera definida. |
| GL-40 | Incidencia | Evento operativo o técnico que altera el funcionamiento esperado del servicio. |

---

# 9. Ambigüedades iniciales del cliente

Las siguientes declaraciones fueron recopiladas durante una reunión simulada de levantamiento de requerimientos.

El cliente no ha establecido todavía una decisión definitiva. El desarrollador deberá identificar los riesgos, formular preguntas y documentar las respuestas antes de implementar las funcionalidades afectadas.

## PA-01. Duración de las reservas

**Declaración del cliente:**

> Normalmente alquilamos por horas, pero algunos grupos juegan una hora y media. Si llegan tarde, a veces les damos unos minutos adicionales.

**Punto a aclarar con el cliente:** ¿Qué duraciones se podrán contratar, cómo se manejarán las extensiones y cuál será su efecto sobre las reservas posteriores?

## PA-02. Clientes sin cuenta registrada

**Declaración del cliente:**

> Hay clientes mayores que siempre reservan por teléfono y no quieren crearse una cuenta ni utilizar correo electrónico.

**Punto a aclarar con el cliente:** ¿Puede un operador registrar una reserva para una persona sin cuenta? ¿Qué información mínima deberá proporcionar esa persona?

## PA-03. Reservas recurrentes

**Declaración del cliente:**

> Tenemos un equipo que juega todos los miércoles a las ocho de la noche. Ellos consideran que ese horario les pertenece.

**Punto a aclarar con el cliente:** ¿Las reservas recurrentes forman parte del producto inicial? ¿Qué condiciones comerciales y límites tendrán?

## PA-04. Cancelaciones por condiciones climáticas

**Declaración del cliente:**

> Cuando llueve muy fuerte solemos ayudar a los clientes, pero depende de cómo esté la cancha.

**Punto a aclarar con el cliente:** ¿Quién determina que las condiciones climáticas impiden prestar el servicio y qué compensaciones corresponden?

## PA-05. Transferencia de una reserva

**Declaración del cliente:**

> A veces quien hizo la reserva no puede asistir, pero manda a los amigos para que jueguen.

**Punto a aclarar con el cliente:** ¿Se permite transferir la titularidad de una reserva o únicamente autorizar la asistencia de terceros? ¿Quién mantiene la responsabilidad económica?

## PA-06. Clientes con comportamientos problemáticos

**Declaración del cliente:**

> Tenemos clientes que reservan muchas veces y después cancelan. No queremos perderlos, pero tampoco queremos que bloqueen las canchas.

**Punto a aclarar con el cliente:** ¿Qué comportamiento se considerará abusivo, qué restricciones se aplicarán y quién podrá levantarlas?

## PA-07. Responsabilidad por errores de empleados

**Declaración del cliente:**

> Si un recepcionista registra mal un pago o una reserva, debería poder corregirlo rápidamente.

**Punto a aclarar con el cliente:** ¿Qué operaciones podrá corregir directamente un empleado y cuáles requerirán aprobación de otro responsable?

## PA-08. Disponibilidad de múltiples instalaciones

**Declaración del cliente:**

> Algunas empresas alquilan dos o tres canchas simultáneamente para actividades recreativas.

**Punto a aclarar con el cliente:** ¿Una operación comercial podrá incluir varias canchas o será necesario registrar reservas independientes? ¿Qué ocurrirá si solo una parte de las instalaciones solicitadas está disponible?

---

# 10. Criterios generales de aceptación del producto

Estos criterios serán utilizados por el cliente durante la recepción final del proyecto.

| ID | Criterio | Condición de aceptación |
|---|---|---|
| CGA-01 | Autenticación | Los usuarios pueden gestionar sus sesiones sin comprometer las credenciales de otros usuarios. |
| CGA-02 | Autorización | Los usuarios no pueden ejecutar acciones ajenas a sus permisos. |
| CGA-03 | Disponibilidad | Las consultas reflejan los compromisos y bloqueos vigentes de las instalaciones. |
| CGA-04 | Concurrencia | Las solicitudes simultáneas no producen dobles reservas incompatibles. |
| CGA-05 | Consistencia financiera | Los pagos, saldos y devoluciones respetan las obligaciones económicas correspondientes. |
| CGA-06 | Integridad histórica | Los cambios posteriores de precios, usuarios o instalaciones no destruyen información histórica necesaria. |
| CGA-07 | Tolerancia a fallos | Una operación interrumpida no deja inconsistencias persistentes contrarias a las reglas del negocio. |
| CGA-08 | Reportes | Los resultados pueden verificarse utilizando conjuntos de datos conocidos. |
| CGA-09 | Auditoría | Las operaciones críticas pueden atribuirse a sus responsables. |
| CGA-10 | Documentación | Un tercero puede instalar, ejecutar y evaluar el proyecto siguiendo su documentación. |
| CGA-11 | Pruebas | Los escenarios funcionales, de seguridad y concurrencia cuentan con evidencia reproducible. |
| CGA-12 | Escalabilidad funcional | Es posible incorporar nuevas sedes, canchas y configuraciones sin modificar el código fuente. |

---

# 11. Control documental de la especificación

## 11.1. Convención de identificadores

Todos los documentos posteriores deberán respetar la siguiente nomenclatura.

| Prefijo | Significado |
|---|---|
| ST | Interesado del proyecto |
| SED | Sede |
| CAN | Cancha |
| PR | Problema del negocio |
| OBJ | Objetivo |
| MOD | Módulo funcional |
| EX | Exclusión del alcance |
| ROL | Rol de usuario |
| PER | Permiso |
| FL | Flujo operativo |
| RES | Restricción |
| GL | Término del glosario |
| PA | Punto a aclarar con el cliente |
| CGA | Criterio general de aceptación |
| HU | Historia de usuario |
| CA | Criterio de aceptación |
| CE | Caso de error |
| RN | Regla de negocio |
| CB | Caso borde |
| RF | Requisito funcional |
| RNF | Requisito no funcional |
| SEG | Requisito de seguridad |
| ENT | Entidad del negocio |
| EP | Endpoint |
| REP | Reporte |
| SQL | Ejercicio de consultas SQL |
| DP | Dato de prueba |
| SP | Sprint |
| CP | Caso de prueba |
| EV | Criterio de evaluación |
| EXT | Extensión opcional |
| PI | Pregunta de entrevista |
| VUL | Vulnerabilidad |
| DEP | Requisito de despliegue |
| DOC | Requisito de documentación |

## 11.2. Registro de decisiones del desarrollador

Cada decisión que resuelva una ambigüedad o establezca una política relevante deberá documentarse utilizando la siguiente estructura.

| Campo | Información requerida |
|---|---|
| Identificador | DEC-001, DEC-002, etc. |
| Requerimiento relacionado | Identificadores del SRS afectados. |
| Problema | Situación que requiere una decisión. |
| Alternativas consideradas | Opciones evaluadas. |
| Decisión adoptada | Alternativa seleccionada. |
| Justificación | Motivo comercial y técnico. |
| Riesgos | Consecuencias negativas potenciales. |
| Impacto | Componentes y requerimientos afectados. |
| Validación del cliente | Pendiente, aprobada o rechazada. |
| Fecha | Fecha de registro de la decisión. |

El desarrollador no deberá resolver silenciosamente las ambigüedades que afecten procesos financieros, seguridad, disponibilidad o compromisos comerciales.

---

**FIN DE LA PARTE 1 DE 8**