<div align="center">

<img src="public/logo.png" alt="Creatr Logo" width="227" height="100" />

### AI-Powered Content Management Platform

<p align="center">
  <strong>Create. Transform. Publish. Grow.</strong><br/>
  A fullstack CMS platform where AI meets creative content — built for modern creators who demand more.
</p>

<p align="center">
  <a href="https://creatr-ai-creators-platform.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/🚀 Live Demo-creatr.vercel.app-6366f1?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <a href="https://github.com/Saket22-CS/AI_Creators_Platform" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-Source Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<br/>

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Convex](https://img.shields.io/badge/Convex-EE342F?style=flat-square&logo=convex&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&logo=clerk&logoColor=white)
![ImageKit](https://img.shields.io/badge/ImageKit-0770E3?style=flat-square&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini_AI-4285F4?style=flat-square&logo=google&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on_Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

---

## What is Creatr?

**Creatr** is a production-grade, AI-powered content management platform built for the modern web. It combines real-time database sync, AI-assisted writing, intelligent image transformations, and a social content ecosystem — all in one seamless application.

Whether you're drafting your next long-form post, enhancing an image with AI, or analyzing the performance of your content, Creatr gives creators the tools to do it all. It's not just a CMS — it's a complete creator ecosystem.

---

## Core Features

### ✍️ AI-Powered Content Creation
- Generate full blog posts (600–800 words) from just a title, category, and tags using **Google Gemini AI**
- Improve existing content with one click — enhance, simplify, or expand
- Rich text editor powered by **React Quill** with full HTML formatting, media embeds, and custom toolbars
- Autosave drafts so no work is ever lost

### 🖼️ Intelligent Image Management
- Drag-and-drop image upload via **ImageKit** with server-side authentication
- AI-powered transformations: background removal, smart cropping, drop shadow, custom text overlays
- Live preview of transformations before applying
- Dynamic URL-based transformation parameters for blazing fast rendering

### 📡 Real-Time Everything
- Powered by **Convex** — a reactive, real-time database
- Likes, comments, follows, and view counts update across all clients instantly
- No polling, no stale data — reactive queries that just work

### 🔐 Secure Authentication
- Seamless sign-in with Google or email via **Clerk**
- JWT token integration between Clerk and Convex for secure API access
- Protected routes via Next.js middleware
- User profile management with username validation and activity tracking

### 📊 Analytics Dashboard
- Track total views, likes, comments, followers, and growth percentages
- Daily views chart with trend lines (react-chartjs-2)
- Recent activity feed: who liked, commented, or followed you
- Post-level analytics with comment counts and engagement metrics

### 🌐 Social Platform Features
- Follow and unfollow users, view follower/following counts
- Infinite scroll feed — posts from users you follow
- Trending tab powered by a custom engagement score algorithm (views + likes weighted)
- Suggested users algorithm based on engagement, follower count, and recent activity
- Public user profiles with posts, follower stats, and follow toggle

### 📅 Publishing Workflow
- Create and save posts as **drafts**
- Schedule posts for future publishing with a datetime picker
- Filter and sort your posts by status, date, views, likes, or title
- Full edit, delete, and publish controls from the dashboard

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | Next.js 15 (App Router) | Fullstack React framework with server actions, dynamic routing, middleware |
| **Database** | Convex | Real-time reactive database; handles queries, mutations, and live sync |
| **Authentication** | Clerk | User management, Google/email sign-in, session handling, JWT integration |
| **AI — Content** | Google Gemini AI | Blog generation, content enhancement, expand/simplify features |
| **AI — Images** | ImageKit | Background removal, drop shadow, smart crop, text overlay transformations |
| **Styling** | Tailwind CSS | Utility-first CSS with dark mode, gradients, and responsive layouts |
| **UI Components** | shadcn/ui | Prebuilt accessible components: buttons, cards, dialogs, tabs, sliders, badges |
| **Rich Text Editor** | React Quill (react-quill-new) | HTML-based WYSIWYG editor with custom toolbar |
| **Form Management** | React Hook Form + Zod | Schema validation for posts, usernames, image transforms |
| **Infinite Scroll** | React Intersection Observer | Threshold-based feed fetching without performance hits |
| **Charts** | react-chartjs-2 + Chart.js | Line chart for daily views analytics |
| **Deployment** | Vercel | CI/CD pipeline with environment variable management |
| **Language** | JavaScript / JSX | With TypeScript config for improved DX |

---

## Project Structure

```
creatr/
├── app/
│   ├── (auth)/                   # Clerk sign-in / sign-up pages
│   │   ├── sign-in/[[...sign-in]]/
│   │   └── sign-up/[[...sign-up]]/
│   ├── (public)/                 # Public-facing routes (no auth required)
│   │   ├── [username]/           # User profile page
│   │   │   └── [postId]/         # Individual post detail page
│   │   └── feed/                 # Global feed with trending + suggested users
│   ├── actions/
│   │   └── gemini.js             # Server actions for Gemini AI calls
│   ├── api/
│   │   └── imagekit/upload/      # Server route for ImageKit authentication & upload
│   └── dashboard/                # Protected creator dashboard
│       ├── create/               # New post creation
│       ├── posts/                # Post management (list, edit)
│       ├── followers/            # Followers management
│       ├── settings/             # Account settings
│       └── page.jsx              # Analytics overview
│
├── components/
│   ├── ui/                       # shadcn/ui primitives
│   ├── post-editor.jsx           # Post editor shell
│   ├── post-editor-content.jsx   # React Quill + AI buttons
│   ├── post-editor-header.jsx    # Title, status, actions
│   ├── post-editor-settings.jsx  # Tags, category, schedule, featured image
│   ├── image-upload-modal.jsx    # ImageKit upload + AI transformations
│   ├── post-card.jsx             # Reusable post display card
│   ├── daily-views-chart.jsx     # Analytics line chart
│   └── header.jsx                # Global navigation
│
├── convex/                       # Backend — all Convex functions
│   ├── schema.js                 # Database schema definitions
│   ├── users.js                  # User mutations and queries
│   ├── posts.js                  # Post CRUD with authorization
│   ├── comments.js               # Comment add/delete/fetch
│   ├── likes.js                  # Toggle likes + sync counts
│   ├── follows.js                # Follow/unfollow logic
│   ├── feed.js                   # Feed, trending, suggested users
│   ├── public.js                 # Public post queries by username
│   ├── dashboard.js              # Analytics aggregations
│   └── auth.config.js            # Clerk JWT configuration
│
├── hooks/
│   ├── use-convex-query.js       # Custom hook for Convex query state
│   └── use-store-user.jsx        # Auto-syncs Clerk user to Convex
│
└── lib/
    ├── data.js                   # Static data (categories, tags, etc.)
    ├── imagekit.js               # ImageKit SDK configuration
    └── utils.js                  # Shared utility functions
```

---

## Database Schema

Creatr uses a fully-indexed Convex schema optimized for fast querying across social and analytics workloads.

### `users`
| Field | Type | Notes |
|-------|------|-------|
| `name` | string | Display name from Clerk |
| `email` | string | Unique, indexed |
| `username` | string | Unique, validated, indexed |
| `imageUrl` | string | Profile picture URL |
| `tokenIdentifier` | string | Clerk JWT identifier — indexed |
| `createdAt` | number | Unix timestamp |
| `lastActiveAt` | number | Updated on every interaction |

### `posts`
| Field | Type | Notes |
|-------|------|-------|
| `title` | string | 1–200 characters |
| `content` | string | Full HTML from rich text editor |
| `status` | `"draft" \| "published"` | Indexed for fast filtering |
| `authorId` | Id<"users"> | Foreign key, indexed |
| `tags` | string[] | Max 10 tags |
| `category` | string | Content category |
| `featuredImage` | string? | ImageKit URL |
| `viewCount` | number | Incremented on each view |
| `likeCount` | number | Synced with likes table |
| `publishedAt` | number? | Indexed for feed ordering |
| `scheduledAt` | number? | Future publish datetime |

### `comments`
| Field | Type | Notes |
|-------|------|-------|
| `postId` | Id<"posts"> | Indexed |
| `authorId` | Id<"users"> | Indexed |
| `content` | string | Comment text |
| `status` | `"approved" \| "pending" \| "rejected"` | Indexed for moderation |

### `likes`
| Field | Type | Notes |
|-------|------|-------|
| `postId` | Id<"posts"> | Composite index with userId prevents duplicates |
| `userId` | Id<"users"> | |

### `follows`
| Field | Type | Notes |
|-------|------|-------|
| `followerId` | Id<"users"> | Composite index prevents duplicate follows |
| `followingId` | Id<"users"> | |

### `dailyStats`
| Field | Type | Notes |
|-------|------|-------|
| `postId` | Id<"posts"> | Composite unique constraint with date |
| `date` | string | ISO date string |
| `views` | number | Aggregated daily view count |

---

## Key API Functions (Convex)

### User Management
| Function | Type | Description |
|----------|------|-------------|
| `storeUser` | Mutation | Upserts Clerk user into Convex on every sign-in |
| `updateUsername` | Mutation | Validates uniqueness, length (3–20 chars), and regex |

### Posts
| Function | Type | Description |
|----------|------|-------------|
| `createPost` | Mutation | Creates post with author check; initializes draft |
| `updatePost` | Mutation | Updates post fields with ownership verification |
| `deletePost` | Mutation | Hard delete with authorization check |
| `getUserDraft` | Query | Fetches the current user's unsaved draft |
| `getUserPosts` | Query | Lists user posts with status filter and sort options |
| `incrementViewCount` | Mutation | Increments view count + writes to dailyStats |

### Social
| Function | Type | Description |
|----------|------|-------------|
| `toggleLike` | Mutation | Likes/unlikes and syncs `likeCount` on post |
| `addComment` | Mutation | Adds comment with validation |
| `deleteComment` | Mutation | Deletes comment with ownership check |
| `toggleFollow` | Mutation | Follows/unfollows; prevents self-follow |
| `getFollowers` / `getFollowing` | Query | Returns count + list of followers/following |

### Feed & Discovery
| Function | Type | Description |
|----------|------|-------------|
| `getFeedPosts` | Query | Paginated posts from followed users |
| `getTrendingPosts` | Query | Ranked by `(views × 0.4) + (likes × 0.6)` |
| `getSuggestedUsers` | Query | Excludes followed users; scores by engagement + recency |
| `getPublishedPostsByUsername` | Query | Public profile posts with pagination |

### Analytics
| Function | Type | Description |
|----------|------|-------------|
| `getDashboardAnalytics` | Query | Aggregates total views, likes, comments, followers + growth % |
| `getRecentActivity` | Query | Timeline of likes, comments, and follows |
| `getPostsWithAnalytics` | Query | Posts with per-post comment counts |

---

## Getting Started

### Prerequisites

- Node.js 18+
- A [Convex](https://convex.dev) account
- A [Clerk](https://clerk.com) account
- An [ImageKit](https://imagekit.io) account
- A [Google AI Studio](https://aistudio.google.com) API key (Gemini)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Saket22-CS/AI_Creators_Platform.git
cd AI_Creators_Platform

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
```

### Environment Variables

Create a `.env.local` file in the root with the following:

```env
# Convex
NEXT_PUBLIC_CONVEX_URL=your_convex_deployment_url

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# ImageKit
NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your_id

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key
```

### Running Locally

```bash
# Start the Convex development server (in a separate terminal)
npx convex dev

# Start the Next.js development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

### Setting Up Clerk + Convex JWT

1. In the Clerk dashboard, go to **JWT Templates** → create a new template named `convex`
2. Copy the **Issuer URL**
3. In `convex/auth.config.js`, paste it as the `domain` value
4. Save and redeploy Convex

---

## Deployment

This project is deployed on **Vercel** with Convex handling the backend infrastructure.

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

Add all environment variables from `.env.local` to your Vercel project settings.

For Convex production deployment:
```bash
npx convex deploy
```

---

## Architecture Overview

```mermaid
graph TD
    subgraph client["Next.js App (Client)"]
        A["App Router\n(Pages & Routes)"]
        B["Server Actions\n(Gemini AI)"]
        C["API Routes\n(ImageKit Auth)"]
    end

    subgraph backend["Backend Services"]
        D[("Convex\nReal-time Database")]
        E["Google Gemini AI\n(Content Generation)"]
        F["ImageKit\n(Images & AI Transforms)"]
    end

    subgraph auth["Auth Layer"]
        G["Clerk\n(Auth + JWT Tokens)"]
    end

    A -->|"queries & mutations"| D
    B -->|"generate / improve content"| E
    C -->|"upload & transform"| F
    A -->|"session management"| G
    G -->|"JWT validation"| D
```

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome!

```bash
# Fork the repo, create a branch
git checkout -b feature/your-feature-name

# Make your changes and commit
git commit -m "feat: add your feature"

# Push and open a Pull Request
git push origin feature/your-feature-name
```

Please keep code consistent with the existing style — ESLint and Tailwind are already configured.

---

## Roadmap

- [ ] Undo/Redo in the rich text editor
- [ ] Post scheduling notifications
- [ ] Bookmark / save posts
- [ ] Advanced image filters (rotate, blur, border radius)
- [ ] Email notifications for follows, likes, and comments
- [ ] Mobile-optimized editor experience
- [ ] SEO metadata per post (OG tags, canonical URLs)
- [ ] Explore page with content discovery beyond trending
- [ ] API rate limiting and abuse protection

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Built with passion using **Next.js**, **Convex**, **Clerk**, **ImageKit**, and **Gemini AI**

⭐ Star this repo if you found it useful!

<a href="https://creatr-ai-creators-platform.vercel.app/">View Live App</a> · <a href="https://github.com/Saket22-CS/AI_Creators_Platform/issues">Report Bug</a> · <a href="https://github.com/Saket22-CS/AI_Creators_Platform/issues">Request Feature</a>

</div>