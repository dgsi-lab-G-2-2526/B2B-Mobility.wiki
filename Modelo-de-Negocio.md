## Artefacto de visión inicial del SIA
El Sistema de Información Automatizado (SIA) que dará soporte al servicio de Car Sharing B2B se ha diseñado basándose en una arquitectura cliente/servidor obligatoria y escalable, utilizando tecnología Web. Esta estructura garantiza la correcta gestión de los procesos de negocio, usuarios y operaciones básicas (CRUD).

El soporte tecnológico se divide en las siguientes capas:

•	**Capa de Presentación (Cliente)**: Está compuesta por una Aplicación Web principal (orientada a los gestores de las empresas clientes para administrar empleados, ver facturas y reportes) y una App Móvil (utilizada por los empleados autorizados para reservar, localizar y realizar la apertura/cierre de los vehículos).

•	**Capa de Negocio (Servidor)**: Un servidor de aplicaciones que gestiona la lógica central del negocio a través de una API. Aquí se procesan las reservas, se gestiona la facturación B2B y opera el servicio de telemetría que se comunica con la flota de vehículos.

•	**Capa de Datos (Persistencia)**: Una Base de Datos Relacional alojada en el servidor. Es la encargada de almacenar el inventario de la flota, los perfiles de los usuarios (empresas y empleados) y el histórico de reservas.

<img width="748" height="614" alt="image" src="https://github.com/user-attachments/assets/2a821a48-6b31-4d89-a1de-2e099338e4c2" />


## Suposiciones y Restricciones

### Suposiciones y Restricciones del Proyecto

Para la viabilidad y correcta ejecución del modelo de negocio de **B2B-Mobility**, se establecen las siguientes suposiciones y restricciones operativas y tecnológicas:

#### **Suposiciones (Assumptions)**
Son las condiciones que consideramos como verdaderas para que el modelo de negocio y el sistema funcionen correctamente:

* **Conectividad y Hardware de Usuario:** Se asume que todos los empleados (usuarios finales) disponen de un *smartphone* con conexión a internet estable y tecnología compatible (Bluetooth/NFC) para poder interactuar con la App Móvil y realizar la apertura y cierre sin llave de los vehículos.
* **Disponibilidad de Infraestructura de Carga:** Asumimos que existe una red de infraestructura de recarga eléctrica suficiente (ya sea propia en los parques empresariales de los clientes o mediante alianzas estratégicas con terceros) para garantizar la operatividad de la flota 100% eléctrica.
* **Conectividad IoT de la Flota:** Se da por hecho que los vehículos cuentan con cobertura de red ininterrumpida para poder transmitir la telemetría en tiempo real (GPS, nivel de batería, estado de las puertas) a la capa de lógica de negocio del servidor.
* **Cumplimiento Legal Previo:** Se supone que el sistema de validación de usuarios aprueba de forma efectiva que todos los empleados registrados poseen un permiso de conducir vigente antes de poder reservar un vehículo.

#### **Restricciones (Constraints)**
Son las limitaciones técnicas, de negocio o de entorno que condicionan el alcance del servicio:

* **Límite Operativo de Tiempo:** Existe una restricción de tiempo crítica en la cadena de valor: el personal de operaciones (Gestor de Flota) tiene un límite estricto de **2 horas** para realizar el mantenimiento, limpieza y recarga entre una devolución y la siguiente reserva.
* **Público Objetivo Cerrado:** El servicio está estrictamente restringido al entorno corporativo (B2B2C). Bajo ninguna circunstancia el usuario final puede ser un particular ajeno a las empresas clientes con contrato vigente.
* **Dependencia de Hardware Externo:** El Sistema de Información Automatizado (SIA) está fuertemente acoplado al correcto funcionamiento del hardware IoT de los vehículos. Un fallo en los sensores físicos del coche impedirá que el proceso E2E de "Reserva y Uso" se complete.
* **Restricción de Arquitectura (Académica):** De acuerdo con los requisitos del proyecto, el sistema de información debe desarrollarse obligatoriamente bajo una arquitectura web cliente/servidor, con persistencia en base de datos, descartando arquitecturas locales aisladas.

## Presiones y respuestas estratégicas

Para asegurar la competitividad del modelo de movilidad corporativa B2B, la organización debe hacer frente a tres presiones fundamentales del mercado actual:
* **Presión Regulatoria y de Sostenibilidad (ESG):** Existe una creciente presión normativa que obliga a las corporaciones a medir, reportar y reducir activamente su huella de carbono. Las empresas cliente necesitan proveedores que les faciliten el cumplimiento de estos criterios ambientales, sociales y de gobernanza.
* **Expectativas de Cliente (Disponibilidad y Fricción Cero):** Los usuarios finales (empleados) demandan inmediatez y disponibilidad constante. Tienen la expectativa de gestionar cualquier servicio 24/7 de forma autónoma, requiriendo poder reservar y acceder a los vehículos sin burocracia, esperas, ni llaves físicas.
*** Presión de Costes Operativos e Inflación:** En un entorno macroeconómico exigente, las empresas cliente buscan transformar sus costes fijos de adquisición y mantenimiento de flotas privadas (CapEx) en modelos más flexibles. Se priorizan soluciones basadas en el uso real (OpEx) para proteger la rentabilidad de las corporaciones.

