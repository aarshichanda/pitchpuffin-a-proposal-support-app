# pitchpuffin-private
Pitchpuffin PDF making proposal handling site
PitchPuffin

PitchPuffin helps freelancers and agencies create and send professional proposal PDFs to their clients.

A user submits a proposal request. The request appears in the Admin panel. Admin uploads a proposal PDF and sends it to the user by email. The user can also track the request status from the Dashboard.

Features

User signup and login
Proposal request form with two attachment sections:
Own business documents
Client business documents
Client Dashboard with request status and revisions
Admin panel with:
All requests, Pending, Sent, Delivered filters
Delete request
Move request to Delivered
Download attached files
Send Proposal PDF by email
Real PayU checkout (test mode)
Proposal PDF email to the user

Tech Stack

Frontend: React + Vite
Backend: Node.js + Express
Database: PostgreSQL
Email: Nodemailer + Gmail
Payment: PayU

Project Structure

pitchpuffin/
  backend/
    server.js
    .env
    package.json
  frontend/
    src/
      pages/
        Home.jsx
        Dashboard.jsx
        Admin.jsx
        RequestProposal.jsx
        Payment.jsx
      App.jsx
      App.css
    package.json

Prerequisites

Node.js 18 or above
PostgreSQL
A Gmail account with App Password enabled

Setup

1. Clone the repository

git clone <your-repo-url>
cd pitchpuffin

2. Backend setup

cd backend
npm install

Create a .env file inside the backend folder:

DATABASE_URL=postgres://postgres:yourpassword@localhost:5432/pitchpuffin
JWT_SECRET=your-secret-key
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-16-digit-gmail-app-password
PAYU_KEY=your-payu-key
PAYU_SALT=your-payu-salt

Note: EMAIL_PASS must be a Gmail App Password, not your normal Gmail password. Create it from Google Account > Security > App Passwords.

Start the backend:

npm start

Backend will run on:

http://localhost:5000

You should see:

Server running on 5000
Tables ready

3. Frontend setup

Open a new terminal:

cd frontend
npm install
npm run dev

Frontend will run on:

http://localhost:5173

How It Works

User signs up and logs in.
User fills the Request Proposal form and uploads documents.
Request appears in the Admin panel.
Admin reviews the request and uploads the proposal PDF.
Admin clicks Send PDF. The PDF is emailed to the user.
User sees the status change to SENT in the Dashboard.
Admin moves the request to Delivered after confirmation.
User can pay using PayU checkout.

Email Notes

Proposal PDF email is sent from the email in EMAIL_USER.
Request Received confirmation email is disabled.
Forgot Password email is disabled.
If email shows as sent but does not arrive in Inbox, check:
Sender Gmail Sent folder
Receiver Spam / Junk folder
Wait 1-2 minutes, Gmail can be slow

Admin Access

Open the Admin page after login with an admin account. Use the sidebar to filter:

All Requests
Pending
Sent
Delivered

Git Push Steps

First time push

cd pitchpuffin
git init
git add .
git commit -m "PitchPuffin initial commit"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main

Later updates

git add .
git commit -m "Describe your change"
git push

Do not push .env file. Make sure .env is in .gitignore.

.gitignore

Create a .gitignore file in the project root:

node_modules/
.env
dist/

License

This project is for personal and commercial use by the PitchPuffin owner.

