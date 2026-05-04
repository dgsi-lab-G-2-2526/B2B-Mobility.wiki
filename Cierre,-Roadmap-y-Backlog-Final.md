### 1. Resumen Ejecutivo

**Estado actual del producto**
Al cierre de este cuarto Sprint, el Sistema de Información Automatizado (SIA) para el servicio de Carsharing B2B ha superado la fase de conceptualización y se ha consolidado en un Producto Mínimo Viable (MVP) operable. El sistema cuenta actualmente con un prototipo interactivo de alta fidelidad que demuestra el flujo de "fricción cero" para el usuario final, respaldado por una arquitectura de datos refinada y una máquina de estados estricta que gobierna el ciclo de vida del vehículo.

**Propuesta de valor**
La solución desarrollada responde de manera directa a las tres presiones competitivas identificadas al inicio del proyecto. En primer lugar, asegura el cumplimiento normativo ESG mediante la trazabilidad automatizada de la huella de carbono de cada viaje. En segundo lugar, elimina la fricción operativa para los empleados al sustituir las llaves físicas por apertura telemática. Finalmente, optimiza los costes de la empresa operadora al reducir el tiempo de inactividad de los vehículos (Turnaround Time) a un máximo de 2 horas.

**Recomendación estratégica**
Tras evaluar el valor de negocio aportado y los riesgos técnicos mitigados durante el laboratorio, la recomendación estratégica del equipo como Product Owners es un "GO" definitivo a la continuidad del proyecto. No obstante, se recomienda condicionar la siguiente ronda de financiación al éxito técnico de una prueba de concepto (Spike) centrada exclusivamente en la conectividad IoT y el fallback Bluetooth, asegurando así los cimientos tecnológicos antes de desarrollar las interfaces administrativas web.

---

### 2. Roadmap de Evolución del SIA (6-12 semanas)

A continuación, se presenta el plan de evolución tecnológica y operativa del Sistema de Información Automatizado (SIA) para las próximas 6 a 12 semanas. Este roadmap ha sido reajustado estratégicamente respecto a la planificación inicial para dar respuesta inmediata al nuevo condicionante de compliance (cambio de licencia de la API IoT externa), integrando soluciones urgentes de privacidad de datos.

#### Quick Wins: Mejoras de impacto inmediato y bajo esfuerzo
En el corto plazo, la estrategia se centra en mitigar los riesgos operativos y legales más críticos con el menor esfuerzo posible. La prioridad absoluta será el desarrollo de un Middleware de Ofuscación de Datos para cumplir con el RGPD frente a las nuevas políticas del proveedor IoT. 
**Trade-off estratégico:** Para poder acometer este desarrollo urgente en las primeras semanas sin aumentar el equipo, hemos tomado la decisión técnica de retrasar el diseño del "Portal Web B2B" hacia el final del roadmap, priorizando la seguridad por encima de las funcionalidades administrativas. Adicionalmente, en este primer bloque se abordará el Dashboard de Control BAM para operaciones, reduciendo el trabajo manual del gestor de flota.

#### Iniciativas Estructurales: Mejoras de mayor calado
En el medio plazo, una vez asegurada la privacidad y el control operativo, el enfoque pasará a proyectos de mayor calado técnico que consoliden la propuesta de valor. Esto incluye la integración a nivel de hardware para el Fallback Bluetooth Offline (BLE), garantizando la apertura de coches en sótanos sin cobertura, y la construcción del Pipeline de Sincronización con el ERP Financiero para automatizar la facturación B2B y el reporte de huella de carbono.

#### Fichas de iniciativas
| Iniciativa | Objetivo | Valor Aportado | Dependencias | Impacto en KPIs y Riesgos | Prioridad / Horizonte |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Desarrollo de Middleware de Ofuscación de Datos (Compliance API)** | Interceptar la telemetría de los vehículos y eliminar cualquier identificador personal antes de que los datos lleguen a la API externa. | Garantizar el cumplimiento del RGPD frente a las nuevas políticas del proveedor. | Auditoría legal previa para definir qué campos del JSON deben enmascararse. | Mitiga un riesgo legal crítico y asegura el KPI 2 (Trazabilidad ESG) permitiendo cálculo de CO2 anónimo. | Máxima (Urgente) / Semanas 1 a 3 |
| **2. Dashboard de Control BAM para Operaciones** | Crear vista centralizada en plataforma web que consolide alertas de vehículos Pendientes de Adecuación. | Reducir drásticamente el tiempo de reacción del Gestor de Flota. | Exposición de eventos de la BBDD relacional hacia el frontend web. | Cumplimiento del KPI 1 (Turnaround Time < 2 horas). | Alta / Semanas 3 a 4 |
| **3. Desarrollo del Fallback Bluetooth Offline (BLE)** | Implementar sistema de contingencia para apertura/cierre por proximidad usando caché local. | Mantener la promesa de fricción cero en sótanos sin cobertura. | Integración a nivel de hardware y firmware con módulos IoT. | Mitiga riesgo operativo principal e impacta en KPI 3 (Satisfacción B2C). | Máxima / Semanas 5 a 8 |
| **4. Pipeline de Sincronización con ERP Financiero** | Conectar módulo de telemetría con sistemas contables para volcar consumos mensuales. | Automatizar facturación (OpEx) y reportes oficiales de huella de carbono. | Acuerdos B2B y contratos de integración (APIs) con ERP estándar. | Consolida KPI 2 (100% Trazabilidad ESG automatizada). | Media / Semanas 9 a 12 |

