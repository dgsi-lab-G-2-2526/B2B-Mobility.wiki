Para materializar la propuesta y el proceso To-Be definido en el Sprint anterior, se ha desarrollado un prototipo interactivo de alta fidelidad. Este MVP demuestra el flujo principal del "Ciclo Integral de Reserva, Uso y Adecuación del Vehículo", mostrando cómo se elimina la fricción operativa y cómo se capturan los datos clave para los KPIs.

Capturas y Trazabilidad del Flujo:
1. Pantalla de Entrada (Captura de datos): Permite al empleado iniciar la solicitud indicando cuándo necesita el vehículo.
1. Pantalla de Revisión y Validación: Muestra el vehículo asignado y su nivel de batería (justificando la métrica de calidad del dato, Timeliness). Incluye el botón de desbloqueo vía NFC/Bluetooth, eliminando el cuello de botella de la entrega física de llaves.
1. Pantalla de Estado (Seguimiento): Panel de control durante el viaje. Muestra en tiempo real la telemetría (tiempo, distancia, batería), datos que alimentarán la base de datos para la posterior facturación.
1. Salida Final (Confirmación): Pantalla de éxito tras bloquear el vehículo. Como valor añadido, muestra el cálculo de CO2 ahorrado, alimentando directamente el KPI de "Trazabilidad ESG" de la empresa cliente.

Aclaración: En el diseño de figma, hacer click donde indican las flechas de las siguientes imágenes para pasar de una pantalla a otra.

<img width="278" height="460" alt="image" src="https://github.com/user-attachments/assets/9cea6c4f-8939-4c81-b347-e134e1db7e93" />
<img width="279" height="460" alt="image" src="https://github.com/user-attachments/assets/7ad1a0b0-1934-412c-8e94-f37e78e262d8" />
<img width="289" height="461" alt="image" src="https://github.com/user-attachments/assets/45e20c67-183f-4539-a7a2-e7133282e0ee" />
<img width="294" height="472" alt="image" src="https://github.com/user-attachments/assets/08faca05-c2fe-4cdb-864a-cd5220e4eacb" />


# Resumen ejecutivo
## Propósito y Alcance del MVP
El presente Minimum Viable Product (MVP) materializa la solución tecnológica diseñada para el proceso core de la organización: el “Ciclo Integral de Reserva, Uso y Adecuación del Vehículo". Este prototipo demostrable ilustra la interacción digital que permite a un empleado de una empresa cliente (B2B) reservar y acceder a un vehículo eléctrico sin fricciones operativas, y al equipo de operaciones gestionar su adecuación inmediata tras su uso.

El MVP captura las pantallas críticas del flujo principal: la solicitud de reserva, el seguimiento del estado del vehículo (trazabilidad de la telemetría) y la salida final de confirmación, cubriendo así el ciclo vital de la propuesta de valor del carsharing corporativo.

## Alineación Estratégica e Impacto en KPIs
El diseño de este MVP responde directamente a las presiones competitivas identificadas en la fase de consultoría. Específicamente, el sistema busca dar solución a la expectativa del cliente de "fricción cero" y a la presión por reducir los costes operativos (CapEx a OpEx).

El principal indicador de rendimiento (KPI) que este MVP impacta es el Tiempo de inactividad del vehículo (Lead Time de adecuación). Al digitalizar el fin de la reserva y conectarlo automáticamente con las alertas del equipo de operaciones, se persigue el objetivo estratégico de reducir el tiempo entre servicios a un máximo de 2 horas. Adicionalmente, el MVP habilita la recolección de datos de uso, lo cual es el habilitador tecnológico para el KPI secundario de Trazabilidad y Compliance ESG, permitiendo a las empresas cliente justificar su huella de carbono.

