## Proceso E2E
El proceso central seleccionado para este proyecto es el "Ciclo Integral de Reserva, Uso y Adecuación del Vehículo".

Este proceso abarca toda la interacción operativa del servicio: desde el momento en que un empleado identifica una necesidad de transporte , hasta que el vehículo vuelve a estar disponible tras su uso, habiendo pasado por una fase de adecuación técnica y de limpieza.

La elección de este proceso como núcleo del sistema de información se basa en:

•	**Impacto en los KPIs**: Es el único proceso que afecta simultáneamente a la satisfacción del usuario (rapidez de reserva) y a la eficiencia operativa.

•	**Generación de Valor**: Representa el núcleo de la promesa de valor: movilidad siempre disponible y sin carga operativa para la empresa.

•	**Complejidad Técnica**: Requiere integrar operaciones CRUD de usuarios, vehículos y transacciones de reserva en tiempo real.

### Procesos de negocio
Los procesos los vamos a dividir en 3 niveles:

* **Procesos Estratégicos**

1.	**Planificación y Estrategia de Flota Eléctrica:** Definición de la adquisición de vehículos y expansión geográfica del servicio.
2.	**Gestión de Alianzas y Red de Carga:** Negociación con proveedores de energía y puntos de carga para asegurar la disponibilidad operativa.
3.	**Auditoría de Sostenibilidad y ESG:** Generación de informes de ahorro de emisiones para el cumplimiento normativo de los clientes.

* **Procesos Operativos (Core)**

4.	**Onboarding y Gestión de Contratos B2B**: Proceso de captación y alta de nuevas empresas cliente en la plataforma.
5.	**Validación de Usuarios y Permisos**: Verificación de licencias de conducir y gestión de credenciales para el personal autorizado.
6.	**Gestión de Reservas y Disponibilidad**: Control de la asignación de vehículos según la demanda y autonomía del coche.
7.	**Ciclo de Uso y Monitorización Telemática**: Supervisión en tiempo real del estado del vehículo (GPS, batería, apertura remota).
8.	**Gestión de Facturación y Liquidación**: Procesamiento de cobros por uso real (OpEx) y generación de facturas corporativas.

* **Procesos de Soporte**

9.	**Mantenimiento y Adecuación del Vehículo**: Tareas de limpieza, recarga y revisión mecánica para garantizar la operatividad.
10.	**Atención al Cliente y Soporte Técnico**: Resolución de incidencias durante el uso del vehículo o fallos en la plataforma tecnológica.

## Proceso actual (As-Is)
El modelo operativo actual (As-Is) presenta un alto grado de intervención manual, lo que genera latencias y pérdida de trazabilidad. El flujo consta de las siguientes actividades y puntos de fricción:
* Actores (Swimlanes): Empleado (Usuario), Recepción / Administración, Gestor de Flota.
* Secuencia de Actividades (As-Is):
 1.	El Empleado solicita un vehículo por email o teléfono a Recepción.
 2.	Recepción consulta un Excel de reservas para comprobar la disponibilidad (Cuello de botella 1: Datos no actualizados en tiempo real).
 3.	Recepción aprueba la reserva y entrega físicamente las llaves al Empleado (Handoff).
 4.	El Empleado utiliza el vehículo y anota los kilómetros y nivel de batería en un parte de papel.
 5.	El Empleado devuelve el vehículo, aparca y entrega las llaves y el papel en la recepción (Handoff).
 6.	Recepción avisa al Gestor de Flota (a menudo con retraso) de que el coche ha regresado (Cuello de botella 2: Espera en la comunicación).
 7.	El Gestor de Flota localiza el coche, lo revisa, lo limpia y lo conecta al cargador.
 8.	El Gestor de Flota avisa a Recepción de que el coche está listo (Handoff).
    9.Recepción actualiza el Excel marcando el coche como "Disponible".
<img width="886" height="459" alt="image" src="https://github.com/user-attachments/assets/9a7645d2-061c-4960-9069-0bb56e7cf3b3" />

## Proceso futuro (To-Be)

