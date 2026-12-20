# WebMotionLab / motion

63 motion recipes for CSS, SVG, Web Animations, Motion, Anime.js and GSAP. [Explore the catalog](https://github.com/webmotionlab/catalog) or browse [the recipe source](recipes.json).

## Try it locally

Use Node 24 or 26 and npm. Run from this checkout.

```sh
npm test
node --input-type=module -e 'import {documentFor} from "./index.js"; console.log(documentFor("trace"))' > example.html
npm pack
```

Open example.html in a modern browser. In a separate app, install the resulting tarball with `npm install ../motion/webmotionlab-motion-0.1.0.tgz` (or use `pnpm add` or `yarn add` with that path).

```ts
import { documentFor, recipes } from "@webmotionlab/motion"
const html: string = documentFor("orbit", { still: false })
console.log(recipes.map(item => item.title), html)
```

## Document API

ESM with JSON import attributes and TypeScript declarations. The generator runs in Node or a compatible bundler. It reads no DOM at import time. Unknown IDs throw RangeError. Each record supplies purpose, timing, HTML, CSS, JS and a background color. Use the complete document in an iframe. Only use reviewed sources. Scripts assume their own document. Scope selectors and bind cleanup to unmount if embedding inline.

The optional still flag suppresses decorative motion. The dark flag applies a color inversion for inspection. Test final theme contrast independently. Style rules are inline. No CSS import or global reset is necessary in the host app. Importing the generator includes the complete recipe collection. Copy one document for the smallest payload.

## Choosing a runtime

Browse [loaders and progress](https://ui.dots.to/#loading), [text and reveals](https://ui.dots.to/#reveals) and [transitions](https://ui.dots.to/#transitions) for 47 CSS and SVG examples. The 16 [button feedback](https://ui.dots.to/#gestures) examples include 13 native Web Animations recipes and three optional engines. Use the engine filter to compare dependencies.

Selected examples by runtime

| ID | Purpose | Runtime |
| --- | --- | --- |
| orbit | Finite loading cue alongside status text | CSS |
| type | Staggered headline | CSS |
| trace | Route drawing | SVG and CSS |
| dots | Typing indication | CSS |
| scan | Document import | CSS |
| progress | Determinate upload progress | CSS |
| underline | Headline emphasis | SVG and CSS |
| postcard | Destination reveal | CSS |
| wipe | Panel wipe | CSS |
| focus | Focus transition | CSS |
| rise | Content entrance | CSS |
| bounce | Tap confirmation | Element.animate |
| lift | Vertical emphasis | motion 12.43.0 |
| pulse | Scale emphasis | animejs 4.5.0 |
| swing | Two-stage rotation | gsap 3.15.1 |

For the last three, write the generated HTML to index.html in a Vite project, install just the named engine (e.g. `npm install motion@12.43.0`) and serve with Vite. The module uses a bare import. Motion and Anime.js use MIT. Read the [GSAP Standard License](https://gsap.com/standard-license/) before using swing. No engine is included in this package.

Use Enter, Space or a tap to replay button feedback. A new play stops the previous run. A preference change or page exit stops the active effect. Static mode leaves a disabled demonstration button. The CSS examples finish within five seconds and keep their content when keyframes are disabled. Keep operational status separate from decoration.

## Updates and support

Preview 0.1.0. Repack a reviewed revision and reinstall the new tarball, or compare the copied source before reapplying local edits. See [changes](CHANGELOG.md), [contributions and support](CONTRIBUTING.md) and [MIT terms](LICENSE).
