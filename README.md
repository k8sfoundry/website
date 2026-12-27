# Web de k8sfoundry.eu (v9 · Selector doble Atlas: Tema + Efectos)

Esta versión mantiene la base **Atlas / Topología** (sin la variante compacta/zero-scroll) y separa la prueba en **dos combos mínimos** arriba a la izquierda:

1. **Tema / Color (`data-theme`)**
   - `light-pure`: Blanco / Atlas Claro
   - `light-blue`: Azul Claro (Ice / Sky)
   - `mid-stone`: Medio · Papel Mineral
   - `mid-slate`: Medio · Pizarra Suave
   - `dark-slate`: Negro · Grafito Mate
   - `dark-abyss`: Negro · Abismo Profundo (con acento cían)
   - `dark-terminal`: Negro · Carbón & Ámbar

2. **Efecto / Animación (`data-effect`)**
   - `none`: Puro (Sin efectos)
   - `hover`: Foco (Hover dims rest)
   - `zones`: Zonas (Foundation vs. Guardrails)
   - `pulse`: Pulso / Radar en KF
   - `flow`: Flujo en conectores (líneas animadas)
   - `combo`: Combo (Zonas + Foco + Pulso + Flujo)

Los dos valores se guardan en `localStorage`, NO usan cookies y NO afectan a `Impressum` ni `Datenschutz`.

Para quitarlo al final:
1. Borra `<div class="design-picker-wrap">...</div>` y el `<script>` al final de `_layouts/default.html`.
2. Deja en `assets/style.css` solo el bloque del tema y efecto elegidos.