El modelo To-Be elimina la fricción administrativa mediante la digitalización del acceso y la automatización de las órdenes de trabajo.
* Actores (Swimlanes): Empleado (Usuario), Sistema/App Carsharing, Gestor de Flota.
* Secuencia de Actividades (To-Be):
1.	El Empleado reserva el vehículo a través de la App (el Sistema valida disponibilidad en milisegundos).
2.	El Empleado desbloquea el coche mediante Bluetooth/NFC con su smartphone.
3.	El Sistema registra automáticamente el inicio del viaje y la telemetría en tiempo real.
4.	El Empleado finaliza la reserva en la App y cierra el vehículo.
5.	El Sistema bloquea el coche, cambia su estado a "En Mantenimiento" y genera una alerta automática en la PDA del Gestor de Flota.
6.	El Gestor de Flota realiza la adecuación (limpieza/carga) y pulsa "Vehículo Apto" en su PDA.
7.	El Sistema actualiza inmediatamente el estado del vehículo a "Disponible" para nuevas reservas.

* **Tipología de Cambios (Consultoría)**

* Quick Wins (Victorias rápidas - Corto plazo):

Sustituir el Excel y el aviso verbal por un formulario web sencillo y notificaciones automáticas por email al Gestor de Flota cuando un usuario devuelva las llaves (implementación sin tocar hardware).
* Cambios Estructurales (Largo plazo):

Integración de hardware IoT en la flota para permitir la apertura telemática sin llaves físicas y la extracción de datos de batería/kilometraje en tiempo real directamente al sistema central.

<img width="886" height="399" alt="image" src="https://github.com/user-attachments/assets/1db9c09c-71cc-4414-8b8c-c2c2c365f4df" />

## Reglas del Negocio y Ciclo de Vida del Proceso

**A. Estados principales del proceso**

El sistema opera sobre la entidad principal Vehículo, la cual transita por los siguientes estados excluyentes:

* **Disponible:** El vehículo está aparcado en una zona habilitada, con un nivel de batería óptimo, limpio, y visible en el catálogo de la App para ser reservado por cualquier empleado B2B.
* **Reservado:** Un usuario ha confirmado la reserva del vehículo, pero aún no ha iniciado el viaje. El coche desaparece del catálogo público y queda bloqueado a la espera de la apertura telemática.
* **En_Uso:** El usuario ha desbloqueado el coche (vía NFC/Bluetooth). Durante este estado, el sistema de telemetría del vehículo transmite de manera continua la geolocalización, el tiempo transcurrido y la batería restante.
* **Pendiente_Adecuacion:** El usuario ha finalizado el viaje y cerrado el vehículo. El sistema bloquea el coche y lo añade automáticamente a la cola de trabajo del equipo de Operaciones.
* **En_Adecuacion:** Un operario de flota ha aceptado la orden de trabajo y se encuentra físicamente en el vehículo realizando labores de limpieza y/o recarga eléctrica.
* **Fuera_De_Servicio (Estado de Excepción):** El vehículo requiere mantenimiento correctivo (avería mecánica, accidente o fallo telemático grave) y no puede retornar al ciclo de reserva habitual.

---

**B. Matriz de Transiciones**

Las transiciones entre los estados definidos se ejecutan únicamente cuando el sistema registra eventos específicos:

* **T1 (Disponible → Reservado):** **Trigger:** El empleado pulsa "Buscar vehículos" y confirma un coche. 
  **Acción del sistema:** Emisión del evento EV_RES_CREADA y asignación de un ID temporal de sesión al usuario.
* **T2 (Reservado → En_Uso):** **Trigger:** El usuario se acerca al vehículo y pulsa "Desbloquear Vehículo" en la App. 
  **Acción del sistema:** Apertura de puertas, activación del motor y emisión del evento EV_VIAJE_INICIO.
* **T3 (En_Uso → Pendiente_Adecuacion):** **Trigger:** El usuario estaciona, sale del vehículo y pulsa "Finalizar Reserva y Bloquear". 
  **Acción del sistema:** Cierre de seguros, cálculo del ahorro de CO2 para el KPI ESG y emisión del evento EV_VIAJE_FIN.
* **T4 (Pendiente_Adecuacion → En_Adecuacion):** **Trigger:** El gestor de flota asume la tarea en su PDA. 
  **Acción del sistema:** Emisión de EV_ADECUACION_INICIO y cálculo de inicio para la alerta BAM de 90/120 minutos.
