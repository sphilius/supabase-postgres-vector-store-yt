# CLAUDE.md - AI Assistant Guide

**Project:** Supabase Postgres Vector Store - Email RAG System
**Last Updated:** November 17, 2025
**For:** AI Assistants (Claude, GPT, etc.)

---

## Overview

This document provides AI assistants with essential context about this codebase, including structure, conventions, development workflows, and critical information needed to effectively contribute to this project.

### Project Summary

A **Next.js 14+ full-stack application** implementing **Retrieval-Augmented Generation (RAG)** for email management using:
- PostgreSQL + pgvector for vector storage
- OpenAI for embeddings and chat completions
- Supabase for database and authentication
- Next.js App Router with TypeScript

**Core Functionality:** Users store emails, which are chunked and embedded. Users can then ask natural language questions, and the system retrieves relevant email sections to generate AI-powered answers.

---

## Table of Contents

1. [Codebase Structure](#codebase-structure)
2. [Technology Stack](#technology-stack)
3. [Development Workflows](#development-workflows)
4. [Code Conventions](#code-conventions)
5. [Database Schema](#database-schema)
6. [API Routes](#api-routes)
7. [Authentication Flow](#authentication-flow)
8. [Common Tasks](#common-tasks)
9. [Known Issues & Limitations](#known-issues--limitations)
10. [Testing Guidelines](#testing-guidelines)
11. [Deployment](#deployment)
12. [Troubleshooting](#troubleshooting)

---

## Codebase Structure

### Directory Layout

```
supabase-postgres-vector-store-yt/
├── app/                              # Next.js App Router (v13+)
│   ├── (auth-pages)/                # Route group for auth pages
│   │   ├── forgot-password/page.tsx
│   │   ├── sign-in/page.tsx
│   │   ├── sign-up/page.tsx
│   │   ├── layout.tsx               # Auth pages wrapper
│   │   └── smtp-message.tsx         # SMTP notice component
│   ├── api/                         # API Routes (serverless functions)
│   │   ├── ask-question/route.ts    # [POST] RAG question-answering
│   │   └── store-email/route.ts     # [POST] Email storage with embeddings
│   ├── ask-question/page.tsx        # Question UI
│   ├── auth/callback/route.ts       # OAuth callback handler
│   ├── protected/                   # Protected routes (auth required)
│   │   ├── page.tsx                 # Dashboard
│   │   └── reset-password/page.tsx
│   ├── send-email/page.tsx          # Email submission form
│   ├── actions.ts                   # Server actions for auth
│   ├── layout.tsx                   # Root layout (global)
│   ├── page.tsx                     # Home page
│   └── globals.css                  # Global styles + Tailwind
│
├── components/                       # React components
│   ├── ui/                          # shadcn/ui components (Radix UI)
│   │   ├── badge.tsx
│   │   ├── button.tsx
│   │   ├── checkbox.tsx
│   │   ├── dropdown-menu.tsx
│   │   ├── input.tsx
│   │   └── label.tsx
│   ├── tutorial/                    # Tutorial step components
│   ├── header-auth.tsx              # Auth state display
│   ├── theme-switcher.tsx           # Dark/light mode toggle
│   └── [other reusable components]
│
├── utils/                           # Utility functions
│   ├── supabase/
│   │   ├── check-env-vars.ts       # Env validation
│   │   ├── client.ts               # Browser Supabase client
│   │   ├── middleware.ts           # Session update logic
│   │   └── server.ts               # Server Supabase client
│   ├── cn.ts                       # className utility (clsx + twMerge)
│   └── utils.ts                    # Redirect helpers
│
├── lib/
│   └── utils.ts                    # Duplicate of utils/cn.ts (TODO: consolidate)
│
├── Configuration
│   ├── package.json                # Dependencies & scripts
│   ├── tsconfig.json               # TypeScript config
│   ├── tailwind.config.ts          # Tailwind customization
│   ├── components.json             # shadcn/ui config
│   ├── next.config.js              # Next.js config
│   ├── postcss.config.js           # PostCSS plugins
│   ├── middleware.ts               # Next.js middleware (auth)
│   └── .gitignore                  # Git ignore patterns
│
└── Documentation
    ├── README.md                    # SQL schema & setup
    ├── UPDATES.md                   # Status report
    └── CLAUDE.md                    # This file
```

### File Naming Conventions

- **Pages:** `page.tsx` (Next.js App Router convention)
- **Layouts:** `layout.tsx`
- **API Routes:** `route.ts` (Next.js convention)
- **Components:** PascalCase (e.g., `HeaderAuth.tsx`, `SubmitButton.tsx`)
- **Utilities:** camelCase (e.g., `checkEnvVars.ts`)
- **Types:** PascalCase interfaces (e.g., `Email`, `EmailSection`)

### Import Aliases

```typescript
// tsconfig.json path alias
"@/*" → "/*"

// Usage examples
import { createClient } from "@/utils/supabase/server"
import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"
```

---

## Technology Stack

### Core Framework
- **Next.js:** latest (App Router, React Server Components, Server Actions)
- **React:** 18.2.0
- **TypeScript:** 5.3.3
- **Node.js:** Runtime for API routes

### Database & Backend
- **PostgreSQL:** Via Supabase (managed)
- **pgvector:** Vector extension for similarity search
- **Supabase:** Database, Auth, Storage (BaaS)
- **Supabase Client:** `@supabase/supabase-js`, `@supabase/ssr`

### AI & ML
- **OpenAI API:** `openai` ^4.67.3
  - **Embeddings:** `text-embedding-3-small` (1536 dimensions)
  - **Chat:** `gpt-4o-mini` (cost-effective, fast)
- **Vector Search:** HNSW index with cosine similarity

### UI & Styling
- **Tailwind CSS:** 3.4.1 (utility-first CSS)
- **shadcn/ui:** Component library (Radix UI primitives)
- **Radix UI:** Accessible component primitives
- **next-themes:** Theme management (light/dark)
- **lucide-react:** Icon library
- **Geist:** Font family (Vercel design system)

### Validation & Utilities
- **Zod:** ^3.23.8 (schema validation)
- **clsx + tailwind-merge:** Class name utilities
- **class-variance-authority:** Component variants

---

## Development Workflows

### Initial Setup

```bash
# 1. Clone repository
git clone <repo-url>
cd supabase-postgres-vector-store-yt

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your credentials

# 4. Set up Supabase database
# - Run SQL from README.md in Supabase SQL Editor
# - Create tables: emails, email_sections
# - Create RPC function: match_filtered_email_sections
# - Enable pgvector extension

# 5. Run development server
npm run dev
# Opens at http://localhost:3000
```

### Environment Variables

**Required in `.env.local`:**

```bash
# Supabase (get from Supabase Dashboard → Settings → API)
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# OpenAI (get from OpenAI Platform → API Keys)
OPENAI_API_KEY=sk-proj-xxxxx...
```

**Notes:**
- `NEXT_PUBLIC_*` variables are exposed to the browser
- `OPENAI_API_KEY` is server-side only (never exposed to client)
- Anon key is safe to expose (Supabase RLS protects data)

### Development Commands

```bash
# Development server (hot reload)
npm run dev

# Production build
npm run build

# Start production server (after build)
npm start

# Type checking (manual, not in package.json)
npx tsc --noEmit

# Linting (not configured yet)
# TODO: Add ESLint
```

### Git Workflow

```bash
# Current development branch
git checkout claude/document-repo-status-01PG99ipEbyeriiQnywwjcSq

# Create feature branch
git checkout -b feature/your-feature-name

# Commit changes
git add .
git commit -m "feat: your feature description"

# Push to remote
git push -u origin feature/your-feature-name
```

### Branch Naming Conventions

- `feature/*` - New features
- `fix/*` - Bug fixes
- `docs/*` - Documentation updates
- `refactor/*` - Code refactoring
- `test/*` - Test additions

---

## Code Conventions

### TypeScript Guidelines

1. **Use Interfaces for Data Structures**
   ```typescript
   interface Email {
     subject: string;
     sender: string;
     recipient: string[];
     cc?: string[];
     bcc?: string[];
     body: string;
   }
   ```

2. **Use Zod for Validation**
   ```typescript
   const emailSchema = z.object({
     subject: z.string(),
     sender: z.string().email(),
     recipient: z.array(z.string().email()),
     body: z.string(),
   });
   ```

3. **Avoid `any` Types**
   - Current issue: RPC function returns `any`
   - TODO: Create proper types for all responses

4. **Use Proper Error Handling**
   ```typescript
   try {
     const result = await operation();
   } catch (error: any) {
     console.error("Operation failed:", error);
     return NextResponse.json(
       { error: error.message },
       { status: 500 }
     );
   }
   ```

### React Component Conventions

1. **Server Components by Default**
   - Use `"use client"` only when needed
   - Server components for data fetching
   - Client components for interactivity

2. **File Organization**
   ```typescript
   // 1. Imports
   import { useState } from "react";

   // 2. Type definitions
   interface Props { ... }

   // 3. Component
   export default function Component({ props }: Props) {
     // 4. Hooks
     const [state, setState] = useState();

     // 5. Event handlers
     const handleEvent = () => { ... };

     // 6. Render
     return <div>...</div>;
   }
   ```

3. **Naming**
   - Components: PascalCase (`EmailForm`)
   - Props: camelCase (`onSubmit`, `isLoading`)
   - Event handlers: `handleX` (`handleSubmit`, `handleClick`)

### API Route Conventions

1. **Structure**
   ```typescript
   // app/api/endpoint/route.ts
   import { NextRequest, NextResponse } from "next/server";

   export async function POST(request: NextRequest): Promise<NextResponse> {
     try {
       // 1. Parse request
       const data = await request.json();

       // 2. Validate
       const validated = schema.safeParse(data);
       if (!validated.success) {
         return NextResponse.json(
           { error: "Invalid data", details: validated.error.errors },
           { status: 400 }
         );
       }

       // 3. Process
       const result = await processData(validated.data);

       // 4. Return
       return NextResponse.json({ result }, { status: 200 });
     } catch (error: any) {
       return NextResponse.json(
         { error: error.message },
         { status: 500 }
       );
     }
   }
   ```

2. **Error Responses**
   - 400: Bad Request (validation errors)
   - 401: Unauthorized (auth required)
   - 500: Internal Server Error (unexpected errors)

### Styling Conventions

1. **Tailwind First**
   ```tsx
   <div className="max-w-lg mx-auto p-4">
     <button className="w-full p-2 bg-blue-500 text-white rounded">
       Submit
     </button>
   </div>
   ```

2. **Use `cn()` for Conditional Classes**
   ```tsx
   import { cn } from "@/lib/utils";

   <button className={cn(
     "w-full p-2 rounded",
     isLoading ? "bg-gray-400" : "bg-blue-500 text-white"
   )}>
   ```

3. **shadcn/ui Components**
   ```tsx
   import { Button } from "@/components/ui/button";

   <Button variant="default" size="lg">
     Click Me
   </Button>
   ```

---

## Database Schema

### Tables

#### `emails`
```sql
CREATE TABLE emails (
  id SERIAL PRIMARY KEY,
  subject TEXT NOT NULL,
  sender TEXT NOT NULL,
  recipient TEXT[] NOT NULL,  -- Array of email addresses
  cc TEXT[],                  -- Optional CC
  bcc TEXT[],                 -- Optional BCC
  body TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Key Points:**
- `recipient`, `cc`, `bcc` are PostgreSQL arrays
- Arrays enable multiple recipients per email
- Use `@>` operator for array containment queries

#### `email_sections`
```sql
CREATE TABLE email_sections (
  id SERIAL PRIMARY KEY,
  email_id INT NOT NULL REFERENCES emails(id) ON DELETE CASCADE,
  section_content TEXT NOT NULL,    -- Chunked text
  embedding VECTOR(1536),           -- OpenAI embedding
  section_order INT,                -- Chunk sequence
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX section_embedding_hnsw_idx
ON email_sections USING hnsw (embedding vector_cosine_ops);
```

**Key Points:**
- Chunks are max 2000 characters (word-boundary split)
- HNSW index enables fast similarity search
- Cosine distance operator: `<->`
- Cascade delete: deleting email removes sections

### RPC Function

#### `match_filtered_email_sections`

**Purpose:** Find email sections similar to a query embedding, filtered by email address.

**Parameters:**
- `query_embedding` (vector(1536)): Question embedding
- `match_threshold` (float): Minimum similarity (-1 to 1)
- `match_count` (int): Max results
- `email_address` (text): Filter by sender or recipient

**Returns:**
```sql
TABLE (
  id int,
  email_id int,
  section_content text,
  similarity float
)
```

**Usage in Code:**
```typescript
const { data, error } = await supabase.rpc(
  "match_filtered_email_sections",
  {
    query_embedding: [0.1, 0.2, ...], // 1536 floats
    match_threshold: -0.3,
    match_count: 10,
    email_address: "user@example.com"
  }
);
```

**Important:**
- Similarity = `1 - cosine_distance`
- Threshold of -0.3 is very permissive
- Results ordered by similarity (descending)
- Limited to min(match_count, 200)

---

## API Routes

### POST `/api/store-email`

**Purpose:** Store an email with vector embeddings

**Request Body:**
```typescript
{
  subject: string;
  sender: string;        // email format
  recipient: string[];   // array of emails
  cc?: string[];         // optional
  bcc?: string[];        // optional
  body: string;
}
```

**Flow:**
1. Validate input with Zod
2. Insert email into `emails` table
3. Split body into chunks (2000 char, word-boundary)
4. For each chunk:
   - Generate embedding via OpenAI
   - Insert into `email_sections` with embedding
5. Return success

**Response:**
```typescript
// Success (200)
{ message: "Email stored successfully!" }

// Error (400)
{ error: "Invalid email data", details: [...] }

// Error (500)
{ error: "Error message" }
```

**File Location:** `/app/api/store-email/route.ts`

### POST `/api/ask-question`

**Purpose:** Answer a question using RAG

**Request Body:**
```typescript
{
  question: string;
}
```

**Flow:**
1. Generate embedding for question
2. Call `match_filtered_email_sections` RPC
   - ⚠️ Currently hardcoded to `"brandon@gmail.com"`
3. Retrieve top 10 similar sections
4. Combine sections as context
5. Call GPT-4o-mini with context + question
6. Return AI-generated answer

**Response:**
```typescript
// Success (200)
{ answer: "AI-generated response..." }

// Error (500)
{ error: "Error message" }
```

**File Location:** `/app/api/ask-question/route.ts`

**CRITICAL ISSUE:** Line 32 has hardcoded email filter:
```typescript
email_address: "brandon@gmail.com"  // ⚠️ FIX THIS
```

**Fix:**
```typescript
// Get user from session
import { createClient } from "@/utils/supabase/server";

const supabase = createClient();
const { data: { user } } = await supabase.auth.getUser();

if (!user?.email) {
  return NextResponse.json(
    { error: "Unauthorized" },
    { status: 401 }
  );
}

// Use user.email instead of hardcoded value
email_address: user.email
```

---

## Authentication Flow

### Supabase Auth

**Provider:** Supabase Auth (email/password)

**Key Files:**
- Server actions: `/app/actions.ts`
- Server client: `/utils/supabase/server.ts`
- Browser client: `/utils/supabase/client.ts`
- Middleware: `/middleware.ts`, `/utils/supabase/middleware.ts`

### Sign Up Flow

1. User submits form at `/sign-up`
2. Form calls `signUpAction` server action
3. Action calls `supabase.auth.signUp()`
4. Supabase sends confirmation email
5. User clicks email link → OAuth callback
6. Callback at `/auth/callback` exchanges code for session
7. Redirect to `/protected`

### Sign In Flow

1. User submits form at `/sign-in`
2. Form calls `signInAction` server action
3. Action calls `supabase.auth.signInWithPassword()`
4. Session created, redirect to `/protected`

### Protected Routes

**Middleware:** `/middleware.ts`
- Runs on every request (except static files)
- Calls `updateSession()` from `/utils/supabase/middleware.ts`
- Refreshes session if needed
- Redirects to `/sign-in` if accessing `/protected` without auth

**Server-Side Protection:**
```typescript
// In page.tsx or route.ts
import { createClient } from "@/utils/supabase/server";

const supabase = createClient();
const { data: { user } } = await supabase.auth.getUser();

if (!user) {
  redirect("/sign-in");
}
```

### Session Management

- Sessions stored in cookies
- Cookies managed by `@supabase/ssr`
- Server-side: Cookie-based client
- Client-side: Local storage + cookies

---

## Common Tasks

### Adding a New API Route

1. **Create file:** `/app/api/your-endpoint/route.ts`

2. **Implement handler:**
   ```typescript
   import { NextRequest, NextResponse } from "next/server";

   export async function POST(request: NextRequest) {
     try {
       const data = await request.json();
       // Process data
       return NextResponse.json({ result: "success" });
     } catch (error: any) {
       return NextResponse.json(
         { error: error.message },
         { status: 500 }
       );
     }
   }
   ```

3. **Add auth if needed:**
   ```typescript
   import { createClient } from "@/utils/supabase/server";

   const supabase = createClient();
   const { data: { user } } = await supabase.auth.getUser();

   if (!user) {
     return NextResponse.json(
       { error: "Unauthorized" },
       { status: 401 }
     );
   }
   ```

### Adding a New Page

1. **Create file:** `/app/your-page/page.tsx`

2. **Implement component:**
   ```typescript
   export default function YourPage() {
     return (
       <div>
         <h1>Your Page</h1>
       </div>
     );
   }
   ```

3. **Add to navigation** (if needed):
   - Update header component
   - Add link with `next/link`

### Adding a New Component

1. **Create file:** `/components/your-component.tsx`

2. **Implement:**
   ```typescript
   interface YourComponentProps {
     // Define props
   }

   export function YourComponent({ props }: YourComponentProps) {
     return <div>Component</div>;
   }
   ```

3. **Import and use:**
   ```typescript
   import { YourComponent } from "@/components/your-component";
   ```

### Adding a shadcn/ui Component

```bash
# Install a component
npx shadcn-ui@latest add <component-name>

# Example
npx shadcn-ui@latest add dialog
```

This adds the component to `/components/ui/`.

### Modifying RAG Behavior

**Chunk Size:**
- File: `/app/api/store-email/route.ts`
- Function: `splitIntoChunks(text, chunkSize = 2000)`
- Change `chunkSize` parameter (smaller = more precise, more API calls)

**Similarity Threshold:**
- File: `/app/api/ask-question/route.ts`
- Line: `match_threshold: -0.3`
- Range: -1 (least similar) to 1 (identical)
- Recommended: 0.5-0.8 for production

**Result Count:**
- File: `/app/api/ask-question/route.ts`
- Line: `match_count: 10`
- Increase for more context (more expensive)

**AI Model:**
- File: `/app/api/ask-question/route.ts`
- Line: `model: "gpt-4o-mini"`
- Alternatives: `gpt-4o`, `gpt-4-turbo`, `gpt-3.5-turbo`

---

## Known Issues & Limitations

### Critical Issues

1. **Hardcoded Email Filter** ⚠️
   - Location: `/app/api/ask-question/route.ts:32`
   - Issue: `email_address: "brandon@gmail.com"`
   - Impact: All users see same results
   - Fix: Use authenticated user's email

2. **No Row-Level Security (RLS)**
   - Issue: No Supabase RLS policies
   - Impact: Users can see all data if they bypass client
   - Fix: Add RLS policies in Supabase

3. **Dependencies Not Installed**
   - Status: `UNMET DEPENDENCIES`
   - Fix: Run `npm install`

4. **No Environment Variables**
   - Issue: No `.env.local` file
   - Impact: App won't connect to services
   - Fix: Create `.env.local` with credentials

### Major Limitations

5. **No Testing**
   - No test framework
   - No tests written
   - Risk: Regressions, bugs

6. **No Rate Limiting**
   - Risk: API abuse, high costs
   - Impact: OpenAI API bills can spike

7. **No Error Recovery**
   - No retry logic
   - API failures not handled gracefully

8. **No Pagination**
   - Limited to 10 results
   - Large datasets not handled

### Minor Issues

9. **Duplicate Utility Files**
   - `/lib/utils.ts` and `/utils/cn.ts`
   - Same function in both
   - Fix: Consolidate

10. **Type Safety Gaps**
    - RPC function returns `any`
    - Some type assertions needed

11. **No Logging**
    - Only `console.log`
    - No structured logging
    - No monitoring

---

## Testing Guidelines

### Test Framework (TODO - Not Implemented)

**Recommended Stack:**
```bash
npm install -D jest @testing-library/react @testing-library/jest-dom
npm install -D @testing-library/user-event
npm install -D jest-environment-jsdom
```

### Test Structure

```
__tests__/
├── api/
│   ├── store-email.test.ts
│   └── ask-question.test.ts
├── components/
│   ├── EmailForm.test.tsx
│   └── QuestionForm.test.tsx
└── utils/
    └── chunking.test.ts
```

### Example API Route Test

```typescript
// __tests__/api/store-email.test.ts
import { POST } from "@/app/api/store-email/route";

describe("POST /api/store-email", () => {
  it("should store email successfully", async () => {
    const request = new Request("http://localhost:3000/api/store-email", {
      method: "POST",
      body: JSON.stringify({
        subject: "Test",
        sender: "test@example.com",
        recipient: ["user@example.com"],
        body: "Test body"
      })
    });

    const response = await POST(request);
    const data = await response.json();

    expect(response.status).toBe(200);
    expect(data.message).toBe("Email stored successfully!");
  });
});
```

### Example Component Test

```typescript
// __tests__/components/QuestionForm.test.tsx
import { render, screen, fireEvent } from "@testing-library/react";
import AskQuestionPage from "@/app/ask-question/page";

describe("AskQuestionPage", () => {
  it("should render question form", () => {
    render(<AskQuestionPage />);
    expect(screen.getByText("Ask a Question")).toBeInTheDocument();
  });

  it("should submit question", async () => {
    render(<AskQuestionPage />);
    const input = screen.getByRole("textbox");
    const button = screen.getByRole("button", { name: /submit/i });

    fireEvent.change(input, { target: { value: "Test question?" } });
    fireEvent.click(button);

    // Assert loading state
    expect(button).toBeDisabled();
  });
});
```

### Running Tests (TODO)

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

---

## Deployment

### Vercel Deployment (Recommended)

**Prerequisites:**
- Vercel account
- Supabase project
- OpenAI API key

**Steps:**

1. **Push to GitHub**
   ```bash
   git push origin main
   ```

2. **Import to Vercel**
   - Go to vercel.com
   - Import repository
   - Configure project

3. **Set Environment Variables**
   - In Vercel Dashboard → Settings → Environment Variables
   - Add:
     - `NEXT_PUBLIC_SUPABASE_URL`
     - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
     - `OPENAI_API_KEY`

4. **Deploy**
   - Vercel auto-deploys on push
   - Or manually trigger deployment

5. **Verify**
   - Test sign-up/sign-in
   - Test email storage
   - Test question-answering

### Environment-Specific Configs

**Development:**
```bash
# .env.local
NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=local-dev-key
OPENAI_API_KEY=sk-dev-key
```

**Production:**
```bash
# Vercel Environment Variables
NEXT_PUBLIC_SUPABASE_URL=https://prod.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=prod-anon-key
OPENAI_API_KEY=sk-prod-key
```

### Post-Deployment Checklist

- [ ] Environment variables set
- [ ] Database migrations run
- [ ] RLS policies enabled
- [ ] SSL enabled
- [ ] Custom domain configured (optional)
- [ ] Monitoring set up
- [ ] Error tracking configured

---

## Troubleshooting

### Common Issues

#### "UNMET DEPENDENCIES" Error

**Problem:** npm shows unmet dependencies

**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
```

#### "Failed to fetch" in Browser

**Problem:** API routes return network errors

**Causes:**
1. Env vars not set
2. Supabase project not configured
3. OpenAI API key invalid

**Debug:**
```bash
# Check env vars
echo $NEXT_PUBLIC_SUPABASE_URL
echo $OPENAI_API_KEY

# Check dev server logs
npm run dev
# Look for errors in console
```

**Fix:**
- Create `.env.local` with correct values
- Restart dev server

#### "Invalid API Key" (OpenAI)

**Problem:** OpenAI returns 401

**Solution:**
- Check API key is valid
- Check key has credits
- Verify key starts with `sk-proj-` or `sk-`

#### "Function match_filtered_email_sections does not exist"

**Problem:** RPC function not found

**Solution:**
- Run SQL from README.md in Supabase SQL Editor
- Verify function exists:
  ```sql
  SELECT * FROM pg_proc WHERE proname = 'match_filtered_email_sections';
  ```

#### TypeScript Errors

**Problem:** TS compilation errors

**Solution:**
```bash
# Check for errors
npx tsc --noEmit

# Fix imports, types
# Common issues:
# - Missing type definitions
# - Incorrect import paths
# - Type mismatches
```

#### Build Fails

**Problem:** `npm run build` fails

**Common Causes:**
1. Type errors
2. Missing env vars (build-time)
3. Import errors

**Debug:**
```bash
npm run build 2>&1 | tee build.log
# Review build.log for specific errors
```

#### Database Connection Issues

**Problem:** Supabase client errors

**Check:**
1. Supabase URL correct
2. Anon key correct
3. Database accessible (not paused)
4. Network connectivity

**Test Connection:**
```typescript
// In API route or page
const { data, error } = await supabase.from("emails").select("count");
console.log("Connection test:", { data, error });
```

### Debugging Tips

1. **Enable Verbose Logging**
   ```typescript
   console.log("Debug:", { variable, state, props });
   ```

2. **Check Network Tab**
   - Browser DevTools → Network
   - Look for failed requests
   - Check request/response payloads

3. **Check Server Logs**
   - Terminal running `npm run dev`
   - API route console.logs appear here
   - Look for error stack traces

4. **Use Supabase Dashboard**
   - Check Table Editor for data
   - Check Logs for queries
   - Check Auth for users

5. **Test Embeddings**
   ```typescript
   // Test OpenAI API
   const openai = new OpenAI();
   const response = await openai.embeddings.create({
     model: "text-embedding-3-small",
     input: "test"
   });
   console.log("Embedding length:", response.data[0].embedding.length);
   // Should be 1536
   ```

---

## AI Assistant Specific Notes

### When Making Changes

1. **Always Read Files First**
   - Don't assume file contents
   - Read before editing
   - Check for recent changes

2. **Follow TypeScript Strictly**
   - Add proper types
   - Avoid `any`
   - Use interfaces

3. **Test Changes Locally**
   - If possible, run `npm run dev`
   - Test in browser
   - Check console for errors

4. **Document Changes**
   - Update this file if architecture changes
   - Update README.md if setup changes
   - Add inline comments for complex logic

5. **Respect Conventions**
   - Follow existing patterns
   - Use established utilities
   - Match code style

### Critical Files - DO NOT BREAK

- `/app/api/store-email/route.ts` - Core email storage
- `/app/api/ask-question/route.ts` - Core RAG logic
- `/utils/supabase/server.ts` - Auth foundation
- `/middleware.ts` - Session management
- `package.json` - Dependency management

### Safe to Modify

- UI components in `/components`
- Page layouts
- Styling (Tailwind classes)
- Documentation files
- Configuration (within reason)

### Before Large Refactors

1. Read UPDATES.md for context
2. Understand existing issues
3. Plan changes carefully
4. Consider backward compatibility
5. Test thoroughly

---

## Version History

- **v1.0** (Nov 17, 2025) - Initial CLAUDE.md creation
  - Comprehensive codebase documentation
  - Development workflows documented
  - Known issues cataloged

---

## Additional Resources

### External Documentation

- **Next.js:** https://nextjs.org/docs
- **Supabase:** https://supabase.com/docs
- **OpenAI API:** https://platform.openai.com/docs
- **pgvector:** https://github.com/pgvector/pgvector
- **Tailwind CSS:** https://tailwindcss.com/docs
- **shadcn/ui:** https://ui.shadcn.com
- **TypeScript:** https://www.typescriptlang.org/docs

### Project-Specific Docs

- **README.md** - SQL schema and setup
- **UPDATES.md** - Current status and roadmap
- **Supabase Dashboard** - Database management
- **OpenAI Dashboard** - API usage and billing

---

## Contact & Support

**Project Owner:** Brandon Hancock
**Email:** brandon@brandonhancock.io

**For AI Assistants:**
- When in doubt, ask the user
- Prefer conservative changes
- Document all assumptions
- Test before committing

---

**Last Updated:** November 17, 2025
**Next Review:** After Phase 1 completion (see UPDATES.md)
