# CommPrep Frontend

Practice interviews, presentations and meetings with saved sessions. CommPrep is a communication preparation app built with React.

**Live demo:** https://commprep-frontend.vercel.app/
**Backend API:** [commprep-backend](https://github.com/DevTaiwo18/commprep-backend)

## Features

- Four practice modes: interviewee, interviewer, presenter and meeting prep
- Question banks, meeting plans and presentation outlines served from static data, so practice is instant and free to run
- Email and password accounts with sign up, sign in and a password reset flow
- Protected routes, and sessions saved per user and listed on a sessions page
- Dashboard and settings pages

## Tech stack

- React and Vite
- Tailwind CSS
- React Router
- ESLint and Prettier

## Run locally

```bash
git clone https://github.com/DevTaiwo18/commprep-frontend.git
cd commprep-frontend
npm install
```

Create a `.env` file with the URL of the backend API:

```bash
VITE_API_BASE_URL=http://localhost:5001
```

Then start the dev server:

```bash
npm run dev
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.

## Routes

`/` landing, `/signup`, `/signin`, `/forgot-password`, `/dashboard`, `/interviewee`, `/interviewer`, `/presenter`, `/meeting-prep`, `/sessions`, `/settings`.

## Notes

Question content is static by design. Adding AI-generated questions would be the natural next step.
