# Copy Argenis deployment

This branch is reserved for deployment of the Craft Anything browser-based Rust/WebAssembly viewer to the separate Netlify site `copy-argenis`, intended for `copy.argenis.net`.

Source: the original Craft Anything ZIP uploaded for this project, with the existing `anything-studio` browser build configuration used as the deployable reference.

The desktop app, CLI, AI agents, and local system inspection capabilities are not supported in the browser viewer.

Netlify build: `bash packaging/web/netlify-build.sh`.
Publish directory: `dist/web`.

Do not deploy this branch over `anything.argenis.net`.
