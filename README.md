# Mi primera aplicación Angular - Homes

Aplicación del tutorial oficial "Your first Angular app" de angular.dev (https://angular.dev/tutorials/first-app).

Muestra una lista de viviendas, permite filtrarlas por ciudad, ver el detalle de cada una y llenar un formulario de solicitud. Los datos se leen de una API local con json-server.

La bitácora del proceso está en [BITACORA.md](BITACORA.md) y las capturas en `docs/capturas/`.

## Requisitos

- Node.js 22 o superior
- Angular CLI 22 (`npm install -g @angular/cli`)

## Cómo ejecutarla

```bash
npm install
npm run api
```

En otra terminal:

```bash
npm start
```

- API: http://localhost:3000/locations
- Aplicación: http://localhost:4200

## Estructura

```
src/app/
  app.ts                  componente raíz con el encabezado y el router-outlet
  routes.ts               rutas: inicio y /details/:id
  housinglocation.ts      interfaz HousingLocation
  housing-service.ts      servicio que consulta la API con fetch
  home/                   lista de viviendas y filtro por ciudad
  housing-location/       tarjeta de una vivienda
  details/                detalle y formulario de solicitud
db.json                   datos que sirve json-server
```

## Cambios respecto al tutorial

- Las imágenes se referencian como `/logo.svg` y `/location-pin.svg`, sin `/public`, porque en un proyecto creado con `ng new` la carpeta `public` se sirve desde la raíz.
- json-server se instaló como dependencia de desarrollo (versión 0.17.4) y se ejecuta con `npm run api`, en lugar de instalarlo de forma global.
