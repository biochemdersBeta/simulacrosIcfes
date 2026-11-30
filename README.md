# Simulacros ICFES · Ciencias Naturales

A gamified practice platform for Colombia's **Saber** standardized tests in Natural Sciences, built by a public-school science teacher in Caquetá, Colombia. Students take practice exams, get instant feedback on every answer, and stay motivated with XP, levels, streaks, achievements, avatars and rankings. Teachers get a dashboard to share exams by link, follow results and generate AI-assisted reinforcement material.

This platform is the foundation of **Lupa**, a proposed local AI system for Colombian public schools.

## ▶ Try the demo

Open the app and click **"Probar la demo sin registrarse"** (*Try the demo without signing up*). No account is needed: type any name and answer a short 10-question Grade 6 sample exam.

> The demo is a shortened sample. The full version adds more practice exams per grade (6th to 11th), XP and levels, achievements, rankings, avatars, AI reinforcement material and the teacher dashboard.

## Screenshots

| Home (signed in) | Avatar and unlockable items |
|---|---|
| ![Student home screen with XP, level and practice modes](https://jfnqxtidsepdwtlerblo.supabase.co/storage/v1/object/public/imagenes/readme/01-inicio.png) | ![Avatar customization with unlockable items](https://jfnqxtidsepdwtlerblo.supabase.co/storage/v1/object/public/imagenes/readme/03-avatar.png) |

| Demo: start without an account | Demo: a question with its reading passage | Demo: instant results |
|---|---|---|
| ![Demo start screen](https://jfnqxtidsepdwtlerblo.supabase.co/storage/v1/object/public/imagenes/readme/06-demo-aviso.png) | ![A Grade 6 question with a water-cycle diagram and data table](https://jfnqxtidsepdwtlerblo.supabase.co/storage/v1/object/public/imagenes/readme/07-demo-pregunta.png) | ![Results with score, time and per-question feedback](https://jfnqxtidsepdwtlerblo.supabase.co/storage/v1/object/public/imagenes/readme/08-demo-resultados.png) |

## Features

- **Practice exams** by grade, in full or random mode, with images and reading passages.
- **Instant feedback**: the correct answer and an explanation after every question.
- **Gamification**: XP, levels, daily streaks, achievements, unlockable avatar items and rankings.
- **Progress tracking**: each student's results over time and by question.
- **Shareable exams**: the teacher picks questions and shares a link; students answer without an account and the teacher sees their results.
- **Schools**: students join their school with an invitation link.
- **AI reinforcement**: AI-generated study material for the questions students miss most (admin only).

## Tech

- A single `index.html` file: HTML, CSS and vanilla JavaScript, no build step.
- [Supabase](https://supabase.com) for Google sign-in, the Postgres database, Row Level Security and an Edge Function that calls the AI model, so no AI key ever reaches the browser.
- Deployed on [Vercel](https://vercel.com).

The Supabase key in the code is the **publishable** key, designed to be public. Data access is enforced in the database through Row Level Security: only the admin can create or edit content, and students only see their own data.

## Run it locally

Serve the folder with any static server, for example:

```bash
npx serve .
```

To use your own backend, change `SUPABASE_URL` and `SUPABASE_KEY` in `index.html`.

---

### En español

Plataforma gamificada para practicar las pruebas **Saber** de Ciencias Naturales, creada por un docente de colegio público en el Caquetá. Para probarla sin registrarte, entra a la app y toca **"Probar la demo sin registrarse"**.

**Autor:** Jhonnatan Andrés Castaño Rojas, químico y docente.
