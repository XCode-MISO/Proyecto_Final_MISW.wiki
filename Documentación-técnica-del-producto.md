# Documentación técnica del producto

## Backend
El backend está compuesto por 7 microservicios (que funcionan en pods de un cluster de
kubernetes), 1 api-gateway (que protege la comunicación con los servicios que están en kubernetes), 2
bases de datos una de lectura y otra de escritura en google cloud, 1 función de google cloud run para el
procesamiento de video, 4 tópicos de Google Pub/Sub para comunicar eventos entre microservicios. 

![image](https://github.com/user-attachments/assets/b6ea8ac1-16e7-4d79-adc7-0a8931ffc114)

El diagrama representa exactamente la manera en que están desplegados los servicios y la manera en que
se comunian entre ellos.
Los servicios funcionan así:
1. Logistica

a. Flask app

b. Conexión con Google Maps APi

c. Conexión con Google Pub/Sub

d. Conexión con base de datos CloudSQL

2. Compras

a. Flask app

b. Conexión con Google Pub/Sub

c. Conexión con base de datos CloudSQL

3. Inventarios

a. Flask app

b. Conexión con Google Pub/Sub

c. Conexión con base de datos CloudSQL

4. Pedidos

a. Flask app

b. Conexión con Google Pub/Sub

c. Conexión con base de datos CloudSQL

5. Recomendaciones-comand

a. Flask app

b. Conexión con Google Pub/Sub

c. Conexión con base de datos CloudSQL

d. Conexión con Google Storage

6. Recomendaciones-query

a. Flask app

b. Conexión con Google Pub/Sub

c. Conexión con base de datos CloudSQL

d. Conexión con Google Storage

7. Ventas

a. Flask app

b. Conexión con Google Pub/Sub

c. Conexión con CloudSQL

8. Ventas_report

a. Flask app

b. Conexión con Google Pub/Sub

c. Conexión con CloudSQL

9. Cloud run

a. Aplicación web

b. Cloud functions que se dispara al cargar un video al storage y consume la Api de Google Video Intelligence

10. API Gateway

a. Requerir autorización para procesar datos


## App Web

La aplicación fue desarrollada en Angular 19 y desplegada usando google cloud run. Se maneja
la autenticación usando firebase auth y se verifica mediante el uso del patrón guard e interceptor en la
navegación de cada ruta. Sigue los patrones de MVC de Angular, pues tiene una página con su servicio y su
respectivo modelo.


## App Móvil

La aplicación fue desarrollada en kotlin, se construyó con la versión de SDK 35, con la
arquitectura MVVM, utilizando Servicios para el procesamiento en “background”, ROOM y Preference
Manager para gestionar el almacenamiento interno, asi como JetPack compose para el desarrollo de la
interfaz gráfica. El proyecto utiliza una variedad de bibliotecas para diversas funcionalidades:

▪ AndroidX Core KTX, Lifecycle Runtime KTX, Activity Compose: Componentes fundamentales de
AndroidX y soporte para Compose en Activities.

▪ Jetpack Compose BOM, UI, Graphics, Tooling Preview, Material3, UI Text Google Fonts, Navigation
Compose: Bibliotecas clave de Jetpack Compose para construir interfaces de usuario modernas y navegación.

▪ Retrofit, Gson Converter: Para realizar peticiones de red y procesar respuestas JSON.

▪ Material Icons Compose: Iconos de Material Design para Compose.

▪ Dagger Hilt (Android, Compiler): Framework para la inyección de dependencias.

▪ Room Database (Runtime, KTX): Biblioteca de persistencia para bases de datos SQLite.

▪ Google Maps (Compose, Play Services Maps, Utils): Integración de mapas en la aplicación, incluyendo
componentes para Compose y utilidades.

▪ Firebase Authentication KTX: Componente de Firebase para autenticación.

▪ Firebase BOM: Plataforma de Firebase para gestionar versiones de las dependencias de Firebase. Se
especifica la versión 33.12.0 del BOM de Firebase, y 22.3.1 específicamente para firebase-auth-ktx.

▪ OkHttp: Cliente HTTP eficiente. Se utiliza la versión 4.10.0.

▪ Bibliotecas de Testing (JUnit, Mockito, Kotlin Coroutines Test, AndroidX JUnit, Espresso Core, Compose
Test Junit4): Herramientas para pruebas unitarias e instrumentadas.