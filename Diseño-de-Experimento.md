# [Historia de Arquitectura Asociada](https://miso-xcode-proyecto-final.atlassian.net/browse/MISOXCODE-132)


# Diseño del Experimento de Arquitectura para el Módulo de Recomendaciones

## Título de experimento
**Evaluación de Consistencia Eventual y Escalabilidad en el Módulo de Recomendaciones (CQRS y EDA)**

## Hipótesis de Diseño
**Hipótesis:**  
La separación de responsabilidades entre el microservicio de _Recomendaciones-Command_ y el de _Recomendaciones-Query_, mediante la implementación de los patrones **CQRS** y **Event-Driven Architecture (EDA)**, permitirá alcanzar consistencia eventual en la replicación de datos y escalar el sistema para procesar entre 20 y 100 solicitudes por minuto, completando el flujo de recomendación en **menos de 1 minuto**.

## Propósito
- **Validar** que el flujo completo, desde la subida del video por parte del vendedor hasta la generación de la recomendación, se ejecute en menos de 1 minuto.
- **Demostrar** que el uso de CQRS y EDA facilita la replicación asíncrona y la consistencia eventual entre el microservicio de comandos y el de consultas.
- **Asegurar** que el sistema pueda manejar cargas de 20 a 100 solicitudes por minuto sin degradar el rendimiento.

## Respuesta Esperada
- **Tiempo de Respuesta:** Cada flujo de recomendación debe completarse en **menos de 1 minuto**.
- **Capacidad de Carga:** El sistema debe procesar **20 solicitudes/min** en condiciones normales y **hasta 100 solicitudes/min** durante picos sin afectar la calidad de la respuesta.
- **Consistencia Eventual:** La replicación entre _Recomendaciones-Command_ y _Recomendaciones-Query_ debe actualizarse de forma oportuna, reflejando datos actualizados (por ejemplo, disponibilidad actual del inventario).


## Interpretación de los Resultados
- **Medición del Tiempo de Respuesta:** Se registrará el tiempo total desde que se sube el video hasta que se entrega la recomendación.  
  - *Aprobado:* Tiempo promedio menor a 1 minuto.
  - *Rechazado:* Tiempo promedio mayor a 1 minuto o alta variabilidad.
- **Consistencia Eventual:** Se medirá la latencia entre la publicación del evento "VideoProcesado" y la actualización en _Recomendaciones-Query*.  
  - *Aprobado:* Latencia aceptable (mínima ventana de inconsistencia).
  - *Rechazado:* Retrasos significativos que impidan generar recomendaciones actualizadas.

- **Uso de Recursos y Escalabilidad:** Se analizará el uso de CPU, memoria y la capacidad de escalado automático en GKE para soportar la carga pico.

## Puntos de Sensibilidad
- **Consistencia Eventual:** La latencia entre la publicación del evento y la actualización del modelo de consulta es crítica para garantizar recomendaciones basadas en datos recientes.
- **Carga de Solicitudes:** El sistema debe mantener un rendimiento estable ante picos de 20 a 100 solicitudes/min.
- **Integración con Servicios Externos:** La robustez en la comunicación con la Video Intelligence API y Google Maps API es esencial.


## Tecnologias Usadas
- **Google Kubernetes Engine (GKE):** Despliegue de microservicios desarrollados en Python/Flask.
- **GCP API Gateway:** Centraliza y asegura el tráfico proveniente del frontend.
- **GCP Pub/Sub:** Facilita la comunicación asíncrona entre _Recomendaciones-Command_ y _Recomendaciones-Query_.
- **Cloud Functions:** Implementa el Facade Pattern para integrar la Video Intelligence API.
- **Google Video Intelligence API:** Analiza los videos subidos y extrae metadatos.
- **Cloud Storage:** Almacena temporalmente los videos si exceden los límites para solicitudes sin almacenamiento.
- **PostgreSQL en VPC Separada:** Base de datos para persistir los datos, con esquemas diferenciados por microservicio.
- **k6:** Herramienta para pruebas de carga, simulando 20 a 100 solicitudes por minuto.
- **Google Cloud Monitoring/Logging:** Recolecta métricas y logs para el análisis del rendimiento y consistencia.

