# Requisitos de Calidad

## Formato

**Como** <usuario>  
**cuando **quiero registrar  
**dado **que <ambiente>  
**quiero **<resultado>  
**para **<objetivo>.  
**Esto **debe suceder en <medida de respuesta>  

## Latencia

### RC001 - Latencia Carga masiva de información

**Como** usuario registrado en el sistema web 
**cuando** quiero registrar masivamente los productos de un fabricante  
**dado que** el sistema funciona normalmente  
**quiero** registrar/actualizar por lo menos 50 productos  
**para** mantener actualizada la información de un proveedor en tiempo real.  
**Esto** debe suceder en menos de 3 segundos.  

### RC002 - Latencia Importar información entre módulo web y las actualizaciones del inventario

**Como** usuario registrado en el sistema web  
**cuando** se hace una actualización del inventario (compra o actualización de un proveedor)  
**dado que** el sistema funciona normalmente  
**quiero** recibir la actualización del inventario  
**para** tener información actualizada del estado de los proveedores.  
**Esto** debe suceder en menos de 2 segundos.  

## Escalabilidad

### RC006 - Escalabilidad Procesar ventas por minuto
**Como** sistema de registro de ventas  
**cuando** estoy registrando ventas  
**dado que** el sistema opera con una carga alta (~400 pedidos * minuto)  
**quiero** poder registrar todas las ventas  
**para** que el sistema sea fiable.  
**Esto** puede suceder durante 1 hora.  

## Seguridad

### RC010 - Seguridad Detección error en la preparación de un pedido 

**Como** sistema de cálculo de rutas  
**cuando** se finalizó la preparación de un pedido
**dado que** se detectó un error en la preparación del pedido  
**quiero** poder detectar y corregir el error
**para** siempre hacer los pedidos que se solicitar.  
**Esto** debe suceder en menos de 2 segundos.  

## Integración

### RC003 - Integración Modificación del algoritmo de recomendación

**Como** desarrollador o soporte del modulo de proveedores web  
**cuando** se quiere modificar el algoritmo de recomendación  
**dado que** el sistema funciona normalmente   
**quiero** poder modificar el algoritmo de recomendación  
**para** mantenerlo actualizado con las necesidades del negocio.  
**Esto** debe suceder en menos de 30 horas/hombre.  

### RC009 - Integración Modificación del algoritmo de cálculo de rutas

**Como** desarrollador o soporte del modulo de logística web  
**cuando** se quiere modificar el algoritmo de cálculo de rutas  
**dado que** el sistema funciona normalmente  
**quiero** poder modificar el algoritmo de cálculo de rutas  
**para** mantenerlo actualizado con las necesidades del negocio.  
**Esto** debe suceder en menos de 20 horas/hombre.  

## Confidencialidad

### RC004 - Confidencialidad Autorización registro de compras/ventas
**Como** usuario registrado en el sistema web  
**cuando** quiero hacer el registro de una compra o autorización de una venta  
**dado que** el sistema funciona normalmente  
**quiero** tener que estar registrado como un usuario con permisos válidos  
**para** poder hacer el registro con éxito.  
**Esto** debe suceder siempre que se haga una compra o autorización de venta.  

### RC005 - Confidencialidad Autorización visualización de inventarios  
**Como** usuario registrado en el sistema web  
**cuando** quiero visualizar el inventario  
**dado que** el sistema funciona normalmente  
**quiero** poder ver todos los inventarios  
**para** poder ver el estado del sistema.  
**Esto** debe suceder siempre que sea un usuario registrado.  

## Disponibilidad

### RC007 - Disponibilidad  Registro de fabricantes
**Como** sistema de registro de fabricantes  
**cuando** estoy registrando un fabricante  
**dado que** el sistema operada con errores (hay servidores caídos, o mala conexión)  
**quiero** poder registrar el producto del fabricante  
**para** que los registros no se pierdan.  
**Esto** tiene que suceder 7X24X365 con una disponibilidad de 99%.  

### RC008 - Disponibilidad Aplicación Móvil  
**Como** usuario registrado de la aplicación móvil  
**cuando** quiero usar la aplicación móvil  
**dado que** el sistema funciona sin conexión  
**quiero** poder abrir la aplicación móvil  
**para** que pueda ver el estado de la aplicación aún sin tener conexión.  
**Esto** debe suceder  con una disponibilidad de 99%.  