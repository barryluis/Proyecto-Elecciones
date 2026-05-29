# Muniscope · Elecciones municipales

Aplicacion web responsiva para consultar resultados municipales historicos y simular un pactometro de concejales para 2027.

## Estructura

- `public/index.html`: pantalla principal de la aplicacion.
- `public/styles.css`: estilos del concepto minimalista editorial.
- `public/app.js`: datos de ejemplo, render de graficos y logica del pactometro.
- `server.js`: servidor Node nativo para desarrollo y Railway.
- `package.json`: scripts de ejecucion.
- `railway.json`: configuracion de despliegue en Railway.

## Desarrollo local

```bash
npm start
```

La aplicacion quedara disponible en:

```bash
http://localhost:4173
```

## Despliegue en Railway

Railway detecta el proyecto con Nixpacks y ejecuta:

```bash
npm start
```

El servidor usa automaticamente `process.env.PORT`, asi que no requiere configuracion extra.

## Proximos datos reales

Los datos de ejemplo viven por ahora en `public/app.js`, dentro de `municipalities`. Cuando conectemos una fuente real, ese bloque se puede sustituir por una llamada a API o por archivos JSON generados desde datos oficiales.
