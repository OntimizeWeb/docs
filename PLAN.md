# Plan: Documentación rama 18.x.x — Completar y crear secciones

## Contexto

La rama `18.x.x` del repositorio de docs se creó como rama huérfana a partir de `15.x.x-develop`. Todo el contenido y configuración sigue referenciando v15. La versión 18 supone una migración mayor: Angular 15→18, Material Design 2→3, componentes standalone, eliminación de flex-layout, nuevos tokens CSS `--mat-sys-*`/`--o-*`, y Material Symbols en lugar de Material Icons. El MIGRATION_GUIDE.md del core (1306 líneas en español) y los CHANGELOGs de cada librería contienen todo el contenido técnico ya redactado. Los pasos intermedios del changelog que no se reflejen en la ultima version no tenerlos en cuenta ya que no son funcionales

La documentacion debe estar redactada en ingles


---

## Archivos críticos a modificar / crear

| # | Acción | Archivo |
|---|---|---|
| 1 | Modificar | `_config.yml` |
| 2 | Modificar | `docs/aditional-information/migration-page.md` |
| 3 | Crear | `docs/aditional-information/21-migrations-to-18.md` |
| 4 | Crear | `docs/aditional-information/22-whats-new-18.md` |
| 5 | Reescribir | `docs/customization/20-theming.md` |
| 6 | Actualizar | `docs/customization/23-icons.md` |
| 7 | Actualizar | `docs/aditional-information/52-versions.md` |
| 8 | Actualizar | `docs/guide/17-add-to-project.md` |
| 9 | Actualizar | `docs/guide/13-routing.md` |
| 10 | Actualizar | `docs/extra-components/installation.md` |
| 11 | Actualizar | `docs/addons/ontimize_web_ngx_charts/general/` (instalación/overview) |
| 12 | Actualizar | `docs/addons/ontimize_web_ngx_filemanager/general/` |
| 13 | Actualizar | `docs/addons/ontimize_web_ngx_report/general/` |
| 14 | Actualizar | `docs/addons/ontimize_web_ngx_gallery/general/` |

---

## Fases de implementación

### Fase 1 — Configuración base (desbloqueante para el resto)

**`_config.yml`**
- `description`: "Welcome to the Ontimize v15 documentation!" → "Welcome to the Ontimize Web NGX v18 documentation!"
- `versions`: añadir entrada `18.x.x` con `selected: true`; quitar `selected: true` de `15.x.x`
- `playgroundurl`: `https://try.imatia.com/ontimizeweb/v15/playground` → `https://try.imatia.com/ontimizeweb/v18/playground`

**`migration-page.md`**
- Añadir enlace: `Migration guide from ontimize web 15 to ontimize web 18` apuntando a `/migration-15-to-18/`

---

### Fase 2 — Nueva página: "What's new in v18" (resumen ejecutivo)

**Crear `docs/aditional-information/22-whats-new-18.md`**

Frontmatter Jekyll:
```
title: "What's new in version 18"
permalink: /whats-new-18/
parent: Aditional information
nav_order: 2
```

Secciones:
1. **Angular 18 + Material 3** — migración del engine de theming M2→M3, tokens `--mat-sys-*`
2. **Standalone by default** — `bootstrapApplication()` + `provideOntimizeWeb()`, módulos wrapper deprecados
3. **Sin @angular/flex-layout** — eliminado; sustituido por clases `o-flex-*`
4. **Material Symbols Outlined** — fuente variable en lugar de ligatura
5. **Inputs fuera de o-form** — los inputs se pueden usar con reactive forms sin `<o-form>` wrapper
6. **Nuevos tokens CSS** — `--o-bg-*`, `--o-fg-*`, `--o-font-family`, tabla `--o-*` vs `--mat-sys-*`
7. **Tabla resumen de cambios breaking** — con columna "antes (v15)" / "después (v18)"

---

### Fase 3 — Nueva guía de migración 15 → 18

**Crear `docs/aditional-information/21-migrations-to-18.md`**

Frontmatter:
```
title: "Migration guide to version 18"
permalink: /migration-15-to-18/
parent: Migration guides
grandParent: Aditional information
nav_exclude: true
```

