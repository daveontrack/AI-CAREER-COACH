<!-- Animated title -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=28&pause=1000&color=7C3AED&center=true&vCenter=true&width=600&lines=AI+Career+Coach;Your+AI-Powered+Career+Partner;Build+Resumes+%7C+Cover+Letters+%7C+Interviews" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://github.com/daveontrack/AI-CAREER-COACH/stargazers"><img src="https://img.shields.io/github/stars/daveontrack/AI-CAREER-COACH?style=for-the-badge&color=7c3aed" alt="Stars" /></a>
  <a href="https://github.com/daveontrack/AI-CAREER-COACH/network/members"><img src="https://img.shields.io/github/forks/daveontrack/AI-CAREER-COACH?style=for-the-badge&color=7c3aed" alt="Forks" /></a>
  <a href="https://github.com/daveontrack/AI-CAREER-COACH/issues"><img src="https://img.shields.io/github/issues/daveontrack/AI-CAREER-COACH?style=for-the-badge&color=7c3aed" alt="Issues" /></a>
  <img src="https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
</p>

---

## About

**AI Career Coach** is a full-stack web app that helps people plan and grow their careers.
It combines AI guidance, industry insights, resume building, cover letter writing, and
interview practice in one place.

> No description, website, or topics provided? This project aims to be your all-in-one
> career partner powered by Google Gemini, Clerk, Prisma, and Next.js.

## Features

- **AI-Powered Career Guidance** — personalized advice based on your industry and skills.
- **Interview Preparation** — practice with role-specific questions and instant feedback.
- **Industry Insights** — real-time trends, salary data, and market analysis.
- **Smart Resume Creation** — generate ATS-optimized resumes with AI assistance.
- **Cover Letter Generator** — tailored letters for any company and role.
- **Progress Tracking** — view past assessments and scores over time.

## How It Works

1. **Onboard** — share your industry, experience, skills, and bio.
2. **Craft Documents** — build ATS-friendly resumes and cover letters.
3. **Practice Interviews** — take AI-generated quizzes for your field.
4. **Track Progress** — monitor improvements with performance analytics.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15, React 19, Tailwind CSS, shadcn/ui |
| Backend | Next.js Server Actions, Prisma |
| Database | PostgreSQL (Neon recommended) |
| Auth | Clerk |
| AI | Google Gemini |
| Background Jobs | Inngest |

## Getting Started

### Prerequisites

- Node.js 18+
- npm
- A PostgreSQL database
- Clerk account
- Google Gemini API key

### Installation

```bash
git clone https://github.com/daveontrack/AI-CAREER-COACH.git
cd AI-CAREER-COACH
npm install
```

### Environment Variables

Create a `.env` file in the root with:

```env
DATABASE_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

GEMINI_API_KEY=
```

### Run the App

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Database

```bash
npx prisma migrate dev
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server with Turbopack |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

## Project Structure

```
app/          # Next.js app router pages
actions/      # Server actions
components/   # UI components
data/         # Static data
lib/          # Prisma, utils, Inngest
prisma/       # Schema and migrations
```

## Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m "Add my feature"`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

## License

This project is open source. Add your preferred license here.

## Acknowledgements

- [Next.js](https://nextjs.org/)
- [Clerk](https://clerk.com/)
- [Google Gemini](https://ai.google.dev/)
- [Prisma](https://www.prisma.io/)
- [Inngest](https://www.inngest.com/)
- [shadcn/ui](https://ui.shadcn.com/)

---

<p align="center">Made with ❤️ for your career growth</p>
