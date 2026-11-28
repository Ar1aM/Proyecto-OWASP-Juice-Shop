# Rama: vulnerable-sqli — SQL Injection en autenticación

## Descripción
Esta rama contiene activa la versión **mitigada** del endpoint de login (`routes/login.ts`), que permite mitigar la autenticación mediante inyección SQL en el campo de correo electrónico.

- **Clasificación:** CWE-89 (SQL Injection) / OWASP A03:2021 (Injection) — A07:2021 (Identification and Authentication Failures)
- **Ubicación:** `routes/login.ts`, dentro de la función retornada por `login()`, llamada a `models.sequelize.query(...)`

## Cómo reproducir la explotación

1. Levantar la aplicación: `npm start` (o `node build/app.js`), accesible en `http://localhost:3000`.
2. Interceptar la petición de login con Burp Suite (o enviarla directo con curl/Postman) a:
   ```
   POST /rest/user/login
   Content-Type: application/json

   {
     "email": "' OR 1=1--",
     "password": "cualquier_valor"
   }
   ```
3. **Resultado esperado (sistema seguro):** `401 Unauthorized`.
4. **Resultado observado (código vulnerable, esta rama):** `200 OK`, con un token de autenticación válido para la cuenta `admin@juice-sh.op` (visible en el campo `umail` de la respuesta).

## Código vulnerable (activo en esta rama)

```typescript
models.sequelize.query(`SELECT * FROM Users WHERE email = '${req.body.email || ''}' AND password = '${security.hash(req.body.password || '')}' AND deletedAt IS NULL`, { model: UserModel, plain: true })
```

El valor de `req.body.email` se inserta directamente en el texto de la consulta mediante interpolación de template literals, sin sanear ni parametrizar. El payload `' OR 1=1--` cierra la comilla del valor esperado, agrega una condición siempre verdadera (`OR 1=1`) y comenta (`--`) el resto de la consulta original, devolviendo el primer usuario de la tabla (el administrador) sin validar la contraseña.

## Cómo aplicar la mitigación

En `routes/login.ts`, **comentar** el bloque vulnerable de arriba y **descomentar** el siguiente bloque (dejado como comentario en esta rama con fines de referencia):

```typescript
models.sequelize.query(
  'SELECT * FROM Users WHERE email = :email AND password = :password AND deletedAt IS NULL',
  {
    replacements: {
      email: req.body.email || '',
      password: security.hash(req.body.password || '')
    },
    model: UserModel,
    plain: true
  }
)
```

Con `replacements` y placeholders (`:email`, `:password`), Sequelize escapa los valores antes de ejecutarlos: el payload `' OR 1=1--` se trata como texto literal, no como código SQL.

## Validación tras aplicar la mitigación

1. Recompilar: `npm run build`.
2. Repetir el mismo payload (`' OR 1=1--`) — debe regresar `401 Unauthorized`.
3. Probar un login legítimo (correo y contraseña reales) — debe seguir funcionando correctamente (prueba de regresión).
