# Rama: vulnerable-sqli

Esta rama contiene la versión **vulnerable** (activa) de SQL Injection en el login, para fines de demostración. El código mitigado queda comentado como referencia en el mismo archivo.

**Archivo:** `routes/login.ts`

## Para activar la mitigación

1. Abrir `routes/login.ts`.
2. **Comentar** el bloque de `models.sequelize.query(...)` que usa template literals (`${req.body.email}`) — es la versión vulnerable actualmente activa.
3. **Descomentar** el bloque de `models.sequelize.query(...)` que usa `replacements` con `:email` / `:password` — está justo arriba o abajo, dejado como comentario.
4. Guardar, recompilar (`npm run build`) y volver a correr (`npm start`).

## Payload de prueba

```
POST /rest/user/login
{
  "email": "' OR 1=1--",
  "password": "cualquier_valor"
}
```

- Vulnerable (esta rama): `200 OK` con token de admin.
- Mitigado: `401 Unauthorized`.
