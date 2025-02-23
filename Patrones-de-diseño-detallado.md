# Patrones de Diseño Utilizados

Se han adoptado los siguientes patrones de diseño para abordar los requerimientos críticos del sistema (ASRs) en términos de seguridad, rendimiento, escalabilidad, mantenibilidad y disponibilidad. A continuación, se detalla cada patrón, los escenarios de calidad asociados y la justificación de su selección.

---

## 1. API Gateway Pattern

**Descripción:**  
El API Gateway centraliza la entrada de todas las solicitudes provenientes del frontend. Se encarga de:
- Validar tokens de autenticación mediante Cloud Identity/IAP.
- Aplicar políticas de seguridad, como rate limiting y terminación TLS.
- Enrutar las solicitudes a los microservicios correspondientes.

**Componentes Involucrados:**  
- **GCP API Gateway** 
- **GCP Identity Provider** (Cloud Identity/IAP)
- **Frontend (Aplicación Web/Móvil)**
- **Microservicios de Dominio**

**Escenarios de Calidad Asociados (ASRs):**  
- **EC017, EC018, EC019:** Seguridad (detección y bloqueo de accesos no autorizados).
- **EC002:** Integración sin pérdida de datos.
- **EC009, EC011, EC012:** Rendimiento y disponibilidad en la comunicación entre frontend y backend.

**Justificación:**  
El uso del API Gateway permite centralizar la autenticación y el enrutamiento, lo que garantiza que solo las solicitudes autenticadas sean procesadas por el backend. Esto simplifica la implementación de políticas de seguridad y monitorización, facilitando la escalabilidad y manteniendo una baja latencia en la interacción con el sistema. Además, al descargar la responsabilidad de la validación y encriptación (terminación TLS) del resto de los microservicios, se optimiza el rendimiento global del sistema.

**Diagrama de secuencia que explica el uso del patrón**  

