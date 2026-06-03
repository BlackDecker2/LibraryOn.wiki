# 🏗️ Arquitectura del Sistema

## Diagrama de Capas

```
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE PRESENTACIÓN                      │
│         React 18  ·  React Router v6  ·  Axios              │
│  LoginPage  │  EditorDashboard  │  AdminDashboard  │  Feed  │
└─────────────────────────┬───────────────────────────────────┘
                          │  HTTP REST + Bearer JWT
┌─────────────────────────▼───────────────────────────────────┐
│                    CAPA DE NEGOCIO                           │
│              Spring Boot 3.2  ·  Spring Security            │
│  AuthController  │  PostController  │  AdminController      │
│  AuthService     │  PostService     │  UserService          │
│  JwtAuthFilter   │  JwtUtils        │  UserDetailsService   │
└─────────────────────────┬───────────────────────────────────┘
                          │  Spring Data JPA / Hibernate
┌─────────────────────────▼───────────────────────────────────┐
│                    CAPA DE DATOS                             │
│                MySQL 8  ·  InnoDB                            │
│   users  │  roles  │  user_roles  │  posts                  │
└─────────────────────────────────────────────────────────────┘
```

## Modelo de Datos

```
users                    roles                 posts
─────────────────        ─────────────         ──────────────────
id          BIGINT PK    id     INT PK          id        BIGINT PK
name        VARCHAR(80)  name   VARCHAR(20)     title     VARCHAR(200)
email       VARCHAR(120) ─────────────         content   TEXT
password    VARCHAR(120)                        published BOOLEAN
active      BOOLEAN      user_roles             author_id BIGINT FK→users
created_at  DATETIME     ─────────────         created_at DATETIME
                         user_id  FK→users      updated_at DATETIME
                         role_id  FK→roles
```

## Flujo de Autenticación JWT

```
Frontend          Backend              DB
   │                  │                 │
   │  POST /auth/login│                 │
   │─────────────────►│                 │
   │                  │  findByEmail()  │
   │                  │────────────────►│
   │                  │◄────────────────│
   │                  │  BCrypt.verify()│
   │                  │  generateJWT()  │
   │◄─────────────────│                 │
   │  { token, roles }│                 │
   │                  │                 │
   │  GET /posts/my   │                 │
   │  Authorization:  │                 │
   │  Bearer <token>  │                 │
   │─────────────────►│                 │
   │                  │  JwtAuthFilter  │
   │                  │  validateToken()│
   │                  │  setAuth()      │
   │◄─────────────────│                 │
   │  [posts array]   │                 │
```

## Estructura de Clases — Backend

```
com.cms/
├── model/
│   ├── ERole.java           ← Enum: ROLE_ADMIN, ROLE_EDITOR
│   ├── Role.java            ← Entidad roles
│   ├── User.java            ← Entidad usuarios con relación N:M a Role
│   └── Post.java            ← Entidad posts con relación N:1 a User
├── repository/              ← Interfaces JpaRepository (acceso a datos)
├── dto/                     ← Objetos de transferencia (request/response)
├── security/
│   ├── JwtUtils.java        ← Generación y validación de tokens JWT
│   ├── JwtAuthFilter.java   ← Filtro que intercepta cada request
│   └── UserDetailsServiceImpl.java ← Carga usuario para Spring Security
├── service/                 ← Lógica de negocio
├── controller/              ← Endpoints REST
└── config/
    ├── SecurityConfig.java  ← Cadena de filtros, CORS, reglas de acceso
    ├── SwaggerConfig.java   ← Configuración OpenAPI/Swagger
    ├── DataInitializer.java ← Crea roles y usuarios demo al arrancar
    └── GlobalExceptionHandler.java ← Respuestas de error consistentes
```

## Decisiones Técnicas

| Decisión | Alternativa considerada | Justificación |
|----------|------------------------|---------------|
| JWT stateless | Sesiones HTTP | Mejor para arquitecturas desacopladas y escalables |
| BCrypt | SHA-256 simple | BCrypt incluye salt automático y es estándar de la industria |
| ArrayList separado por contexto | Una sola lista con flags | Claridad en la separación de responsabilidades |
| H2 en memoria para tests | MySQL con Docker en test | Más rápido, sin dependencias externas en CI |
| Playwright para E2E | Selenium | API más moderna, mejor soporte para SPA en React |
