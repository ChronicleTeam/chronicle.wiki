# System Architecture

> Merge this page with other pages

Chronicle uses a Standard [3-tier architecture](https://en.wikipedia.org/wiki/Multitier_architecture#Three-tier_architecture) for its architecture. 

## High-Level Design
### Front-end
Chronicle makes use of [Svelte](https://svelte.dev/)+[SvelteKit](https://svelte.dev/docs/kit/introduction)'s Modular component system for structure along with [Tailwind CSS](https://tailwindcss.com/) for styling comprises Chronicle's front-end.

### Backend
Chronicle's backend is a standard [REST API](https://en.wikipedia.org/wiki/REST) using a [Rust](https://www.rust-lang.org/)-based web framework known as [Axum](https://github.com/tokio-rs/axum) serves as the core of Chronicle's backend. [Shuttle](https://www.shuttle.dev/) is another key component of our backend strategy, as it is used to manage secrets and provision the database. 

The API is segmented into individual modules based on the relevant system components it touches. 
- All API routes exist within the `routes` module/subdirectory.
- All database interactions exist within the `db` module/subdirectory.
- All file interactions exist within the `io` module/subdirectory.
- All type interactions and definitions exist within the `models` module/subdirectory.
- All data interactions exist within the `data` module/subdirectory.
- All dashboard management interactions exist within the `viz` module/subdirectory.

### Database
[PostgreSQL](https://www.postgresql.org/) and [SQLx](https://github.com/launchbadge/sqlx) act as our backend database driver.

## Technologies & Frameworks

### Front-end

**Languages:**
- [TypeScript](https://www.typescriptlang.org/)
- [Svelte](https://svelte.dev/)
- [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)

**Frameworks:**
- [SvelteKit](https://svelte.dev/docs/kit/introduction)

**Libraries:**
- [Tailwind CSS](https://tailwindcss.com/)

**Deployment:**
- [Vercel](https://vercel.com/)


### Back-end

**Languages:**
- [Rust](https://www.rust-lang.org/)
- [SQL](https://en.wikipedia.org/wiki/SQL)
- [PLpgSQL](https://www.postgresql.org/docs/current/plpgsql.html)

**Frameworks:**
- [Axum](https://github.com/tokio-rs/axum)

**Libraries:**
- [SQLx](https://github.com/launchbadge/sqlx)
- [axum-login](https://github.com/maxcountryman/axum-login)
- [umya-spreadsheet](https://github.com/MathNya/umya-spreadsheet/tree/master)

**Deployment:**
- [Shuttle](https://www.shuttle.dev/)

## Deployment Strategy

Our current strategy for deployement is a temporary solution until we work with our client to deploy on their infrastruction.

We are using two managed services to run our front-end and back-end seperately.

[Vercel](https://vercel.com/) is used for deploying our front-end with Server Side Rendering (SSG) and [Shuttle](https://www.shuttle.dev/) is used to deploy our back-end and provision our database. Both services are free since we are not currently using a large amount of ressources for our users.