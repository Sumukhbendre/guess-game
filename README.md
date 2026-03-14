# Number Guessing Game

A real-time two-player number guessing game built with Next.js, Tailwind CSS, Framer Motion, and Supabase.

## Features

- Real-time multiplayer gameplay using Supabase Realtime
- Global leaderboard
- Room-based matchmaking with short codes
- Sleek UI with glassmorphism and neon accents
- Responsive design for mobile and desktop

## Tech Stack

- **Frontend**: Next.js (App Router), React, Tailwind CSS, Framer Motion, Lucide React
- **Backend/Real-time**: Supabase (PostgreSQL, Supabase Realtime)
- **Deployment**: Vercel (frontend), Supabase (backend)

## Setup

1. Clone the repository
2. Install dependencies: `npm install`
3. Set up Supabase:
   - Create a new Supabase project
   - Run the SQL schema from `schema.sql` in the Supabase SQL editor
   - Copy your project URL and anon key to `.env.local`
4. Run the development server: `npm run dev`

## Game Rules

1. Players enter a username and join a room via code or find match
2. Both players secretly pick a number between 1-100
3. Players take turns guessing the opponent's number
4. Receive hints: Higher ⬆️ or Lower ⬇️
5. First to guess correctly wins +10 points

## Deployment

- **Frontend**: Deploy to Vercel
- **Backend**: Already handled by Supabase

## Getting Started

First, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.
