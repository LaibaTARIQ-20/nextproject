# Name Prediction App

A Next.js app that predicts age, gender, and nationality from a name using public APIs.
Output Screenshots:
<img width="1055" height="731" alt="image" src="https://github.com/user-attachments/assets/ae9f5aba-098b-47c3-b20f-c9ebecb02dfd" />
<img width="1596" height="384" alt="image" src="https://github.com/user-attachments/assets/81bcd596-914b-4665-91c8-56726156d07a" />
<img width="554" height="712" alt="image" src="https://github.com/user-attachments/assets/87ba6880-45f4-45cc-a816-3ec9d13c0b6b" />

## Features
- Age prediction (Agify API)
- Gender prediction (Genderize API)  
- Nationality prediction (Nationalize API)
- Dynamic routing with Next.js App Router
- Server-side rendering

## Tech Stack
- Next.js 13+
- TypeScript
- Tailwind CSS
- React 18

## Getting Started
```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## How It Works
1. Enter a name → Navigate to `/prediction/[name]`
2. Server fetches from 3 APIs in parallel
3. Displays age, gender, nationality

## Project Structure
```
app/
├── page.tsx              # Home (/)
└── prediction/[name]/    # Prediction page
    ├── page.tsx
    ├── loading.tsx
    └── error.tsx
```

## Example
**Input**: "Laiba"  
**Output**: Age: 42, Gender: female, Nationality: PK