* **T5 (En_Adecuacion → Disponible):** **Trigger:** El operario verifica visualmente el coche y pulsa "Marcar como Apto". 
  **Acción del sistema:** Emisión de EV_ADECUACION_FIN, cerrando el SLA de adecuación en menos de 2 horas y publicando nuevamente el coche en el catálogo.

---

**C. Validaciones y Calidad del Dato (DQ)**

Para evitar fallos operativos que impacten en la percepción de "fricción cero" del cliente, se configuran las siguientes reglas previas a las transiciones:

* **Validación de Permisos (B2B):** Antes de la transición T1, el sistema valida vía API con el CRM que la empresa del usuario tiene un contrato activo y que el carné de conducir del empleado no está caducado.
* **Validación de Calidad del Dato (Métrica de Timeliness / Actualidad):** Esta es la validación más crítica del proceso. Antes de mostrar la batería al "85%" en la pantalla de revisión, el sistema comprueba el campo ultima_sincronizacion del vehículo. 
  **Regla:** Si timestamp_actual - ultima_sincronizacion > 5 minutos, el dato de batería se considera "obsoleto" (baja calidad del dato). 
  **Acción:** El sistema fuerza una petición (ping) telemática al coche. Solo si el vehículo responde con un nivel de batería real superior al 20%, se permite la reserva. Esto evita que un usuario reserve un coche que en realidad está descargado.

---

**D. Gestión de Excepciones Típicas**

El flujo ideal puede verse interrumpido por incidencias del entorno físico o tecnológico. El sistema contempla los siguientes flujos de compensación:

* **Excepción E1: Caducidad por incomparecencia (No-Show)** **Contexto:** Un usuario realiza una reserva, el estado pasa a Reservado, pero el usuario nunca llega a desbloquear el coche. 
  **Resolución:** Si transcurren 30 minutos sin recibir el evento EV_VIAJE_INICIO, el sistema ejecuta un proceso de cancelación automática. El estado revierte a Disponible y se aplica una penalización (o aviso) a la cuenta de la empresa cliente.
* **Excepción E2: Fallo de cobertura en la transición T2/T3** **Contexto:** El usuario intenta abrir o cerrar el vehículo en un garaje subterráneo sin red móvil (IoT inaccesible). 
  **Resolución:** El sistema ejecuta un mecanismo de reintento y fallback basado en Bluetooth Low Energy (BLE). La App almacena el comando en caché (comprobando un token offline renovado previamente), abre el coche por proximidad, y sincroniza los eventos (EV_VIAJE_INICIO o EV_VIAJE_FIN) en cuanto el smartphone recupera la conexión de datos.
* **Excepción E3: Descarga anómala o pasiva de batería** **Contexto:** Un vehículo en estado Disponible sufre una caída de batería por debajo del 20% debido a temperaturas extremas o un fallo en las celdas, detectado mediante un ping rutinario. 
  **Resolución:** El sistema intercepta el dato y fuerza una transición inmediata al estado Pendiente_Adecuacion de forma autónoma. Se genera una alerta de subsanación para que el equipo de operaciones intervenga, retirando el vehículo del catálogo de los clientes para evitar malas experiencias.

## Métricas y KPIs

Vamos a establecer 3 KPIs críticos vinculados directamente al proceso E2E , garantizando así su monitorización.
### KPI 1: Tiempo de Adecuación de Flota (Turnaround Time)
Mide la eficiencia operativa y el impacto de la eliminación de los cuellos de botella en la comunicación.
* Fórmula:  ∑ (Hora de estado "Apto" - Hora de estado "Fin de Viaje") / Número total de reservas.
* Eventos de inicio/fin: Comienza cuando el Empleado pulsa "Finalizar Viaje" en la app. Termina cuando el Gestor de Flota registra el "Vehículo Apto" en el sistema.
* Fuente de datos: Log de estados del vehículo en la base de datos relacional del Sistema.
* Baseline (As-Is): Estimado en 6 horas (debido a la dependencia de horarios de recepción y comunicación manual).
* Target (Objetivo To-Be): < 2 horas.

### KPI 2: Tasa de Trazabilidad ESG (Compliance Sostenibilidad) 