Contenido extraído directamente del `MIGRATION_GUIDE.md` del core (`c:\work\ontimize-web-ngx\18.x.x\ontimize-web-ngx\MIGRATION_GUIDE.md`), adaptado a formato Jekyll con `{% include toc %}` y base_path donde aplique:

| Sección | Origen en MIGRATION_GUIDE.md |
|---|---|
| 1. Requisitos previos | Sección 1 — tabla Node/CLI/TS |
| 2. Actualizar dependencias | Sección 2 — ng update, npm install, uninstall flex-layout, tabla fxLayout→o-flex |
| 3. Theming M3 | Sección 3 completa (3.1 a 3.5) — factory, paletas, tokens CSS |
| 4. Bootstrap standalone | Sección 4 — bootstrapApplication + provideOntimizeWeb |
| 5. Componentes standalone | Sección 5 |
| 6. Rutas standalone | Sección 6 (opcional) |
| 7. Guards funcionales | Sección 7 — authGuard, permissionsGuard |
| 8. Formularios tipados | Sección 8 — ng schematic |
| 9. SCSS → tokens M3 | Sección 9 — tabla equivalencias |
| 10. Checklist | Sección 10 |
| 11. Problemas conocidos | Sección 11 — iconos, NG0303, NullInjectorError, SCSS errors |
| 12. Migración a M3 nativo (next.2) | Sección 12 — firma factory, tokens eliminados |
| 13. Inputs HTML nativos → Ontimize | Sección 13 — o-text-input, o-combo, o-date-input |
| 14. Clear SaSS (next.4) | Sección 14 — neutral surfaces, scrollbar, paleta neutral |

---

### Fase 4 — Reescribir `20-theming.md`

Archivo actual: describe Material 2, paletas M2 (`primary`, `accent`, `warn`), helper `mat.m2-define-palette()`, temas predefinidos con nombres M2.

**Cambios necesarios:**

1. **Introducción** — actualizar a "Material 3 (desde Angular Material 18)"
2. **Cómo funciona el theming** — sustituir explicación M2 por M3: `mat.define-theme()` interno, paletas M3 con tonos 0..100
3. **Configurar el tema en styles.scss** — reemplazar snippets M2 por el factory `o-mat-light-theme((primary: mat.$azure-palette))`
4. **Paletas predefinidas** — tabla con las 12 paletas `mat.$*-palette` de Angular Material 18
5. **Paleta custom (CLI)** — `ng generate @angular/material:m3-theme`, cómo adaptar la salida al factory Ontimize
6. **Temas predefinidos Ontimize** — mantener `ontimize-blue`, actualizar snippet de uso (sin cambio de API pública)
7. **Dark mode** — actualizar clase `.dark-theme` → `.o-dark`, tabla tokens superficie
8. **Density** — nueva sección: parámetro `density` del factory, opciones A/B/C/D
9. **Tokens CSS (--o-* y --mat-sys-*)** — nueva sección con la tabla completa de tokens disponibles en runtime
10. **Herramientas de paletas** — actualizar links; mencionar `ng generate @angular/material:m3-theme` como método oficial
11. **Eliminar** — secciones sobre `mat.m2-define-palette`, `@mixin` con paletas M2, `mat.m2-get-color-from-palette`

---

### Fase 5 — Actualizar `23-icons.md`

Cambios puntuales:
1. **Link en index.html** — cambiar de `Material+Icons` a `Material+Symbols+Outlined`
2. **Nota** — añadir nota: "Los iconos migran de Material Icons (ligatura) a Material Symbols Outlined (fuente variable). Los nombres de los iconos no cambian."
3. **Clase CSS** — si se menciona `class="material-icons"`, actualizar a `class="material-symbols-outlined"`
4. **Personalización de color** — actualizar el snippet de `O_INPUTS_OPTIONS` si usa API v15

---

### Fase 6 — Actualizar `52-versions.md`

Añadir nueva tabla para Angular 18:

| ontimize-web-ngx | filemanager | map | charts | gallery | report | extra-components |
|---|---|---|---|---|---|---|
| 18.0.0-next.4 | 18.0.0-next.0 | 15.0.1* | 18.0.0-next.0 | 18.0.0-next.0 | 18.0.0-next.0 | 18.0.0-next.0 |

