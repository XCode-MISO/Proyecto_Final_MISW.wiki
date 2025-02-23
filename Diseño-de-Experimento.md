# [Historia de Arquitectura Asociada](https://miso-xcode-proyecto-final.atlassian.net/browse/MISOXCODE-132)


# Diseño del Experimento - Módulo de Recomendaciones

---

## Título del Experimento
**Evaluación de Consistencia Eventual y Escalabilidad en el Módulo de Recomendaciones (CQRS y EDA)**

---

## Propósito del Experimento
Validar que el flujo completo, desde que se confirma la subida del video (cuando el microservicio de *Recomendaciones-Command* sube el video a Cloud Storage y retorna el `jobID`) hasta que se genera la recomendación, se ejecute en **menos de 1 minuto**. Se busca experimentar con la replicación asíncrona (consistencia eventual) entre *Recomendaciones-Command* y *Recomendaciones-Query* y demostrar que el sistema puede soportar cargas de 20 a 100 solicitudes por minuto.

---

## Resultados Esperados
- **Tiempo de Respuesta:** Flujo completo (desde que se recibe el `jobID`) en menos de 1 minuto.
- **Capacidad de Carga:** Soporte para 20 solicitudes/min en condiciones normales y hasta 100 solicitudes/min en picos.
- **Consistencia Eventual:** Replicación oportuna entre *Recomendaciones-Command* y *Recomendaciones-Query* (latencia baja).
- **Duración de Video:**   Se debería obtener un valor en el cual podamos definir un limite de tamaño o duración de los videos para que podamos cumplir con los tiempos y evitar saturació del sistema

---

## Recursos Requeridos
- **Software:** Python, Flask, k6, herramientas de monitorización (Google Cloud Monitoring/Logging).
- **Hardware/Infraestructura:** Google Kubernetes Engine (GKE), Cloud Storage, PostgreSQL en VPC separada.
- **Librerías/Frameworks:** Flask, librerías para integración con Google Video Intelligence API.
- **Plataforma de despliegue:** GKE, GCP API Gateway, GCP Pub/Sub, Cloud Functions.

---

## Elementos de Arquitectura Involucrados

| ASR Asociado           | Elementos de Arquitectura                        | Vista/Modelo                  | Puntos de Sensibilidad                        |
|------------------------|--------------------------------------------------|-------------------------------|-----------------------------------------------|
| EC024           | Recomendaciones-Command, Recomendaciones-Query, Pub/Sub | COncurrencia CQRS y EDA             | Replicación asíncrona  |

---

## Hipótesis de Diseño
La separación de responsabilidades entre *Recomendaciones-Command* y *Recomendaciones-Query* (usando CQRS y EDA) permitirá lograr consistencia eventual y escalar el sistema para procesar entre 20 y 100 solicitudes por minuto, completando el flujo de recomendación en **menos de 1 minuto**.  
*Nota:* El tiempo se cuenta a partir de que el video se sube a Cloud Storage y se retorna el `jobID`. La restricción de tamaño/duración (máximo 100 MB o 1 min) se aplica para evitar saturación.

---

## Nivel de Incertidumbre
- **Moderado-Alto:**  
  La incertidumbre radica en la latencia en la replicación asíncrona y la variabilidad en el procesamiento de videos (especialmente bajo cargas concurrentes), así como la capacidad de mantener la ventana de 1 minuto para la generación de recomendaciones.

---

## Estilos de Arquitectura Asociados
**Arquitectura de Microservicios:**  
Cada microservicio opera de manera independiente, permitiendo actualizaciones y escalabilidad sin afectar a otros componentes.

**Análisis (ASRs):**
- **Favorece:**  
  - *Mantenibilidad y Evolución:* Actualización independiente de microservicios (CQRS, Facade).  
  - *Escalabilidad:* Posibilidad de escalar cada servicio según la demanda (EDA, API Gateway).  