Mide el porcentaje de viajes de los cuales se obtienen datos fiables de consumo eléctrico para el reporte de sostenibilidad de la empresa cliente.
* Fórmula: (Número de viajes con registro completo de kWh consumidos / Número total de viajes finalizados) * 100.
* Eventos de inicio/fin: El evento se evalúa al cierre de cada ciclo de facturación mensual, contando los registros telemáticos validados.
* Fuente de datos: Módulo de telemetría IoT integrado con el ERP.
* Baseline (As-Is): 0% (actualmente se estima a ojo con los kilómetros apuntados en papel).
* Target (Objetivo To-Be): 100% de trazabilidad automatizada.

### KPI 3: Nivel de Fricción en el Acceso (Satisfacción B2C) 
Evalúa la promesa de valor de disponibilidad y fricción cero para el empleado.
* Fórmula: Promedio de las puntuaciones de valoración de la experiencia de apertura/reserva (escala 1 al 5).
* Eventos de inicio/fin: Se dispara una notificación push solicitando valoración 5 minutos después del evento "Finalizar Viaje".
* Fuente de datos: Módulo de encuestas / Base de datos del CRM.
* Baseline (As-Is): Estimado en 3.0 / 5 (penalizado por las colas en la recepción y burocracia).
* Target (Objetivo To-Be): > 4.5 / 5

## Eventos y BAM (Business Activity Monitoring)
Para garantizar el gobierno del proceso To-Be, el sistema se ha diseñado bajo una arquitectura orientada a eventos. Esto permite la medición pasiva de los KPIs sin requerir la intervención manual de los usuarios.

**Instrumentación de Eventos**

Los siguientes eventos trazan el flujo de la reserva y alimentan las tablas de logs del sistema:

* **EV_RES_CREADA:** Se dispara cuando el empleado confirma la solicitud de un vehículo. Alimenta el volumen de demanda.
* **EV_VIAJE_INICIO:** Se dispara mediante la apertura telemática del vehículo vía App. Marca el inicio de la facturación y del consumo.
* **EV_VIAJE_FIN:** Se dispara cuando el usuario bloquea el coche y finaliza su reserva. Emite un payload con la ubicación GPS y el nivel de batería restante.
* **EV_ADECUACION_INICIO:** Se dispara cuando el operario de flota acepta la orden de trabajo para limpiar y recargar el vehículo.
* **EV_ADECUACION_FIN:** Se dispara cuando el operario marca el coche como "apto". Cambia el estado del vehículo a "Disponible" en la plataforma.

**Alerta BAM**

Para ejercer un control operativo sobre la promesa de valor (vehículos listos en < 2h), se configura la siguiente alerta en el sistema:

* **Nombre de la Alerta:** Brecha de SLA en Adecuación de Flota.
* **Umbral:** Se activa si la diferencia de tiempo (timestamp) entre el evento `EV_VIAJE_FIN` y el evento `EV_ADECUACION_INICIO` supera los 90 minutos (alerta preventiva) o los 120 minutos (alerta crítica de incumplimiento).
* **Responsable (Matriz RACI operativa):** * **Responsible (R):** Operario de Flota (encargado de ejecutar la limpieza/carga).
  * **Accountable (A):** Gestor de Operaciones (quien responde por la métrica ante el negocio).
* **Acción Esperada:** Tras saltar la alerta, el sistema reasigna automáticamente la tarea al operario más cercano o envía una notificación push al Gestor de Operaciones para que intervenga manualmente y evite que el vehículo quede inmovilizado.

### Marco de Operación y Control GRC
Para garantizar que el modelo de negocio es gobernable a escala, se ha diseñado un marco de operación y control (GRC-lite) sustentado en la arquitectura orientada a eventos definida en el Sprint 3.

#### Monitorización basada en alertas
El sistema de supervisión se basa en dos alertas operativas críticas que protegen la promesa de valor al cliente:

* **Alerta 1: Brecha de SLA en Adecuación de Flota (KPI Operativo)**
  * **Umbral:** Se activa si la diferencia de tiempo entre el evento de fin de viaje y el inicio de la adecuación supera los 90 minutos (preventiva) o los 120 minutos (crítica).
  * **Responsable (RACI):** El Operario de Flota es el *Responsible* (ejecutor) y el Gestor de Operaciones es el *Accountable* (responsable ante negocio).
  * **Acción Esperada:** Reasignación automática de la orden de trabajo al operario libre más cercano o notificación push al Gestor para intervención manual.

