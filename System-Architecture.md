# System Architecture
Chronicle uses a Standard [3-tier architecture](https://en.wikipedia.org/wiki/Multitier_architecture#Three-tier_architecture) for its design. 

## High-Level Design
### Front-end
Chronicle makes use of [Svelte](https://svelte.dev/)+[SvelteKit](https://svelte.dev/docs/kit/introduction)'s Modular component system for structure along with [Tailwind CSS](https://tailwindcss.com/) for styling comprises Chronicle's front-end.

### Backend
Chronicle's backend is a standard [REST API](https://en.wikipedia.org/wiki/REST) using a [Rust](https://www.rust-lang.org/)-based web framework known as [Axum](https://github.com/tokio-rs/axum) serves as the core of Chronicle's backend. [Shuttle](https://www.shuttle.dev/) is another key component of our backend strategy, as it is used to manage secrets and similar requirements. 

The API is segmented into individual modules based on the relevant system components it touches. 
- All API routes exist within the `routes` module/subdirectory.
- All database interactions exist within the `db` module/subdirectory.
- All file interactions exist within the `io` module/subdirectory.
- All type interactions and definitions exist within the `models` module/subdirectory.
- All data interactions exist within the `data` module/subdirectory.
- All dashboard management interactions exist within the `viz` module/subdirectory.

### Database
[PostgreSQL](https://www.postgresql.org/) and [sqlx](https://github.com/launchbadge/sqlx) act as our backend database solution.

## Technologies & Frameworks
[Rust](https://www.rust-lang.org/), [Axum](https://github.com/tokio-rs/axum), [PostgreSQL](https://www.postgresql.org/), [Svelte](https://svelte.dev/), [SvelteKit](https://svelte.dev/docs/kit/introduction), [Shuttle](https://www.shuttle.dev/), [Vercel](https://vercel.com/), [Tailwind CSS](https://tailwindcss.com/)

## Deployment Strategy
Chronicle makes use of [Vercel](https://vercel.com/) for deployment and hosting.