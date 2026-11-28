# Rama: vulnerable-access-control

Esta rama documenta el hallazgo de **Broken Object Level Authorization (BOLA/IDOR)** en el endpoint de consulta de carrito, identificado y reproducido por el equipo.

**Archivo vulnerable:** `routes/basket.ts`, función `retrieveBasket()`

## Descripción

El endpoint `GET /rest/basket/:id` permite que un usuario autenticado consulte el carrito de **otro usuario** modificando el identificador en la ruta, ya que la consulta solo filtra por `id` del carrito sin validar que pertenezca al usuario autenticado.

- **Clasificación:** CWE-639 (Authorization Bypass Through User-Controlled Key); OWASP Top 10 2021 — A01 (Broken Access Control); OWASP API Security Top 10 2023 — API1 (Broken Object Level Authorization)

## Contenido de esta rama

- `GUIA_REPRODUCCION_BOLA_IDOR.md` — guía completa de reproducción paso a paso (preparación del entorno, creación de cuentas de prueba, captura con OWASP ZAP, PoC y criterios de validación).
- `test/api/basket.test.ts` y `test/api/basket-item.test.ts` — pruebas automatizadas aportadas por el equipo que validan el control de autorización sobre el endpoint.

## Payload de prueba

```
GET /rest/basket/ID_DEL_CARRITO_DE_OTRO_USUARIO
Authorization: Bearer <token del usuario B>
```

- Vulnerable: `200 OK` con los datos del carrito de otro usuario.
- Esperado (mitigado): `404 Not Found` ("Basket not found").

## Nota

A diferencia de las otras ramas de este repositorio, aquí no se mantiene un bloque de código "antes/después" dentro del mismo archivo, ya que la evidencia aportada para este hallazgo consiste en la guía de reproducción y las pruebas automatizadas referenciadas arriba, siguiendo el trabajo realizado por este miembro del equipo.
