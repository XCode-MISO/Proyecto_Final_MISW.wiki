# Resultados Experimento

Hipótesis: La arquitectura es capaz de procesar hasta 100 generaciones de recomendaciones al procesar un video por minuto.
Pruebas: 
- 100 solicitudes por minuto durante 15 minutos
- 100 solicitudes por minuto durante 30 minutos

## Avance en la Ejecución de los Experimentos

    Desarrollo de Microservicios:
        Recomendations-Command:
            Se implementó la lógica para recibir un video, registrarlo en la base de datos (generando un job_id) y publicar un mensaje en Pub/Sub con dicho job_id.
        Se incluyó la integración con Google Storage, para almacenar las imágenes, y se procesan los videos usando Google Video Intelligence API.
        Recomendations-Query:
            Se implementó un sistema pull para actualizar la información en el sistema de query cuando se finaliza el procesamiento de un video.

    Configuración y Despliegue en GCP:
        Se configuró y desplegó un clúster de GKE con nodos económicos, hay un service para ambos deployments.
        Se crearon instancias de Cloud SQL y un bucket en Cloud Storage, y se configuró Pub/Sub para la comunicación asíncrona.
        Se integró con el servicio de Google Video Intelligence
        Se integró el sistema Pub/Sub con el microservicio de comandos.

### Prueba 1:
        Se hicieron experimentos de carga validando 100 solicitudes de video por minuto, durante un intervalo de tiempo de 15 minutos. 

Las pruebas funcionan de esta manera:

1. Se carga un video al servicio de comandos
2. Se hace polling cada 500ms al servicio de queries
3. Se finaliza de prueba cuando se obtiene una respuesta != a 400 del servicio de queries

Durante este periodo se obtuvieron los siguientes resultados:

![image](https://github.com/user-attachments/assets/b28dabb6-dbd5-432a-b869-3b135f67f956)

![image](https://github.com/user-attachments/assets/af7400e1-b9a3-4534-997f-5a432f759f34)

![image](https://github.com/user-attachments/assets/d80e06cd-af3e-49cf-96c2-8d7b057ac3c2)

![image](https://github.com/user-attachments/assets/ff3f0072-3e67-41d6-b603-aa39d030d68a)

![image](https://github.com/user-attachments/assets/9190175d-989e-406a-a14a-2e5b942a9bc6)

Viendo los resultados podemos inferir lo siguiente:

1. Hubo un error en el sistema de comandos, que se cayó al tercer minuto de prueba, pero el servicio de consultados estuvo funcionando bien. Esto sucedió porque se hizo un despliegue que reinició los pods de comandos y los inhabilitó por unos minutos.
2. El sistema es capaz de soportar, por lo menos por periodos de 15 minutos, la prueba de 100 solicitudes por minuto. De hecho, el resultado mostró que en promedio se resuelven solicitudes, desde el ingreso del video hasta su procesamientop y actualización, en 2s. Tiene un p99 de 29.6 segundos que es relativamente alto, pero igual cumple el requerimiento.
3. El CPU de la réplica de lectura se vió usando hasta el 29%, pues se hacen llamadas constantes para preguntar el estado de cada una de las recomendaciones. En la siguiente imágen se ven que hay hasta 30 VUs (virtual units o hilos de ejecución) ejecutando en un mismo instante. Esto implicaría que el servicio de queries recibe 60 solicitudes por segundo de solicitud, que van a la base de datos.
![image](https://github.com/user-attachments/assets/e4e2b273-916c-4b72-9158-aa8a19b9001e)
4. La base de datos de lectura tiene un uso cpu relativamente alto, pues está siendo llamada por el servicios de queries y también tiene que ser actualizada cuando cada video es procesado. 

### Prueba 2

Se hicieron experimentos de carga validando 100 solicitudes de video por minuto, durante un intervalo de tiempo de 30 minutos.

![image](https://github.com/user-attachments/assets/86b838a8-94a0-49f6-9f6b-5b50841cd438)

![image](https://github.com/user-attachments/assets/f717cd44-f7c8-4fc5-926c-7efbb8c2a81e)

![Imagen de WhatsApp 2025-03-09 a las 15 57 15_0feeb074](https://github.com/user-attachments/assets/2077cb48-0859-4d11-b5dd-e7338e0b63c8)

![image](https://github.com/user-attachments/assets/652b1662-ea09-4b80-afba-8ab8aa8c4d39)

![image](https://github.com/user-attachments/assets/c98c284a-a107-4675-9f6a-335be6af8248)

1. Se repitió el mismo error que en la prueba anterior, donde en los primeros minutos hubo muchas solicitudes fallidas. Después de invetigar, aprendimos que esto sucedió porque los deployments tuvieron que recrearse ya que el nodo se quedó sin espacio de disco. 
2. Los servicios siguieron respondiendo bien y el tiempo promedio de procesamiento fue similar al de la prueba anterior.
3. Se hará una última prueba donde el servicio de comandos no guarde en memoria los videos, pues él los está guardando en cloud storage y esta funcionalidad no es necesaria. Esperamos que no hayan recreaciones de los deployments por problemas de disco. 

### Prueba 3

Ajustes de código y prueba de 30 minutos. 

![image](https://github.com/user-attachments/assets/83f01d99-f638-4995-a90d-de941ee480b5)

![image](https://github.com/user-attachments/assets/0ecd0425-c2f5-4bb2-a4b0-9b12b91456f3)

![image](https://github.com/user-attachments/assets/85fd2224-589b-4442-87a8-a1b1d054fcf5)

![image](https://github.com/user-attachments/assets/a3f5216a-5403-420d-a998-0a941009b9c7)

1. Se arregló el problema creando los pods
2. Se validó efectivamente la hipótesis para periodos largos de tiempo (30 minutos)