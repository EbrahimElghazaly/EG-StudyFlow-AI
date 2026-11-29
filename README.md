# EG-StudyFlow AI

<p align="center">
  <strong>Study Smarter. Learn Faster. Achieve More.</strong><br />
  An AI-powered workspace for planning, organizing, and improving your learning journey.
</p>

<p align="center">
  <em>Created & Developed by Eng. Ibrahim Al-Ghazaly</em>
</p>

---

## Overview

**EG-StudyFlow AI** is a study-management and learning-productivity platform designed to bring the essential parts of a learner's workflow into one organized workspace.

Instead of spreading study plans, tasks, notes, resources, and progress tracking across multiple tools, EG-StudyFlow AI brings them together and adds a Gemini-powered study assistant to help users think through their learning goals, organize material, and plan their next steps.

The platform is designed for university students, self-learners, and developers who want a clearer and more consistent way to manage what they learn.

## Why EG-StudyFlow AI?

Learning often involves several disconnected activities: deciding what to study, planning when to study it, collecting resources, taking notes, completing tasks, and reviewing progress. EG-StudyFlow AI is intended to connect those activities in one place.

**The core idea:** one workspace to organize learning, take action, and understand progress.

## Key Capabilities

### Study and subject management

- Organize learning into subjects and categories.
- Keep subject descriptions and related learning material together.
- Connect subjects with tasks, notes, resources, and study activity.
- Track subject-level learning progress.

### Tasks and daily planning

- Create study tasks with descriptions, priorities, and due dates.
- Organize work around a daily and weekly schedule.
- Plan study blocks and review upcoming activities.
- Track task status and completed work.
- Keep planned activities connected to the relevant subject.

### Calendar and study sessions

- Review scheduled learning activities in a calendar or agenda view.
- Start, pause, resume, and finish study sessions where supported by the application.
- Record study duration and session notes.
- Review previous sessions to understand study habits over time.

### Notes and learning resources

- Keep notes organized by subject.
- Store learning documents and supporting resources.
- Associate uploaded materials with the appropriate subject or learning activity.
- Access files through user-authorized storage workflows.

### Gemini-powered AI study assistant

EG-StudyFlow AI is designed around **Google Gemini as its AI provider**.

The assistant can support learning workflows such as:

- Explaining difficult concepts in simpler language.
- Summarizing study notes and supported learning materials.
- Organizing notes into clearer sections.
- Suggesting study schedules and priorities.
- Breaking large learning goals into manageable tasks.
- Generating practice questions, quizzes, and revision material.
- Suggesting learning roadmaps.

AI-generated plans or changes should be presented for review before being saved to a user's planner or learning data. AI output should not silently modify personal records.

> Gemini features require a valid server-side Gemini API configuration and available API quota. Model availability, usage limits, and billing depend on the connected Google AI project.

### Learning paths and progress insights

- Break a learning goal into ordered topics or milestones.
- Track progress through a learning path.
- Review study activity and completed tasks.
- Use summaries and charts to understand learning consistency.

### Arabic and English experience

The application is intended to support both:

- **English** — left-to-right (LTR).
- **Arabic** — right-to-left (RTL).

Language selection should be reflected throughout navigation, forms, messages, dates, validation, and other user-facing content. Arabic and English layouts should remain usable across desktop, tablet, and mobile screens.

## Product Areas

| Area | Purpose |
| --- | --- |
| Dashboard | A focused overview of today's learning and progress |
| Subjects | Organize courses, topics, and learning material |
| Tasks | Manage study actions, priorities, and deadlines |
| My Day / Planner | Arrange study blocks and daily priorities |
| Calendar | Review scheduled activities over time |
| Study Sessions | Record focused study time |
| Notes & Resources | Keep learning content and files organized |
| Learning Paths | Break goals into structured milestones |
| Gemini Assistant | Get AI-powered learning support |
| Quiz Generation | Create practice questions from selected learning topics or supported material |
| Analytics | Review study activity and progress |
| Settings | Manage account, language, appearance, and preferences |

