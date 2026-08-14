# VM Servicios Metalúrgicos — sitio nuevo

## Cómo reemplazar los placeholders por fotos reales

Cada foto pendiente está marcada en el código como un bloque `<div class="ph" data-label="Foto — Categoría">`.
Para reemplazarlo por una foto real:

1. Guardá la imagen dentro de `assets/particulares/<categoria>/` o `assets/petroleros/<categoria>/` según corresponda (ya están las carpetas creadas).
2. En el HTML, cambiá el bloque:
   ```html
   <div class="ph" data-label="Foto — Portones"></div>
   ```
   por:
   ```html
   <img src="assets/particulares/portones/portones-01.jpg" alt="Portón corredizo automatizado fabricado por VM Servicios Metalúrgicos">
   ```
3. Repetí esto por cada foto. El resto del diseño (tamaños, bordes, grilla) ya está resuelto por el CSS — no hace falta tocar nada más.

## Estructura del proyecto

```
site/
├── index.html          Inicio
├── particulares.html   Galería filtrable — Servicios Particulares
├── petroleros.html      Galería filtrable — Servicios Petroleros
├── contacto.html        Contacto + mapa
├── css/styles.css       Todos los estilos
├── js/main.js           Menú, scroll, contadores, filtros, FAQ
└── assets/              Carpetas listas para las fotos, separadas por rubro y categoría
```

## Pendientes / a definir juntos
- Reemplazar todas las fotos placeholder por las reales (organizadas por categoría).
- Revisar el logo: por ahora hay una "M" genérica en el header — se puede reemplazar por el logo real en PNG/SVG.
- Confirmar si el número de WhatsApp (+54 299 409-4672) es el correcto en todos los botones.
