# LocalBoost AI

LocalBoost AI is a Next.js app for generating a local business presence with AI. It turns a simple business brief into business details, landing page content, marketing copy, and a polished dashboard experience.

## What it does

- Generates business identity details such as a description, tagline, SEO keywords, and services.
- Builds landing page content for a modern business website.
- Produces marketing assets for social and ad copy.
- Analyzes an existing website when a business already has one.
- Saves generated businesses into a showcase experience.

## Tech Stack

- Next.js 15 with the App Router
- React 19 and TypeScript
- Tailwind CSS and shadcn/ui components
- Framer Motion for motion and transitions
- Genkit with Google AI for content generation
- Firebase App Hosting support

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- A Google AI API key for Genkit

### Install

```bash
npm install
```

### Configure environment variables

Create a `.env.local` file and add your Google AI key:

```bash
GOOGLE_API_KEY=your_api_key_here
```

If you are using a different local setup for Genkit or Firebase, add the required variables there as well.

### Run the app

```bash
npm run dev
```

The app runs on port `9002` by default.

### Run Genkit locally

```bash
npm run genkit:dev
```

Use the watch mode if you want Genkit to reload on file changes:

```bash
npm run genkit:watch
```

## Available Scripts

- `npm run dev` - Start the Next.js development server.
- `npm run build` - Build the app for production.
- `npm run start` - Start the production server.
- `npm run lint` - Run Next.js linting.
- `npm run typecheck` - Run TypeScript checks.
- `npm run genkit:dev` - Start Genkit with the AI flows.
- `npm run genkit:watch` - Start Genkit in watch mode.

## Project Structure

- `src/app` - App Router pages and layouts.
- `src/components` - Shared UI and feature components.
- `src/ai` - Genkit configuration and AI flows.
- `src/context` - Application context providers.
- `src/hooks` - Reusable React hooks.
- `src/lib` - Shared utility helpers and assets.

## Notes

- The homepage is defined in [src/app/page.tsx](src/app/page.tsx).
- AI flow definitions live in [src/ai/flows](src/ai/flows).
- The app uses a dark, high-contrast visual style with animated UI elements.
