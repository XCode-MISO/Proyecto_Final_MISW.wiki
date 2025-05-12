# 📑 Informe de Seguridad – Penetración con ZAP sobre el API Gateway

**Fecha del primer escaneo:** 2025-05-11 &nbsp;|&nbsp; **Objetivo:** `https://microservicios-gateway-1qkjvfz9.uc.gateway.dev/api`  
**Herramienta:** OWASP ZAP `2.16.1` (docker) • Modo API Scan • Auth header vía replacer  
**Archivo de definición:** [`api-spec-v2.yaml`](https://github.com/XCode-MISO/Proyecto_Final_MISW/blob/master/api-gateway/api-spec-v2.yaml)  
**Reporte HTML completo:** [`zap-report.html`](https://github.com/XCode-MISO/Proyecto_Final_MISW/blob/master/api-gateway/zap-report.html)

---

## 1️⃣ Resumen Ejecutivo

| Métrica                                  | Valor antes de mitigación |
|------------------------------------------|---------------------------|
| **Alto** (Fail-NEW)                      | 0                         |
| **Medio** (WARN-NEW)                     | 1                         |
| **Bajo** (WARN-NEW)                      | 3                         |
| **Informativo** (INFO)                   | 1                         |
| Requests evaluados                       | 109                       |
| 2xx / 3xx / 4xx / 5xx                    | 0 / 0 / **233** / 0       |
| Tiempo total                             | 00 min 32 s               |

---

## 2️⃣ Hallazgos Detallados y Recomendaciones

| # | Severidad | Alerta & Descripción breve | Instancias | Acción recomendada |
|:-:|:---------:|---------------------------|:-----------:|--------------------|
| 1 | **Medium** | **Content Security Policy Header Not Set** – Falta la directiva CSP que evita la carga de recursos ajenos. | 12 | Definir<br>`Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'` en el Gateway o en cada backend. |
| 2 | Low | **Permissions-Policy Header Not Set** – Sin control de APIs del navegador (geoloc, cámara…). | 12 | Añadir encabezado:<br>`Permissions-Policy: geolocation=(), camera=(), microphone=()` |
| 3 | Low | **Strict-Transport-Security Header Not Set** – No fuerza HTTPS en navegadores. | 12 | Incluir:<br>`Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` |
| 4 | Low | **Unexpected Content-Type Was Returned** – Respuestas devolvieron `text/plain` en lugar de `application/json`. | 233 | Ajustar cabeceras `Content-Type` en controladores o en API Gateway. |
| 5 | Info | **Non-Storable Content** – Respuestas sin cabecera `Cache-Control`. | 12 | Añadir `Cache-Control: no-store` o política adecuada. |

---

## 3️⃣ Plan de Remediación

1. **Headers de seguridad globales**  
   Configurar en Cloud API Gateway  los encabezados CSP, Permissions-Policy y HSTS anteriores.  

2. **Tipos de contenido coherentes**  
   Verificar los controladores Flask y las reglas del Gateway para que toda respuesta JSON incluya `Content-Type: application/json`.  

3. **Cache-Control**  
   Para endpoints con datos sensibles (p. ej. inventarios, pedidos) devolver `Cache-Control: no-store, no-cache`.  

4. **Re-ejecutar escaneo ZAP**  
   Una vez aplicadas las cabeceras, lanzar de nuevo el contenedor ZAP:  
