### Disponibilidad de la consulta de información de vendedores

[HA en JIRA](https://miso-xcode-proyecto-final.atlassian.net/browse/MISOXCODE-128)

Hipótesis: La arquitectura es capaz de responder 20 solicitudes por segundo, con un bajo porcentaje de error, cuando ocurre un error externo y una de las instancias de los microservicios de venta falla
Pruebas: 

- 20 solicitudes por segundo durante 2 minutos

## Ejecución del Experimento

El experimento se ejecuta 3 veces, acá se puede ver la ejecución de la primera prueba

[Video](https://www.youtube.com/watch?v=5w3vRGOIGRo)


La prueba funciona de esta manera:

1. Se inician las 20 solicitudes por segundo
2. Al transcurrir 30 segundos se borra un pod
3. Se verifica el porcentaje de éxito de la prueba.

### Prueba 1

![Resultado prueba 1](https://github.com/user-attachments/assets/5ddb1c5d-f7c6-4c8b-ae96-01ddad3cc1e9)

### Prueba 2



### Prueba 3

## Conclusiones


