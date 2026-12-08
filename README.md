# dialogandoconelespejo.com

Web del libro **Dialogando con el Espejo. De la IA al SPI**, de Jorge G. Gosálvez Gosálvez.
Página única en HTML y CSS, sin dependencias ni compilación. Se publica en Netlify.

## Estructura

```
site/
  index.html          portada (todo el contenido y el CSS van en este fichero)
  gracias/index.html  página tras enviar el formulario de opinión
  img/portada.jpg     portada del libro (también se usa como imagen al compartir)
  robots.txt
  sitemap.xml
netlify.toml          publica la carpeta site/ sin comando de compilación
```

## Cómo hacer un cambio

1. Edita `site/index.html` (textos, enlaces, estilos).
2. Ábrelo en el navegador para revisarlo (doble clic en el fichero).
3. Haz commit y push a la rama `main`. Si el repositorio está conectado a Netlify, se publica solo
   en 1-2 minutos; si no, avisa a Ramón para que lo publique.

Para probar algo sin publicarlo, trabaja en otra rama y abre un pull request: Netlify genera una
vista previa con su propia dirección.

## Cosas que no hay que romper

- **Formulario «opinion-libro».** Lo recoge Netlify Forms. Mantén `name='opinion-libro'`,
  `data-netlify='true'` y el campo oculto `form-name`. Si cambias el nombre del formulario,
  Netlify lo trata como uno nuevo.
- **`<link rel="canonical">`, título y descripción** (en `<head>`): son los que salen en Google.
  La web está indexada; cambiar el título o la descripción cambia el resultado de búsqueda.
- **`robots.txt` y `sitemap.xml`**: si añades una página, súmala al sitemap y actualiza `lastmod`.
- **Imagen de compartir** (`og:image`): `img/portada.jpg`. Si la cambias, deja el mismo nombre o
  actualiza la etiqueta.
- **Dominio y DNS**: el dominio está en GoDaddy y apunta a Netlify. No se toca desde aquí.

## Enlaces que usa la web

- Amazon (libro): https://www.amazon.es/dp/8416473684
- Ficha en Cultiva tu IA: https://cultivatuia.com/libros/dialogando-con-el-espejo-gosalvez/
- Actividad UNED: https://extension.uned.es/actividad/idactividad/55605
