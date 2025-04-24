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

## Conclusiones

1. Hay un 96% de disponibilidad para los 7 llamados por segundo al tumbar pods cada 30 segundos
2. Hay un cuello de botella gigantesco entre los pods y la base de datos de lectura
