# Mentores de la Maestría y Especialización en Gestión de la Innovación, Universidad Icesi

Landing page de los mentores de la Maestría y la Especialización en Gestión de la Innovación. El resultado es un único archivo, `docs/index.html`, con fuentes, logo y fotos incluidos.

## Estructura

| Ruta | Contenido |
|---|---|
| `data/mentores.json` | Perfiles. El orden del archivo es el orden en la página |
| `data/config.json` | WhatsApp, mensaje, enlaces de los programas, director y mosaico de portada |
| `assets/fotos/` | Una foto por mentor, nombrada con su `slug` |
| `assets/hero.webp` | Imagen de portada en duotono |
| `assets/logo-icesi-negativo.svg` | Logo institucional |
| `src/build.py` | Genera la página. Los textos de las secciones están aquí |
| `src/style.css`, `src/app.js` | Estilos e interacción |
| `docs/index.html` | Página generada y publicable |

## Generar la página

Requiere Python 3 y Node.js.

```bash
npm install
npm run build
```

En Windows, si `python3` no existe, ejecuta `python src/build.py`.

No edites `docs/index.html` a mano: se sobrescribe en cada generación.

## Cambios frecuentes

- **Foto:** agrega `assets/fotos/<slug>.jpg`. Vertical 4:5 (640x800), ojos cerca del 38 % desde arriba. Mientras no exista, la tarjeta muestra las iniciales.
- **Mentor nuevo:** agrega su bloque en `data/mentores.json` y su foto en `assets/fotos/`.
- **WhatsApp:** campo `whatsapp` en `data/config.json`, con indicativo y sin `+` ni espacios.
- **Director:** el `slug` indicado en `director` siempre queda de último.

## Publicar con GitHub Pages

1. Crea un repositorio vacío en GitHub y sube el contenido de esta carpeta.
2. En el repositorio: **Settings > Pages > Deploy from a branch**, rama `main`, carpeta `/docs`.

Con el plan gratuito de GitHub, Pages requiere que el repositorio sea público.

## Pendientes antes de publicar

- **Fotos:** Revisar que las demás sean fotos reales de cada mentor.
- **Confirmar identidad en LinkedIn:** Ana Lucía Martínez, Fernando Camilo Fernández y Carla Baena, porque los nombres de sus perfiles no coinciden exactamente con la lista.
- **Ana Lucía Martínez:** verificar su cargo actual en Tecnoquímicas.
- **Autorización:** confirmar que los mentores aceptan que su perfil se publique.

## Estilo

- Son **mentores**, no profesores.
- Azul `#5454e9`, amarillo `#e4eb60`, Plus Jakarta Sans.
- Tarjetas y botones sin bordes redondeados.
- Banderas en SVG, sin emojis.

Dependencias: Plus Jakarta Sans (OFL-1.1), Phosphor Icons (MIT).
