# Pruebas de Confidencialidad - Movil

## Evaluación de Confidencialidad

Este informe es una extension del mostrado en la seccion anterior; este detalla los resultados de las pruebas automatizadas de control de acceso y confidencialidad implementadas en la aplicacion movil. Se realizaron pruebas e2e para verificar la proteccion de la informacion de acuerdo a los roles establecidos en el diseño del sistema.

## Metodología de Evaluación

Se han realizado múltiples pruebas para verificar que cada rol solo pueda acceder a las opciones diseñadas según su perfil. Para la aplicacion movil se tienen siguientes roles:
- vendedor
- cliente

## Analisis por Rol
### Vendedor
Tiene habilitadas todas las funciones en la aplicacion, adicionalmente se le muestra al usuario el mensaje "Hola Vendedor" (Hello Seller)
### cliente
Tiene habilitadas todas las funciones de "pedidos" e "inventario" de la aplicacion, adicionalmente se le muestra al usuario el mensaje "Hola Cliente" (Hello Client)

## Conclusiones
Las pruebas automatizadas se realizaron con los roles de cliente y vendedor demostrando el correcto funcionamiento en cada caso
- Video de Ejecucion de Pruebas

https://github.com/user-attachments/assets/e01150b2-5c82-442b-8c96-c69849ce3d31

- Imagen de la Ejecucion de Pruebas

![confidencialidad_e2e_movil](https://github.com/user-attachments/assets/9163cd82-c56a-417a-9123-50c7a6908595)
