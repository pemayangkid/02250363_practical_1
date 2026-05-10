# TikTok Clone — Next.js Web App

> A TikTok-inspired short-video web application built with Next.js, featuring a scrollable video feed, user authentication, and content upload functionality.

---

## Project Overview

This application replicates the core experience of TikTok's web interface — a sidebar-navigated layout with a video feed (For You / Following), user profiles, an explore page, live streams section, and upload functionality. Authentication is handled through login and signup forms with client-side validation.

---

## Technology Stack

| Category | Technology |
|---|---|
| **Framework** | Next.js (App Router) |
| **Language** | JavaScript (JSX) |
| **Styling** | Tailwind CSS |
| **Form Handling** | React Hook Form |
| **Icons** | react-icons |
| **Linting** | ESLint |

---

## Setup Instructions

### 1. Clone the repository

```bash
git clone [repository-url]
cd [project-name]
```

### 2. Install dependencies
npm install

### 3. Start the development server
npm run dev

### 4. Open in your browser
http://localhost:3000

---

## Application Structure
src/
├── app/
│   ├── layout.js              # Root layout with MainLayout wrapper
│   ├── page.js                # Home page — Video Feed (For You)
│   ├── following/
│   │   └── page.jsx           # Following feed page
│   ├── explore/
│   │   └── page.jsx           # Explore / discover page
│   ├── live/
│   │   └── page.jsx           # Live streams page
│   ├── upload/
│   │   └── page.jsx           # Video upload interface
│   ├── profile/
│   │   └── page.jsx           # User profile page
│   ├── login/
│   │   └── page.jsx           # Login form page
│   └── signup/
│       └── page.jsx           # Registration form page
├── components/
│   ├── layout/
│   │   └── MainLayout.jsx     # Sidebar + header shell layout
│   └── ui/
│       ├── VideoCard.jsx      # Individual video card component
│       └── VideoFeed.jsx      # Scrollable video feed list
└── lib/                       # Utility functions (future use)

---

## Key Components

### `MainLayout.jsx`
**Purpose:** The persistent shell that wraps all pages. Renders the left sidebar navigation and top header bar.  
**Contains:** Navigation links (Home, Following, Explore, Live, Profile, Upload), Login/Signup buttons.

### `VideoCard.jsx`
**Purpose:** Displays a single video post with metadata.  
**Props:** `video` object — includes title, author, likes, comments, and video source.

### `VideoFeed.jsx`
**Purpose:** Renders a scrollable list of `VideoCard` components simulating TikTok's For You feed.  
**Data:** Uses placeholder/mock data for video entries.

---

## Pages & Routes

| Route | Page | Description |
|---|---|---|
| `/` | Home | For You video feed |
| `/following` | Following | Feed from followed accounts |
| `/explore` | Explore | Discover trending content |
| `/live` | Live | Live stream listings |
| `/upload` | Upload | Video upload interface |
| `/profile` | Profile | User profile with video grid |
| `/login` | Login | Email & password login form |
| `/signup` | Sign Up | Registration form with validation |

---

## Authentication Flow

Authentication is handled entirely on the client side using **React Hook Form**.

1. **Login** (`/login`) — User enters email and password. On submit, a loading state is shown and the form simulates an API call.
2. **Signup** (`/signup`) — User fills in name, email, password, password confirmation, and agrees to terms. Validation runs before submission.
3. **Navigation** — Login/Signup buttons are present in the sidebar and header via `MainLayout.jsx`.
---

## Features Implemented

- **Video Feed (For You):** Scrollable feed of placeholder video cards on the home page.
- **Sidebar Navigation:** Persistent left nav with links to all major sections, styled to match TikTok's web layout.
- **Following Page:** Dedicated page for followed-account content.
- **Explore Page:** Grid-based discovery layout for trending content.
- **Live Page:** Placeholder live stream listings.
- **Upload Page:** UI for uploading video content, matching TikTok's upload flow.
- **Profile Page:** User profile with avatar, stats (followers, following, likes), and video grid.
- **Login Form:** Email/password form with validation (required fields, email format, min password length).
- **Signup Form:** Registration form with validation (required fields, email format, password match, terms checkbox).
- **Form Validation:** Implemented via React Hook Form with `register`, `handleSubmit`, `watch`, and `errors`.
- **Loading States:** Visual feedback during form submission to prevent duplicate requests.
- **Responsive Layout:** Tailwind CSS utility classes used throughout for layout and spacing.

---

## Form Validation Rules

| Field | Rules |
|---|---|
| Email | Required, must match email regex pattern |
| Password | Required, minimum 8 characters |
| Confirm Password | Must match the `password` field (custom `validate`) |
| Terms Checkbox | Must be checked (required) |

---

## Resources

- [React Docs](https://legacy.reactjs.org/docs)
- [Next.js Docs](https://nextjs.org/docs)
- [Next.js Routing & Navigation](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating)
- [React Hook Form Guide](https://www.freecodecamp.org/news/how-to-create-forms-in-react-using-react-hook-form/)
- [Tailwind CSS with Next.js](https://tailwindcss.com/docs/guides/nextjs)
- [MDN — Regular Expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)
