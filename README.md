# Rama: vulnerable-error-handling

Esta rama contiene activo el manejo de errores **vulnerable**, que expone información sensible del servidor (stack trace, consulta SQL, rutas del sistema) ante una excepción no controlada. La versión mitigada queda comentada como referencia en el mismo archivo.

**Archivo:** `server.ts`

## Para activar la mitigación

1. Abrir `server.ts`, bloque `/* Error Handling */`.
2. **Comentar** la línea `app.use(errorhandler())` (versión vulnerable, activa actualmente).
3. **Descomentar** el bloque `if (process.env.NODE_ENV === 'development') { ... } else { ... }` (versión mitigada, con falla segura).
4. Guardar, recompilar (`npm run build`) y volver a correr (`npm start`).

## Payload de prueba

```
POST /rest/user/login
{
  "email": "'",
  "password": "x"
}
```

- Vulnerable (esta rama): `500` con stack trace, SQL y rutas del sistema expuestas.
- Mitigado: `500` con `{"error": "Internal Server Error"}` únicamente.
