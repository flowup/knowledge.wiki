# Prerequisites

- Node.js (LTS version)

# Creating a new Nx workspace with Angular application

1. Run `npx create-nx-workspace@latest` and fill in the prompts:
   - enter a workspace name (typically same as repository and references organization and/or product)
   - select a workspace with a single Angular app
   - select a name for your application (more specific than workspace name, e.g. `client` or `website`)
   - select `scss` stylesheet format
2. Once dependencies have been installed and workspace has been created, navigate to workspace directory (or open it in your IDE). Try running Angular app with `ng serve` or `ng serve <app-name>` and visit http://localhost:4200/ in your browser.
3. Optionally, you may also verify production build by running `ng build` or `ng build <app-name>` and then previewing resulting static assets via `npx lite-server --baseDir=dist/apps/<app-name>`.

# Customizing workspace configuration

TODO