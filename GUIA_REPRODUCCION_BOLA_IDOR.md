# Guía de reproducción de vulnerabilidad BOLA/IDOR en OWASP Juice Shop

## 1. Objetivo

Documentar el procedimiento utilizado para identificar y reproducir una vulnerabilidad de Broken Object Level Authorization (BOLA), también conocida como IDOR, en el endpoint:

`GET /rest/basket/:id`

La vulnerabilidad permite que un usuario autenticado consulte información del carrito perteneciente a otro usuario mediante la modificación del identificador del recurso solicitado.

Esta práctica se realiza exclusivamente sobre una instancia local de OWASP Juice Shop y con cuentas creadas para pruebas.

## 2. Requisitos previos

- Windows o Linux.
- Node.js y npm instalados.
- Código fuente de OWASP Juice Shop.
- OWASP ZAP instalado.
- Dos cuentas de prueba independientes.
- La aplicación ejecutándose localmente.

## 3. Preparación del entorno

Clonar el repositorio:

```bash
git clone URL_DEL_REPOSITORIO
```

Entrar al directorio:

```bash
cd juice-shop
```

Instalar las dependencias:

```bash
npm ci
```

Iniciar la aplicación:

```bash
npm start
```

Abrir la aplicación en el navegador:

`http://localhost:3000/`

Si se realiza la prueba desde otra máquina virtual, utilizar la dirección IP del equipo donde se ejecuta Juice Shop y el puerto 3000. Por ejemplo:

`http://192.168.56.1:3000/`

La dirección IP debe sustituirse por la correspondiente al entorno de laboratorio.

## 4. Creación de las cuentas de prueba

1. Abrir Juice Shop.
2. Registrar una primera cuenta, denominada Usuario A.
3. Registrar una segunda cuenta independiente, denominada Usuario B.
4. Iniciar sesión como Usuario A.
5. Agregar al menos un producto al carrito.
6. Registrar el identificador del carrito de A.
7. Cerrar sesión e iniciar sesión como Usuario B.
8. Agregar al menos un producto al carrito de B.
9. Registrar el identificador del carrito de B.

Los identificadores pueden variar entre instalaciones. No se deben asumir valores fijos.

## 5. Captura de solicitudes mediante OWASP ZAP

1. Abrir OWASP ZAP.
2. Seleccionar la opción Manual Explore.
3. Introducir la URL de la instancia de Juice Shop.
4. Abrir el navegador lanzado por ZAP.
5. Iniciar sesión como Usuario A y consultar su carrito.
6. Repetir el procedimiento con Usuario B.
7. En ZAP, abrir la pestaña History.
8. Localizar las solicitudes GET correspondientes a:

`/rest/basket/ID_DEL_CARRITO`

9. Identificar la solicitud realizada por Usuario B a su propio carrito.

## 6. Reproducción controlada de BOLA/IDOR

La prueba consiste en modificar el identificador del carrito solicitado, conservando la autenticación de Usuario B.

Procedimiento:

1. En la pestaña History de ZAP, seleccionar la solicitud GET del carrito de Usuario B.
2. Abrir la solicitud en el editor de solicitudes de ZAP o utilizar la función de reenvío disponible.
3. Conservar los encabezados de autenticación y el resto de la solicitud.
4. Modificar únicamente el identificador del carrito en la ruta.
5. Sustituir el identificador de B por el identificador del carrito de A.
6. Enviar la solicitud.
7. Revisar el código de estado HTTP y el cuerpo de la respuesta.

Ejemplo ilustrativo:

Solicitud legítima de B:

`GET /rest/basket/ID_B`

Solicitud modificada:

`GET /rest/basket/ID_A`

La solicitud modificada debe conservar la sesión de B. No se deben sustituir las credenciales ni utilizar identificadores de personas ajenas al laboratorio.

## 7. Resultado observado antes de la corrección

Durante la prueba realizada en el entorno de laboratorio, Usuario B pudo consultar el carrito de Usuario A al modificar el identificador de la ruta.

El servidor respondió con HTTP 200 OK y devolvió los datos correspondientes al carrito solicitado, aunque este pertenecía a otra cuenta.

Este comportamiento confirma una falla de autorización a nivel de objeto.

**Clasificación:**

- OWASP Top 10 2021: A01 – Broken Access Control.
- OWASP API Security Top 10 2023: API1 – Broken Object Level Authorization.
- CWE-639 – Authorization Bypass Through User-Controlled Key.

## 8. Causa raíz identificada

En el archivo `routes/basket.ts`, la función `retrieveBasket()` realiza una consulta del carrito mediante su identificador:

`BasketModel.findOne({ where: { id } ... })`

La consulta no restringe el resultado al propietario autenticado del carrito.

El campo `UserId` del modelo Basket permite identificar al propietario y debe utilizarse para validar la autorización antes de devolver los datos.

## 9. Validación posterior a la corrección

Una vez implementado el parche, repetir las pruebas con las mismas dos cuentas.

Casos mínimos:

| Prueba | Resultado esperado |
|---|---|
| Usuario A consulta su propio carrito | Acceso permitido |
| Usuario B consulta su propio carrito | Acceso permitido |
| Usuario B consulta el carrito de A | Acceso denegado |
| Solicitud sin autenticación | Comportamiento seguro conforme al diseño |
| Identificador inexistente | Respuesta controlada |

La corrección solo se considerará validada cuando se compruebe que un usuario no puede acceder al carrito de otro y que las operaciones legítimas continúan funcionando.

## 10. Evidencias

Las capturas de pantalla se almacenan en `docs/evidencias/`.

Se recomienda incluir:

- `01_usuario_A_carrito.png`: Usuario A consultando su propio carrito.
- `02_usuario_B_carrito.png`: Usuario B consultando su propio carrito.
- `03_prueba_BOLA_IDOR.png`: Usuario B solicitando el carrito de A y la respuesta del servidor.
- `04_validacion_correccion.png`: resultado de repetir la solicitud después de aplicar el parche.

Antes de publicar las capturas, ocultar tokens JWT, cookies, contraseñas y cualquier dato de autenticación.

## 11. Consideraciones de seguridad

Esta prueba debe ejecutarse únicamente en una instancia propia o autorizada de OWASP Juice Shop. Las cuentas y los carritos deben ser datos ficticios creados para el laboratorio.

No utilizar esta técnica contra aplicaciones, usuarios o recursos de terceros.

La evidencia documenta una prueba de lectura no autorizada de información del carrito. No se debe afirmar que se demostró modificación de carritos o acceso a información adicional si no se realizaron y documentaron esas pruebas.
