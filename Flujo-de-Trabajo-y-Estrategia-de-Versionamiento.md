
## 1. Introducción

Este documento define el flujo de trabajo, la estrategia de versionamiento y el proceso de despliegue del proyecto, que se desarrolla en un monorepo e integra los siguientes componentes:

- **Backend:** Microservicios desplegados en Google Kubernetes Engine (GKE).
- **Aplicación Web:** Desarrollada en Angular y desplegada en Cloud Run.
- **API Gateway:** Configurado mediante un archivo YAML en Google Cloud, que expone las APIs de los microservicios.
- **Aplicación Móvil:** Desarrollada en Kotlin.

La estrategia se basa en un **versionado global** –utilizando la convención SemVer (Major.Minor.Patch)– cuyo tag se genera y actualiza manualmente. Además, se automatiza por medio de los pipelines de release:
- La inyección de el número de versión en archivos de configuración (por ejemplo, en `version.config` para la aplicación web y en `version.json` para la app móvil).
- Inyeccción de la versión y actualización de la configuración del API Gateway.
- Despliegue de los componentes


---

## 2. Flujo de Trabajo

### 2.1 Gestión de Ramas

- **Rama master:**  
  Es la línea principal de integración. Todos los cambios aprobados se fusionan en master y constituyen el estado estable del proyecto.

- **Ramas feature/ y fix/:**  
  - **feature/:** Se utilizan para desarrollar nuevas funcionalidades a partir de master.  
  - **fix/:** Se destinan para correcciones o ajustes puntuales.

Este esquema, similar a un trunk-based development adaptado a nuestras necesidades, permite trabajar de forma modular mediante Pull Requests (PR), que, tras ser revisados y aprobados, se fusionan a master.

### 2.2 Proceso de Integración y Validación

1. Los desarrolladores trabajan en las ramas feature/ o fix/.
2. Se crea un PR contra la rama master.
3. El equipo revisa el PR y ejecuta pruebas unitarias e integradas para validar los cambios.
4. Una vez aprobado, se fusiona el PR a master, dejando este último en condiciones de release.

---

## 3. Estrategia de Versionamiento Global Manual

### 3.1 Principios del Versionado SemVer

Se utiliza el formato **Major.Minor.Patch**, en el cual:
- **Major:** Se incrementa cuando se introducen cambios incompatibles o ruptores.
- **Minor:** Se incrementa al agregar nuevas funcionalidades manteniendo compatibilidad.
- **Patch:** Se incrementa para correcciones y mejoras menores.

### 3.2 Versión Global Única

Todos los componentes del monorepo (backend, aplicación web, API Gateway y app móvil) comparten un único número de versión, que se genera y actualiza de forma manual. Por ejemplo, tras evaluar los cambios en master, el equipo genera el tag manualmente, por ejemplo:

```bash
git tag -a v1.3.2 -m "Release v1.3.2: [descripción de cambios]"
git push origin v1.3.2
```
El pipeline de release extrae esta versión y la inyecta en el yaml del ApiGateway y los archivo de configuración de la app movil y web para que se muestren en el footer