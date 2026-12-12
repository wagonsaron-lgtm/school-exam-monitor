# School Exam Monitor

A browser-based, multi-tenant examination and AI-assisted proctoring platform for schools. The application provides separate teacher and student portals, supports PDF-based and digital-question exams, and sends examination and proctoring events to a Supabase backend.

**Live application:** https://wagonsaron-lgtm.github.io/school-exam-monitor/  
**Repository:** https://github.com/wagonsaron-lgtm/school-exam-monitor

> The project is deployed as two standalone HTML applications. There is no `index.html` entry point.

---

## Contents

- [Overview](#overview)
- [Application portals](#application-portals)
- [Features](#features)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Supabase configuration](#supabase-configuration)
- [Deployment](#deployment)
- [Browser permissions and compatibility](#browser-permissions-and-compatibility)
- [Security and privacy](#security-and-privacy)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

## Overview

School Exam Monitor is designed to help schools publish examinations, monitor active exam sessions, and review events that may require a teacher's attention.

The platform separates teacher administration from the student examination experience. School context is passed to the student portal through a school-specific URL parameter, while exam data, submissions, and monitoring events are coordinated through Supabase.

Proctoring features use browser-accessible camera and microphone input with client-side machine-learning models. Detection results are **signals for review**, not automatic proof of academic misconduct.

## Application portals

### 1. Teacher Admin & CCTV Control Room

File: `teacher-admin-v5.html`

The teacher portal provides the administrative and monitoring interface.

- PIN-gated access to the teacher interface.
- School tenant creation and school invitation-link generation.
- Exam creation and publishing.
- PDF-based exams with answer bubble sheets.
- Direct multiple-choice and True/False questions.
- Live student monitoring grid.
- Violation/event filtering, including configurable risk thresholds.
- Real-time exam-completion notifications with visual and audio alerts.

### 2. Student Examination Portal

File: `student-exam-v5.html`

The student portal provides the examination interface for a selected school.

- School context selected through the `school` URL parameter.
- English and Amharic interface toggle.
- Timed examination sessions.
- PDF exam viewing with digital answer bubbles.
- Direct multiple-choice and True/False question answering.
- Browser-event monitoring, including tab visibility, window focus, fullscreen changes, and clipboard-related events.
- Client-side face, hand, and object detection using MediaPipe.
- Audio-based activity signals using the Web Audio API.
- Monitoring events and snapshots sent to Supabase where configured.

Example URL format:

```text
https://wagonsaron-lgtm.github.io/school-exam-monitor/student-exam-v5.html?school=YOUR_SCHOOL_CODE
```

Replace `YOUR_SCHOOL_CODE` with the school identifier generated for the intended tenant. Do not use a sample school code as a real tenant credential.

## Features

| Area | Capabilities |
|---|---|
| Multi-school workflow | School-specific tenant context and invitation links |
| Exam authoring | PDF + bubble-sheet exams and direct digital questions |
| Question types | Multiple choice (A/B/C/D) and True/False |
| Student experience | Bilingual UI, countdown timer, exam interface |
| Session monitoring | Live monitoring view and completion notifications |
| Proctoring signals | Face, hand, object, browser-event, and audio activity signals |
| Backend | Supabase database and real-time event flow |

## Technology stack

- **Frontend:** HTML, CSS, and JavaScript.
- **Hosting:** GitHub Pages.
- **Backend services:** Supabase.
- **Database:** PostgreSQL through Supabase.
- **Live updates:** Supabase Realtime (where enabled in the project configuration).
- **Computer vision:** MediaPipe Tasks Vision, including Face Landmarker, Hand Landmarker, and Object Detector.
- **Audio analysis:** Web Audio API.

The frontend is intentionally lightweight and does not require a Node.js build step for GitHub Pages deployment.

## Architecture

```text
                    GitHub Pages
                         |
             +-----------+-----------+
             |                       |
     teacher-admin-v5.html   student-exam-v5.html
             |                       |
       Teacher actions          Student exam session
             |                       |
             +-----------+-----------+
                         |
                      Supabase
                         |
        +----------------+----------------+
        |                |                |
   school_exams     school_invites   exam_violations
        |                |                |
        +--------- PostgreSQL ------------+
                         |
                  Realtime events
                         |
              Teacher monitoring UI
```

The diagram shows the main components and data flows described for the application. The exact database schema, policies, and enabled Realtime publications are determined by the Supabase project configuration.

### Tenant context

The student portal receives a school identifier through the URL, for example `?school=YOUR_SCHOOL_CODE`. This is a way to select tenant context in the user interface; it is **not, by itself, a security boundary**.

Tenant data access must be enforced by database policies and trusted authorization checks. See [Security and privacy](#security-and-privacy).

## Repository structure

The primary application entry points are:

```text
school-exam-monitor/
├── teacher-admin-v5.html
├── student-exam-v5.html
└── README.md
```

Other assets or supporting files may be added as the project evolves. The two HTML files are opened directly; there is no root `index.html` redirect page.

## Getting started

### Use the hosted application

- Teacher portal: https://wagonsaron-lgtm.github.io/school-exam-monitor/teacher-admin-v5.html
- Student portal: https://wagonsaron-lgtm.github.io/school-exam-monitor/student-exam-v5.html?school=YOUR_SCHOOL_CODE

Teacher access requires the configured authorization code. Obtain access details from the project administrator through a secure channel. **Access codes are intentionally not published in this README.**

### Run locally

1. Clone or download the repository.
2. Open the project folder.
3. Serve the files using a local static web server, or use a browser-supported local development workflow.
4. Open `teacher-admin-v5.html` or `student-exam-v5.html` directly through the local server.
5. Confirm that the Supabase project configuration points to the intended development environment.

Camera and microphone access generally require a secure context: HTTPS or localhost. Opening files directly with a `file://` URL may prevent browser APIs or model assets from working correctly.

No package installation or frontend build command is required for the current standalone HTML deployment.

## Supabase configuration

The application uses Supabase for backend data and live event exchange. The project description identifies these core tables:

- `school_exams` — exam records and published exam content.
- `school_invites` — school invitation and tenant onboarding records.
- `exam_violations` — proctoring and browser-event records.

The deployed database may contain additional tables or supporting objects. Use the actual Supabase schema as the source of truth.

When configuring a development or production environment:

1. Create or select the appropriate Supabase project.
2. Apply the database schema and migrations required by the current frontend.
3. Configure the frontend with the correct Supabase project URL and **publishable/anon key**.
4. Enable Realtime for only the tables that need live updates.
5. Configure and test Row Level Security (RLS) policies for every tenant-owned table.
6. Test teacher, student, and cross-tenant access using separate test accounts and school tenants.

### Key management

A browser-based application cannot keep credentials embedded in its JavaScript secret. A Supabase publishable/anon key is designed for client use when access is protected by appropriate database policies.

**Never place a Supabase `service_role` key, database password, private API key, or other privileged secret in either HTML file or any public repository.** Rotate any privileged key that has been exposed.

## Deployment

The project is hosted using GitHub Pages.

1. Push the application files to the repository's deployment branch.
2. In the repository, open **Settings → Pages**.
3. Confirm the configured source branch and folder.
4. Save changes and wait for the GitHub Pages deployment to complete.
5. Test both portal URLs over HTTPS.
6. Verify that the production frontend connects to the intended Supabase project.

Because there is no `index.html`, users should be given the direct portal URLs rather than the repository root URL.

## Browser permissions and compatibility

The student portal may request access to:

- **Camera:** for face, hand, and object-detection signals.
- **Microphone:** for audio activity analysis.

Students should be informed before an exam about what is collected, why it is collected, who can review it, and how long it is retained. Permission denial, unavailable devices, background tabs, network interruptions, and browser differences can affect monitoring.

Use a current browser version with WebRTC, Web Audio, and the required MediaPipe model/runtime features. Test the actual supported browser/device combinations before using the system in a school examination.

## Security and privacy

This application handles sensitive educational and potentially biometric or audio-derived information. A production deployment should be reviewed before use with real students.

Recommended safeguards:

- Enforce tenant isolation in Supabase using RLS policies based on authenticated identity and trusted tenant membership.
- Do not rely on a URL parameter, hidden UI element, or client-side PIN check as authorization.
- Ensure teacher actions are authorized by trusted backend rules, not only by frontend gating.
- Restrict invitation creation, redemption, and reuse with server-validated rules and appropriate expiry.
- Keep privileged keys and secrets out of browser code and Git history.
- Limit access to camera/microphone-derived data and monitoring snapshots.
- Define retention and deletion rules for exam records, violations, and snapshots.
- Use HTTPS and restrict database access to the minimum required operations.
- Test that a user from one school cannot read or modify another school's records.
- Provide clear notice and obtain any required consent before collecting camera, microphone, or other monitoring data.

Browser-level restrictions such as fullscreen prompts, tab-switch detection, focus monitoring, and clipboard event handling are deterrents and monitoring signals. They cannot make a normal web page equivalent to a dedicated secure examination browser or prevent every form of circumvention.

AI detection can be wrong due to lighting, camera quality, accessibility needs, background activity, device limitations, and other environmental factors. Risk scores and alerts should support human review and should not independently determine a student's academic outcome.

## Known limitations

- The frontend is a browser application; it cannot fully control the operating system or the student's device.
- Camera and microphone monitoring depend on user permission and device availability.
- Computer-vision and audio models may produce false positives or miss events.
- Network connectivity is required for Supabase-backed synchronization.
- Actual tenant security depends on correctly configured backend authorization and RLS policies.
- A GitHub Pages deployment serves static frontend files; it does not provide a private server environment for secrets or privileged operations.

## Contributing

Contributions and issue reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes and test both portals.
4. Confirm that no credentials, student data, or private configuration are included.
5. Open a pull request describing the change and how it was tested.

For security-sensitive issues, avoid posting exploitable details or private student data in public issues.

## License

No license is specified in this repository's current README. Unless and until a license is added by the project owner, do not assume that the source code is licensed for reuse, redistribution, or modification by others.
