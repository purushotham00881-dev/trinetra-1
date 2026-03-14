# Ottolearn UI Shell 🎨

This is a **static UI-only** version of the Ottolearn Tutor Platform, built for interns and UI collaborators.

> **No backend required. No database. No API keys.**
> All data is hardcoded mock data. Just `npm install` and `npm run dev`.

---

## Getting Started

```bash
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

> **Login hint:** Go to `/tutors/login` and use any email/password — it will work (mock login).

---

## What You Can See

| URL | Page |
|-----|------|
| `/` | Tutor Dashboard (opens directly) |
| `/tutors/login` | Login page UI |
| `/become-a-tutor` | Tutor application multi-step form |
| `/course/ai-in-web-development/learn/intro` | Course player with sidebar + chatbot |
| `/assessment` | Assessment/quiz page |
| `/enroll` | Enrollment page |

---

## How to Connect Your Own Backend

When you're ready to plug in a real backend, here's what to replace:

### 1. Mock data → Real API calls
Each page has a matching `*.mockData.ts` file. Replace those imports with your own `useQuery` / `fetch` calls.

For example, in `TutorDashboardPage.tsx`:
```ts
// REPLACE THIS:
const coursesResponse = { courses: mockCourses };

// WITH THIS (your real API):
const { data: coursesResponse } = useQuery({
  queryKey: ['courses'],
  queryFn: () => fetch('/api/tutors/me/courses').then(r => r.json())
});
```

### 2. Session stub → Real auth
All auth logic lives in `src/utils/session.ts`. Every function is currently a no-op stub.
Replace them with your real JWT storage, refresh, and session logic.

### 3. ChatBot → Real RAG API
In `src/components/ChatBot.tsx`, find the `// UI SHELL: mock response` block and replace it with:
```ts
const response = await fetch('/api/assistant/query', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${token}` },
  body: JSON.stringify({ courseId, question, history })
});
const { answer } = await response.json();
```

### 4. Email / AI Improve → Real API
In `TutorDashboardPage.tsx`, search for `// UI SHELL: mock email send` and `// UI SHELL: mock AI improvement` — replace with your real endpoints.

---

## Project Structure

```
src/
├── pages/
│   ├── TutorDashboardPage.tsx       ← Main dashboard (all tabs)
│   ├── TutorDashboard.mockData.ts   ← 🔧 Replace with real API calls
│   ├── TutorLoginPage.tsx           ← Login form (mock submit)
│   ├── BecomeTutorPage.tsx          ← Tutor application form
│   ├── CoursePlayerPage.tsx         ← Course player + sidebar
│   ├── AssessmentPage.tsx           ← Quiz/assessment
│   └── EnrollmentPage.tsx           ← Enrollment gateway
├── components/
│   ├── ui/                          ← 55 shadcn/Radix UI base components
│   ├── ChatBot.tsx                  ← 🔧 Mock chatbot — connect to your RAG API
│   ├── CourseSidebar.tsx            ← Course navigation sidebar
│   ├── VideoPlayer.tsx              ← YouTube video player
│   └── ...other components
├── utils/
│   └── session.ts                   ← 🔧 All stubs — replace with real auth
└── lib/
    └── queryClient.ts               ← 🔧 Stub API client — replace with real fetch
```

> Files marked 🔧 are the ones you need to connect to your backend.

---

## Tech Stack (same as production)

- **React 18** + TypeScript
- **Vite** (build tool)
- **Wouter** (routing)
- **Radix UI** + **Tailwind CSS** (UI components)
- **Framer Motion** (animations)
- **TanStack React Query** (ready for your API calls)
- **React Hook Form** (forms)
