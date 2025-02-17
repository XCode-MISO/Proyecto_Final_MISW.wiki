# Título del experimento

Escalabilidad del Sistema en la Generación de recomendaciones para la distribución de productos en tiendas al subir videos

# [Historia de Arquitectura Asociada](https://miso-xcode-proyecto-final.atlassian.net/browse/MISOXCODE-132)

## Propósito del experimento
 Evaluar la escalabilidad del microservicio de subida de videos, incluyendo la generación de recomendaciones dummy, el almacenamiento de la información en una base de datos y la implementación del patrón CQRS, con alta demanda, asegurando que el sistema pueda manejar la carga de usuarios esperada

## Resultados esperados

* Obtener información sobre la capacidad del sistema para manejar la carga de usuarios, incluyendo la generación de recomendaciones dummy, el almacenamiento en base de datos, la implementación del patrón CQRS y el almacenamiento y procesamiento del video.
* Identificar posibles cuellos de botella y áreas de mejora.
* Determinar si el sistema cumple con la hipotesis.

## Recursos requeridos

* GKE: Plataforma de orquestación de contenedores  
* Flask: Framework web para desarrollo  
* K6: Herramienta para simular la carga de usuarios  
* Google Cloud Monitoring: Para recopilar métricas de rendimiento  
* Almacenamiento de objetos: Google Cloud Storage.  
* Base de datos: Google Cloud SQL  
* Balanceador de carga: Para distribuir el tráfico entre las instancias del microservicio.  
* CQRS: Patrón de diseño para separar la lectura de escritura de los videos y recomendaciones 
* Google Cloud Pub/Sub: Para la comunicación asíncrona entre el microservicio de videos, el worker y el microservicio de inventario.

## Elementos de arquitectura involucrados

* Microservicio de subida de videos con funcionalidad de recomendación dummy.
* GKE: Plataforma de despliegue.
* JMeter: Herramienta para simular la carga de usuarios.
* Balanceador de carga: Para distribuir el tráfico.
* Almacenamiento de objetos: Para almacenar los videos.
* Base de datos: Para almacenar metadatos de los videos y las recomendaciones.
* CQRS: Implementado dentro del microservicio.
* Google Cloud Pub/Sub: Para la comunicación asíncrona.

## Esfuerzo estimado:

Tiempo: 2 semanas
Horas hombre: 40 horas 

# Hipótesis de diseño

El sistema puede manejar la carga de 20 solicitudes por minuto de forma sostenida y hasta 100 solicitudes por minuto en periodos de una hora, incluyendo la generación de recomendaciones dummy con consulta asíncrona al inventario, el procesamiento asíncrono de videos, el almacenamiento en base de datos y la implementación del patrón CQRS, cumpliendo con los criterios de aceptación de un tiempo de respuesta menor a un minuto para la subida del video.


## Punto de sensibilidad
 
La capacidad del sistema para:

* Manejar la carga de usuarios subiendo videos.  
* Generando recomendaciones dummy.
* Escribiendo en la base de datos.  
* Procesando videos.

El tiempo de respuesta del sistema para la subida y procesamiento de videos, la generación de recomendaciones y la escritura en la base de datos.  
El uso de recursos del microservicio y la base de datos

## Nivel de incertidumbre

Moderado. Se desconoce la capacidad real del sistema para manejar la carga de usuarios esperada, incluyendo la generación de recomendaciones dummy, el almacenamiento en base de datos, el procesamiento de videos y la implementación del patrón CQRS.

# Arquitectura de microservicios

Permite la escalabilidad independiente del microservicio de subida de videos

## Tácticas de Arquitectura asociadas al experimento

