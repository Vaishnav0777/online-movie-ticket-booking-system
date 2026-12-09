# Online Movie Ticket Booking System

A client-side movie discovery and ticket-booking experience built with React, TypeScript, Vite, and Tailwind CSS.

> **Scope:** This is a frontend application. It does not include a documented production booking API, payment provider, or persistent reservation backend.

## Features

- Home and movie browsing pages
- Movie detail routes
- Theater listing page
- Ticket booking flow
- React Router client-side navigation
- Tailwind and reusable UI components
- TanStack Query and React form utilities

## Tech stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack Query
- React Hook Form and Zod
- ESLint

## Getting started

### Requirements

- Node.js 18+
- npm

### Installation

```bash
git clone https://github.com/Vaishnav0777/online-movie-ticket-booking-system.git
cd online-movie-ticket-booking-system
npm ci
npm run dev
```

Vite normally serves the app at <http://localhost:5173>.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run build:dev` | Create a development-mode build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project structure

```text
src/
├── components/   # Shared UI components
├── hooks/        # React hooks
├── lib/          # Shared utilities
├── pages/        # Home, movie, theater, and booking pages
├── services/     # Data and service integration
├── types/        # TypeScript types
├── App.tsx       # Routes and providers
└── main.tsx      # Application entry point
```

## Routes

| Route | Page |
| --- | --- |
| `/` | Home |
| `/movies` | Movie catalogue |
| `/movie/:id` | Movie details |
| `/theaters` | Theaters |
| `/booking/:id` | Booking flow |

## Contributing

Run lint and build checks before submitting changes:

```bash
npm run lint
npm run build
```

## License

No license is currently specified.
