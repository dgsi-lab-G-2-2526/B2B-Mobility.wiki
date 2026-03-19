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
* Target (Objetivo To-Be): > 4.5 / 5.




