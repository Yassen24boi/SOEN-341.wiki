# CareerConnect Wiki

CareerConnect is a web application for job seekers and recruiters. Job seekers can manage a profile and resumes, find jobs, apply, and follow application progress. Recruiters can manage company details and job postings, review applicants, and send interview invitations.

## Wiki pages

- [[Getting Started]]
- [[Architecture]]
- [[Features]]
- [[Testing]]
- [[Contributing]]
- [[Troubleshooting]]

## Related documentation

- [Resume feedback AI](https://github.com/Yassen24boi/SOEN-341/blob/develop/Documentation/AI/resume-feedback.md)
- [Job matching AI](https://github.com/Yassen24boi/SOEN-341/blob/develop/Documentation/AI/job-matching.md)
- [Sprint 4 E2E demo script](https://github.com/Yassen24boi/SOEN-341/blob/develop/Documentation/Sprint_4_Demo_Script.md)
- [Contribution guidelines](https://github.com/Yassen24boi/SOEN-341/blob/develop/CONTRIBUTING.md)

# Getting Started

## Prerequisites

- Node.js 22 and npm.
- Git.
- A MongoDB database that the server can reach. For local development, use an approved development database; local MongoDB or an authorized MongoDB Atlas URI can be used.
- Ollama is optional and is only needed for the AI features.

Do not commit database credentials, tokens, or other secrets. Keep your local `server/.env` file private.

## Clone and install

```bash
git clone https://github.com/Yassen24boi/SOEN-341.git
cd SOEN-341

cd server
npm install

cd ../client
npm install


### `Architecture`

```markdown
# Architecture

CareerConnect consists of a React web client and a Node.js/Express API. MongoDB stores application data through Mongoose. Ollama is an optional local service for AI-assisted features.

## Main components

| Component | Location | Responsibility |
|---|---|---|
| Web client | `client/src/` | React pages, navigation, and browser-side interactions. Vite serves the development client. |
| API server | `server/server.js` | Express app, API middleware, database connection, scheduled reminders, and route registration. |
| API routes | `server/routes/` | Authentication, profiles, jobs, applications, notifications, resumes, recruiter tools, and saved jobs. |
| Data models | `server/models/` | Mongoose schemas for users, profiles, jobs, applications, resumes, interviews, notifications, and saved jobs. |
| Services | `server/services/` | Shared business logic, including reminders and local AI integrations. |
| Tests | `client/src/tests/`, `client/e2e/`, `server/tests/` | Frontend tests, browser-level flows, and backend tests. |

## Request flow

1. A user interacts with a page in the React client.
2. The client sends an HTTP request to the Express API.
3. Authentication middleware validates the user's token for protected operations.
4. Route handlers use Mongoose models and services to read or update MongoDB.
5. The API returns JSON for the client to render.

## API route groups

| Prefix | Purpose |
|---|---|
| `/api/auth` | Registration and login |
| `/api/profile` | Job-seeker profile |
| `/api/recruiter` | Recruiter profile and recruiter-specific operations |
| `/api/jobs` | Job postings, search, details, and recommendations |
| `/api/applications` | Applications and application status |
| `/api/notifications` | User notifications |
| `/api/resumes` | Resume-related operations and feedback |
| `/api/saved-jobs` | Saved job postings |

The server exposes `/api/health` for a simple health check.

## Client routes

The primary pages are declared in `client/src/App.jsx`. They include sign-in and account creation, job search and details, candidate profiles, saved jobs, application history, notifications, recruiter pages, and recruiter application details. Protected pages require authentication.

## Background and AI services

The server starts a reminder job for application-related reminders. AI features use a local Ollama model; they are optional and are not required for the rest of the application to run.

# Features

CareerConnect supports two account roles: job seeker and recruiter.

## Job seekers

- Create an account and sign in.
- Maintain a profile and manage resumes.
- Browse and search job postings and view job details.
- Save jobs for later.
- Apply to postings and review application history and status.
- Receive notifications and interview invitations.
- Optionally request resume feedback or job recommendations from the local AI features.

## Recruiters

- Maintain a recruiter profile, including company information.
- Create job postings and manage recruiter-owned postings.
- Review applications and candidate details.
- Update application status and send interview invitations.
- Receive notifications about applications.

## AI features

AI functionality is optional and runs through a locally hosted Ollama model:

- [Resume feedback documentation](https://github.com/Yassen24boi/SOEN-341/blob/develop/Documentation/AI/resume-feedback.md) describes general and job-tailored CV suggestions.
- [Job matching documentation](https://github.com/Yassen24boi/SOEN-341/blob/develop/Documentation/AI/job-matching.md) describes job recommendations.

AI-generated suggestions and scores should be reviewed by the user; they are not guarantees of job fit or hiring outcomes.

