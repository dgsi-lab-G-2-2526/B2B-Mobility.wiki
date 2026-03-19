## Riesgos y mitigación
Hemos encontrado 2 riesgos en nuestra empresa:
* Riesgo Operativo: Fallo de conectividad IoT en el vehículo.

Descripción: Nuestro sistema asume que los vehículos transmiten telemetría en tiempo real (GPS, batería, estado de puertas) a la capa de negocio. El riesgo es que un vehículo pierda cobertura de red en un garaje subterráneo, impidiendo que el empleado pueda abrirlo con su móvil (fricción cero) o que el sistema registre el fin del viaje.

Mitigación propuesta: Implementar un sistema de apertura redundante vía Bluetooth (NFC local) que no dependa de la red celular en el momento exacto de la apertura. Además, la plataforma asignará automáticamente un vehículo alternativo si detecta que el original lleva más de 15 minutos sin emitir señal ("offline").

* Riesgo de Compliance/Privacidad: Rastreo indebido de geolocalización.

Descripción: Al ofrecer un servicio B2B2C, monitorizamos el uso y la ubicación en tiempo real de los empleados. El riesgo es el incumplimiento del RGPD si un administrador del sistema o el gestor de la empresa cliente accede injustificadamente al historial de rutas personales de un empleado fuera del horario laboral o una vez finalizado el servicio.
	
Mitigación propuesta: Aplicar anonimización de datos geográficos. Una vez que el usuario notifica la finalización del servicio, los datos exactos de la ruta se disocian de su identidad. Para los informes ESG de la empresa, solo se enviarán datos agregados de kilometraje y ahorro de emisiones, nunca trayectos individuales.

## Calidad del Dato (DQ)
Para esta parte tenemos que identificar un dato critico, para el cual hemos elegido el estado de la batería, ya que impacta directamente en nuestra promesa de valor.
* **Dato Crítico:** Nivel de carga de la batería del vehículo (Telemetría).
* **Métrica DQ elegida**: Actualidad (Timeliness).

Esta métrica mide el desfase temporal entre el estado real del coche físico y el dato almacenado en la Base de Datos Relacional. Se mediría comprobando el timestamp (marca de tiempo) del último paquete de datos recibido a través de la API REST. Si el dato tiene una antigüedad superior a 5 minutos, se considera "desactualizado".
Esto afecta directamene al objetivo de “Maximizar la satisfacción del usuario” y a nuestra promesa de "Disponibilidad y Fiabilidad". Si el sistema cree que un coche tiene un 80% de batería basándose en un dato obsoleto, pero en realidad está al 10%, el sistema permitirá la reserva. El empleado llegará, no podrá hacer su viaje, y el KPI de satisfacción caerá en picado.
