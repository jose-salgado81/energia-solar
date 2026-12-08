# Energía Solar

Landing page estática para promover paneles solares. No requiere dependencias ni proceso de compilación.

## Publicar en Cloudflare Pages

1. Importa el repositorio `jose-salgado81/energia-solar` en Cloudflare Pages.
2. Selecciona **None** como framework preset.
3. Deja vacío el comando de compilación y usa `.` como directorio de salida.
4. Guarda y despliega.

La página de entrada es `index.html`; `products.html` muestra el panel bifacial PS-640W-B y enlaza a su ficha de producto en `producto-panel.html`. `about.html` presenta la distribuidora y al fabricante Tonalli, y `envios.html` describe envíos y garantía.

El botón **Buy now** lleva al checkout de demostración en `checkout.html`; no abre WhatsApp ni procesa pagos. Para aceptar compras reales, confirma precios y disponibilidad y conecta una pasarela de pago antes de publicar la tienda como funcional.

La página de producto incluye los precios unitarios por volumen de la lista proporcionada. Los importes están expresados en USD y antes de IVA.
