# Good Bite Club

A fictional, original food-brand website and 3D interaction experiment. The public adaptation preserves an earlier local concept's procedural geometry, product animation, sample menu and bag; all real-world business identities, contact/location details and private working notes were removed. This is not a real restaurant or an official client project.

## Features

- Four hash-routed views: Home, Menu, Experience and About
- Original Three.js pizza, burger and coffee cup models, with procedural textures and materials
- Scroll-driven pizza anatomy, keyboard-friendly model rotation, ingredient toggles and exploded views
- Category filtering, menu search, fictional sample bag and quantity controls
- Lighting scenes and adjustable render quality with live renderer counters
- Responsive layout and motion-reduction options

No personal data is needed. No real checkout, payment, reservation, transmission, map, backend, or third-party tracking. Values in the menu use a generic display currency sign solely to demonstrate UI interaction.

## Run

Requires Node.js compatible with Vite 8. The exact direct dependency versions are pinned in package.json. Run:

```sh
npm install
npm run dev
```

Use `npm run build` for production assets, `npm run preview` for a local preview. This repository contains source rather than a prebuilt bundle or vendored dependencies. For a subpath deployment, set Vite's base path when building.

## Verification

The production Vite build passed with existing dependencies. Browser testing used 1440×900 desktop and 390×844 mobile viewports, with no horizontal overflow on Home or Menu. Six menu items, category/search filtering, model selection, topping and layer controls, sample bag quantity/total/clear, lighting changes and About navigation passed. The actual WebGL canvas rendered on both viewport sizes. Normal-motion scroll progress moved from 82% back to 0%. No runtime errors or external network requests were observed during the tested flows. This is a capability demo, not a guaranteed performance benchmark.

## License

Original project code and original procedural artwork are MIT licensed (LICENSE). Three.js and Vite are MIT; Manrope and Syne use OFL 1.1; GSAP has its own standard no-charge license. These are separate dependencies, not work authored by this project. See THIRD-PARTY-NOTICES.txt.

