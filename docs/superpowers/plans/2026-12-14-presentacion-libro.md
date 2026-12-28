# Presentación libro — Implementation Plan

> **For agentic workers:** Implementar en esta misma sesión (urgencia: evento mañana).

**Goal:** HTML fullscreen profesional para presentar «La furia de San Julián» en 15–20 min.

**Architecture:** Una página `presentacion/index.html` autocontenida (CSS+JS embebidos), imágenes en `presentacion/assets/`. Navegación por teclado y clic.

**Tech Stack:** HTML5, CSS (variables, tipografía Google Fonts), JS vanilla. Sin build.

## Global Constraints

- Sin Office; debe abrirse en cualquier navegador
- Sin `!important` en CSS
- Textos en español; autor de cubierta: Petrix Iesus
- Fotos a sangre; tipografía serif expresiva; paleta azul/dorado/blanco
- No arrancar servidores de app innecesarios; abrir archivo o servidor estático mínimo solo para la presentación

## Tasks

- [x] Spec y assets copiados
- [ ] Crear `presentacion/index.html` con ~16 slides
- [ ] Abrir en navegador Cursor y verificar
- [ ] Indicar al usuario sitios web para verla online
