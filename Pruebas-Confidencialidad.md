# Evaluación de Confidencialidad

El presente informe detalla los resultados de las pruebas automatizadas de control de acceso y confidencialidad implementadas. Estas pruebas evalúan la efectividad de los mecanismos de seguridad que restringen el acceso a funcionalidades específicas según el rol del usuario, un componente crítico para garantizar la confidencialidad de la información.

## Metodología de Evaluación
Se han realizado múltiples pruebas para verificar que cada rol de usuario:

Solo puede acceder a las secciones autorizadas según su perfil
Es redirigido adecuadamente al intentar acceder a recursos no autorizados
Recibe mensajes de error apropiados cuando corresponde
Las pruebas se ejecutaron para los siguientes roles:

Director de Ventas
Director de Compras
Director de Logística
Administrador

## Resultados Clave
Control de Acceso General
El sistema muestra un alto nivel de efectividad en el control de acceso por roles. Los intentos de acceso no autorizado son detectados y bloqueados de manera consistente, presentando el mensaje "Acceso Denegado" cuando corresponde.

## Análisis por Rol
### Director de Ventas:

Se restringe correctamente el acceso a secciones de compras y logística
Las redirecciones a la página de acceso denegado funcionan según lo esperado
No se detectaron brechas de seguridad en las pruebas realizadas

### Director de Compras:

El acceso a secciones de ventas y logística está adecuadamente restringido
El mecanismo de control funcionó en todas las pruebas realizadas
Los mensajes de error son claros y descriptivos
Director de Logística:

Se impide correctamente el acceso a áreas de ventas y compras
El comportamiento del sistema es coherente con la matriz de permisos definida
No se observaron inconsistencias en el control de acceso

## Conclusión
Las pruebas de confidencialidad demuestran que el sistema implementa correctamente los controles de acceso basados en roles, asegurando que los usuarios solo puedan acceder a la información pertinente a sus responsabilidades. Esto contribuye significativamente a la protección de la información sensible y al cumplimiento de políticas de seguridad.

## Video de ejecución de pruebas e2e automatizadas

https://github.com/user-attachments/assets/f0a7afe6-efa6-4c86-b9c0-c50a55c6b15b

## Reporte gráfico
![Reporte de Confidencialidad_page-0001](https://github.com/user-attachments/assets/326eb6dc-164e-449c-856d-4422adb3198a)

![Reporte de Confidencialidad_page-0002](https://github.com/user-attachments/assets/9e8d25a7-cc73-4c4a-9b57-79d16133edc1)


