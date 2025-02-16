## Descripción del Experimento
**Propósito:**
* Validar que los componentes dispuestos en la arquitectura propuesta nos ayude a cumplir con los requisitos de calidad necesarios para la implementación de la solución

**Respuesta:**
* Procesar 20 videos y dar las recomendaciones para ellos por minuto.
* Procesar hasta 100 videos y dar las recomendaciones para ellos por minuto. Esto puede durar hasta 1 hora. (100/min ~ 1 hora)

**Tecnologías:**
* Google Kubernetes Engine (GKE)
* API Gateway
* Postgresql
* Python - Flask
* JMeter

**Interpretación de Resultado:**
* Se realizarán pruebas de carga con JMeter, procesando primero los 100 pedidos y posteriormente los 400 pedidos, para cada caso se anotarán los resultados y se relizarán los ajustes necesarios

**Esfuerzo Asociado:**
|Tarea                                         | Horas |
|----------------------------------------------|-------|
| Elaboración de diagramas                     | 6     |
| Preparación del entorno de prueba            | 4     |
| Construcción de los componentes asociados    | 20    |
| Ejecución del experimento                    | 4     |
| Ejecución de Pruebas                         | 2     |
| Ajustes e imprevistos                        | 6     |
| Interpretación de Resultados                 | 4     |
| Documentación                                | 6     |
| **Total**                                    | **52**|


## Diagramas
### Vista Funcional
![vista_funcional](https://github.com/user-attachments/assets/01864fd3-6f0c-4924-8072-72f7366ed3e1)

### Vista de Despliegue
![vista_despliegue](https://github.com/user-attachments/assets/8d145f29-9c6a-4c9c-992d-7a4ea4d96e37)

### Vista de Información
![vista_informacion](https://github.com/user-attachments/assets/e7e5aae8-a086-42bc-b381-e45cf33af971)

### Vista de Concurrencia
![vista_concurrencia](https://github.com/user-attachments/assets/ab02c630-d800-4a6c-85eb-b81c613be963)

## Patrones de Diseño Utilizados y su Justificación
A continuación, se describen los patrones de diseño aplicados en la arquitectura del sistema, junto con su justificación en relación con los Atributos de Calidad del Sistema (ASRs). 

### 1. Microservicios 
**Patrón:**
* Arquitectura basada en microservicios.

**Justificación:**
* Separa los módulos de Compras, Ventas e Inventarios, permitiendo integración en tiempo real (EC02). 
* Permite escalabilidad independiente de servicios como procesamiento de pedidos y optimización de compras (EC10, EC03). 
* Facilita la modificación de reglas tributarias y algoritmos de optimización sin afectar el sistema (EC04, EC05). 

### 2. Event-Driven Architecture (EDA) con Pub-Sub
**Patrón:**
* Arquitectura dirigida por eventos (Event-Driven Architecture, EDA).

**Justificación:**
* Garantiza sincronización en tiempo real de módulos de ventas, compras e inventarios mediante eventos (EC02, EC07). 
* Habilita procesamiento de eventos concurrentes para alta demanda de pedidos (EC10). 
* Facilita la generación y notificaciones automáticas de pedidos y tiempos de entrega (EC08). 

### 3. CQRS (Command Query Responsibility Segregation) 
**Patrón:**
* Separación entre operaciones de lectura y escritura.

**Justificación:**
* Acelera consultas de información en tiempo real, como la disponibilidad de inventarios y estados de pedidos (EC07, EC12). 
* Permite escritura asincrónica sin afectar el rendimiento de lectura, mejorando la experiencia del usuario. 
 

### 4. API Gateway 
**Patrón:**
* API Gateway para gestionar solicitudes y autenticación.

**Justificación:**
* Centraliza el acceso a microservicios y asegura comunicación segura (EC17). 
* Maneja balanceo de carga y caching para mejorar tiempos de respuesta en consultas de usuarios (EC09, EC12). 

### 5. Circuit Breaker (Resilience4j) 
**Patrón:**
* Prevención de fallos en cascada mediante interrupción de servicios inestables.

**Justificación:**
* Asegura disponibilidad 24/7 del sistema, protegiéndolo de sobrecargas (EC09). 
* Permite recuperación rápida ante fallos de servicios críticos como procesamiento de pagos y consultas de stock. 

### 6. Load Balancing y Autoescalado 
**Patrón:**
* Balanceo de carga y escalado automático (Kubernetes + HPA).

**Justificación:**
* Permite escalar servicios en momentos de alta demanda (EC10). 
* Mejora la disponibilidad y distribución de carga en servidores de base de datos y API. 

## Relación con los ASRs 
| ASR  | Requerimiento                        | Patrón de Diseño Relacionado       | Justificación                                         |
|------|--------------------------------------|------------------------------------|-----------------------------------------------------|
| EC01 | Carga masiva de productos            | CQRS, Event-Driven                | Mejora la eficiencia de carga con procesamiento asíncrono. |

## Conclusión 
El diseño basado en microservicios con patrones como Event-Driven Architecture, CQRS, API Gateway y Load Balancing permite un sistema altamente escalable, disponible y optimizado. Se logra una arquitectura flexible que satisface los requerimientos de integración, procesamiento en alta demanda y seguridad del sistema. 

Este diseño garantiza el cumplimiento de los ASRs del proyecto, asegurando eficiencia, escalabilidad y disponibilidad en operaciones críticas. 