- **Desfavorece:**  
  - *Latencia:* Comunicación entre servicios puede aumentar la latencia.  
  - *Consistencia:* La replicación asíncrona introduce desafíos para mantener la consistencia inmediata.

---

## Tácticas de Arquitectura Asociadas al Experimento

| Táctica                     | Descripción                                                                                                                                  |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **CQRS Pattern**                 |Separa la lógica de escritura y lectura, mejorando la escalabilidad, el rendimiento y la consistencia eventual.                                  |
| **Event-Driven Architecture (EDA)**      | Permite una comunicación asíncrona y desacoplada mediante Pub/Sub, aumentando la tolerancia a fallos.                      |
| **Facade Pattern** | Simplifica la integración con la Video Intelligence API a través de Cloud Functions, encapsulando la complejidad. |


---

## Listado de Componentes Involucrados

| Microservicio                | Propósito y Comportamiento Esperado                                                               | Tecnología Asociada        |
|------------------------------|---------------------------------------------------------------------------------------------------|----------------------------|
| **Recomendaciones-Command**  | Recibe el video, lo sube a Cloud Storage y retorna el `jobID` para iniciar el conteo crítico.       | Python/Flask    |
| **Recomendaciones-Query**    | Se suscribe a Pub/Sub, actualiza su modelo de consulta con la información procesada y consulta Inventario. | Python/Flask               |
| **Inventario**               | Proporciona datos en tiempo real para filtrar productos disponibles.                              | Python/Flask, PostgreSQL   |
| **API Gateway**              | Centraliza el enrutamiento y la seguridad de las solicitudes desde el frontend.                   | GCP API Gateway            |
| **Cloud Functions**          | Actúa como fachada para integrar la Video Intelligence API y publicar eventos en Pub/Sub.         | Cloud Functions, Python    |
| **Cloud Storage**            | Almacena temporalmente los videos para su procesamiento asíncrono.                                | Cloud Storage              |

---

## Listado de Conectores Involucrados

| Conector                  | Comportamiento Deseado                                             | Tecnología Asociada             |
|---------------------------|--------------------------------------------------------------------|---------------------------------|
| **HTTP/REST**             | Comunicación sincrónica entre Frontend, API Gateway y microservicios. | GCP API Gateway, Python/Flask   |
| **GCP Pub/Sub**           | Comunicación asíncrona para la publicación y suscripción de eventos.  | GCP Pub/Sub                     |
| **Cloud Functions**       | Actúa como interfaz (facade) entre el microservicio y la Video Intelligence API. | Cloud Functions, Python         |
| **Conexiones de Base de Datos** | Comunicación segura entre GKE y PostgreSQL en VPC separada.             | VPC Peering, Private Service Connect |

---

## Tecnología Asociada con el Experimento
- **Lenguaje de Programación:** Python  
- **Framework de Desarrollo:** Flask  
- **Plataforma de Despliegue:** Google Kubernetes Engine (GKE)  
- **Base de Datos:** PostgreSQL en VPC separada  
- **Pruebas de Carga:** k6  
- **Monitorización y Logging:** Google Cloud Monitoring/Logging  
- **Librerías y Herramientas:** Flask Google Cloud SDK

---

## Distribución de Actividades (Esfuerzo Asociado)



| Actividad                                | Descripción                                                                                                                    | Esfuerzo Estimado (Horas Hombre) |
|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| **Configuración del Entorno**            | Despliegue del clúster de GKE, configuración de API Gateway, Pub/Sub, Cloud Functions, Cloud Storage y PostgreSQL en VPC separada. | 20                               |
| **Desarrollo de Microservicios (Backend)** | Implementación de microservicios en Python/Flask, *Recomendaciones-Command*, *Recomendaciones-Query* y *Inventarios* aplicando CQRS. | 40                               |
| **Integración de Servicios Externos**      | Desarrollo de la integración con la Video Intelligence API mediante Cloud Functions (Facade Pattern) y publicación de eventos en Pub/Sub. | 30                               |                           |
| **Pruebas de Carga y Monitorización**      | Desarrollo y ejecución de scripts de carga con k6 y configuración de Google Cloud Monitoring/Logging para análisis de métricas.   | 20                               |
| **Iteración, Optimización y Documentación** | Ajustes en la configuración, análisis de resultados y documentación final del experimento.                                      | 20                               |
| **Total Aproximado**                       |                                                                                                                                | **130 Horas Hombre**             |
         


