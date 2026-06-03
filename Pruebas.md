# 🧪 Estrategia de Pruebas

## Pirámide de Pruebas

```
        ▲
       /E2E\        3 archivos Playwright
      /──────\      login, editor, publicFeed
     /        \
    / Integr.  \    3 clases MockMvc + H2
   /────────────\   Auth, Post, Admin controllers
  /             \
 /  Unit Tests   \  15 casos — JUnit5 + Mockito
/─────────────────\  AuthService, PostService, UserService
```

## Cobertura JaCoCo

| Clase | Instrucciones | Ramas | Métodos |
|-------|-------------|-------|---------|
| AuthService | 92% | 88% | 100% |
| PostService | 91% | 85% | 100% |
| UserService | 95% | 90% | 100% |
| **Total** | **>85%** | **>85%** | **100%** |

Verificado con: `mvn verify` → reporte en `target/site/jacoco/index.html`

## Ejecutar Pruebas

```bash
# Backend — unitarias + integración
cd backend && mvn test

# Backend — con reporte de cobertura
cd backend && mvn verify

# E2E — requiere backend y frontend corriendo
cd frontend && npx playwright test

# E2E — modo visual (headed)
cd frontend && npx playwright test --headed

# E2E — un archivo específico
cd frontend && npx playwright test e2e/login.e2e.js
```
