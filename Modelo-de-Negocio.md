## Artefacto de visión inicial del SIA
El Sistema de Información Automatizado (SIA) que dará soporte al servicio de Car Sharing B2B se ha diseñado basándose en una arquitectura cliente/servidor obligatoria y escalable, utilizando tecnología Web. Esta estructura garantiza la correcta gestión de los procesos de negocio, usuarios y operaciones básicas (CRUD).

El soporte tecnológico se divide en las siguientes capas:

•	**Capa de Presentación (Cliente)**: Está compuesta por una Aplicación Web principal (orientada a los gestores de las empresas clientes para administrar empleados, ver facturas y reportes) y una App Móvil (utilizada por los empleados autorizados para reservar, localizar y realizar la apertura/cierre de los vehículos).

•	**Capa de Negocio (Servidor)**: Un servidor de aplicaciones que gestiona la lógica central del negocio a través de una API. Aquí se procesan las reservas, se gestiona la facturación B2B y opera el servicio de telemetría que se comunica con la flota de vehículos.

•	**Capa de Datos (Persistencia)**: Una Base de Datos Relacional alojada en el servidor. Es la encargada de almacenar el inventario de la flota, los perfiles de los usuarios (empresas y empleados) y el histórico de reservas.

<img width="748" height="614" alt="image" src="https://github.com/user-attachments/assets/2a821a48-6b31-4d89-a1de-2e099338e4c2" />


## Suposiciones y Restricciones