> The availability of each area depends on the current implementation and its required Firebase or Gemini configuration. See the project reports and test results before treating a feature as production-ready.

## Technology Stack

The project is designed around the following technologies. Confirm the current repository's `package.json` and Firebase configuration for the exact versions and enabled services.

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| UI styling | Tailwind CSS and reusable UI components |
| Navigation | React Router |
| Data fetching and state | TanStack Query where used |
| Forms and validation | React Hook Form and Zod where used |
| Charts | Recharts where used |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File storage | Firebase Storage |
| AI | Google Gemini API |
| Security | Firebase Security Rules, server-side authorization, and App Check where configured |
| Deployment target | Google Cloud Run, if enabled for the current deployment |

## Architecture Principles

EG-StudyFlow AI is intended to follow these principles:

1. **User-owned data:** private records must be associated with the authenticated user.
2. **Server-side AI access:** Gemini API credentials must never be exposed in browser code.
3. **Explicit user approval:** AI-generated changes to tasks, notes, or schedules should require confirmation.
4. **Persistent storage:** user records and uploaded files should use persistent Firebase services rather than temporary browser or server memory.
5. **Validated input:** forms, API requests, and file uploads must be validated.
6. **Clear failure states:** missing credentials, quota exhaustion, network errors, and failed uploads must be reported honestly.
7. **Responsive and bilingual UI:** English LTR and Arabic RTL should be supported across screen sizes.

## Authentication and Security

The intended account workflow uses Firebase Authentication and includes:

- Account registration and sign-in.
- Sign-out and session restoration.
- Password recovery.
- Email verification before access to private workspace features.
- Protected routes and server-side authentication checks.
- Per-user access restrictions for Firestore documents and Storage files.

Security requirements for a production deployment include:

- Firestore Security Rules that enforce authentication, verified email where required, and record ownership.
- Storage Security Rules that restrict files to their owners and validate allowed file types and sizes.
- Server-side Firebase ID-token verification for privileged backend operations.
- App Check where configured and verified.
- Input validation, safe Markdown rendering, request limits, and secure error handling.
- Secrets stored in server-side environment configuration, never in client bundles.

**No application can be guaranteed to be completely secure.** Review the actual deployed rules, server endpoints, dependencies, and test evidence before using the platform with sensitive information.

## Getting Started

The exact commands depend on the scripts present in the current repository. The following steps describe the expected setup; use the project's actual configuration rather than copying placeholder values.

### Prerequisites

- Node.js version supported by the repository.
- npm (or the package manager specified by the lockfile).
- Access to the Firebase project used by the application.
- A Gemini API key for AI features.

### 1. Get the source code

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

Replace the placeholders with the actual repository URL and directory name.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Firebase

Use the Firebase project already associated with the application, where possible. Verify the configuration for:

- Firebase Authentication.
- Email/Password sign-in.
- Email verification templates and authorized domains.
- Cloud Firestore.
- Firestore Security Rules and required indexes.
- Firebase Storage and Storage Security Rules.
- App Check, if enabled.

Do not replace production Firebase configuration with a new project without a migration plan.

### 4. Configure Gemini securely

Add the Gemini API key to the server-side secrets or environment configuration supported by the deployment environment:

```text
GEMINI_API_KEY=<YOUR_GEMINI_API_KEY>
```

Never place the private Gemini key in a public frontend variable, commit it to Git, or paste it into source files. If the project uses a different server-side secret name, follow the actual backend configuration.

Gemini API access is subject to the connected project's model availability, rate limits, quota, and billing configuration. A `429` response may indicate a rate limit or exhausted quota; these cases should be distinguished and handled without endless retries.

### 5. Run the application

Inspect the available scripts first:

```bash
npm run
```

Then use the development command defined by the repository, commonly:

```bash
npm run dev
```

### 6. Build for production

Use the actual production build script defined in `package.json`, commonly:

```bash
npm run build
```

Do not assume a successful build proves that authentication, uploads, Gemini requests, or deployment are working. Test those workflows separately.

## File Upload Expectations

The file-management workflow should:

