<div align="center">

<img src="https://raw.githubusercontent.com/aarshichanda/pitchpuffin-a-proposal-support-app/main/assets/pitchpuffin-mascot.png" width="112" alt="PitchPuffin mascot" />

# PitchPuffin

### Your next client deserves a better proposal.

An AI-powered proposal generator for freelancers and independent service providers.
Turn project details into structured client proposals and downloadable PDF documents.

[![Live application](https://img.shields.io/badge/Live%20Application-Open%20PitchPuffin-FF705B?style=for-the-badge&logo=vercel&logoColor=white)](https://pitchpuffin.vercel.app/)
[![Built by WhiskingMonkey](https://img.shields.io/badge/Built%20by-WhiskingMonkey-17243A?style=for-the-badge)](https://whiskingmonkey.com/)

</div>

---

## A look inside PitchPuffin

PitchPuffin helps freelancers move from a project brief to a polished proposal without building every document from scratch.

<p align="center">
  <img src="https://raw.githubusercontent.com/aarshichanda/pitchpuffin-a-proposal-support-app/main/assets/pitchpuffin-home.webp" width="100%" alt="PitchPuffin landing page" />
</p>

<p align="center"><em>The public landing page introduces the proposal-generation workflow and product plans.</em></p>

---

## How it works

PitchPuffin follows a simple journey: provide the project context, generate a proposal, and manage the resulting document from your account.

```mermaid
flowchart TD
    A([Create an account / Sign in]) --> B[Open the proposal form]
    B --> C[Enter sender, client and project details]
    C --> D[Choose proposal size, tone and visual theme]
    D --> E[Optionally attach business and client documents]
    E --> F[Submit proposal request]
    F --> G[Backend sends context to Gemini]
    G --> H[Proposal content is generated]
    H --> I[PDF document is created]
    I --> J[Proposal is saved to the account]
    J --> K[Access, download or manage it in the dashboard]
```

### 1. Add the project context

Provide the sender and client details, project title, requirements, budget and timeline. You can also select the proposal size, writing tone and document theme.

### 2. Add supporting documents

Attach relevant business documents and client-provided files to give the generator more context. The application accepts PDF, image and text files in its proposal workflow.

### 3. Generate the proposal

The backend prepares the supplied information and uses the Gemini API to generate a structured proposal. The prompt is designed to avoid inventing project details, prices, dates or claims that were not supplied.

### 4. Get the PDF and manage it

PitchPuffin creates a PDF proposal and saves the request against the signed-in user's account. Users can access their proposal history and download generated documents from the dashboard.

---

## The user dashboard

The dashboard gives users a single place to monitor proposal activity and access their work.

<p align="center">
  <img src="https://raw.githubusercontent.com/aarshichanda/pitchpuffin-a-proposal-support-app/main/assets/pitchpuffin-dashboard.webp" width="100%" alt="PitchPuffin user dashboard with personal email address blurred" />
</p>

The dashboard includes:

- Total proposal count
- Generating, generated and failed status counts
- Quick access to create a new proposal
- Links to proposal history and plan information
- Account settings

---

## What is included

| Area | Capabilities |
|---|---|
| Account access | Sign-up, login, password recovery and reset |
| Proposal creation | Client details, project brief, budget and timeline |
| Personalisation | Proposal size, tone and visual theme options |
| Supporting files | Upload sender and client documents |
| AI generation | Gemini-powered proposal content generation |
| PDF output | Generate and download proposal PDFs |
| Proposal management | View proposal history, regenerate and delete own requests |
| Payments | Plan selection and Paddle payment webhook handling |
| Email | Transactional email and proposal delivery workflows |
| Administration | Review proposal requests and manage request status |

---

## User and admin workflows

```mermaid
flowchart LR
    subgraph User[Freelancer]
      U1[Sign in] --> U2[Submit proposal brief]
      U2 --> U3[Upload supporting files]
      U3 --> U4[Receive generated PDF]
      U4 --> U5[Manage proposals]
    end

    subgraph System[PitchPuffin services]
      S1[Express API] --> S2[(PostgreSQL)]
      S1 --> S3[Gemini API]
      S1 --> S4[PDF generation]
      S1 --> S5[Cloudinary]
      S1 --> S6[Email service]
      S1 --> S7[Paddle webhook]
    end

    subgraph Admin[Admin]
      A1[Review requests] --> A2[Update request status]
    end

    U2 --> S1
    U3 --> S5
    S3 --> S4
    S4 --> U4
    S2 --> U5
    S1 --> A1
```

The admin interface provides a separate view for reviewing proposal requests and updating their statuses. The repository also contains admin-side file handling and proposal-management functionality.

---

## Technology and integrations

<div align="center">

![React](https://img.shields.io/badge/React-19-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat&logo=postgresql&logoColor=white)

</div>

| Layer | Technology / Service | Purpose |
|---|---|---|
| Frontend | React 19, Vite, React Router | User interface and client-side routing |
| Backend | Node.js, Express 5 | REST API and application logic |
| Database | PostgreSQL (`pg`) | Users, proposal requests and payment records |
| Authentication | JSON Web Tokens, bcryptjs | Authenticated access and password hashing |
| AI | Google Gemini API | Proposal content generation |
| PDF | PDFKit | Proposal document creation |
| File storage | Cloudinary, Multer | Upload handling and cloud file storage |
| Payments | Paddle webhook integration | Payment event handling |
| Email | Nodemailer | Email delivery |
| Deployment configuration | Vercel configuration files | Frontend/API deployment routing |

---

## Application structure

```text
pitchpuffin/
├── api/
│   └── send-email.js
├── backend/
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── pages/
│   │   │   ├── Admin.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── RequestProposal.jsx
│   │   │   ├── Pricing.jsx
│   │   │   ├── Payment.jsx
│   │   │   └── ...
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── vercel.json
└── README.md
```

---

## Product plans

PitchPuffin includes a plans and pricing experience with monthly proposal-generation allowances and downloadable PDF output. Current plan prices and allowances are displayed on the [live pricing page](https://pitchpuffin.vercel.app/pricing).

---

## Project status

PitchPuffin is deployed and has an implemented frontend and backend. The repository includes the core proposal-generation workflow, account access, dashboard, PDF generation, file uploads, payment-event handling and administrative screens.

This README describes the implementation represented in the supplied project source. It does not claim independent production security, load or end-to-end testing.

---

## About PitchPuffin

PitchPuffin is a product by **WhiskingMonkey**. It is built to help freelancers and independent professionals spend less time formatting proposals and more time moving client conversations forward.

<div align="center">

**PitchPuffin — Make your next proposal count.**

[Website](https://pitchpuffin.vercel.app/) · [WhiskingMonkey](https://whiskingmonkey.com/) · [Contact](mailto:hello@whiskingmonkey.com)

<sub>This repository provides a public overview of PitchPuffin. Application source code and deployment configuration are maintained separately where applicable.</sub>

<sub>© PitchPuffin. All rights reserved.</sub>

</div>
