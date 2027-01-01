# Tienda Blushy Makeup & Beauty

Página de la tienda en línea de Blushy (Florencia, Caquetá).

- `index.html`: la página.
- `productos.json`: productos, precios y unidades disponibles. Se actualiza desde la caja de Blushy.
- `ref.json`: precios anteriores que se muestran tachados.
- `img/`: fotos de los productos, logo e íconos.
- `b3/`: la dirección de B3, la marca para hombre. Es la que se comparte: WhatsApp arma la tarjeta del enlace con los datos fijos de esa
  carpeta (logo y nombre de B3), sin abrir la tienda. Solo reenvía a `index.html`, que abre en B3 y deja `…/tienda/b3/` en la barra del navegador
  (`b3/#busos` abre una sección, `b3/#p-<código>` un producto). Los datos de la tarjeta de B3 están en `b3/index.html`; los de Blushy, en `index.html`.

B3 vive en la misma página. En la caja, los productos de hombre van en las categorías «B3 Perfumes», «B3 Busos», «B3 Pantalones», «B3 Correas»…
Cada categoría que empiece por «B3 » sale sola como sección de B3.
