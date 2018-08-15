See: https://docs.google.com/presentation/d/1GOz3WS1V2KLsZBDac011gHSzXfXy5VetYhVIgELcgTg/edit#slide=id.g3aa348773b_1_0

### Plugin API Integration
```javascript
// "Headless" (Mirador Desktop, server-side only, mobile app)
import {m3core} from 'mirador'
// ... mirador desktop stuff here

// React type interface
import {Mirador, m3core} from 'mirador'
import 'mirador-plugin-video';
import 'mirador-plugin-kitchen-sink';

<Mirador
  plugins=[
    mirador-plugin-kitchen-sink,
    mirador-plugin-video
  ],
  config=config
/>


// React w/out webpack
return React.createElement('Mirador', plugins: [mirador-plugin-kitchen-sink]);


// jQuery like Interface
$.Mirador(id: '123334')


// WebComponent interface
// ... example here

```

To support each of these contexts, we need the following build tasks/artifacts:
1. mirador.min.js bundle (released on npm and unpkg)
2. mirador.js development bundle (or above w/ source map)
3. mirador.full.js bundle that includes all dependencies
3. mirador.js npm package (for containing applications to do their own dependency resolution)