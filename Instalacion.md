# ⚙️ Guía de Instalación

## Requisitos Previos

| Herramienta | Versión mínima | Verificar con |
|-------------|---------------|---------------|
| Java JDK | 17 | `java -version` |
| Maven | 3.8 | `mvn -version` |
| Node.js | 18 | `node -version` |
| npm | 9 | `npm -version` |
| MySQL | 8.0 | `mysql --version` |
| Git | 2.x | `git --version` |

---

## Instalación Local (sin Docker)

### 1. Clonar el repositorio

```bash
git clone https://github.com/BlackDecker2/LibraryOn.git
cd LibraryOn
```

### 2. Preparar la base de datos MySQL

```sql
-- Conectarse a MySQL como root
mysql -u root -p

-- Crear base de datos
CREATE DATABASE cms_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Verificar
SHOW DATABASES;
EXIT;
```

### 3. Configurar el backend

```bash
# Copiar el archivo de ejemplo
cp backend/src/main/resources/application.properties.example \
   backend/src/main/resources/application.properties

# Editar con tu editor favorito
nano backend/src/main/resources/application.properties
```

Modificar estas líneas:
```properties
spring.datasource.password=TU_CONTRASEÑA_MYSQL
app.jwt.secret=UnaClaveSecretaMuyLargaYSeguraDeAlMenos32Caracteres
```

### 4. Arrancar el backend

```bash
cd backend
mvn spring-boot:run
```

Al arrancar, verás en los logs:
```
INFO  - Rol ROLE_ADMIN creado.
INFO  - Rol ROLE_EDITOR creado.
INFO  - Admin creado: admin@cms.com / admin123
INFO  - Editor creado: editor@cms.com / editor123
INFO  - Started CmsApplication in 4.2 seconds
```

**Verificar:** Abrir http://localhost:8080/swagger-ui.html

### 5. Arrancar el frontend

```bash
# En una nueva terminal
cd frontend
npm install
npm start
```

**Verificar:** Abrir http://localhost:3000

---

## Instalación con Docker Compose

> Solo para aprendizaje — no se requiere instalar Docker para la entrega.

```bash
# Copiar variables de entorno
cp .env.example .env

# Editar .env con contraseñas seguras
nano .env

# Construir y arrancar todos los servicios
docker-compose up --build

# Arrancar en background
docker-compose up -d

# Ver logs
docker-compose logs -f backend

# Detener todo
docker-compose down
```

---

## Ejecutar Pruebas

### Pruebas unitarias e integración (backend)

```bash
cd backend

# Ejecutar todas las pruebas
mvn test

# Ejecutar con reporte de cobertura JaCoCo
mvn verify

# Ver reporte: backend/target/site/jacoco/index.html
```

### Pruebas E2E (Playwright)

```bash
# Requiere backend y frontend corriendo
cd frontend
npm install
npx playwright install chromium

# Ejecutar pruebas E2E
npx playwright test

# Ver reporte visual
npx playwright show-report
```

---

## Variables de Entorno

| Variable | Descripción | Valor por defecto |
|----------|-------------|-------------------|
| `spring.datasource.password` | Contraseña MySQL | — (requerida) |
| `app.jwt.secret` | Clave de firma JWT | — (cambiar, mín. 32 chars) |
| `app.jwt.expiration-ms` | Expiración del token | 86400000 (24h) |
| `REACT_APP_API_URL` | URL del backend | http://localhost:8080 |

---

## Solución de Problemas Comunes

**Error: `Unable to acquire JDBC Connection`**
→ MySQL no está corriendo o la contraseña es incorrecta. Verificar `application.properties`.

**Error: `Port 8080 already in use`**
→ Cambiar `server.port=8081` en `application.properties`.

**Error: `CORS policy blocked`**
→ Verificar que `REACT_APP_API_URL` apunte al backend correcto y que el origen esté en `SecurityConfig.java`.