* Despliegue en la nube (GKE): Permite el escalado horizontal del microservicio.  
* Monitoreo: Para recopilar métricas de rendimiento y detectar posibles problemas.  
* Balanceo de carga: Para distribuir el tráfico y asegurar la disponibilidad.  
* CQRS: Para separar la lógica de lectura y escritura, mejorando la escalabilidad y el rendimiento.  
* Paralelización: Se aplica la paralelización del procesamiento de videos para poder soportar una mayor carga de videos. Al finalizar el procesamiento se hace la consulta de la recomendación de un video.  
* Escalamiento Horizontal: Se mantienen varias copias del microservicio de procesamiento de videos que escalan de manera automática mediante la configuración del deployment de Kubernetes.
* Procesamiento asíncrono: Para mejorar la escalabilidad y la experiencia del usuario.
* Comunicación asíncrona: Para desacoplar los microservicios y mejorar la escalabilidad.



## Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito | Tecnología |
| --- | --- | ---|
| Subida de Videos | Se espera que la carga de videos de distribuya entre varias instancias de video y el así se paralelice su procesamiento. El microservicio con autoescalamiento deberá soportar hasta 100 videos por minuto durante 1 hora. 1.6 videos por segundo. | Flask, GKE. |
| Worker de procesamiento | Se espera que el microserivcio sea capaz de procesar videos y generar recomendacion en base al video y la consulta de productos. El microservicio con autoescalamiento deberá soportar hasta 100 videos por minuto durante 1 hora. 1.6 videos por segundo. | Flask, GKE. |
| Consulta de Productos | Se espera que haya un microservicio para hacer Consultas, siguiento el patrón CQRS, que permita hacer consultas al servicio de recomendación de videos. Las consultas serán de los productos recomendados | Flask, GKE | 

## Listado de conectores involucrados en el experimento

| Conector | Comportamiento | Tecnología |
| ---- | ---- | ---- |
| Procesar video | El conector de procesar video debe ser capaz de mantener la conexión abierta mientras se hace el procesamiento del video | Flask |
| Buscar Productos Disponibles | El conector de buscar productos disponibles debe poder hacer consultas según las sugerencias obtenidas por el módulo de procesamiento de video | Flask |

## Tecnología asociada con el experimento:

* Lenguaje de programación: Python
* Plataforma de despliegue: GKE
* Herramientas de simulación: K6s
* Sistema de monitoreo: Google Cloud Monitoring
* Almacenamiento de objetos: Google Cloud Storage
* Base de datos: Google Cloud SQL y PostgreSQL
* Balanceador de carga: Balanceador de carga de GKE
* Cloud Pub/Sub

## Distribución de actividades por integrante

* **Esneider Restrepo**: Desarrollar el microservicio de subida de videos con Flask, incluyendo la funcionalidad de enviar mensajes a la cola de mensajes para el procesamiento asíncrono. Desplegar el microservicio en GKE, configurar el balanceador de carga, configurar Google Cloud Monitoring y configurar la base de datos para videos y recomendaciones
* **Andres Losada**: Desarrollar el microservicio de inventario con Flask. Desplegar el microservicio en GKE y configurar la base de datos para inventario.
* **Esneider Restrepo**: Desarrollar el microservicio worker con Flask, incluyendo la funcionalidad de recomendación dummy con consulta asíncrona al microservicio de inventario, y la actualización de la información del video en la base de datos. Desplegar el microservicio worker en GKE.
* **Andres Losada**: Configurar K6 para simular la carga de usuarios. Ejecutar el experimento y recopilar las métricas de rendimiento, incluyendo las métricas de las bases de datos. Analizar los resultados y documentar las conclusiones

## Diagramas

### Funcional

![image](https://github.com/user-attachments/assets/578cc0f2-7a1c-498c-8d46-762dc80beed9)

### Despliegue

![image](https://github.com/user-attachments/assets/9b076ca6-d5bb-40a5-ab7d-933c434d5f09)

### Concurrencia
![Diagrama de concurrencia](https://github.com/user-attachments/assets/4a4029cc-277b-4bb1-8a0e-b516358ef978)


### Información
![Diagrama de informacion](https://github.com/user-attachments/assets/14cf28ba-e470-4e7d-9aca-7d2c8f0cc822)


