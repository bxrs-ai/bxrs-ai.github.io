# BXRS · First Light

This repository contains the source for [bxrs.ai](https://bxrs.ai/), a single-page website featuring an interactive mountain landscape. Select **View at night** to switch from the warm colors of dawn to a cool night sky. **View at dawn** brings back the sunrise.

JavaScript draws the sky, stars, layered ridges, and connected points on an HTML canvas. The scene redraws when the window changes size, keeping the landscape full screen on phones and desktops.

## Preview locally

Download or clone the repository and open `index.html` in a browser with JavaScript enabled. The page runs offline without a build step, external libraries, or image downloads.

## Edit the landscape

All site code lives in [index.html](./index.html). The CSS positions the logo, controls, and scene label. The `draw()` function sets the sky gradients and ridge colors for both views. It uses a fixed random seed so the same peaks stay in place when you switch between dawn and night.

Before publishing, try both views at phone and desktop widths. Check that the controls remain readable and the landscape fills the screen.

## Publish changes

GitHub Pages publishes changes from `main`. After merging or committing an update, check the [deployment status](https://github.com/bxrs-ai/bxrs-ai.github.io/actions) and review the published page. The [CNAME](./CNAME) file sets the custom domain to `bxrs.ai`. Keep it in the repository root unless the domain changes.

## License

[BSD 2-Clause](./LICENSE) © 2026 bxrs-ai.
