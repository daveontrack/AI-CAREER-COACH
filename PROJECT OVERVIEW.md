# AI Career Coach - Project Overview

## What is AI Career Coach?

AI Career Coach is a web app that helps people plan and grow their careers.
It uses AI to give personal advice, industry insights, and job documents.
Users sign in, complete a short onboarding, and get tools for their field.

## What problem does it solve?

- Job seekers lack personal, up-to-date career advice.
- Resumes and cover letters take time and often fail ATS checks.
- Interview practice is hard to get without a real interviewer.
- Industry data (salaries, skills, trends) is scattered and hard to trust.

The app brings these needs into one place and keeps them current with AI.

## Who are the target users?

- Students and recent graduates starting a career.
- Professionals changing roles or industries.
- People preparing for interviews.
- Anyone who wants an ATS-friendly resume or cover letter.

## What makes it different?

- Advice is tied to the user's industry and skills, not generic tips.
- AI generates and improves resumes, cover letters, and quiz questions.
- Industry insights update on a schedule (weekly) via background jobs.
- One account covers onboarding, documents, practice, and progress tracking.

## Main features (implemented)

1. Authentication and onboarding
   - Sign up and sign in with Clerk.
   - Choose industry, experience, skills, and bio.
   - Redirect new users to onboarding first.

2. Dashboard with industry insights
   - Salary ranges by role.
   - Growth rate, demand level, and market outlook.
   - Top skills, key trends, and recommended skills.
   - Insights are generated with Gemini and stored in the database.

3. Resume builder
   - Save resume content as Markdown.
   - Improve bullet points with AI for impact and ATS keywords.

4. Cover letter generator
   - Enter company, role, and job description.
   - AI writes a tailored cover letter in Markdown.

5. Interview preparation
   - Generate 10 technical multiple-choice questions for the user's field.
   - Save quiz results and scores.
   - Get an AI improvement tip based on wrong answers.

6. Progress tracking
   - View past assessments and scores over time.

## Tech stack

- Frontend: Next.js 15, React 19, Tailwind CSS, shadcn/ui.
- Backend: Next.js server actions, Prisma, PostgreSQL.
- Auth: Clerk.
- AI: Google Gemini.
- Background jobs: Inngest.
- Database: PostgreSQL (Neon recommended).

## Future features (not yet implemented)

- Job matching and saved job listings.
- LinkedIn profile review and optimization.
- Salary negotiation guidance.
- Mentor or peer mock interviews.
- Mobile app support.
- Export resume to PDF with templates.
- Notifications for insight updates.

## 5-minute talk track

1. Problem (1 min): Career growth is hard without personal, current guidance.
2. Solution (1 min): AI Career Coach centralizes advice, documents, and practice.
3. Demo flow (2 min): Sign up, onboard, view dashboard insights, build resume,
   generate cover letter, take an interview quiz.
4. Tech and roadmap (1 min): Next.js, Prisma, Clerk, Gemini, Inngest; then
   job matching and mobile support.

## Likely questions and short answers

- What is AI Career Coach?
  A web app that gives AI-powered career guidance, resumes, cover letters,
  and interview practice.

- What problem does it solve?
  It replaces scattered, generic career help with one personalized platform.

- Who are its target users?
  Students, job seekers, and professionals changing roles.

- What makes it different?
  It personalizes by industry and skills, and keeps insights updated with AI.
