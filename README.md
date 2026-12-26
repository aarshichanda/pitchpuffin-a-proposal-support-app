# PitchPuffin

**Professional proposals, without the struggle.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20PitchPuffin-000000?logo=vercel&logoColor=white)](https://pitchpuffin.vercel.app/)

PitchPuffin is an AI-powered proposal generator built for freelancers, consultants and agencies. Enter project and client details, upload supporting documents, and generate a professional, client-ready PDF proposal in minutes.

**Enter details. Generate. Download and send.**

- **Live application:** https://pitchpuffin.vercel.app/
- **Contact:** hello@whiskingmonkey.com
- **Built by:** WhiskingMonkey

---

## Table of Contents

1. [Overview](#overview)
2. [How It Works](#how-it-works)
3. [Features](#features)
4. [Pricing](#pricing)
5. [Technology Stack](#technology-stack)
6. [Integrations](#integrations)
7. [Project Structure](#project-structure)
8. [Getting Started](#getting-started)
9. [API Reference](#api-reference)
10. [Database](#database)
11. [Deployment](#deployment)
12. [Security Considerations](#security-considerations)
13. [License](#license)

---

## Overview

Creating professional proposals can be time-consuming. Freelancers and agencies often need to interpret client briefs, organise service information, determine project scope and pricing, and prepare a polished document before they can even begin a client engagement.

PitchPuffin simplifies this process by using AI to transform project information and supporting documents into structured, professional proposals.

The platform supports document uploads, proposal customisation, PDF generation, account-based generation credits and a dashboard for managing previously generated proposals.

## How It Works

1. A freelancer or agency creates an account and logs in.
2. The user selects a subscription or one-time plan.
3. Payment is processed through Paddle.
4. Proposal generation credits are added to the user's account.
5. The user opens **Generate a New Proposal** and enters project details, client name, budget and timeline.
6. Supporting documents can be uploaded, including the client's brief and the freelancer's or agency's service information or price list.
7. PitchPuffin uses Google Gemini to generate the proposal.
8. The generated PDF becomes available in the user's dashboard and is also sent by email.
9. The user downloads the proposal and forwards it to the client.

### Important Field Distinction

| Field | Meaning |
|---|---|
| When do you need the proposal? | The deadline by which the freelancer needs the proposal. This date does not appear in the client-facing proposal. |
| Project Timeline | The estimated time required to complete the project, written from the agency's perspective and shown in the proposal. |

These fields serve different purposes and must not be treated as interchangeable.

---

## Features

### 1. AI-Powered Proposal Generation

- Generates professional, client-ready proposal content using Google Gemini.
- Accepts project details, client name, budget and project timeline.
- Supports document uploads in PDF, PNG, JPG and TXT formats.
- Supports files up to 5 MB per upload.
- Processes client documents and sender documents separately to maintain the correct source of scope and pricing information.
- Offers proposal size, theme and tone customisation.
- Generates downloadable PDF proposals.
- Supports regeneration of existing proposals.
- Delivers generated proposal PDFs through email.

### 2. User Accounts and Dashboard

- User registration and login.
- JWT-based authentication.
- Password hashing using bcrypt.
- Forgot-password and email-based password-reset workflow.
- Dashboard displaying previously submitted proposal requests.
- View and download generated proposals.
- Regenerate existing proposals.
- Delete proposals.
- Proposal status tracking:
  - `GENERATING`
  - `GENERATED`
  - `FAILED`
- Plan and pricing information within the dashboard.
- INR and USD currency selection.
- Review option for generated proposals.

### 3. Website and User Experience

- Responsive marketing homepage.
- INR/USD pricing toggle.
- Public sample proposal page.
- Mobile-responsive navigation.
- Privacy Policy, Terms of Service and Refund Policy pages.
- Penguin mascot favicon.

### 4. Payment and Credit Management

- Paddle checkout integration.
- Separate INR and USD prices for each plan.
- One-time Starter plan.
- Monthly Pro and Agency subscriptions.
- Generation credits associated with the logged-in user account.
- Online activation of access and credits after successful payment.

---

## Pricing

| Plan | India | International | Included |
|---|---:|---:|---|
| Starter | ₹499 one-time | $6 one-time | 1 generation credit |
| Monthly Pro | ₹1,999/month | $24/month | 10 generation credits every month |
| Agency | ₹4,999/month | $59/month | Unlimited generation credits |

PitchPuffin is a digital software product. Users purchase access to proposal-generation functionality through a one-time payment or subscription.

**Client project fees are separate from PitchPuffin charges.**

Freelancers and agencies independently determine and collect their project fees from their clients.

For example, a freelancer may charge a client ₹15,000 for a project, with 50% payable in advance and 50% on delivery. PitchPuffin earns only the applicable proposal fee or subscription fee.

---

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | React, Vite, React Router |
| Backend | Node.js, Express |
| Database | PostgreSQL (Neon) |
| AI Generation | Google Gemini |
| Authentication | JWT, bcrypt |
| Payments | Paddle |
| Email | Nodemailer, Titan Email SMTP |
| File Handling | Document upload and PDF generation |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

---

## Integrations

### Google Gemini

Google Gemini powers AI proposal generation.

The generation process uses:
- Project information entered by the user.
- Client-provided supporting documents.
- Freelancer or agency service information.
- Proposal customisation preferences.

Client documents and sender documents are processed separately to ensure the generated proposal uses the appropriate information for project requirements, scope and pricing.

### Paddle Payments

Paddle manages checkout and subscription billing.

The integration supports:
- INR and USD pricing.
- Separate prices for each plan and currency.
- One-time and recurring payments.
- Association of the selected plan and currency with the logged-in user.
- Account-based generation credit allocation.

### Email Delivery

Email functionality uses Nodemailer with Titan Email SMTP.

Email workflows include:
- Account-related emails.
- Password-reset emails.
- Delivery of generated proposal PDFs.

---

## Project Structure

```text
PitchPuffin/
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Signup.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── RequestProposal.jsx
│   │   │   ├── Pricing.jsx
│   │   │   ├── Payment.jsx
│   │   │   ├── SampleProposal.jsx
│   │   │   ├── ReviewBox.jsx
│   │   │   ├── PrivacyPolicy.jsx
│   │   │   ├── Terms.jsx
│   │   │   └── RefundPolicy.jsx
│   │   ├── assets/
│   │   │   ├── penguin.png
│   │   │   └── favicon.png
│   │   ├── App.jsx
│   │   └── index.html
│   └── package.json
│
├── backend/
│   ├── server.js
│   ├── .env
│   └── package.json
│
└── README.md
```

---

## Getting Started

### Prerequisites

Ensure the following are available:

- Node.js and npm.
- A Neon PostgreSQL database.
- A Google Gemini API key.
- A Paddle account with live prices configured for each plan and currency.
- Titan Email SMTP credentials.

### 1. Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
DATABASE_URL=your_neon_postgres_url
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key

EMAIL_HOST=smtp.titan.com
EMAIL_USER=your_titan_email
EMAIL_PASS=your_titan_app_password

PORT=5000
```

Start the backend:

```bash
node server.js
```

The backend runs locally at:

```text
http://localhost:5000
```

### 2. Set Up the Frontend

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_URL=http://localhost:5000
VITE_PADDLE_CLIENT_TOKEN=your_paddle_client_token

VITE_PADDLE_PITCHPUFFIN_SINGLE_PRICE_499=your_price_id
VITE_PADDLE_PITCHPUFFIN_SINGLE_PRICE_6=your_price_id

VITE_PADDLE_PITCHPUFFIN_PRO_PRICE_1999=your_price_id
VITE_PADDLE_PITCHPUFFIN_PRO_PRICE_24=your_price_id

VITE_PADDLE_PITCHPUFFIN_AGENCY_PRICE_4999=your_price_id
VITE_PADDLE_PITCHPUFFIN_AGENCY_PRICE_59=your_price_id
```

The Vite development server runs locally at:

```text
http://localhost:5173
```

**Important:** Never commit real `.env` files or expose API keys, passwords, database credentials or payment secrets.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/signup` | Create a user account |
| POST | `/api/login` | Authenticate a user |
| POST | `/api/forgot-password` | Send a password-reset email |
| POST | `/api/reset-password` | Reset the account password |
| POST | `/api/request-proposal` | Submit proposal details and generate a proposal |
| GET | `/api/my-requests` | Retrieve the logged-in user's proposals |
| GET | `/api/my-requests/:id/pdf` | Download a generated proposal PDF |
| POST | `/api/my-requests/:id/regenerate` | Regenerate an existing proposal |
| DELETE | `/api/my-requests/:id` | Delete a proposal |

---

## Database

PitchPuffin uses PostgreSQL hosted on Neon.

### Users

The `users` table stores account information, including:

- User ID.
- Name.
- Email address.
- Hashed password.
- Subscription plan.
- Generation credits.

### Proposal Requests

The `proposal_requests` table stores proposal-related information, including:

- Request ID.
- User association.
- Client name.
- Project title.
- Project details.
- Budget.
- Project timeline.
- Proposal size.
- Theme.
- Tone.
- Generation status.
- Request date.

### Proposal Statuses

| Status | Meaning |
|---|---|
| `GENERATING` | Proposal generation is in progress. |
| `GENERATED` | The proposal PDF has been generated and is ready. |
| `FAILED` | Proposal generation failed. The user can attempt regeneration. |

---

## Deployment

PitchPuffin uses the following deployment architecture:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | Neon PostgreSQL |

### Deployment Configuration

1. Configure backend environment variables in Render.
2. Set the production API URL in the frontend's Vercel environment variables.
3. Configure Paddle client tokens and price IDs in Vercel.
4. Ensure the backend has the correct Neon database connection.
5. Configure Titan Email SMTP credentials securely.
6. Verify the deployed frontend and backend communicate correctly.

All credentials and sensitive configuration values must remain in environment variables.

---

## Security Considerations

- Passwords are hashed using bcrypt.
- JWT authentication protects authenticated user workflows.
- Database credentials and API keys are stored in environment variables.
- Uploaded documents should be validated by file type and size.
- User proposal records must remain associated with the correct authenticated account.
- Payment and credit allocation must be tied to verified payment events.

---

## License

**All rights reserved. PitchPuffin.**

The source code is maintained in a private repository. This repository contains the public product overview and documentation.

Built by **[WhiskingMonkey](https://whiskingmonkey.com/)**.