### Evolución y Mejoras del Prototipo (Sprint 4)
Para consolidar la madurez del sistema y dar respuesta a los riesgos operativos detectados durante el análisis, se han introducido tres mejoras fundamentales en el prototipo interactivo:
1.	Indicador de "Frescura del Dato" (Timeliness) en telemetría (Mejora de Calidad del Dato y Riesgo): En la vista de detalle del vehículo asignado, se ha añadido una etiqueta de trazabilidad que muestra el timestamp o tiempo transcurrido desde la última sincronización del estado de la batería con el sistema central.
2.	Indicador visual de Estado de Conexión y Fallback (Mejora de Operatividad y Trazabilidad): Se ha integrado un componente visual (icono de cobertura de red vs. icono de Bluetooth) tanto en la pantalla de desbloqueo como en el panel de control del viaje activo, para informar al usuario de la vía de comunicación que está utilizando la App con el vehículo.
3.	Checklist de Adecuación y Reporte rápido en la finalización (Mejora de Proceso y Validación): En el flujo de cierre ("Finalizar Reserva y Bloquear"), se ha añadido un paso de validación obligatorio (tipo toggle o botones de selección rápida) donde el empleado debe confirmar que deja el vehículo limpio y sin desperfectos antes de bloquearlo.

Para dar respuesta a los nuevos requerimientos legales, se ha introducido una cuarta mejora en el prototipo interactivo:

4.	Panel de Transparencia y Consentimiento de Datos (Mejora de Compliance y Riesgo Legal): En la pantalla previa al desbloqueo del vehículo, se ha añadido un componente visual tipo banner o tooltip de privacidad que informa explícitamente al usuario B2C de que sus datos de geolocalización serán ofuscados y disociados de su identidad antes de ser procesados por la API de terceros.

**¿Por qué estas mejoras hacen que el prototipo sea más maduro y operable?**

Estas mejoras hacen que el prototipo sea sustancialmente más maduro y gobernable a escala, conectando directamente el frontend con el marco de control GRC-lite diseñado:

* Justificación Mejora 1: Aporta transparencia al usuario y mitiga el riesgo de "Reserva de un coche sin autonomía real". Esta mejora se apoya en la regla de calidad del dato (Timeliness 5 min) definida en la Alerta 2, evitando bloqueos operativos por lecturas obsoletas.
* Justificación Mejora 2: Da soporte al mecanismo de contingencia para escenarios sin cobertura (aparcamientos subterráneos), abordando el riesgo técnico identificado y alineándose con el Ítem 2 del backlog priorizado (Desarrollo del Fallback Bluetooth Offline). Aumenta la robustez del flujo principal.
* Justificación Mejora 3: Es una mejora de validación de entrada que alimenta directamente la Alerta 1: Brecha de SLA en Adecuación de Flota. Si el usuario marca un desperfecto, el sistema puede disparar el evento de necesidad de adecuación de forma inmediata para el Gestor de Operaciones, optimizando el tiempo de inactividad.
* Justificación Mejora 4: Esta mejora es la respuesta directa a nivel de interfaz (UX) del nuevo condicionante legal introducido por el cambio de licencia de la API IoT externa. Aporta transparencia, cumple con el principio de "Privacidad desde el Diseño" (Privacy by Design) exigido por el RGPD, y materializa el control mitigante acordado por el equipo frente a los riesgos de la integración de datos.

### Comparativa "Antes vs. Después" mediante capturas del prototipo actualizado.
Enlace figma: https://www.figma.com/make/j6nMMio0IDYEjQXgM3pTDs/Pantalla-de-reserva-de-veh%C3%ADculo?t=Ridcyqo9ErAP7DEY-1&preview-route=%2Funlock

Antes:

<img width="341" height="552" alt="image" src="https://github.com/user-attachments/assets/13ca5622-b94c-465e-8df3-e44366899af1" />
<img width="341" height="548" alt="image" src="https://github.com/user-attachments/assets/4720bee8-056f-4f4e-9641-6bff6dc85b87" />

Después: 

<img width="355" height="552" alt="image" src="https://github.com/user-attachments/assets/1f9a7939-d300-425d-a3b0-d74ca328df7a" />
<img width="351" height="553" alt="image" src="https://github.com/user-attachments/assets/fa85e894-c7dc-4108-830c-2a4e627f7c06" />
<img width="346" height="538" alt="image" src="https://github.com/user-attachments/assets/24dee399-bcc1-4d4a-adce-1c7256188614" />
<img width="331" height="538" alt="image" src="https://github.com/user-attachments/assets/0730cd6d-d7c4-40ba-add7-334c878e04e8" />

    


## Enlace a Figma
https://www.figma.com/make/j6nMMio0IDYEjQXgM3pTDs/Pantalla-de-reserva-de-veh%C3%ADculo?fullscreen=1&t=zCOeK3VAKZ9ztCTl-1