---

## Estrategia para Lograr la Consistencia Eventual
1. **Subida de Video y Retorno de `jobID`:**  
   - El microservicio *Recomendaciones-Command* recibe el video, lo sube a Cloud Storage y retorna inmediatamente el `jobID` al frontend. A partir de ese momento se inicia el tiempo crítico (1 minuto).
2. **Procesamiento Asíncrono con Cloud Functions:**  
   - Cloud Storage dispara una Cloud Function al detectar un nuevo video. Esta función invoca la Video Intelligence API de forma asíncrona y, una vez obtenidos los metadatos, publica el evento "VideoProcesado" en Pub/Sub.
3. **Actualización en Recomendaciones-Query:**  
   - *Recomendaciones-Query* se suscribe al tópico de Pub/Sub y, al recibir el evento, actualiza su modelo de consulta en la entidad `Recomendacion` con los datos denormalizados. Además, consulta al microservicio de Inventario para filtrar productos no disponibles.
4. **Polling y Respuesta Final:**  
   - El cliente (o k6) realiza polling a *Recomendaciones-Query* utilizando el `jobID` hasta que la recomendación esté lista. Luego, se obtiene y se muestra la recomendación final.


---

## Diagramas

### Funcional

![Diagramas de Arquitectura CPP - Componenetes Experimento](https://github.com/user-attachments/assets/3a25edcd-6b07-40fe-b80c-4be844f55734)


### Despliegue

![Diagramas de Arquitectura CPP - Despliegue experimento](https://github.com/user-attachments/assets/22e5ddfb-45b9-4182-a2a0-8adbbb2f4764)

### Información


![Diagramas de Arquitectura CPP - Informacion experimento](https://github.com/user-attachments/assets/e7239559-de9a-492e-b89c-a83f3aec1f00)

### Concurrencia

![Diagramas de Arquitectura CPP - Concurrencia experimento](https://github.com/user-attachments/assets/d490947e-e70a-40c4-a175-1996d88df905)

---

## Script de k6
Con el siguiente script de k6, se simula el flujo completo, midiendo el tiempo desde que se recibe el `jobID` hasta la obtención de la recomendación final:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend } from 'k6/metrics';

let processingTime = new Trend('processing_time');

export let options = {
  vus: 50,        // Número de usuarios virtuales concurrentes
  duration: '10m' // Duración total de la prueba
};

export default function () {
  // Paso 1: Subida del video
  let uploadRes = http.post('https://recomendaciones-cmd/upload', { /* datos del video */ });
  check(uploadRes, {
    'upload success': (r) => r.status === 200 && r.json('jobId') !== undefined,
  });
  
  let jobId = uploadRes.json('jobId');
  
  // Se inicia el tiempo crítico a partir de que se recibe el jobID
  let startTime = new Date().getTime();
  
  // Paso 2: Polling del estado del procesamiento
  let processed = false;
  while (!processed) {
    let statusRes = http.get(`https://api.example.com/status/${jobId}`);
    if (statusRes.status === 200 && statusRes.json('state') === 'processed') {
      processed = true;
    } else {
      sleep(1);
    }
  }
  
  let endTime = new Date().getTime();
  let totalProcessingTime = (endTime - startTime) / 1000; // en segundos
  processingTime.add(totalProcessingTime);
  
  // Paso 3: Obtener la recomendación final
  let recoRes = http.get(`https://api.example.com/recommendation/${jobId}`);
  check(recoRes, { 'reco received': (r) => r.status === 200 });
  
  sleep(1);
}