Frente a las presiones identificadas, la organización plantea las siguientes iniciativas estratégicas para consolidar su ventaja competitiva:
* **Automatización Operativa y Reducción del "Lead Time":** Para satisfacer la demanda de disponibilidad y optimizar los costes, la empresa apuesta por automatizar la telemetría y el flujo de adecuación de la flota. Esta respuesta busca reducir drásticamente el tiempo de inactividad de un vehículo a un máximo de 2 horas entre servicios.
* **Refuerzo de Trazabilidad y Compliance:** Para dar respuesta a la presión regulatoria, la organización integra un sistema de medición y reporte automático de los trayectos eléctricos. Esto garantiza a la empresa cliente (B2B) la recepción de informes de impacto ESG de manera transparente

## Blueprint SIA (To-Be)


Para soportar este MVP y las métricas de calidad del dato (DQ) establecidas, el modelo de datos requiere las siguientes evoluciones estructurales:

* **Empresa:** Almacena los datos fiscales y contratos del cliente directo. Tiene una relación de 1 a N con *Usuario*.
* **Usuario:** Contiene credenciales y permisos. Tiene una relación de 1 a N con *Reserva*.
* **Vehículo:** Registra la matrícula, estado (Disponible, En Uso, En Mantenimiento) y nivel de batería. Tiene una relación de 1 a N con *Reserva* y *Telemetría*. Se incorpora el atributo ultima_sincronizacion (Timestamp). Este campo es el habilitador técnico para medir la métrica de Actualidad (Timeliness) de la batería y evitar reservas fallidas.
* **Reserva:** Entidad transaccional que une un *Usuario* con un *Vehículo* en un rango de tiempo. Pasa a ser gestionada mediante una máquina de estados controlada (incluyendo estados como Pendiente_Adecuacion y Cerrada).
* **Telemetría:** Almacena los registros de consumo (kWh) y geolocalización vinculados a una *Reserva*. Se crea como tabla transaccional para almacenar consumo_kwh y co2_ahorrado, garantizando el almacenamiento persistente para los reportes ESG (Compliance).

**Vista del modelo:** 

<img width="886" height="978" alt="image" src="https://github.com/user-attachments/assets/fae5ed2d-5534-479e-911f-1662bd81127a" />



#### System of Record y Sincronización:

* **System of Record (SoR):** La Base de Datos Relacional del servidor central actúa como la única fuente de la verdad (SoR) para el estado del inventario de vehículos y las reservas activas.
* **Sincronización en Tiempo Real:** Los eventos críticos (ej. desbloqueo por smartphone, fin de viaje) disparan actualizaciones inmediatas en la base de datos a través de la API para evitar conflictos de doble reserva.
* **Sincronización Asíncrona (Batch):** Los datos masivos de telemetría IoT se acumulan en caché y se sincronizan periódicamente con el módulo de facturación para no saturar el sistema central durante los picos de uso.

La arquitectura tecnológica se despliega a través de múltiples canales conectados por una capa central de lógica de negocio:

#### Canales de Interacción:
* **App Móvil (B2C):** Interfaz para que el empleado reserve y ejecute la apertura vía Bluetooth/NFC.
* **PDA / Interfaz Gestor de Flota:** Canal operativo para recibir alertas de mantenimiento y liberar vehículos.
* **Portal Web (B2B):** Panel de control para que los responsables de movilidad de la empresa cliente descarguen informes ESG.

#### APIs Core:
* El sistema expone una **API REST principal** que orquesta las peticiones de los canales. Además, consume una **API de hardware (IoT)** proporcionada por los fabricantes de los vehículos para ejecutar comandos remotos (abrir/cerrar) y extraer el estado de la batería.

#### Integraciones con Sistemas Corporativos y contratos tecnicos:
* **Integración con ERP:** El SIA envía mensualmente los datos agregados de telemetría y tiempos de uso al ERP corporativo. Esto permite automatizar la facturación (OpEx) y generar los informes oficiales de ahorro de huella de carbono para el cumplimiento ESG.
* **Integración con CRM:** Se sincroniza con el módulo de atención al cliente para gestionar incidencias. Además, automatiza el envío de encuestas de satisfacción tras el fin del viaje para alimentar el "KPI 3 de Fricción en el Acceso".

* **Contrato 1: Recepción de Telemetría (IoT a Sistema)**
* **Endpoint:** `POST /api/v1/flota/telemetria`
* **Payload (JSON):**
```json
{
  "id_vehiculo": "1234-ABC",
  "timestamp_lectura": "2026-04-19T14:45:00Z",
  "bateria_pct": 72,
  "odometro_km": 12.5,
  "coordenadas": {"lat": 39.86, "lng": -4.02}
}

* **Contrato 2: Emisión de Cargos (Sistema a ERP Cliente)**
* **Endpoint**: POST /api/v1/b2b/liquidaciones/nuevo_cargo

* **Descripción**: Al finalizar cada viaje (Evento EV_VIAJE_FIN), el SIA envía automáticamente los minutos de uso y el CO2 ahorrado al ERP del cliente para transformar el CapEx en OpEx de forma automatizada.