![Diagramas de Arquitectura CPP - Patron API Gateway (1)](https://github.com/user-attachments/assets/65b73f44-444b-437e-abf3-07caee94092b)


---

## 2. CQRS Pattern (Command/Query Responsibility Segregation)

**Descripción:**  
El patrón CQRS separa el modelo de escritura (commands) del modelo de lectura (queries) en módulos distintos. Esto permite optimizar cada camino según sus necesidades:
- **Recomendaciones-Command:** Se encarga de procesar operaciones intensivas como el procesamiento de video y generación de metadatos.
- **Recomendaciones-Query:** Se enfoca en responder rápidamente a las consultas, utilizando un modelo de datos denormalizado.

**Componentes Involucrados:**  
- **Recomendaciones-Command Microservicio** (maneja la entidad *VideoProcess*)
- **Recomendaciones-Query Microservicio** (maneja la entidad *Recomendacion*)
- **GCP Pub/Sub:** Para la replicación asíncrona de eventos como "VideoProcesado".

**Escenarios de Calidad Asociados (ASRs):**  
- **EC010, EC024:** Escalabilidad en la gestión de cargas y picos de demanda.
- **EC011, EC012:** Rendimiento en consultas (respuesta rápida a la UI).
- **EC004, EC022:** Mantenibilidad en la actualización y mejora de algoritmos de procesamiento.

**Justificación Detallada:**  
Al separar la lógica de escritura de la de lectura, CQRS permite que cada parte se escale de forma independiente. Esto es especialmente útil para el módulo de recomendaciones, donde el procesamiento intensivo del video (en el lado Command) no afecta la capacidad de respuesta en las consultas (lado Query). Además, la replicación de eventos mediante Pub/Sub asegura que el modelo de consulta se actualice de manera asíncrona, permitiendo alcanzar consistencia eventual sin sacrificar la velocidad de respuesta.

---

## 3. Event-Driven Architecture

**Descripción:**  
Este patrón utiliza un bus de eventos para desacoplar la comunicación entre microservicios. Los eventos se publican y consumen de manera asíncrona, permitiendo que cada componente reaccione a los cambios sin depender de una llamada directa.

**Componentes Involucrados:**  
- **GCP Pub/Sub:** Canaliza eventos como "CompraRealizada", "PedidoCreado", "VideoProcesado", etc.

**Escenarios de Calidad Asociados (ASRs):**  
- **EC002:** Integración sin pérdida de datos.
- **EC010, EC024:** Manejo de cargas pico y escalabilidad.
- **EC013:** Tolerancia a fallos y resiliencia.

**Justificación:**  
La arquitectura basada en eventos permite que los microservicios se comuniquen de forma desacoplada. Esto mejora la resiliencia del sistema, ya que un fallo en un componente no bloquea el procesamiento global, y permite escalar cada servicio de forma independiente. Además, la replicación de eventos facilita la actualización de modelos de consulta en el contexto de CQRS, asegurando que los datos se propaguen sin afectar la respuesta en tiempo real.


**Vista de concurrencia través de un diagrama de secuencia que explica el uso del patrón CQRS y EDA**  

![Diagramas de Arquitectura CPP - Patron CQRS y EDA (2)](https://github.com/user-attachments/assets/c8556bbe-e903-49b7-b988-6731e309d2fc)


---

## 4. Facade Pattern

**Descripción:**  
El Facade Pattern proporciona una interfaz simplificada para interactuar con servicios externos complejos. En nuestro sistema, se utiliza para integrar la Video Intelligence API a través de Cloud Functions, ocultando la complejidad de la comunicación y el manejo de errores.

**Componentes Involucrados:**  
- **Cloud Functions:** Actúa como fachada para la integración con la Video Intelligence API.
- **Google Video Intelligence API:** Servicio externo que analiza el video.
- **GCP Pub/Sub:** Se utiliza para publicar el evento "VideoProcesado" en lugar de devolver la respuesta directamente.

**Escenarios de Calidad Asociados (ASRs):**  
- **EC008, EC015:** Rendimiento y latencia en la integración con servicios externos.
- **EC004, EC022:** Mantenibilidad en la lógica de integración.

**Justificación:**  
El uso del Facade Pattern simplifica la interacción con la Video Intelligence API, encapsulando toda la lógica compleja (incluyendo manejo de errores y transformacion de datos) en una Cloud Function. Esto permite que el microservicio de Recomendaciones-Command se centre en su logica de negocio y delegue la integracion a un componente especializado. Además, la Cloud Function publica un evento en Pub/Sub, lo que desacopla el procesamiento y mejora la escalabilidad del sistema.

**Diagrama de componentes que explica es uso del patron facade**  


![Diagramas de Arquitectura CPP - Patron Facade](https://github.com/user-attachments/assets/90ec5a8d-21d0-47ef-a2df-52fbea4cb7e8)

---

## 5. Circuit Breaker Pattern

**Descripción:**  
El Circuit Breaker Pattern monitorea las llamadas a servicios externos o a otros microservicios, y, en caso de que se detecten fallos o tiempos de respuesta excesivos, abre el circuito para evitar reintentos continuos. Esto protege al sistema de fallos en cascada y mejora la disponibilidad.

**Componentes Involucrados:**  
- **Librerias de resiliencia (pybreaker en Python):** Implementan la logica de Circuit Breaker en los microservicios críticos.
- **Microservicios Críticos:** Por ejemplo, el microservicio de Logistica (para llamadas a Google Maps API) y, opcionalmente, el microservicio de Recomendaciones-Command.

**Escenarios de Calidad Asociados (ASRs):**  
- **EC023:** Disponibilidad y resiliencia frente a fallos.
- **EC017, EC018, EC019:** Seguridad y respuesta ante fallos.
- **EC010, EC024:** Escalabilidad y manejo de picos de carga.

**Justificación:**  
La implementación del Circuit Breaker Pattern permite detectar rápidamente fallos en la comunicación (por ejemplo, con Google Maps API) y redirigir las solicitudes a instancias alternativas o activar mecanismos de fallback. Esto evita que fallos temporales se conviertan en errores críticos que afecten a todo el sistema. Al integrarse en los microservicios (por ejemplo, usando la librería pybreaker en Python), se garantiza que, en caso de error, el sistema degrade su servicio de forma controlada, manteniendo la disponibilidad y reduciendo la latencia.


**Vista de concurrencia través de un diagrama de secuencia que explica el uso del patrón Circuit Breaker**  


![Diagramas de Arquitectura CPP - Patron circuit breaker](https://github.com/user-attachments/assets/ed0f5342-0952-4f87-a149-3468ae8e52aa)

---

# Resumen

La combinación de estos patrones de diseño permite que se cumpla con los ASRs del proyecto:

- **Seguridad e Integracion:** El API Gateway centraliza la validación y el acceso, protegiendo el sistema contra accesos no autorizados.
- **Rendimiento y Escalabilidad:** CQRS y Event-Driven Architecture permiten manejar cargas pico y responder rapidamente a las solicitudes.
- **Mantenibilidad:** El Facade Patterns facilitan la integracion con servicios externos.
- **Disponibilidad y Resiliencia:** El Circuit Breaker Pattern garantiza que el sistema se mantenga operativo ante fallos y evita que errores se propaguen.

Cada patrón ha sido seleccionado en función de su capacidad para mejorar aspectos críticos del sistema, y su implementación permite que la aplicación sea robusta, escalable y segura, alineado con los requerimientos y escenarios de calidad definidos.

