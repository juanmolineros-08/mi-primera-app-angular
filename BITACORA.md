# Bitácora - Mi primera aplicación Angular

Nombre: Juan David Molineros
Tutorial: Your first Angular app (https://angular.dev/tutorials/first-app)
Versión de Angular: 22.3
Servidor de datos: json-server 0.17.4

## Preparación

Se instaló Angular CLI y se creó el proyecto sin pruebas ni SSR, con CSS como hoja de estilos.

```bash
npm install -g @angular/cli
ng new first-app --style=css --ssr=false --skip-tests
cd first-app
ng serve
```

La aplicación queda disponible en http://localhost:4200.

## Lección 1 - Hello world

Se cambió el título de la pestaña a "Homes" en `index.html`. En `app.ts` la plantilla quedó con un solo `h1` que dice "Hello world!".

![Lección 1](docs/capturas/01-hello-world.png)

## Lección 2 - Componente Home

```bash
ng generate component home
```

Se creó el componente `Home` con el campo para filtrar por ciudad y el botón Search, y se agregó en la plantilla del componente raíz junto con el logo. También se copiaron los estilos globales de la lección.

![Lección 2](docs/capturas/02-home.png)

## Lección 3 - Componente HousingLocation

```bash
ng generate component housingLocation
```

Se creó el componente de la tarjeta de vivienda y se agregó dentro de `Home`. Por ahora solo muestra el texto "housing-location works!".

![Lección 3](docs/capturas/03-housing-location.png)

## Lección 4 - Interfaz

```bash
ng generate interface housinglocation
```

Se definió la interfaz `HousingLocation` con id, nombre, ciudad, estado, foto, unidades disponibles, wifi y lavandería. En `Home` se creó un objeto de prueba con esa forma. Visualmente la página no cambia.

![Lección 4](docs/capturas/04-interfaz.png)

## Lección 5 - Inputs

Se agregó en `HousingLocation` la propiedad `housingLocation` como `input.required<HousingLocation>()`, para que el componente reciba los datos desde el padre.

![Lección 5](docs/capturas/05-inputs.png)

## Lección 6 - Property binding

Desde `Home` se pasa el objeto con `[housingLocation]="housingLocation"`. La tarjeta ya recibe los datos.

![Lección 6](docs/capturas/06-property-binding.png)

## Lección 7 - Interpolación

La plantilla de la tarjeta muestra la foto, el nombre, la ciudad y el estado con `{{ }}`, y se agregaron sus estilos.

![Lección 7](docs/capturas/07-interpolacion.png)

## Lección 8 - Lista con @for

`Home` tiene ahora una lista de diez viviendas y la recorre con `@for` para dibujar una tarjeta por cada una.

![Lección 8](docs/capturas/08-for.png)

## Lección 9 - Servicio

```bash
ng generate service housingService
```

Los datos pasaron de `Home` a `HousingService`, que tiene los métodos `getAllHousingLocations()` y `getHousingLocationById()`. `Home` obtiene el servicio con `inject()`.

![Lección 9](docs/capturas/09-servicio.png)

## Lección 10 - Rutas

```bash
ng generate component details
```

Se creó `routes.ts` con dos rutas: la de inicio y `details/:id`. En `main.ts` se agregó `provideRouter(routes)` y en el componente raíz se cambió `<app-home>` por `<router-outlet>`. En la captura se navega a `/details/1` y se ve "details works!".

![Lección 10](docs/capturas/10-rutas.png)

## Lección 11 - Página de detalle

El componente `Details` lee el `id` de la ruta con `ActivatedRoute` y pide la vivienda al servicio. Cada tarjeta tiene un enlace "Learn More" con `routerLink`.

![Lección 11](docs/capturas/11-detalle.png)

## Lección 12 - Formulario

Se agregó un formulario reactivo con `FormGroup` y tres campos: nombre, apellido y correo. Al presionar "Apply now", el servicio escribe en la consola del navegador:

```
Homes application received: firstName: Ana, lastName: Prueba, email: ana.prueba@ejemplo.test.
```

Para la prueba se usaron datos ficticios.

![Lección 12](docs/capturas/12-formulario.png)

## Lección 13 - Búsqueda

`Home` guarda una lista filtrada aparte. El botón Search la filtra por ciudad sin distinguir mayúsculas de minúsculas, y con el campo vacío se muestran todas. En la captura se buscó "Chicago" y aparecen las dos viviendas de esa ciudad.

![Lección 13](docs/capturas/13-busqueda.png)

## Lección 14 - HTTP

Los datos se movieron a `db.json` y se sirven con json-server. `HousingService` los consulta con `fetch` y sus métodos pasaron a ser `async`.

```bash
npm run api
npm start
```

La API responde en http://localhost:3000/locations y la aplicación muestra las viviendas que llegan desde ahí.

![Lección 14](docs/capturas/14-app-final.png)

## Problemas encontrados

| Problema | Causa | Solución |
|---|---|---|
| El logo y el ícono de ubicación no cargaban | En un proyecto creado con `ng new` la carpeta `public` se sirve desde la raíz, y el tutorial usa rutas `/public/...` | Se cambiaron las rutas a `/logo.svg` y `/location-pin.svg` |
| `json-server --watch` no funcionaba con la versión más reciente | La versión 1 cambió las opciones de la línea de comandos | Se instaló la versión 0.17.4 como dependencia de desarrollo y se agregó el script `npm run api` |
| En la lección 6 la foto de la vivienda de prueba no aparece | El objeto de prueba apunta a una imagen que no existe en el proyecto | En la lección 8 se reemplaza por la lista real, que sí tiene fotos |

## Conclusiones

- Un componente agrupa su plantilla, sus estilos y su lógica. Los datos pasan de padre a hijo con `input()` y property binding.
- Con `@for` y la interpolación se generan listas a partir de un arreglo, sin repetir HTML.
- Sacar los datos a un servicio deja los componentes más simples y permite cambiar de dónde vienen los datos (arreglo fijo o API) sin tocar las pantallas.
- El router permite tener varias pantallas en una sola aplicación y leer parámetros de la URL.
- Los formularios reactivos manejan los valores del formulario desde la clase del componente.
