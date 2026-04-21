# SPRINT 3: Materialización y Especificación Operable

## Objetivos y planificación del Sprint

En este tercer Sprint, el equipo "B2B-Mobility" da el paso definitivo desde la planificación estratégica hacia la materialización técnica de la solución. El objetivo central es transformar el proceso optimizado (To-Be) diseñado en el Sprint anterior en una propuesta funcional y operable. Esto implica no solo el diseño visual de la experiencia de usuario (UX), sino la especificación detallada de la lógica del sistema: su arquitectura de datos, sus reglas de negocio y la instrumentación necesaria para medir el éxito en tiempo real.

1. **Objetivo Principal**: Entregar un MVP (Minimum Viable Product) demostrable y una especificación técnica operable que permita a un equipo de desarrollo implementar el sistema de Carsharing corporativo sin ambigüedades, asegurando la trazabilidad total con los KPIs de eficiencia y sostenibilidad.

2. **Enfoque de materialización**: La construcción de esta solución no se limita a la interfaz, sino que se asienta sobre tres pilares de ingeniería de procesos:
   * **Prototipado de Alta Fidelidad**: Crear un flujo interactivo en Figma que cubra desde la solicitud inicial hasta el cierre del caso, demostrando visualmente cómo se elimina la fricción operativa (p.ej. desbloqueo sin llaves físicas).
   * **Especificación Lógica y de Datos**: Refinar el modelo de datos (ER) e implementar una máquina de estados que gobierne el comportamiento del sistema ante validaciones de calidad del dato (DQ) y excepciones del mundo real.
   * **Control y Trazabilidad (BAM)**: Instrumentar el flujo mediante eventos técnicos para alimentar los KPIs de negocio y configurar alertas operativas que garanticen el cumplimiento de los acuerdos de nivel de servicio (SLA).

3. **Gestión del entorno**:
   El equipo mantiene el marco Scrum y la disciplina técnica en GitHub para asegurar un entregable de nivel profesional:
   * **Flujo de Trabajo (GitFlow)**: Se refuerza el uso de ramas y Pull Requests (PRs) para cada tarea, garantizando que ninguna actualización llegue a la documentación final sin ser revisada por el Scrum Master.
   * **Tablero Kanban**: Gestión estricta del estado, peso (weight) y fechas de cada issue para garantizar la entrega antes del cierre del Sprint.

## Tareas y análisis 

Para alcanzar el Sprint Goal, el Backlog se ha desglosado en tareas críticas categorizadas según la especificación técnica requerida:

* **Análisis de Prototipo y Experiencia (MVP):** Diseño del flujo interactivo completo. Incluye la creación de las 4 pantallas obligatorias: captura de datos, revisión/validación (con métrica DQ de batería), estado/seguimiento en ruta y salida final con impacto ESG.
* **Análisis de Datos e Integración Técnica:** Refinamiento del modelo ER para soportar la telemetría y la calidad del dato. Definición de contratos de integración (APIs/Eventos) con sistemas corporativos como el CRM y el ERP de facturación.
* **Análisis de Lógica Operable:** Redacción de la máquina de estados, transiciones y reglas de negocio. Incluye la gestión de excepciones típicas como fallos de cobertura (fallback Bluetooth) o incomparecencias (no-show).
* **Análisis de Medición y Control (BAM):** Concreción de los eventos que alimentan los KPIs y diseño de una alerta operativa con umbral de tiempo y matriz RACI para garantizar la adecuación del vehículo en menos de 2 horas.

## Fechas del Sprint

* **Fecha de apertura**: lunes, 20 de abril de 2026.
* **Fecha de cierre**: viernes, 24 de abril de 2026.