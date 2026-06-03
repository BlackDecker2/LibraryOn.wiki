# 📚 LibraryOn CMS — Wiki

Bienvenido a la Wiki oficial del proyecto **LibraryOn CMS**, un sistema de gestión de contenido con autenticación JWT y control de acceso por roles, desarrollado con Spring Boot, React y MySQL.

---

## Índice de la Wiki

| Página | Descripción |
|--------|-------------|
| [🏠 Inicio](Home) | Esta página |
| [⚙️ Instalación](Instalacion) | Guía paso a paso para ejecutar el proyecto localmente |
| [🏗️ Arquitectura](Arquitectura) | Diagrama de capas, entidades y flujos del sistema |
| [📋 API Reference](API-Reference) | Endpoints, parámetros y ejemplos de uso |
| [🧪 Pruebas](Pruebas) | Estrategia de pruebas, cobertura y resultados |
| [🚀 Despliegue](Despliegue) | Guía de CI/CD, Docker y producción en Render/Vercel |
| [🔄 Retrospectiva](Retrospectiva) | Aprendizajes, decisiones y métricas del equipo |

---

## Descripción del Proyecto

LibraryOn CMS permite a equipos editoriales crear y publicar contenido de forma controlada. El sistema diferencia dos roles principales:

- **EDITOR**: puede crear, editar, publicar y eliminar sus propios posts.
- **ADMIN**: tiene acceso total al sistema, incluyendo gestión de usuarios y todos los posts.

El feed de publicaciones es accesible públicamente sin necesidad de autenticación.

---

## Acceso Rápido

| Recurso | URL |
|---------|-----|
| Aplicación en producción | https://libraryon.vercel.app |
| API Backend | https://libraryon-backend.onrender.com |
| Swagger UI | https://libraryon-backend.onrender.com/swagger-ui.html |
| Repositorio | https://github.com/BlackDecker2/LibraryOn |
| Pipeline CI/CD | https://github.com/BlackDecker2/LibraryOn/actions |

---

## Cuentas Demo

| Email | Contraseña | Rol |
|-------|-----------|-----|
| admin@cms.com | admin123 | ADMIN |
| editor@cms.com | editor123 | EDITOR |

> ⚠️ Cambiar estas credenciales antes de cualquier despliegue en producción.
