# Informe de Avance en la Ejecución de los Experimentos de Arquitectura sobre Validación de ASR

## 1. Avance en la Ejecución de los Experimentos 

Durante la primera semana del experimento se ha avanzado en el desarrollo y despliegue de dos microservicios críticos para la funcionalidad de recomendación: **Recomendations-Command** y **Recomendations-Query**. A continuación se resumen las principales actividades realizadas:

- **Desarrollo de Microservicios:**
  - **Recomendations-Command:**  
    - Se implementó la lógica para recibir un video a través del endpoint `/api/upload`, registrarlo en la base de datos (generando un `job_id`) y publicar un mensaje en Pub/Sub con dicho `job_id`.
    - Se omitió temporalmente la subida a Cloud Storage para simplificar la integración y aislar problemas de conectividad o permisos.
  - **Recomendations-Query:**  
    - Se implementó el endpoint `/api/pubsub_update` para recibir mensajes de Pub/Sub, registrando en la base de datos la recomendación pendiente basada en el `job_id` recibido.
    - Se creó también el endpoint `/api/recommend` para consultar el estado y resultados de la recomendación.

- **Configuración y Despliegue en GCP:**
  - Se configuró y desplegó un clúster de GKE con nodos económicos (tipo e2-standard-2).
  - Se crearon instancias de Cloud SQL y un bucket en Cloud Storage, y se configuró Pub/Sub para la comunicación asíncrona.
  - Se verificó la conectividad y la correcta asignación de variables de entorno (como `DB_URI`, `VIDEO_BUCKET`, `GCP_PROJECT` y `PUBSUB_TOPIC`) en cada microservicio.

- **Pruebas Iniciales:**
  - Se realizaron pruebas unitarias y de integración (usando herramientas como Postman) para validar la generación del `job_id`, la publicación de eventos en Pub/Sub y la actualización en la base de datos.
  - Se verificó la salida a Internet de los Pods y se ajustaron los permisos necesarios para la comunicación con los servicios de Google Cloud.

## 2. Avance del Análisis de Resultados y Justificación de las Decisiones de Diseño Frente a los ASR 

### Análisis de Resultados:

- **Puntos Positivos:**
  - **Separación de Responsabilidades:**  
    La implementación de dos microservicios (Command y Query) para la funcionalidad de recomendación ha permitido enfocar la lógica de escritura y la de lectura de forma independiente, lo cual es consistente con el patrón CQRS.
  - **Integración con GCP:**  
    La integración con servicios nativos de GCP (GKE, Cloud SQL, Pub/Sub) ha facilitado la validación de aspectos críticos de disponibilidad, escalabilidad y rendimiento.
  - **Publicación de Eventos:**  
    La utilización de Pub/Sub para transmitir el `job_id` asegura un desacoplamiento entre la generación y el procesamiento de eventos, permitiendo la replicación eventual sin impactar la transaccionalidad.

- **Áreas a Revisar y Decisiones a Corregir:**
  - **Eliminación de la Funcionalidad de Subida a Cloud Storage:**  
    Dado que inicialmente se detectaron problemas con la subida de archivos (403 Forbidden) debido a conectividad y permisos, se decidió eliminar esa parte para simplificar el flujo. En futuras iteraciones se evaluará la reincorporación de esta funcionalidad una vez se optimicen las configuraciones de red y permisos.
  - **Optimización de la Comunicación y Consistencia Eventual:**  
    Se requiere seguir evaluando la latencia en la replicación asíncrona del `job_id` a través de Pub/Sub y su impacto en la actualización de las vistas en el microservicio Query.


### Justificación de Decisiones de Diseño:

- **Implementación Inicial Limitada a Dos Microservicios:**  
  Al inicio del experimento se optó por implementar únicamente los microservicios de Recomendations (Command y Query) para concentrarse en validar los ASR críticos de disponibilidad, escalabilidad y consistencia eventual. Esto permite reducir la complejidad y enfocar recursos en la validación de la comunicación asíncrona mediante Pub/Sub.
  
- **Uso de Patrones CQRS y EDA:**  
  La separación entre Command y Query facilita la optimización de cada flujo (escritura y lectura) y permite que la replicación eventual se realice sin afectar la performance de la operación transaccional. Además, el uso de Pub/Sub ayuda a desacoplar los procesos y a mejorar la tolerancia a fallos.

- **Despliegue en GCP con Servicios Nativos:**  
  La elección de GKE, Cloud SQL y Pub/Sub garantiza una alta disponibilidad y escalabilidad, permitiendo validar en un entorno real las decisiones de diseño adoptadas y asegurando que el sistema pueda crecer en complejidad conforme se añadan más microservicios.

## Conclusiones y Próximos Pasos

- **Conclusiones:**
  - Durante esta primera semana se ha logrado implementar y desplegar con éxito dos microservicios críticos de recomendación, validando los aspectos fundamentales de la arquitectura basados en CQRS y EDA.
  - Se han identificado áreas de mejora, en especial en la gestión de permisos y en la futura reincorporación de la funcionalidad de subida a Cloud Storage.
  - La integración con los servicios de GCP ha permitido obtener un ambiente de prueba real, lo que refuerza la viabilidad del diseño propuesto.

- **Próximos Pasos:**
  - **Pruebas de Carga y Rendimiento:**  
    Empezar a usar herramientas como K6 para medir la respuesta del sistema bajo alta demanda y validar la escalabilidad y latencia.
  - **Optimización de Configuración de Red y Permisos:**  
    Revisión y ajuste de reglas de firewall,
  - **Revisión de la Funcionalidad de Subida a Cloud Storage:**  
    Una vez estabilizados los otros aspectos, se revisará si se reincorpora la subida al bucket, optimizando la configuración de permisos y la gestión de metadata.