1. Validate file extension, MIME type, and size on the client and server where applicable.
2. Upload files to private Firebase Storage paths owned by the authenticated user.
3. Track real upload progress when resumable uploads are used.
4. Save file metadata in Firestore only after the upload workflow reaches the appropriate state.
5. Handle cancellation, retry, and partial failures.
6. Authorize previews and downloads.
7. Delete both the Storage object and its metadata safely, with recovery handling for partial failures.
8. Ensure one user cannot access another user's files.

Do not store large file contents as Base64 strings in Firestore. Do not make private learning files publicly readable as a shortcut.

## Deployment

The deployment target may use Google Cloud Run. Before publishing:

- Confirm the production build succeeds.
- Confirm the production start command uses the actual compiled entry point.
- Read the port from `process.env.PORT`.
- Bind the web server to `0.0.0.0` when running on Cloud Run.
- Verify Firebase and Gemini server-side configuration.
- Verify authentication authorized domains and email action URLs.
- Verify Firestore and Storage rules.
- Test `/health` if the application provides a health endpoint.
- Test the public URL after deployment.

A Cloud Run container must listen on the port provided by the environment. Increasing the startup timeout does not fix an application that never starts its HTTP server.

## Quality Assurance Checklist

Before considering a release ready, test the complete workflows:

### Authentication

- [ ] Registration creates a real account.
- [ ] Verification email is delivered.
- [ ] Unverified users are blocked from private pages and APIs.
- [ ] Valid verification links work.
- [ ] Expired or reused links show a recovery option.
- [ ] Login, logout, session restoration, and password recovery work.

### Study management

- [ ] Subjects can be created, edited, and deleted safely.
- [ ] Tasks can be created, updated, completed, and reopened.
- [ ] Planner entries persist after refresh.
- [ ] Calendar displays actual saved activities.
- [ ] Study sessions record accurate durations.
- [ ] Notes and learning paths persist correctly.

### File management

- [ ] Supported files upload successfully.
- [ ] Unsupported and oversized files are rejected.
- [ ] Upload progress reflects the actual upload task.
- [ ] Cancel and retry work.
- [ ] Files remain available after refresh and re-login.
- [ ] Authorized previews and downloads work.
- [ ] Deletion handles Storage and metadata correctly.
- [ ] Cross-user file access is denied.

### Gemini AI

- [ ] Gemini requests run server-side.
- [ ] Chat messages and conversations persist.
- [ ] Arabic and English prompts are handled correctly.
- [ ] Quiz generation validates the returned structure.
- [ ] File-based AI requests use actual supported file content.
- [ ] Missing keys and quota errors produce clear messages.
- [ ] Fallback models are used only when configured, supported, and available.
- [ ] No fake success response is shown when Gemini fails.

### Security and release

- [ ] Firestore ownership rules are tested.
- [ ] Storage ownership rules are tested.
- [ ] Backend endpoints verify authentication and authorization.
- [ ] Secrets are not exposed in frontend bundles or logs.
- [ ] Arabic RTL and English LTR work across supported screen sizes.
- [ ] Production build succeeds.
- [ ] Production startup and public deployment are verified.

## Project Status

**Status: Active development.**

EG-StudyFlow AI is being developed as a full-stack learning and productivity platform. Feature availability and production readiness must be confirmed against the current source code, configuration, and test reports. External services such as Firebase and Gemini require valid project configuration and may be subject to usage limits or billing.

## Future Development

Potential areas for continued development include:

- More advanced AI-assisted study recommendations.
- Improved document extraction and study-material processing.
- Richer learning analytics.
- Expanded scheduling and recurring study plans.
- More comprehensive accessibility testing.
- Additional automated end-to-end coverage.

## Creator and Copyright

**Created & Developed by Eng. Ibrahim Al-Ghazaly**  
**تم إنشاء وتطوير المنصة بواسطة الباشمهندس إبراهيم الغزالي**

© EG-StudyFlow AI. All Rights Reserved.

---

<p align="center">
  <strong>EG-StudyFlow AI</strong><br />
  <em>Your Learning. Your Goals. One Smart Workspace.</em>
</p>
