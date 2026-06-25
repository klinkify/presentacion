# Presentación Fly Growth · Currículum 2026 — Preparado para RECOPE

Presentación corporativa en formato **16:9 (1280×720)**, construida en HTML/CSS con la
identidad de **Fly Growth** y la estructura del "concepto estructural de presentación".
Contenido base: `curriculum-flygrowth-fapre.pdf` (versión ya dirigida al Fondo de Ahorro de RECOPE).

## Archivos

```
Presentación FAPRE - RECOPE/
├── index.html                                  ← la presentación (abrir en navegador)
├── Presentación Fly Growth 2026 - RECOPE.pdf   ← export listo para enviar
├── LÉEME.md                                     ← este archivo
└── assets/
    ├── logos/      logo Fly, ícono Fly, logo RECOPE
    ├── equipo/     mateo-2026.webp, lucas-2026.webp (fotos nuevas 2026)
    ├── clientes/   logotipos para prueba social
    └── graficos/   tramas de fondo
```

## Las 8 slides

1. **Portada** — Logo Fly + título de marca + logo RECOPE colocado en bloque "Preparado para".
2. **La agencia** — definición + diferencia + KPIs (16 / +45 / 3 países) + presencia.
3. **Qué hacemos** — 5 servicios (Estrategia, Branding, Growth, Desarrollo web, Contenido).
4. **Resultados** — 6 casos con métrica grande (Zarah Carter, Jamachi, Beta, Juana Casa, Entre Nous, +45 reseñas).
5. **Quiénes lideran** — Mateo Rendón y Lucas Viale con **fotos 2026** + capacidades del equipo.
6. **Por qué Fly Growth** — 3 razones.
7. **El desafío (RECOPE)** — slide oscura: "el reto no es financiero, es de percepción" + datos del Fondo + nuestro terreno.
8. **Cierre / contacto** — CTA + datos de contacto.

## Sistema de diseño (marca Fly)

- **Acento:** fucsia Fly `#E94073` · **Negro:** `#0E0B0C` · **Texto:** `#141414`
- **Tipografía:** **Satoshi** (Fontshare) en toda la presentación — Bold (700) títulos · Medium (500) subtítulos/labels · Regular (400) cuerpo. Es la tipografía original de marca Fly.
- Todo está parametrizado en variables CSS (`:root`) — para cambiar el acento, edita `--accent`.

## Cómo editarla y exportarla EN FIGMA

El objetivo es tenerla editable en Figma. Pasos:

1. En Figma, instala el plugin gratuito ****html.to.design****
   (Menú → Plugins → buscar "html.to.design").
2. Abre el plugin → pestaña **"Import with code / Upload"** → sube `index.html`
   (o pega el contenido). El plugin la convierte en **capas nativas editables** de Figma.
3. Importa cada slide a la página **"Presentacion"** de tu archivo
   `-Fly-Growth- Archivo de Proyecto`.
4. Desde ahí editas textos/colores y **exportas** con las herramientas nativas de Figma
   (Export → PDF / PNG / SVG).

> Nota: la tipografía **Satoshi** debe estar disponible en tu Figma. Es gratuita
> (Fontshare → fontshare.com/fonts/satoshi). Instalala en el sistema o activala en el
> archivo para que aparezcan los estilos Bold / Medium / Regular.

## Exportar a PDF directamente (sin Figma)

Abre `index.html` en Chrome → **Imprimir** → Destino "Guardar como PDF" →
Márgenes "Ninguno" → Tamaño/Orientación horizontal. Ya hay un PDF generado en esta carpeta.
