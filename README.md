# 🥚 ¿Qué huevo eres del cartón? — Cuestionario

Mini juego de personalidad para el equipo de la bodega (Central de Abasto CDMX). 40 preguntas originales en 4 niveles, con recolección de huevos, gallinita de progreso y un resultado que eclosiona 🐣. Sitio 100% estático servido con **GitHub Pages**.

## Qué hace

El trabajador escanea un QR, deja su nombre y correo, juega los 4 niveles, escribe sus mensajes para Don Chepo y José Manuel, y ve en pantalla su arquetipo con fortalezas y tips de trabajo en equipo. Al terminar, el sitio envía la respuesta al backend (Google Apps Script), que guarda los datos, le manda al participante un correo HTML con su análisis y genera un PDF con análisis de IA para el coordinador.

## Configuración

En `index.html`, al inicio del bloque `<script>`, pega la URL de tu implementación de Apps Script:

```js
const URL_BACKEND = "https://script.google.com/macros/s/XXXXX/exec";
```

Después activa GitHub Pages: **Settings → Pages → Deploy from a branch → main / (root)**.

## Seguridad

Este repositorio **no contiene ningún secreto** y puede ser público sin riesgo: ni PIN ni llaves de API. Esos valores viven exclusivamente en las Propiedades del script de Google Apps Script. Nunca agregues llaves a este repo.

## Repos hermanos

El panel de resultados (protegido con PIN) vive en el repo `resultados-huevo`. El backend no vive en GitHub: es un Google Apps Script vinculado a la hoja de cálculo del coordinador.
