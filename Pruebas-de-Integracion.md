# Informe de Integración E2E: Consistencia Eventual entre ms_compras, ms_inventarios y pedidos


**Objetivo:** Verificar la consistencia eventual del stock entre los tres microservicios:  
1. **ms_compras** (creación de productos)  
2. **ms_inventarios** (exposición de stock)  
3. **ms_pedidos** (creación de pedidos y propagación de cambios)

---

## 📋 Microservicios Involucrados

| Servicio        | Endpoint clave                                      |
| --------------- | ---------------------------------------------------- |
| **ms_compras**  | `POST /api/productos` → crea producto y publica evento |
| **ms_inventarios** | `GET  /api/inventarios/{producto_id}` → devuelve stock |
| **pedidos**  | `POST /create_pedido` → crea pedido y publica evento  |

---

## 🔄 Flujo de Prueba

1. **Crear producto**  
   - Se invoca a `ms_compras` con un _payload_ aleatorio:  
     ```json
     {
       "nombre": "Producto-X9aB3C2Q",
       "fabricanteId": 1,
       "cantidad": 100,
       "precio": 120.00,
       "moneda": "USD",
       "bodega": "B1", "estante": "E1", "pasillo": "P1"
     }
     ```
   - Se obtiene `productoId` y `cantidad` reportados por ms_compras.

2. **Verificar stock inicial**  
   - Polling en `ms_inventarios` hasta que `stock == 100`.  
   - Asegura que el evento de creación llegó correctamente.

3. **Crear pedido**  
   - Se invoca a `ms_pedidos` con:
     ```json
     {
       "products": [ { "id": "<productoId>", "amount": 10 } ],
       "price": 1200.00,
       "state": "Pendiente",
       "deliveryDate": "2025-05-13"
       // …otros campos obligatorios…
     }
     ```
   - Se obtiene confirmación de creación de pedido.

4. **Verificar stock tras pedido**  
   - Polling en `ms_inventarios` hasta que `stock == 90`.  
   - Asegura que el decremento propagado a través de Pub/Sub es eventual.

---

## ✅ Resultados y Aserciones

| Paso                             | Esperado | Obtenido | Estado |
| -------------------------------- | :------: | :------: | :----: |
| Stock tras creación (ms_inventarios) | 100      | 100      | ✔️     |
| Stock tras pedido (ms_inventarios)   |  90      |  90      | ✔️     |

> **Logs de ejemplo:**
> ```
> ✅ Producto creado: id=11, nombre=Producto-X9aB3C2Q, stock inicial=100
> 🔍 Verificando stock tras creación…
> ✔ Stock confirmado: 100
> 🛒 Pedido creado: { "pedidoId": "...", "state": "Pendiente", … }
> 🔍 Verificando stock tras pedido…
> ✔ Stock final confirmado: 90 (esperado 90)
> 🎉 Todas las aserciones pasaron — flujo E2E OK
> ```

---

## 📝 Conclusiones

- **Consistencia eventual**: El stock creado y el decremento tras el pedido se reflejan correctamente en `ms_inventarios` tras un breve retardo (≤ 15 s).  
- **Colas de eventos**: La integración con Pub/Sub entre los 3 microservicios está funcionando según lo esperado.  
- **Próximos pasos**:
  - Ampliar cobertura a flujos de carga masiva y errores de red.  
  - Automatizar ejecución periódica en CI (GitHub Actions) para detectar regresiones.  

---

## 📂 Recursos

- [Script de prueba E2E (test_e2e.py)](https://github.com/XCode-MISO/Proyecto_Final_MISW/blob/main/services/tests/integration/test_e2e.py)