# Galería de tatuajes — Tapu Studio

La página espera estos archivos dentro de `imagenes/tatuajes/`:

- `tatuaje-01.jpg` … `tatuaje-12.jpg` (respaldo JPG)
- `tatuaje-01-600.webp` … `tatuaje-12-600.webp` (miniaturas)
- `tatuaje-01-1200.webp` … `tatuaje-12-1200.webp` (vista ampliada)

Los WebP se sirven mediante `<picture>`; el JPG es el respaldo. El paquete `tapu-studio-tatuajes-assets.zip` contiene los 36 archivos preparados. Extrae su contenido en la raíz del repositorio para que las imágenes queden en esta carpeta.

## Tamaños

En `index.html`, cada tarjeta tiene `data-size="grande|mediano|pequeño"`. Las nuevas fotos están inicialmente en `mediano`. Ajusta ese atributo cuando decidas el tamaño visual final. Hay una lista de referencia en un comentario junto a los filtros.

## Pendiente

Los originales de piercing y lobuloplastia continúan con sus rutas JPG existentes. Para servir WebP de esos trabajos hay que generar y subir sus variantes, conservando los JPG.