*map no tiene versión 18 todavía (CHANGELOG más reciente es v15.0.1)

Nota al pie: Angular ^18.2.0 · TypeScript ~5.5.4 · Node.js ≥ 20 · ng-packagr ^18.2.0

---

### Fase 7 — Actualizar `17-add-to-project.md`

Añadir **Opción A — Standalone bootstrap (recomendado)** encima del enfoque NgModule existente:
- `bootstrapApplication()` + `provideOntimizeWeb(CONFIG)` en `main.ts`
- `app.component.ts` standalone con `RouterOutlet`
- `app.routes.ts` en lugar de AppRoutingModule

Mantener la opción NgModule actual como "Opción B" marcada con `> **Nota**: OntimizeWebModule está marcado como @deprecated en v18`.

---

### Fase 8 — Actualizar `13-routing.md`

Añadir sección **"Guards funcionales (Angular 18)"**:
- `authGuard`, `permissionsGuard`, `canActivateFormLayoutChildGuard` del import de `ontimize-web-ngx`
- Ejemplo de uso en rutas
- Nota: los guards de clase están obsoletos en Angular 18

---

### Fase 9 — Actualizar `extra-components/installation.md`

- Cambiar `ontimize-web-ngx v15.9.0+` → `ontimize-web-ngx v18.0.0+`
- Actualizar el comando npm si ha cambiado la versión
- Añadir nota sobre control flow: los templates usan `@if`/`@for` en v18
- Importar el componente standalone directamente si aplica (ya no es solo `OExtraComponentsModule`)

---

### Fase 10 — Actualizar addons (general/installation pages)

Para cada addon, localizar el archivo de instalación/overview en `general/` y:
- Actualizar la versión de compatibilidad: `@18.0.0-next.0`
- Añadir requisito `ontimize-web-ngx ^18.0.0-next.0`
- Añadir nota sobre componentes standalone (ya no es necesario `declarations:`)
- Quitar referencia a `@angular/flex-layout` en filemanager, report, gallery, charts
- En **charts**: añadir dependencia `luxon ^3.4.0`; mencionar `OChartOnDemandComponent` standalone
- En **filemanager**: mencionar `OTableSkeletonComponent` built-in (ya no `OTableSkeletonExtendedComponent`)
- En **report**: mencionar iconos cambiados a Material icons/Symbols; `ngx-extended-pdf-viewer ^21.0.0`

Addons afectados:
- `docs/addons/ontimize_web_ngx_charts/general/`
- `docs/addons/ontimize_web_ngx_filemanager/general/`
- `docs/addons/ontimize_web_ngx_report/general/`
- `docs/addons/ontimize_web_ngx_gallery/general/`

---

## Orden de ejecución sugerido

```
1. _config.yml                          (desbloqueante, <5 min)
2. migration-page.md                    (desbloqueante, <2 min)
3. 21-migrations-to-18.md (nueva)       (más largo, contenido del MIGRATION_GUIDE.md)
4. 22-whats-new-18.md (nueva)           (resumen ejecutivo)
5. 20-theming.md (reescribir)           (critical, muchos cambios)
6. 23-icons.md (actualizar)             (pequeño)
7. 52-versions.md (actualizar)          (añadir tabla v18)
8. 17-add-to-project.md (actualizar)    (añadir opción standalone)
9. 13-routing.md (actualizar)           (añadir guards funcionales)
10. extra-components/installation.md    (actualizar versión)
11. Addons general/ (actualizar x4)     (instalación/overview por addon)
```
## Fase 11. Revisar todos los ejemplos de codigo para que sean compatibles con Angular 18 y componentes standalone

## Fase 12. Migrar todos los ejemplos del apartado Tutorial
Segun las directrices que se han seguido en la migracion

## Fase 13. Actualizar documentacion de los inputs
Ya que ahora son independientes del componente o-form y compatible con formularios reactivos de Angular

## Verificación

- `bundle exec jekyll serve` en la raíz del repo para comprobar que el sitio compila sin errores
- Revisar visualmente: nav muestra "18.x.x" seleccionado, theming page refleja M3, migration page lista las 3 guías
- Comprobar que los permalinks de las nuevas páginas (`/migration-15-to-18/`, `/whats-new-18/`) resuelven correctamente