## Tácticas y Patrones Utilizados
- **CQRS Pattern:** Separa la lógica de escritura y lectura, mejorando escalabilidad, rendimiento y consistencia eventual.
- **Event-Driven Architecture (EDA):** Permite una comunicación asíncrona y desacoplada mediante Pub/Sub, aumentando la tolerancia a fallos.
- **API Gateway Pattern:** Centraliza el enrutamiento, facilitando la integración.

## Componentes Involucrados en el Experimento

- **Microservicios:**  
  - *Recomendaciones-Command:* Procesa el video y registra la entidad `VideoProcess`.
  - *Recomendaciones-Query:* Actualiza el modelo de consulta (`Recomendacion`) a partir de eventos.
  - *Inventario* que interactúan mediante REST.


## Conectores Involucrados en el Experimento
- **HTTP/REST:**  
  Se utiliza para la comunicación sincrónica entre el Cliente y el API Gateway, y desde el API Gateway hacia los microservicios.
- **GCP Pub/Sub:**  
  Facilita la comunicación asíncrona entre *Recomendaciones-Command* y *Recomendaciones-Query*
- **Cloud Functions:**  
  Actúa como interfaz para integrar la Video Intelligence API y publicar eventos en Pub/Sub.



## Esfuerzos Asociados
- **Configuración del Entorno:**  
  Desplegar el clúster de GKE, configurar el API Gateway, Pub/Sub, Cloud Functions, Cloud Storage y la instancia de PostgreSQL en una VPC separada.
- **Desarrollo e Integración:**  
  Implementar los microservicios en Python/Flask, aplicando CQRS en el módulo de recomendaciones, integrando la fachada con Cloud Functions para la Video Intelligence API.
- **Pruebas y Monitorización:**  
  Desarrollar pruebas de carga con k6, monitorear el desempeño con Google Cloud Monitoring/Logging y analizar las métricas para ajustar la escalabilidad y la replicación.
- **Iteración y Optimización:**  
  Ajustar la configuración y la arquitectura en base a los resultados de las pruebas para cumplir con los requisitos de tiempo de respuesta, consistencia y escalabilidad.


## Estrategia para Lograr la Consistencia Eventual
1. **Publicacion de Eventos con Pub/Sub:**  
   - El microservicio _Recomendaciones-Command_ procesa el video y registra la información en la entidad `VideoProcess`. Luego, publica un evento "VideoProcesado" en Pub/Sub, incluyendo los metadatos relevantes.
   
2. **Suscripcion y Actualizacion en Recomendaciones-Query:**  
   - El microservicio _Recomendaciones-Query_ se suscribe al tópico de Pub/Sub. Al recibir el evento, actualiza su modelo de consulta en la entidad `Recomendacion` con los datos denormalizados y, de forma sincrónica, consulta al microservicio de Inventario para filtrar productos no disponibles.
   
3. **Monitorizacion y Ajustes:**  
   - Se utilizarán herramientas de monitorización (Google Cloud Monitoring/Logging) para medir la latencia entre la publicación y la actualización, ajustando parámetros de escalado y tiempos de espera para garantizar que la replicación se complete en menos de 1 minuto.

## Conclusiones Esperadas
- **Tiempo de Respuesta:** El flujo completo (desde la subida del video hasta la generación de la recomendación) debe completarse en **menos de 1 minuto**.
- **Consistencia Eventual:** La replicación de datos entre _Recomendaciones-Command_ y _Recomendaciones-Query_ debe ser oportuna, garantizando que las recomendaciones se basen en información actualizada.
- **Escalabilidad:** El sistema debe soportar picos de hasta **100 solicitudes por minuto** sin degradar el rendimiento.


---


## Diagramas

### Funcional

![Diagramas de Arquitectura CPP - Componenetes Experimento](https://github.com/user-attachments/assets/3a25edcd-6b07-40fe-b80c-4be844f55734)


### Despliegue

![Diagramas de Arquitectura CPP - Despliegue experimento](https://github.com/user-attachments/assets/22e5ddfb-45b9-4182-a2a0-8adbbb2f4764)

### Concurrencia

![Diagramas de Arquitectura CPP - Patron CQRS y EDA (2)](https://github.com/user-attachments/assets/072982f6-1ebe-4c46-a1f4-ed80f1c46cac)

