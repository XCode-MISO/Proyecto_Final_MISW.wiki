# Restricciones de Tecnología
## Formato

## Restricción 1

| Item | |
| ---- | ---- |
| Descripción de la restricción | El desarrollo de la aplicación Web se hará en Angular. |
| Justificación para la restricción | El desarrollo se hará en Angular debido a las habilidades y la experiencia de los 4 desarrolladores que harán parte del proyecto. |
| Cómo considera que puede afectar la arquitectura del sistema | El uso de Angular facilita la implementación de Web Apps que siguen principios SOLID y se integran de manera eficiente con APIs RESTf/gRPC/graphQL. |

## Restricción 2

| Item | |
| ---- | ---- |
| Descripción de la restricción | El desarrollo de la aplicación móvil se hará en Kotlin con Jetpack Compose y debe soportar api 24 (Nougat). |
| Justificación para la restricción | El desarrollo se hará en Kotlin debido a las habilidades y la experiencia de los 4 desarrolladores que harán parte del proyecto. Además, los dispositivos Android son los más usados en la región latinoamericana y especialmente en las zonas remotas a donde se busca entrar en el mercado. Además, la versión 24 es soportada por el [97.4](https://composables.com/android-distribution-chart) de los usuarios, facilitando la integración con vendedores, distribuidores y mercados. |
| Cómo considera que puede afectar la arquitectura del sistema | El uso de Jetpack Compose facilita la organización y el desarrollo de aplicaciones móviles que sirvan online y offline, y soporta métodos asíncronos. Estas dos funcionalidades permiten integrar la aplicación móvil fácilmente con cualquier estrategia asíncrona que sea diseñada en la arquitectura. |

## Restricción 3

| Item | |
| ---- | ---- |
| Descripción de la restricción | PostgreSQL será el motor de bases de datos utilizado |
| Justificación para la restricción | Es robusto y favorecido por el equipo de desarrollo. |
| Cómo considera que puede afectar la arquitectura del sistema | Hay que tener en cuenta el motor y sus costos para determinar cual es la mejor manera de implementarlo. |

## Restricción 4

| Item | |
| ---- | ---- |
| Descripción de la restricción | GCP (Google Cloud Platform) |
| Justificación para la restricción | Es favorecido por el equipo de desarrollo y tiene un plan gratuito ámplio. |
| Cómo considera que puede afectar la arquitectura del sistema | Estamos ligados a una sola plataforma y se tiene que pensar la arquitectura de solución con las herramientas que esta misma provee. |