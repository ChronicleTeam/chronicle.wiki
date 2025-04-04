TODO: Rémi

# Implementation Details

## Code Structure

### Backend

### Frontend
The frontend code has the following structure (most lowest-level files omitted for the sake of brevity):

- `static/`: Staticly served files.
- `src/`: Application source code.
  - `lib/`: Utility code.
    - `api/`: API interaction.
    - `components/`: Reusable Svelte UI components.
    - `types/`; Model type definitions.
  - `routes/`: Website URL routes.
    - `login/`, `logout/`, `register/`: User authentication pages.
    - `(authGuarded)/`: Remaining pages, requires authentication.
      - `tables/`: Pages for data management.
      - `dashboards/`: Pages for dashboard management.
      - `+page.svelte`: Home page.
      - `+layout.svelte`: shared page layout
  - `app.html`, `app.css`, `app.d.ts`: Top-level Svelte application.
- `*`: Configuration files.

The basic layout of the source code has two main directories: `routes/`, where frontend code (i.e. HTML, CSS, JS/TS) is saved, and `lib/`, where shared application logic and utility code is saved.

Note that SvelteKit uses [filesystem-based routing](https://svelte.dev/docs/kit/routing), which means that the directory structure of the `routes/` directory correlates with the URL structure of the website. One exception to this rule is when directory names are placed within parentheses `()`, like `(authGuarded)`. Those directories are not included in the URL, but can be used to group together common routes as done here. Thus, the `.svelte` files in `routes/(authGuarded)/tables` will be rendered and served when a request for `https://[web-address]/tables` is made to the server.

Each route has a `+page.svelte` and an optional `+layout.svelte` file which Svelte uses to render a web-page. Files not prefixed with a `+` are route-specific components used to modularize the code.

The `lib/` folder structure does not influence SvelteKit's filesystem-based routing. It is instead organized by purpose. The `api/` folder provides an abstraction layer to make API requests, the `components/` folder holds shared svelte components, the `types/` folder holds TypeScript type definitions, and the `user.svelte.ts` file holds user-related logic. This code is used by webpages in the `routes/` directory. 




## Key Features & Modules

