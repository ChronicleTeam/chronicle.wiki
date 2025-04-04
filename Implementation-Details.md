TODO: Rémi

# Implementation Details

## Code Structure

### Backend

### Frontend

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


## Key Features & Modules