* **Alerta 2: Fricción por Calidad del Dato Obsoleto (Métrica DQ)**
  * **Umbral:** Se activa en el momento de la pre-reserva si el campo de "última sincronización" de la batería del vehículo tiene una antigüedad superior a 5 minutos.
  * **Responsable (RACI):** El Sistema SIA (automatizado) es el *Responsible* y el equipo de IT Ops es el *Accountable*.
  * **Acción Esperada:** El sistema fuerza un ping telemático (IoT) al vehículo. Si no hay respuesta o la batería real es inferior al 20%, bloquea la reserva y retira el coche del catálogo.

#### Evidencias auditables
Para garantizar la transparencia ante las empresas cliente (B2B) y los auditores de cumplimiento ESG, el sistema genera dos tipos de evidencias inmutables:

* **Log Transaccional de Telemetría:** Registro auditable que vincula de forma unívoca el ID del viaje, los kilómetros recorridos y los kWh consumidos, siendo la única fuente de verdad para la facturación OpEx.
* **Log de Excepciones y Trazabilidad:** Registro de los eventos de apertura offline (Bluetooth) y de los bloqueos generados por baja calidad del dato (DQ), permitiendo auditar por qué un usuario no pudo acceder al servicio.

#### Cuadro de mando de control mínimo

| Riesgo de Negocio | Control Mitigante | Evidencia Auditable | Accountable (Responsable) |
| :--- | :--- | :--- | :--- |
| **Vehículo no disponible para el siguiente cliente** | Alerta BAM de SLA de Adecuación (< 2h) | Timestamp en tabla de eventos | Gestor de Operaciones |
| **Reserva de un coche sin autonomía real** | Regla de Calidad del Dato (Timeliness 5 min) | Log de peticiones API IoT fallidas | IT Ops / Data Steward |
| **Pérdida de datos para reporte ESG y facturación** | Sincronización obligatoria al cierre de seguros | Tabla relacional de telemetría consolidada | Financiero / Compliance |

#### Continuidad técnica
Este modelo de gobierno aprovecha nativamente los artefactos construidos en los Sprints anteriores. Las alertas se alimentan de los eventos del sistema (`EV_VIAJE_FIN`, `EV_ADECUACION_INICIO`) definidos en la máquina de estados, y las reglas de validación de batería leen directamente el atributo de "última sincronización" introducido en el modelo Entidad-Relación del Sprint 3.

## Impacto esperado y Trade-offs

* **Mecanismos de Mejora sobre los KPIs (Target)**
La implementación del flujo demostrado en este MVP impactará positivamente en los siguientes indicadores:

* **KPI 1: Reducción del Turnaround Time** (Objetivo: < 2 horas).
  * **Mecanismo:** Eliminación del "tiempo en blanco" de comunicación. Actualmente (As-Is), el operador depende de revisiones manuales o llamadas. Con el MVP, el evento de finalización del usuario en su App entra directamente en la cola de trabajo (To-Be) del personal de limpieza/carga en tiempo real, reduciendo drásticamente el tiempo de respuesta.

* **KPI 2: Trazabilidad de Trayectos para ESG** (Objetivo: 100% de los viajes registrados).
  * **Mecanismo:** La captura automatizada de los kilómetros recorridos en la pantalla de "Cierre del caso" del MVP garantiza que no haya pérdida de información. Estos datos alimentan automáticamente el repositorio para la facturación (OpEx) y la generación de reportes de sostenibilidad (Compliance) de la empresa B2B.

* **Identificación de Trade-offs y Mitigación**
Cualquier automatización conlleva un coste de oportunidad o un riesgo asociado.

* **Trade-off introducido:** Alta dependencia de la conectividad (IoT). Al digitalizar el proceso E2E y eliminar las llaves físicas y el papel, introducimos el riesgo de que la pérdida de cobertura móvil (por ejemplo, en un aparcamiento subterráneo corporativo) impida que se disparen los eventos `EV_VIAJE_FIN` o la apertura del vehículo, paralizando el proceso y arruinando la experiencia "cero fricciones".
* **Mecanismo de Control:** Como medida de mitigación, la especificación operable debe contemplar un sistema de fallback mediante conectividad Bluetooth Low Energy (BLE) entre el smartphone del empleado y el vehículo, permitiendo registrar los eventos en caché local y sincronizarlos cuando el dispositivo recupere la conexión a internet.