# Especificación de Requisitos de Software (SRS)
## Proyecto: Galería de Perros

---

## 1. Introducción
### 1.1 Propósito
Este documento define los requisitos funcionales, no funcionales y técnicos de la aplicación web **Galería de Perros**, una interfaz interactiva que permite a los usuarios visualizar fotografías aleatorias de perros, filtrarlas por raza o subraza, y cargar imágenes adicionales de forma dinámica.

### 1.2 Alcance
La aplicación es una solución *Single Page Application* (SPA) ligera desarrollada en HTML5, Tailwind CSS y JavaScript puro (Vanilla JS) que consume datos en tiempo real desde la API pública **Dog CEO** (`https://dog.ceo/api`).

---

## 2. Requisitos Funcionales (RF)

### RF-01: Carga Inicial de la Galería
* **Descripción:** Al abrir o recargar la página, el sistema debe solicitar y mostrar automáticamente un lote inicial de **50 imágenes** aleatorias de perros de todas las razas disponibles.
* **Endpoint asociado:** `GET /breeds/image/random/50`

### RF-02: Carga y Poblado del Selector de Razas
* **Descripción:** Al iniciar la aplicación, se debe consultar el listado completo de razas y subrazas de la API para poblar el menú desplegable (`<select id="raza">`).
* **Reglas de negocio:**
  * Debe mantener como primera opción por defecto `"Todas las razas"` (con valor vacío `""`).
  * Las subrazas deben formatearse con la estructura `raza/subraza` en el valor interno y capitalizadas visualmente (ej. `Hound/afghan`).
  * El listado debe ordenarse alfabéticamente.
* **Endpoint asociado:** `GET /breeds/list/all`

### RF-03: Filtrado de Imágenes por Raza
* **Descripción:** Cuando el usuario seleccione una raza o subraza en el selector, el sistema debe limpiar la galería actual y cargar **50 nuevas imágenes** correspondientes exclusivamente a esa selección.
* **Reglas de negocio:** Si el usuario cambia de raza mientras una petición anterior sigue en curso, la petición previa debe cancelarse (`AbortController`) para evitar condiciones de carrera (*race conditions*).
* **Endpoint asociado:** `GET /breed/{raza}/images/random/50`

### RF-04: Visualización de Tarjetas de Imagen
* **Descripción:** Cada imagen obtenida debe renderizarse dentro de una tarjeta individual que contenga:
  * La fotografía del perro ajustada al contenedor (`object-cover`).
  * El nombre de la raza extraído directamente de la URL de la imagen, reemplazando guiones por espacios y capitalizando la primera letra.
  * Un atributo `alt` descriptivo para lectores de pantalla (`"Perro de raza {raza}"`).

### RF-05: Contador Dinámico de Resultados
* **Descripción:** La interfaz debe mostrar y actualizar en tiempo real un texto informativo sobre la galería con el formato: `{cantidad} imágenes · raza: {Raza seleccionada o "Todas"}`.

### RF-06: Carga Incremental sin Duplicados ("Traer 5 imágenes")
* **Descripción:** Al hacer clic en el botón **"Traer 5 imágenes"**, el sistema debe obtener y añadir hasta **5 fotografías nuevas** al final de la galería actual sin borrar las existentes.
* **Reglas de negocio:**
  * Ninguna de las imágenes agregadas debe estar ya presente en la galería actual.
  * Si la API devuelve imágenes repetidas, el sistema realizará hasta un máximo de **5 intentos** adicionales para completar el cupo de 5 fotos únicas.
  * Si tras los 5 intentos se consiguen menos de 5 imágenes nuevas (por ejemplo, en razas con pocas fotos en la base de datos), se agregará lo encontrado y se mostrará un aviso informativo al usuario (`"Solo se encontraron X fotos nuevas para esta raza."`).

### RF-07: Gestión de Estados de Carga
* **Descripción:** Mientras exista una petición de imágenes activa hacia la API:
  * Se mostrará el mensaje `"Cargando imágenes..."` en pantalla.
  * El botón **"Traer 5 imágenes"** permanecerá deshabilitado (`disabled`) para evitar múltiples envíos simultáneos.

### RF-08: Manejo de Errores y Recuperación
* **Descripción:** Si ocurre un fallo de red, un error HTTP o una respuesta inválida de la API (`status !== 'success'`), el sistema debe ocultar el estado de carga y desplegar una alerta visual con el detalle del error y un botón **"Reintentar"**.
* **Reglas de negocio del botón Reintentar:**
  * Si la galería está vacía, volverá a ejecutar la carga inicial de 50 imágenes.
  * Si falló al agregar 5 imágenes extras, reintentará únicamente esa acción conservando las fotos ya cargadas.
  * Si falló la carga inicial del listado de razas, volverá a solicitar el catálogo de razas.

---

## 3. Requisitos No Funcionales (RNF)

### RNF-01: Diseño Responsivo (Responsive Design)
* La cuadrícula de la galería debe adaptarse al ancho de la pantalla mediante Tailwind CSS:
  * **Móvil:** 1 columna (`grid-cols-1`).
  * **Tableta (`>= 640px`):** 2 columnas (`sm:grid-cols-2`).
  * **Escritorio (`>= 1024px`):** 4 columnas (`lg:grid-cols-4`).

### RNF-02: Rendimiento
* Todas las etiquetas `<img>` de la galería deben implementar carga diferida nativa (`loading="lazy"`) para optimizar el consumo de ancho de banda y el renderizado inicial del DOM.

### RNF-03: Accesibilidad (A11y)
* El documento debe declarar el idioma español (`lang="es"`).
* Todos los controles interactivos (`<select>`, `<button>`) deben contar con etiquetas asociadas (`<label>`) e indicadores visuales claros de foco (`focus-visible:outline`).
* Los mensajes dinámicos deben usar roles ARIA adecuados: `role="status"` para estados de carga/avisos y `role="alert"` para mensajes de error.

### RNF-04: Compatibilidad y Dependencias
* No requiere proceso de compilación (*build step*) ni backend propio.
* Depende exclusivamente de conexión a internet para cargar el CDN de **Tailwind CSS v4** y consumir la API REST de **Dog CEO**.