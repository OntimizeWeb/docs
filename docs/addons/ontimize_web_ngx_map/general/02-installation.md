---
permalink: /map/installation/
title: "Installation"
layout: default
parent: Map
grand_parent: Addons
nav_order: 2
---

{% include base_path %}

## Installation

```bash
npm install ontimize-web-ngx-map --save
```

### Compatibility

| ontimize-web-ngx-map | ontimize-web-ngx | Angular |
|---|---|---|
| 18.0.0-next.0+ | ^18.0.0-next.0 | ^18.2.0 |

> **Breaking change**: `@angular/flex-layout` has been removed. Replace `fxLayout`/`fxFlex` template attributes with `o-flex-*` CSS utility classes.

> **Breaking change**: all map components (`OMapComponent`, `OMapLayerComponent`, `OMarkerComponent`, etc.) are now **standalone**. `OMapModule` is kept for backward compatibility and re-exports them.

## Usage

### Import into your application

#### Option A — Standalone component (recommended)

Import the map components you use in your template and register `OMAP_PROVIDERS`. These providers include the map translation service, which `OMapModule` used to register for you:

```typescript
import { OMAP_PROVIDERS, OMapComponent } from 'ontimize-web-ngx-map';

@Component({
  standalone: true,
  imports: [OMapComponent],
  providers: [...OMAP_PROVIDERS],
  template: `<o-map attr="basic-usage-map" center="42.240599, -8.720727" zoom="11"></o-map>`
})
export class MyComponent {}
```

If you project other map components into `o-map` (for example `o-map-layer` or `o-map-base-layer`), add their classes (`OMapLayerComponent`, `OMapBaseLayerComponent`, ...) to `imports` too.

You can also register `OMAP_PROVIDERS` once for the whole application instead of in each component:

```typescript
bootstrapApplication(AppComponent, {
  providers: [
    provideOntimizeWeb(CONFIG),
    ...OMAP_PROVIDERS
  ]
});
```

#### Option B — NgModule

`OMapModule` exports every map component and registers `OMAP_PROVIDERS`:

```typescript
import { OMapModule } from 'ontimize-web-ngx-map';

@NgModule({
  imports: [OMapModule]
})
export class ExampleModule {}
```


### Configure angular.json dependencies

You must add the module styles definition and the leaflet images in your '*.angular.json*':

```bash
...
"assets": [
  ....
  {
    "glob": "**/*",
    "input": "node_modules/ontimize-web-ngx-map/images",
    "output": "/assets"
  }
  ....
],
"styles": [
  ...
  "node_modules/ontimize-web-ngx-map/styles.scss",
  ....
],
...
```


### Add  a map to your component

Insert the `o-map` component in your application component template.


```html
   <o-map #oMapBasic attr="basic-usage-map" center="42.240599, -8.720727" zoom="11" min-zoom="3" max-zoom="20"
      zoom-control="yes" search-control="yes"></o-map>
```

![Basic map]({{ "/assets/images/map/basic-map.png" | absolute_url }}){: .comp-example-img }
