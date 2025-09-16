# Sección de Carrusel de Productos en Shopify

Esta sección es un fragmento de Liquid (`.liquid`) para tiendas Shopify que te permite mostrar una colección de productos en un diseño de cuadrícula (grid) o en un carrusel con scroll horizontal. Está diseñada para ser flexible, moderna y completamente configurable a través del editor de temas de Shopify.

### Características Principales

* **Dos Modos de Visualización:** Elige entre una cuadrícula tradicional (grid) o una fila con scroll horizontal, ideal para móviles.
* **Efecto Hover Avanzado:** Al pasar el cursor sobre un producto, la imagen cambia automáticamente a través de todas las imágenes de la galería del producto, creando una experiencia visual dinámica.
* **Configuración Flexible:** Personaliza la cantidad de productos a mostrar, el número de columnas por dispositivo (escritorio y móvil) y habilita o deshabilita el carrusel de scroll.
* **Optimización para Dispositivos Móviles:** La sección se adapta perfectamente a diferentes tamaños de pantalla, asegurando una visualización óptima en cualquier dispositivo.

---

### Estructura de la Sección

La sección está compuesta por dos partes principales: el código Liquid y el esquema JSON para la configuración.

#### Código Liquid

El archivo de la sección (`.liquid`) contiene el HTML, CSS y el JavaScript necesario.

* **HTML:** Estructura las tarjetas de producto con un contenedor especial para el carrusel de imágenes (`image-track`).
* **CSS:** Los estilos son modulares. Hay estilos globales para las tarjetas de producto, y estilos específicos que se activan según si el modo de **scroll horizontal** está habilitado o no.
* **JavaScript:** Un script simple y eficiente que gestiona el efecto de `hover` en las imágenes. Calcula la cantidad de imágenes por producto y las anima en un bucle al pasar el cursor.

#### Esquema de Configuración (JSON)

El bloque `{% schema %}` al final del archivo define todas las opciones personalizables que aparecerán en el editor de temas de Shopify, como:

* **`collection`**: Para seleccionar la colección de productos.
* **`enable_horizontal_scroll`**: Un checkbox para alternar entre el modo grid y el modo carrusel.
* **`products_to_show`**: Un rango para definir el límite de productos.
* **`rows_to_display`**, **`columns_desktop`**, **`columns_mobile`**: Controles para la vista de cuadrícula.

---

### Instalación y Uso

Para usar esta sección en tu tienda Shopify, sigue estos pasos:

1.  En tu panel de administración, navega a **Tienda online > Temas**.
2.  Busca el tema que deseas editar y haz clic en **Acciones > Editar código**.
3.  En el directorio `Sections`, haz clic en **Add a new section** y crea un archivo llamado `product-scroll-dev.liquid`.
4.  Copia y pega el código completo de la sección (`liquid` y `schema` incluidos) en el nuevo archivo.
5.  Guarda el archivo.
6.  Ahora, ve al **Personalizador del tema** y, en cualquier página de tu tienda, podrás agregar esta nueva sección llamada **"Product Scroll"**.
7.  Configura las opciones según tus preferencias desde el panel lateral.

---

### Notas Técnicas

El efecto de `hover` utiliza un `setInterval` en JavaScript para cambiar las imágenes. Esto permite una transición fluida por todas las imágenes del producto. Ten en cuenta que en dispositivos móviles, donde el `hover` no existe, este efecto no se activará, pero la funcionalidad principal de la sección permanece intacta.

El `padding` y el `margin` están configurados de manera responsiva para garantizar que la sección se vea bien en todas las resoluciones de pantalla.