---

### 3. Backlog Final Priorizado y Siguiente Paso

#### Inventario de ítems pendientes
Tras la finalización del Sprint 4, el equipo ha consolidado un inventario de tareas pendientes que mezcla nuevas funcionalidades, integraciones técnicas, gobernanza de datos y mecanismos de control. El criterio de priorización se basa en la matriz de "Valor de Negocio vs. Riesgo Operativo". Tienen prioridad máxima las tareas técnicas que resuelven riesgos de bloqueo (apertura telemática, fallos de red) y las mejoras de cumplimiento normativo (RGPD).

#### Priorización técnica

| Ítem | Tipo | Prioridad / Peso | Valor Esperado | Dependencia | Criterio de Terminado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Conexión bidireccional con API del fabricante** | Técnica / Integración | Máxima / 8 | Permitir la apertura y cierre telemático real del coche desde la App. | Acceso a documentación y credenciales del fabricante. | El sistema bloquea y desbloquea un coche de pruebas mediante petición POST en el servidor. |
| **2. Desarrollo del Fallback Bluetooth Offline (BLE)** | Riesgo / Técnica | Máxima / 8 | Garantizar la apertura del vehículo en aparcamientos subterráneos sin cobertura móvil. | Ítem 1 (Conexión API) finalizado. | La App almacena el token en caché local y abre el coche por proximidad sin red celular. |
| **3. Bloqueo de reserva por caducidad de permisos** | Calidad del Dato / Riesgo | Alta / 3 | Evitar contingencias legales impidiendo la reserva a usuarios no aptos. | API de validación expuesta por el CRM del cliente. | El sistema muestra error y deniega automáticamente la reserva si el permiso está caducado. |
| **4. Anonimización de trayectos (RGPD)** | Control / Riesgo | Alta / 3 | Garantizar la privacidad del empleado eliminando su rastro geográfico. | Ninguna. | La base de datos disocia el ID del usuario de la telemetría tras el fin de viaje. |
| **5. Dashboard de Control BAM para Operaciones** | Operación / Control | Media / 5 | Reducir el tiempo de reacción del gestor al tener las alertas centralizadas. | Exposición de los eventos de la base de datos al frontend. | El portal muestra en tiempo real los coches "Pendientes de Adecuación" con semáforos. |
| **6. Portal Web B2B para responsables de movilidad** | Historia de Usuario | Media / 5 | Dotar de autonomía a la empresa cliente para revisar el estado de su flota. | Dashboard operativo estabilizado. | Un administrador cliente puede visualizar el inventario de vehículos asignados a su empresa. |
| **7. Pipeline de sincronización con ERP Financiero** | Integración / Datos | Media / 8 | Automatizar la facturación (OpEx) y la generación de reportes de carbono. | Tabla transaccional consolidada e integración ERP. | El sistema envía un lote automático mensual con consumos y CO2 ahorrado validados. |
| **8. Penalizaciones automáticas por No-Show** | Historia de Usuario | Baja / 3 | Optimizar la disponibilidad liberando coches reservados pero no utilizados. | Lógica de eventos temporales en el servidor. | Tras 30 min sin inicio de viaje, el estado pasa a Disponible y genera un recargo. |
| **9. Instrumentación de tiempos de aceptación en PDA** | Operación / Control | Baja / 2 | Medir con exactitud cuánto tarda un operario en asumir una tarea de limpieza. | Aplicación de la PDA del operario desplegada. | La tabla de logs registra un timestamp exacto cuando el operario pulsa aceptar. |
| **10. Actualización del blueprint técnico** | Documentación | Baja / 2 | Mantener la arquitectura y Wiki sincronizadas con las nuevas integraciones IoT. | Cierre formal de los ítems 1 y 2. | Diagrama de arquitectura del repositorio actualizado con canales IoT y APIs. |
| **11. Auditoría legal de cláusulas de privacidad IoT** | Riesgo / Control | Máxima / 5 | Asegurar que el contrato protege la privacidad del cliente B2B. | Recepción de ToS y DPA actualizados del proveedor. | Informe de auditoría aprobado por el área legal. |
| **12. Implementación de ofuscación de coordenadas** | Técnica / SIA | Máxima / 8 | Desvincular la identidad del empleado de los datos geográficos antes de enviarlos. | Finalización de ítem 11 (Auditoría legal). | Código fuente demuestra envío agregado/ofuscado según DPA. |

#### Recomendación del siguiente paso
Tras la defensa final del proyecto y el cierre del Sprint 4, el comité directivo debería aprobar como siguiente paso inmediato la ejecución técnica de los **Ítems 1 y 2 del backlog** (Spike técnico de conectividad IoT y desarrollo del Fallback Bluetooth). 

El motivo de esta recomendación es puramente estratégico y de mitigación de riesgos: la viabilidad del modelo de negocio de carsharing B2B y la promesa de "fricción cero" dependen de manera crítica de la capacidad del sistema para abrir y cerrar los vehículos telemáticamente sin fallos. Antes de invertir recursos en programar interfaces visuales (como el Portal B2B) o flujos administrativos (como la sincronización con el ERP), el equipo de desarrollo debe demostrar que es capaz de establecer una comunicación robusta, segura y sin latencia con el hardware físico, garantizando así los cimientos tecnológicos de todo el Sistema de Información Automatizado.