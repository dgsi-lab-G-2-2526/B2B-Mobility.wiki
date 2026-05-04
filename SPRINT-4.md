## Objetivos y planificación del Sprint

En este cuarto y último Sprint, el equipo "B2B-Mobility" se centra en el cierre formal del proyecto, la evaluación crítica del trabajo realizado y la planificación del futuro del producto. El objetivo central es consolidar el MVP desarrollado en los Sprints anteriores y definir una hoja de ruta estratégica que garantice la escalabilidad, la operabilidad y el cumplimiento normativo (compliance) del Sistema de Información Automatizado (SIA).

1. **Objetivo Principal**: Entregar un paquete de cierre profesional y defendible que evalúe el aprendizaje obtenido (Retrospectiva), refine el MVP incorporando controles operativos de negocio (GRC), y trace un Roadmap técnico y un Backlog Priorizado que prepare el sistema para su siguiente fase de inversión y desarrollo.

2. **Enfoque de cierre y escalado**: La consolidación de este proyecto se asienta sobre tres pilares analíticos y estratégicos:
   * **Auditoría y Retrospectiva**: Análisis crítico de las decisiones técnicas tomadas, identificando las fortalezas del proceso E2E, las carencias detectadas y justificando los compromisos técnicos (*trade-offs*) aceptados durante el laboratorio.
   * **Refinamiento de Control y MVP**: Integración de un modelo de gobierno basado en alertas (BAM) y actualización del prototipo interactivo para responder visualmente a los riesgos operativos y a los nuevos condicionantes legales de privacidad (RGPD).
   * **Estrategia de Evolución**: Diseño de un Roadmap a 6-12 semanas y un Backlog final (12 ítems) estructurado por valor de negocio y riesgo técnico, asegurando un traspaso ordenado a futuros equipos de desarrollo.

3. **Gestión del entorno**:
   El equipo mantiene el rigor Agile y la disciplina en GitHub hasta el último momento de la entrega:
   * **Hito de Release**: Congelación del estado del código, diseños y documentación mediante la creación de la etiqueta de versión definitiva (`vP4_Entrega`) en el repositorio.
   * **Tablero Kanban**: Verificación estricta para garantizar que el 100% de las *issues* planificadas han alcanzado la columna "Done" cumpliendo todos sus Criterios de Terminado (DoD).

## Tareas y análisis 

Para alcanzar el Sprint Goal de cierre, el Backlog de este ciclo se ha desglosado en tareas de consolidación operativa, análisis estratégico y adaptación ágil a imprevistos:

* **Análisis Retrospectivo y Decisiones:** Redacción estructurada de la retrospectiva del equipo. Incluye la justificación de simplificaciones clave, como la priorización del canal B2C frente al portal administrativo o la definición de *webhooks* en lugar de flujos continuos para la telemetría.
* **Planificación Estratégica (Roadmap y Backlog):** Elaboración del plan de evolución que prioriza iniciativas urgentes (*Quick Wins*) frente a mejoras estructurales. Se ha definido la tabla de priorización técnica final asegurando las dependencias lógicas entre tareas (p.ej., conexión API antes que fallback Bluetooth).
* **Gestión de Compliance (Imprevisto Legal):** Análisis de impacto y mitigación de un nuevo condicionante introducido por el cambio de licencia de la API IoT externa. El roadmap se ha reajustado estratégicamente para incluir de urgencia un middleware de ofuscación de coordenadas.
* **Refinamiento del Prototipo y Operación (GRC):** Integración en el MVP en Figma de 4 mejoras funcionales obligatorias vinculadas directamente a la mitigación de riesgos: indicador de frescura del dato (timeliness), estado de conexión (fallback), checklist de adecuación rápida y un panel de transparencia de datos B2C.

## Fechas del Sprint

* **Fecha de apertura**: miércoles, 29 de abril de 2026.
* **Fecha de cierre**: martes, 5 de mayo de 2026.