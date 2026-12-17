# twitter-localstorage

**Lista de "tweets" que se guarda en el navegador con `localStorage`.**

Una app de una sola página para añadir y borrar entradas de texto. Cada "tweet" se pinta en una lista y se persiste en `localStorage` como un array de cadenas, así que sobrevive a recargas y cierres del navegador sin backend, sin base de datos y sin red.

A pesar del nombre, no hay ninguna integración con Twitter/X: no se usa su API, no hay autenticación ni peticiones de red. "Tweet" es solo el nombre que recibe cada ítem de la lista. El objetivo del proyecto es practicar el ciclo de vida del DOM y la persistencia local.

- Frontend: HTML5 + JavaScript vanilla, sin frameworks ni bundler
- Estilos: normalize.css 3.0.2, Skeleton 2.0.4 y un `custom.css` propio (todo vendorizado)
- Persistencia: `localStorage`, clave `tweets`, array de cadenas
- Estado: demo/ejercicio (repositorio de tres commits), sin tests ni build
- Red: ninguna; la app funciona sin conexión una vez cargada

## Tabla de contenidos

- [Características](#características)
- [Stack y arquitectura](#stack-y-arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo funciona](#cómo-funciona)
- [Datos en localStorage](#datos-en-localstorage)
- [Interfaz](#interfaz)
- [Requisitos](#requisitos)
- [Puesta en marcha](#puesta-en-marcha)
- [Uso](#uso)
- [Casos límite y comportamiento real](#casos-límite-y-comportamiento-real)
- [Pruebas manuales](#pruebas-manuales)
- [Solución de problemas](#solución-de-problemas)
- [Seguridad y privacidad](#seguridad-y-privacidad)
- [Limitaciones y próximos pasos](#limitaciones-y-próximos-pasos)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

## Características

- **Añadir entradas**: formulario con `textarea` y botón Agregar; el envío se intercepta con `preventDefault`.
- **Borrado por ítem**: cada `<li>` lleva un enlace `X` a la derecha que elimina la entrada del DOM y del almacenamiento.
- **Persistencia real**: al recargar, `DOMContentLoaded` reconstruye la lista desde `localStorage`.
- **Sin backend**: todo ocurre en el navegador; no hay rutas, ni servidor, ni peticiones.
- **Sin inyección de HTML**: los textos se insertan con `innerText`, no con `innerHTML`, así que un `<script>` escrito en el textarea se muestra como texto.
- **Rejilla responsive**: Skeleton aporta el contenedor de 960 px y dos columnas de seis que se apilan en móvil.
- **Cero dependencias instalables**: las tres hojas de estilo están en `assets/css`, sin CDN ni `npm`.

## Stack y arquitectura

| Capa | Tecnología | Notas |
| --- | --- | --- |
| Marcado | HTML5 | `index.html`, 37 líneas; solo una vista |
| Estilos | normalize.css 3.0.2 + Skeleton 2.0.4 + `custom.css` | Vendorizados en `assets/css`; `custom.css` son 13 líneas |
| Lógica | JavaScript vanilla (ES5/ES6) | `assets/js/app.js`, 115 líneas; funciones globales |
| Persistencia | Web Storage API (`localStorage`) | Clave `tweets`; `JSON.stringify` / `JSON.parse` |
| Red / backend | Ninguno | No hay `fetch`, ni API de Twitter, ni servidor |

```mermaid
flowchart TD
    A["submit del formulario"] --> B["agregarTweet(e)"]
    B --> C["Crea li con texto + enlace X"]
    C --> D["#lista-tweets.appendChild(li)"]
    B --> E["agregarTweetLocalStorage(tweet)"]
    E --> F[("localStorage['tweets'] = JSON array")]

    G["DOMContentLoaded"] --> H["localStorageListo()"]
    H --> I["obtenerTweetsLocalStorage()"]
    I --> F
    I --> J["Un li por cada cadena guardada"]

    K["click en X"] --> L["borrarTweet(e)"]
    L --> M["li.remove() del DOM"]
    L --> N["borrarTweetLocalStorage(innerText)"]
    N --> F
```

No hay estado en memoria: la única fuente de verdad duradera es `localStorage`, y el DOM es una proyección suya que se reconstruye al cargar. En cada operación se vuelve a leer el array completo, se modifica y se reescribe entero.

## Estructura del proyecto

```text
twitter-localstorage/
├── index.html                 # Formulario, lista y carga de estilos y script
├── assets/
│   ├── css/
│   │   ├── normalize.css      # normalize.css v3.0.2 (MIT), vendorizado
│   │   ├── skeleton.css       # Skeleton V2.0.4 (MIT), vendorizado
│   │   └── custom.css         # Ajustes propios: centrado de títulos, X roja a la derecha
│   └── js/
│       └── app.js             # Alta, listado inicial y borrado con localStorage
└── README.md
```

| Fichero | Líneas | Responsabilidad |
| --- | --- | --- |
| `index.html` | 37 | Contenedor Skeleton, formulario `#formulario`, `textarea#tweet`, `#lista-tweets` y carga de `app.js` al final del `body` |
| `assets/css/normalize.css` | 426 | Reset de estilos base (v3.0.2) |
| `assets/css/skeleton.css` | 418 | Grid de 12 columnas, tipografía, botones y utilidades (V2.0.4) |
| `assets/css/custom.css` | 13 | `h1`/`h2` centrados, margen superior de `#contenido` y estilo de `.borrar-tweet` |
| `assets/js/app.js` | 115 | `eventListeners`, `agregarTweet`, `borrarTweet`, `localStorageListo`, `agregarTweetLocalStorage`, `obtenerTweetsLocalStorage`, `borrarTweetLocalStorage` |

Las rutas son relativas (`assets/css/...`, `assets/js/app.js`), así que funciona en la raíz de un dominio o en un subdirectorio. El script se carga al final del `body` sin `defer`.

## Cómo funciona

Alta de una entrada:

1. El `submit` de `#formulario` dispara `agregarTweet`, que hace `preventDefault()` para no navegar.
2. Se lee `document.getElementById('tweet').value` sin recortar ni validar.
3. Se crea un `<a class="borrar-tweet">X</a>` y un `<li>` cuyo `innerText` es el texto del textarea.
4. Se añade el enlace al `li` y el `li` a `#lista-tweets`.
5. Se llama a `agregarTweetLocalStorage`: lee el array actual, hace `push` del texto y reescribe la clave `tweets` con `JSON.stringify`.

Carga inicial:

1. `eventListeners()` se ejecuta en cuanto se evalúa el script y registra `DOMContentLoaded`, `submit` y el `click` delegado de la lista.
2. Al dispararse `DOMContentLoaded`, `localStorageListo` pide los tweets a `obtenerTweetsLocalStorage`, que devuelve `[]` si la clave no existe o el array parseado si existe.
3. Por cada cadena se crea el mismo par `li` + `X` y se añade a la lista, en el mismo orden en que se guardaron.

Borrado:

1. El `click` en `#lista-tweets` llega a `borrarTweet`, que comprueba `e.target.className === 'borrar-tweet'`.
2. Si coincide, elimina el `li` padre del DOM y llama a `borrarTweetLocalStorage(e.target.parentElement.innerText)`.
3. `borrarTweetLocalStorage` recorta el último carácter del texto (la `X`), busca coincidencias exactas en el array y las elimina con `splice`, y reescribe la clave.

Funciones de `app.js`:

| Función | Entrada | Efecto |
| --- | --- | --- |
| `eventListeners()` | — | Registra `submit`, el `click` de la lista y `DOMContentLoaded` |
| `agregarTweet(e)` | evento `submit` | Crea `li` + `X`, lo añade al DOM y guarda el texto |
| `borrarTweet(e)` | evento `click` | Si el destino tiene la clase `borrar-tweet`, quita el `li` y el registro |
| `localStorageListo()` | — | Pinta las entradas guardadas al cargar la página |
| `agregarTweetLocalStorage(tweet)` | string | `push` al array y `setItem('tweets', ...)` |
| `obtenerTweetsLocalStorage()` | — | `getItem` + `JSON.parse`, con `[]` cuando la clave es `null` |
| `borrarTweetLocalStorage(tweet)` | string con `X` al final | Recorta la `X`, elimina coincidencias y reescribe |

La creación del `li` y del enlace está duplicada en `agregarTweet` y en `localStorageListo`: un cambio de marcado hay que hacerlo en los dos sitios.

## Datos en localStorage

| Aspecto | Valor |
| --- | --- |
| Origen | `window.localStorage` |
| Clave | `tweets` |
| Formato | JSON array de cadenas |
| Identificador de cada ítem | Ninguno; se identifica por su texto |
| Marcas de tiempo | Ninguna |
| Operaciones usadas | `getItem`, `setItem` (nunca `removeItem` ni `clear`) |

Ejemplo del contenido de la clave tras añadir dos entradas:

```json
["Hola mundo", "Segundo tweet"]
```

Detalles del modelo:

- Es un array plano de strings, no de objetos: no hay `id`, ni fecha, ni autor. Eso hace que dos entradas idénticas sean indistinguibles.
- Se añade al final (`push`), así que las entradas más nuevas quedan abajo, no arriba.
- Borrar la última entrada deja `[]` guardado; la clave no se elimina, y `getItem` seguirá devolviendo `"[]"` en lugar de `null`.
- La clave `tweets` es global para el origen: cualquier otra página servida en el mismo host y puerto comparte ese espacio y puede leer o sobrescribir el array.
- `JSON.parse` se llama sin `try/catch`. Si el valor guardado no es JSON válido (por ejemplo, porque otra página del mismo origen escribió basura), la excepción corta la carga y la lista no se pinta; al añadir, el `li` se inserta en el DOM pero el guardado falla.

## Interfaz

| Control | Elemento | Comportamiento |
| --- | --- | --- |
| Campo de texto | `textarea#tweet` | Sin `maxlength`, sin `required`, sin `placeholder` |
| Agregar | `input[type=submit].button-primary` | Envía `#formulario`; el JS cancela la navegación y añade la entrada |
| Lista | `#lista-tweets` | Un `<li>` por entrada, en orden de inserción |
| Borrar | `a.borrar-tweet` | Texto `X`, rojo y flotado a la derecha; borra esa fila |
| Título | `h1` "Local Storage" | Estático |
| Columna derecha | `h2` "Mis Tweets" | Estático |

Detalles de presentación:

- El layout usa `container` y dos `six columns` de Skeleton: a partir de 550 px van lado a lado, por debajo se apilan.
- `custom.css` solo centra `h1`/`h2`, añade `margin-top: 40px` a `#contenido` y estiliza `.borrar-tweet`.
- Los textos de la interfaz están mezclados: los títulos y botones en español, el encabezado de la página y el `title` en inglés.
- El formulario tiene `action="#"` y un `label` vacío extra antes del `textarea`; el primero, `label for="tweet"`, sí apunta al campo.
- No hay estado de "lista vacía": si no hay entradas simplemente no se pinta nada.

## Requisitos

| Componente | Detalle |
| --- | --- |
| Navegador | Cualquiera con `localStorage`, `JSON`, `classList` y `Element.remove` (todos los actuales; IE11 no soporta `remove`) |
| Servidor | Opcional; sirve cualquier servidor de estáticos o abrir el HTML |
| Node, npm, PHP, base de datos | No se necesitan |
| Red | No se necesita después de descargar el repositorio |

No hay `package.json` ni proceso de build: los ficheros que hay son los que se sirven.

## Puesta en marcha

1. Clona el repositorio:

   ```bash
   git clone https://github.com/jsersan/twitter-localstorage.git
   cd twitter-localstorage
   ```

2. Sirve la carpeta y abre la página:

   ```bash
   python3 -m http.server 8000
   ```

   Visita `http://localhost:8000/`. También funciona abriendo `index.html` con doble clic, pero conviene usar `http://` porque el comportamiento de `localStorage` en `file://` cambia entre navegadores: en algunos se comparte entre ficheros locales y en otros se bloquea, y entonces la lista no persiste.

3. Prueba el ciclo completo: escribe algo, pulsa Agregar, recarga y comprueba que sigue ahí.

Despliegue: cualquier hosting estático (GitHub Pages, Netlify, Vercel, un Apache cualquiera). No hay rutas absolutas ni reescrituras.

## Uso

1. Escribe en el campo de texto y pulsa Agregar: la entrada aparece abajo a la derecha con una `X`.
2. Repite para añadir más; cada nueva entrada se coloca al final de la lista.
3. Pulsa la `X` de una entrada para borrarla del DOM y del almacenamiento.
4. Recarga la página: se reconstruyen las entradas guardadas.
5. Para empezar de cero, borra las entradas una a una o vacía la clave desde las herramientas del navegador (Application → Local Storage → `tweets`).

El campo no se limpia después de agregar: el texto sigue en el `textarea` y hay que borrarlo a mano para escribir otra entrada.

## Casos límite y comportamiento real

| Caso | Qué pasa | Por qué |
| --- | --- | --- |
| Entrada vacía | Se crea un `<li>` sin texto con su `X` y se guarda `""` | No hay validación ni `trim` |
| Texto repetido | Se permiten duplicados sin aviso | No hay deduplicación ni `id` |
| Borrar con duplicados | Puede eliminar más de una entrada del almacenamiento | `forEach` recorre el array mientras `splice` lo muta; con tres `"a"`, un solo clic deja dos `<li>` en pantalla y una sola entrada guardada, así que tras recargar desaparecen dos |
| Texto que acaba en `X` | Se borra bien | `innerText` termina en la `X` del enlace y `substring` quita solo ese último carácter |
| Texto con saltos de línea | Se guarda con ellos, pero el borrado depende de cómo normalice `innerText` el navegador | Se identifica la entrada por el texto renderizado, no por un identificador |
| `class` extra en el enlace | El borrado no se dispara | La comparación es `e.target.className === 'borrar-tweet'`, exacta |
| Clic en el `li` (fuera de la X) | No hace nada | El handler solo actúa sobre `.borrar-tweet` |
| Datos corruptos en `tweets` | La carga falla y la lista aparece vacía; al agregar, el `li` se pinta pero no se guarda | `JSON.parse` sin `try/catch` |
| Cuota llena | `setItem` lanza `QuotaExceededError` no controlada | No hay manejo del error de almacenamiento |
| Modo incógnito o almacenamiento bloqueado | La escritura puede fallar o no persistir al cerrar | Política del navegador |
| Otra app en el mismo origen | Comparte la clave `tweets` | `localStorage` está particionado por origen, no por página |
| Navegación normal del formulario | No ocurre: se cancela con `preventDefault` | Salvo que JavaScript falle al cargar, y entonces el `submit` navega a `#` |

El borrado se basa en el texto visible, no en un índice ni en un id, y por eso el "quitar la última letra" (`substring(0, tweet.length - 1)`) es la pieza más frágil del proyecto: cualquier cambio en el marcado del `li` (un icono extra, un espacio, un contador) rompe la correspondencia entre DOM y almacenamiento.

## Pruebas manuales

No hay tests automatizados. Lista de comprobaciones:

| # | Caso | Resultado esperado |
| --- | --- | --- |
| 1 | Cargar sin datos | Página con el formulario y la lista vacía, sin errores en consola |
| 2 | Agregar "Hola" | Aparece un `<li>` con "Hola" y una `X` roja |
| 3 | Recargar | "Hola" sigue en la lista |
| 4 | Agregar dos entradas | Se muestran en orden de inserción |
| 5 | Borrar una | Desaparece de la lista y no vuelve tras recargar |
| 6 | Borrar todas | Lista vacía; `localStorage.tweets` vale `"[]"` |
| 7 | Agregar vacío | `<li>` vacío con `X`; se guarda `""` |
| 8 | Agregar `<b>hola</b>` | Se muestra literal, no en negrita |
| 9 | Tres entradas "a" y borrar una | Comprobar la desincronización descrita en casos límite |
| 10 | Editar `tweets` a `"no-json"` y recargar | La lista no se pinta y la consola muestra `SyntaxError` |

Comprobación del almacenamiento desde la consola del navegador:

```js
JSON.parse(localStorage.getItem('tweets'))
localStorage.getItem('tweets')
localStorage.removeItem('tweets')   // reinicio manual
```

## Solución de problemas

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| Al recargar no hay nada | Abriste el HTML como `file://` y el navegador aísla o bloquea el almacenamiento | Sirve por `http://` con `python3 -m http.server` |
| Los datos no persisten al cerrar el navegador | Modo incógnito, almacenamiento bloqueado o limpieza automática | Usa una ventana normal y revisa la configuración del navegador |
| La lista sale vacía pero hay datos | `tweets` no es JSON válido | Mira la consola; corrige o borra la clave desde Application → Local Storage |
| Al agregar no aparece nada | Error de JS anterior (ruta del script, `JSON.parse` roto) | Revisa la consola y que `assets/js/app.js` carga con 200 |
| El botón Agregar recarga la página | El JS no se cargó; el `submit` sigue su curso a `action="#"` | Comprueba la ruta del script y la consola |
| La `X` no borra | El clic no cae en un elemento con `class` exactamente `borrar-tweet` | Verifica que el enlace no tenga clases añadidas |
| Se borran entradas de más | Textos duplicados y `splice` dentro de `forEach` | Evita duplicados o corrige el borrado (ver próximos pasos) |
| Los estilos no se aplican | Rutas de `assets/css` rotas o carpeta movida | Mantén la estructura `assets/css` y `assets/js` |
| Las entradas desaparecen en otro navegador o dispositivo | `localStorage` es local a cada navegador y perfil | Es por diseño; requiere backend para sincronizar |

## Seguridad y privacidad

| Punto | Situación actual | Recomendación |
| --- | --- | --- |
| XSS en el listado | Se usa `innerText`, así que el HTML escrito se muestra como texto | Mantenerlo; evitar `innerHTML` al añadir metadatos |
| Contenido almacenado | `localStorage` no cifra: cualquier script del mismo origen puede leerlo | No guardar datos sensibles; asumir que es legible |
| Origen compartido | La clave `tweets` es visible y escribible por otras páginas del mismo origen | Usar una clave con prefijo propio o un `namespace` |
| Datos de ejemplo | No hay datos personales ni telemetría; no se envía nada a ningún servidor | Sin cambios |
| Integridad | Se confía en el JSON guardado; no hay validación de forma | Validar con `Array.isArray` y `typeof` antes de pintar |
| Dependencias | CSS vendorizados y congelados; sin CDN | Revisar versiones si se actualizan |

No hay cookies, ni analítica, ni peticiones externas. Todo lo que se escribe se queda en el perfil del navegador de quien lo usa, y se pierde al limpiar los datos de navegación.

## Limitaciones y próximos pasos

Limitaciones conocidas:

- No hay edición de entradas ni marcas de tiempo; solo alta y borrado.
- El borrado identifica por texto y recorta el último carácter, lo que lo hace frágil ante cambios de marcado y problemático con duplicados.
- Sin validación: se aceptan entradas vacías y cadenas larguísimas.
- `JSON.parse` sin `try/catch` y sin validar la forma del array.
- Sin manejo de `QuotaExceededError` ni de almacenamiento bloqueado.
- La creación de nodos está duplicada en dos funciones.
- Sin tests, sin lint, sin CI y sin build.
- Sin `removeItem` ni acción de "borrar todo".
- Accesibilidad mejorable: la `X` es un `<a>` sin `href` (no recibe foco ni se activa con teclado), no tiene `aria-label`, hay un `label` vacío duplicado y no hay anuncio del número de entradas.
- `Element.remove` deja fuera a navegadores muy antiguos; `classList` se asigna como string completo, lo que sobrescribe clases previas.
- Interfaz mezclando español e inglés.

Ideas para continuar:

1. Guardar objetos `{ id, text, createdAt }` y borrar por `id` en lugar de por texto.
2. Reutilizar una única función `crearTweet(tweet)` para alta y render inicial.
3. Envolver el parseo en `try/catch`, validar con `Array.isArray` y avisar en la interfaz si los datos están corruptos.
4. Rechazar o recortar entradas vacías y limitar la longitud.
5. Añadir edición, contador de caracteres y "borrar todo" con confirmación.
6. Convertir la `X` en `<button>` con `aria-label="Eliminar"` y foco visible.
7. Migrar a objetos y añadir tests de las funciones de almacenamiento con Vitest o Jest y un `localStorage` simulado.

## Contribuir

1. Haz fork y crea una rama descriptiva (`fix/borrado-duplicados`, `feat/ids`).
2. Mantén el proyecto sin dependencias de build salvo que el cambio lo justifique.
3. Prueba los casos de [Pruebas manuales](#pruebas-manuales) que afecten a tu cambio, sobre todo los de duplicados y datos corruptos.
4. Abre el PR contra `main` explicando el qué y el porqué.

Los issues del repositorio están habilitados para dudas y propuestas.

## Licencia

El repositorio no incluye un archivo de licencia propio, así que el código de la aplicación no concede permiso explícito de uso, modificación ni redistribución más allá de lo que permita la plataforma. Las hojas vendorizadas sí tienen la suya: normalize.css v3.0.2 y Skeleton V2.0.4 se distribuyen bajo licencia MIT, según sus propias cabeceras. Si vas a reutilizar el proyecto, contacta con el autor o añade una licencia; MIT encaja con el tamaño y el propósito.

Autor: [jsersan](https://github.com/jsersan) · Repositorio: [github.com/jsersan/twitter-localstorage](https://github.com/jsersan/twitter-localstorage)
