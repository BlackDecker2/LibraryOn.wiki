# 📋 Referencia de API

Base URL: `http://localhost:8080/api` (local) | `https://libraryon-backend.onrender.com/api` (prod)

> **Swagger UI completo:** `/swagger-ui.html` — incluye ejemplos interactivos y soporte Bearer JWT.

---

## Autenticación

Todos los endpoints protegidos requieren el header:
```
Authorization: Bearer <jwt_token>
```

### POST /auth/login

Autentica al usuario y retorna un JWT.

**Request:**
```json
{ "email": "editor@cms.com", "password": "editor123" }
```

**Response 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer",
  "id": 2,
  "name": "Editor Demo",
  "email": "editor@cms.com",
  "roles": ["ROLE_EDITOR"]
}
```

**Response 401:** Credenciales inválidas.

---

### POST /auth/register

Registra un nuevo usuario. Rol por defecto: `EDITOR`.

**Request:**
```json
{
  "name": "Nuevo Usuario",
  "email": "nuevo@mail.com",
  "password": "pass1234",
  "role": "editor"
}
```

**Response 200:** `{ "message": "Usuario registrado exitosamente." }`
**Response 400:** `{ "error": "El email ya está en uso: nuevo@mail.com" }`

---

## Posts

### GET /posts/published _(público)_

Lista posts publicados con paginación.

**Query params:** `?page=0&size=10&sort=createdAt,desc`

**Response 200:**
```json
{
  "content": [{ "id": 1, "title": "...", "published": true, "authorName": "..." }],
  "pageNumber": 0,
  "totalElements": 25,
  "totalPages": 3,
  "last": false
}
```

---

### POST /posts 🔒 EDITOR|ADMIN

Crea un post como borrador.

```json
{ "title": "Mi artículo", "content": "Contenido completo..." }
```

---

### PUT /posts/{id} 🔒 Autor|ADMIN

Actualiza título y contenido.

---

### PATCH /posts/{id}/publish 🔒 Autor|ADMIN

Cambia el estado a publicado.

---

### PATCH /posts/{id}/unpublish 🔒 Autor|ADMIN

Revierte a borrador.

---

### DELETE /posts/{id} 🔒 Autor|ADMIN

Elimina el post permanentemente.

---

### GET /posts/my 🔒 EDITOR|ADMIN

Lista todos los posts del usuario autenticado.

---

## Administración

### GET /admin/users 🔒 ADMIN

Lista todos los usuarios registrados.

**Response:**
```json
[{ "id": 1, "name": "Admin", "email": "admin@cms.com", "active": true, "roles": ["ROLE_ADMIN"] }]
```

---

### PATCH /admin/users/{id}/toggle-active 🔒 ADMIN

Activa o desactiva un usuario.

---

### DELETE /admin/users/{id} 🔒 ADMIN

Elimina un usuario permanentemente.

---

### GET /admin/posts 🔒 ADMIN

Lista todos los posts del sistema (borradores + publicados de todos los autores).

---

## Códigos de Respuesta

| Código | Significado |
|--------|-------------|
| 200 | OK — Operación exitosa |
| 400 | Bad Request — Datos inválidos |
| 401 | Unauthorized — Token faltante o inválido |
| 403 | Forbidden — Rol insuficiente |
| 404 | Not Found — Recurso no existe |
