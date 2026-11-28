# Proyecto 3: Explotación controlada y mitigación de una vulnerabilidad

Proyecto que consiste en identificar, explotar de forma controlada y mitigar vulnerabilidades reales dentro de **OWASP Juice Shop**, una aplicación web intencionalmente insegura, mantenida por OWASP con fines educativos.

## Objetivo

Analizar el mecanismo de autenticación de Juice Shop bajo un modelo de **defensa en profundidad**, identificando fallas concretas de programación segura, documentando su explotación de forma reproducible, e implementando mitigaciones directamente en el código fuente.

## Hallazgos trabajados

1. **SQL Injection en login** (`routes/login.ts`) — CWE-89 / OWASP A03:2021-A07:2021. Permite evadir la autenticación sin conocer la contraseña real.
2. **Exposición de información en mensajes de error** (`server.ts`) — CWE-209 / OWASP A05:2021. Expone stack trace, consultas SQL y rutas del sistema ante excepciones no controladas.

Esta rama (`main`) contiene la **versión mitigada** de ambas fallas.

## Ramas del repositorio

- `main` — código con las mitigaciones aplicadas (versión final).
- `vulnerable-sqli` — demostración aislada de la falla de SQL Injection, con instrucciones de cómo revertir a la versión mitigada.
- `vulnerable-error-handling` — demostración aislada de la falla de exposición de errores, con instrucciones de cómo revertir a la versión mitigada.

## Cómo correr el proyecto

Requisitos: Node.js y npm instalados.

```bash
git clone https://github.com/Ar1aM/Proyecto-OWASP-Juice-Shop.git
cd Proyecto-OWASP-Juice-Shop
npm install
npm run build
npm start
```

La aplicación queda disponible en `http://localhost:3000`.

Para reproducir cualquiera de las dos fallas, cambiar a la rama correspondiente (`git checkout vulnerable-sqli` o `git checkout vulnerable-error-handling`) y seguir las instrucciones de su propio README.

## Advertencia

Esta aplicación es intencionalmente vulnerable. No desplegar en redes públicas ni en entornos accesibles desde internet — su uso es exclusivamente educativo y en entorno aislado.
