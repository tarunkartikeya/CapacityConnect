# CapacityConnect

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)

**Live Deployment:** [https://capacity-connect-sih-2026.vercel.app](https://capacity-connect-sih-2026.vercel.app) *(repository homepage metadata; not live-probed during this audit)*

CapacityConnect is an interactive **frontend-only hackathon prototype** (Smart India Hackathon 2026 concept) illustrating a digital capacity-building and learning management portal built with Next.js 14 (App Router), React 18, TypeScript, and Tailwind CSS. All workflows, data, authentication, quizzes, and credential checks run strictly in client-side React state (`useState`) with no backend, database, or external API integrations.

---

## Key Features (Client-Side Prototype)

- **Four Role Portal Views:** Dedicated UI dashboards for Learner (`/learner`), Manager (`/manager`), Trainer (`/trainer`), and Super Admin (`/admin`), alongside landing (`/`), login (`/login`), signup (`/signup`), and verification (`/verify/[code]`) routes.
- **Competency Visualization:** Interactive SVG `SkillRadar` and `CompetencyHeatmap` components across Level 1–5 competency ratings seeded in `src/data/capacityData.ts`.
- **Deterministic Skill Gap Calculator (`SkillGapAdvisor.tsx`):** Compares user competency levels against target job-role requirements using arithmetic deltas (`requiredLevel - currentLevel`), readiness percentage, and course filtering.
- **Interactive UI Components:** Course player modal, session booking UI, peer wiki/Q&A UI with upvoting and posting in memory, `Ctrl+K` command palette, notification drawer, and demo control bar.

---

## Technology Stack

From `package.json`:

- **Framework:** Next.js 14.2 (App Router), React 18.3, TypeScript 5.5
- **Styling & Motion:** Tailwind CSS 3.4, PostCSS, Autoprefixer, Framer Motion 11.3, Lucide React, `canvas-confetti`, `clsx`, `tailwind-merge`
- **External Static Resources:** Google Fonts (`Inter`, `JetBrains Mono`) and remote avatar image URLs

*No backend framework, database, ORM, auth SDK, AI SDK, or test runner is installed.*

---

## Architecture

```mermaid
flowchart LR
    Layout["AppLayoutWrapper + AppStateProvider (In-Memory useState)"]
    Data["src/data/capacityData.ts (Seeded Arrays)"]
    Routes["App Router Pages: /, /login, /signup, /learner, /manager, /trainer, /admin, /verify/[code]"]
    Components["UI Modules: SkillRadar, Heatmap, CoursePlayerModal, QuizModal*, KnowledgeHub, CommandPalette"]

    Data --> Layout
    Layout --> Routes
    Routes --> Components
```

*\*Client-side simulation; state resets completely on browser refresh.*

---

## Project Structure

```text
CapacityConnect/
├── src/
│   ├── app/                   # page, login, signup, learner, manager, trainer, admin, verify/[code]
│   ├── components/
│   │   ├── ai/                # SkillGapAdvisor (deterministic arithmetic)
│   │   ├── competency/        # CompetencyHeatmap, SkillRadar
│   │   ├── courses/           # AIQuizGeneratorModal (mocked), CoursePlayerModal
│   │   ├── knowledge/         # KnowledgeHub
│   │   ├── landing/           # ArchitectureDiagram, EcosystemCanvas
│   │   ├── shell/             # AppHeader, AppSidebar, CommandPalette, DemoControlBar, NotificationCenter
│   │   └── ui/                # AttendanceMeter, Badge, SimpleChart, StatCard
│   ├── context/AppStateContext.tsx
│   └── data/
│       ├── capacityData.ts    # Active seeded dataset
│       └── mockDatabase.ts    # Unused leftover file
├── PITCH.md
├── next.config.mjs
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

---

## Prerequisites

- **Node.js 18+** and `npm`

---

## Installation and Setup

```bash
git clone https://github.com/tarunkartikeya/CapacityConnect.git
cd CapacityConnect
npm install
npm run dev
```

Open `http://localhost:3000`.

### Production Build

```bash
npm run build
npm run start
```

---

## Environment Variables

None required.

---

## Testing and Validation

- No automated tests, test runner, or test scripts are present.
- Local `npm install` / `npm run build` were **not executed** during this audit.

---

## Important Prototype Limitations (Mocked & Simulated Behavior)

This repository is strictly a **UI/UX concept prototype**. The following items advertised in the UI/pitch are mocked in client code:

1. **No persistence or backend:** Zero API routes, zero database, zero `fetch()`/`axios` calls, and zero `localStorage` usage. Every user action resets on page reload.
2. **Simulated "AI Quiz Generator" (`AIQuizGeneratorModal.tsx`):** Ignores input text, waits `800ms` via `setTimeout`, and always returns the same three hardcoded Kubernetes multiple-choice questions.
3. **Deterministic "AI Skill Gap Advisor" (`SkillGapAdvisor.tsx`):** Performs simple subtraction and `.filter()` matching against seeded data — no LLM or ML model is involved.
4. **Simulated Certificate Verification (`src/app/verify/[code]/page.tsx`):** Displays a hardcoded static hash string and falls back to the first seeded certificate for unknown codes, displaying them as verified.
5. **Client-side demo auth & RBAC bypass:** Demo accounts default to authenticated `learner` state, share a hardcoded demo passcode in the client bundle (`AppStateContext.tsx`), and portal pages include 1-click demo activation buttons that sign directly into elevated roles.
6. **Leftover template artifacts:** `package.json` retains `"name": "smart-campus-os"`, `ArchitectureDiagram.tsx` still displays college/ERP `"Smart Campus OS"` copy, and `src/data/mockDatabase.ts` is unused.
7. **Build config:** `next.config.mjs` sets `eslint: { ignoreDuringBuilds: true }`.

---

## Future Improvements

- Replace in-memory state with a real backend API and relational database (e.g., Next.js Route Handlers + PostgreSQL).
- Implement real authentication and server-side RBAC (removing hardcoded passcodes and 1-click admin buttons).
- Integrate an LLM API behind a server route for genuine quiz generation and competency recommendations.
- Issue signed/hashed credentials returning HTTP `404` for unknown verification codes.
- Remove leftover `"smart-campus-os"` references and unused `mockDatabase.ts`, re-enable ESLint during builds, and add automated tests.

---

## Contributors

- **Bhavana Tarun Bala Anjani Kartikeya** (`tarunkartikeya` / `klu-2500030890`) — sole contributor in git history (6 commits).

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until a license is added.
