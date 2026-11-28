# Rama: vulnerable-error-handling — Falla segura / exposición de información

## Descripción
Esta rama contiene activo el manejo de errores **vulnerable** (`server.ts`), que expone información sensible del servidor (stack trace, consulta SQL completa, rutas del sistema) cuando ocurre una excepción no controlada.

- **Clasificación:** CWE-209 (Generation of Error Message Containing Sensitive Information) / OWASP A05:2021 (Security Misconfiguration)
- **Ubicación:** `server.ts`, dentro de la función `configureApp`, bloque `/* Error Handling */`

## Cómo reproducir la explotación

1. Levantar la aplicación: `npm start` (o `node build/app.js`), accesible en `http://localhost:3000`.
2. Enviar una petición que provoque una excepción no controlada en el backend (un error de sintaxis SQL basta):
   ```
   POST /rest/user/login
   Content-Type: application/json

   {
     "email": "'",
     "password": "x"
   }
   ```
3. **Resultado esperado (sistema seguro):** `500 Internal Server Error` con un mensaje genérico, sin detalles internos.
4. **Resultado observado (código vulnerable, esta rama):** `500`, con un cuerpo JSON que expone el `stack` completo, la consulta `sql` ejecutada (con nombres de tabla/columna) y rutas absolutas del sistema de archivos del servidor.

## Código vulnerable (activo en esta rama)

```typescript
/* Error Handling */
app.use(verify.errorHandlingChallenge())
app.use(errorhandler())
```

El middleware `errorhandler()` se registra de forma **incondicional**, sin verificar si la aplicación corre en modo desarrollo o producción. Este paquete está diseñado explícitamente para mostrar el stack trace completo en la respuesta HTTP, y su propia documentación advierte no usarlo en producción.

## Cómo aplicar la mitigación

En `server.ts`, **comentar** las dos líneas vulnerables de arriba y **descomentar** / agregar el siguiente bloque (dejado como referencia en esta rama):

```typescript
if (process.env.NODE_ENV === 'development') {
  app.use(errorhandler())
} else {
  app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
    console.error(err) // detalle solo en logs del servidor, nunca en la respuesta
    res.status(500).json({ error: 'Internal Server Error' })
  })
}
```

Esto aplica el principio de **falla segura**: ante la ausencia de `NODE_ENV` (comportamiento por defecto si no se configura explícitamente), el sistema cae en la rama segura (`else`) en vez de exponer información por omisión.

## Validación tras aplicar la mitigación

1. Recompilar: `npm run build`.
2. Repetir el mismo payload (`{"email":"'","password":"x"}`) — la respuesta debe seguir siendo `500`, pero con el cuerpo `{"error": "Internal Server Error"}` únicamente, sin stack trace, SQL ni rutas del sistema.
3. Confirmar que el resto de la aplicación siga funcionando con normalidad (prueba de regresión).
