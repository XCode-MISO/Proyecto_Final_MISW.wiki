### Disponibilidad de la consulta de información de vendedores

[HA en JIRA](https://miso-xcode-proyecto-final.atlassian.net/browse/MISOXCODE-128)

Hipótesis: La arquitectura es capaz de responder 20 solicitudes por segundo, con un bajo porcentaje de error, cuando ocurre un error externo y una de las instancias de los microservicios de venta falla
Pruebas: 

- 7 solicitudes por segundo durante 2 minutos

## Ejecución del Experimento

El experimento se ejecuta 3 veces, acá se puede ver la ejecución de la primera prueba

[Video](https://www.youtube.com/watch?v=5w3vRGOIGRo)

La prueba funciona de esta manera:

1. Se inician las 20 solicitudes por segundo
2. Al transcurrir 30 segundos se borra un pod
3. Se verifica el porcentaje de éxito de la prueba.

### Prueba 1

![image](https://github.com/user-attachments/assets/96a53db0-ed19-4e42-9d29-8398212eabcd)

### Prueba 2

![image](https://github.com/user-attachments/assets/70970dab-3f4b-414c-a9a9-e58d0f65cd8e)

### Prueba 3

![image](https://github.com/user-attachments/assets/b824bf87-bdf5-4066-a650-d5e04876842e)

### Prueba 4

Se incrementaron los recursos y se cambió a otro tipo de base de datos en la nube. La prueba se hace por dos minutos con 20 requests/s => 120 requests/minuto.

El aumento de los recursos y la configuración de networking dentro del mismo google cloud permitió soportar la cantidad necesaria de usuarios sin presentar errores de disponibilidad.

![image](https://github.com/user-attachments/assets/cf78e663-dc8a-43a3-b2f2-9d039596df65)

[html-report.zip](https://github.com/user-attachments/files/20219079/html-report.zip)


## Conclusiones

1. Hay una disponibilidad del 100% al aumentar los recursos de la base de datos y tener una configuración estable 
2. El cuello de botella se solucionó al aumentar la capacidad de la base de datos.
