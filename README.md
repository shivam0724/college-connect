# College Connect

College Connect is a comprehensive web platform built with Next.js, designed to enhance communication and resource sharing between students and faculty members within an educational institution. It provides a centralized hub for academic activities, real-time interaction, and information dissemination.

## Features

*   **Role-Based Access:** Distinct interfaces and functionalities for Students and Faculty.
*   **Authentication:** Secure user login and session management using NextAuth.js.
*   **User Profiles:** View and manage personal, contact, and college details.
*   **Notice Board:** Faculty can post notices and announcements visible to students and/or faculty.
*   **Assignments:** Faculty can create and assign tasks; students can view assigned work.
*   **Notes & Course Material:** Faculty can share educational materials (PDFs, documents) with students.
*   **Timetable:** Display of class schedules.
*   **Live Chat:** Real-time chat rooms for interactive sessions (powered by Socket.IO).
*   **Group Chat & Private Chat:** Dedicated spaces for group discussions and one-on-one conversations.
*   **Quiz Section:** Platform for posting and taking quizzes.
*   **Faculty Directory:** Information about faculty members.
*   **File Uploads:** Securely upload and manage files for notes and notices.
*   **Password Reset:** Functionality for users to reset forgotten passwords.
*   **Responsive Design:** UI built with Tailwind CSS and Shadcn UI for a consistent experience across devices.

## Tech Stack

*   **Frontend:** Next.js (v15+ with App Router), React (v19+), Tailwind CSS (v4+), Shadcn UI
*   **Backend:** Next.js (API Routes), Node.js, Express.js (for Socket.IO server)
*   **Database:** MongoDB (with Mongoose)
*   **Authentication:** NextAuth.js (v5 beta)
*   **Real-time Communication:** Socket.IO (v4+)
*   **Form Handling:** React Hook Form, Zod (for validation)

## Prerequisites

*   Node.js (LTS version recommended, e.g., v18 or v20)
*   npm, yarn, pnpm, or bun
*   MongoDB instance (local or cloud-hosted)

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/shivam0724/college-connect.git
    cd college-connect
    ```

2.  **Install dependencies:**
    Choose your preferred package manager:
    ```bash
    npm install
    # or
    yarn install
    # or
    pnpm install
    # or
    bun install
    ```

3.  **Set up environment variables:**
    Create a `.env.local` file in the root of the project and add the following variables:
    ```plaintext
    MONGO_URI=your_mongodb_connection_string_here
    AUTH_SECRET=generate_a_strong_secret_for_nextauth # You can generate one using: openssl rand -base64 32
    API=http://localhost:3000/api # Base URL for Next.js API routes
    PORT=3000 # Port for the Next.js application
    ROOT=http://localhost:3000 # Root URL of the application
    ```
    Replace `your_mongodb_connection_string_here` with your actual MongoDB connection string and generate a secure `AUTH_SECRET`.

4.  **Run the Socket.IO server:**
    The live chat feature requires a separate Socket.IO server. Open a new terminal window/tab in the project root and run:
    ```bash
    node server.js
    ```
    This will start the Socket.IO server, by default on `http://localhost:4000`.

5.  **Run the Next.js development server:**
    In another terminal window/tab:
    ```bash
    npm run dev
    # or
    yarn dev
    # or
    pnpm dev
    # or
    bun dev
    ```
    Open [http://localhost:3000](http://localhost:3000) (or the port you specified in `PORT`) with your browser to see the result.

You can start editing the main page by modifying `app/page.js`. The page auto-updates as you edit the file.
This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Project Structure

A brief overview of the key directories:
```
└── college-connect/
    ├── app/                  # Next.js App Router (pages, API routes, layouts)
    │   ├── (root)/           # Main application routes (login, student/faculty dashboards)
    │   └── api/              # API endpoints (auth, file uploads)
    ├── components/           # React components
    │   ├── dashboard/        # Components for different dashboard sections
    │   ├── Navigation/       # Navbar and Sidebar components
    │   └── shadcn/           # Shadcn UI components
    ├── hooks/                # Custom React hooks (Socket.IO, session management)
    ├── lib/                  # Core logic and utilities
    │   ├── db/               # Database connection and operations
    │   ├── schema/           # Mongoose schemas for database models
    │   ├── dashboard/        # Logic for dashboard features (assignments, notes, notices)
    │   └── types/            # Zod schemas for data validation
    ├── public/               # Static assets and user-uploaded files
    ├── server.js             # Standalone Express/Socket.IO server for live chat
    ├── auth.js               # NextAuth.js configuration
    ├── middleware.js         # Next.js middleware for route protection
    ├── next.config.mjs       # Next.js configuration
    └── package.json          # Project dependencies and scripts
```
