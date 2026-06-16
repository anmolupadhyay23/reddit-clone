# 🚀 Next-Gen Reddit Clone (MERN + AI Microservices)

A sophisticated, full-stack social media platform built entirely from scratch using the **MERN Stack** (MongoDB, Express, React, Node.js) paired with an independent **Python AI microservice**. 

This project is a deep dive into building production-grade system architectures, handling complex deeply-nested data structures, mastering robust user authentication, and layering advanced AI capabilities into a classic social web experience.

---

## 🏗️ System Architecture

To ensure high performance and strict separation of concerns, the application splits core input/output operations from CPU-intensive AI computations:

* **Primary Backend (Node.js & Express):** Manages relational CRUD actions, handles database integrity, routes requests, and secures authentication.
* **AI Microservice (Python / FastAPI or Flask):** Handles natural language processing, vector generation, and execution of Large Language Models (LLMs).
* **Database Tier (MongoDB Atlas):** Centralized storage utilizing native JSON document flexibility and **Atlas Vector Search** to store application data and text embeddings seamlessly.

---

## 🛠️ Feature Roadmap

### 📋 Phase 1 & 2: Core Platform Features (True to Reddit)

#### 1. User Authentication & Profile Management
* **A. Secure Registration & Login:** A frictionless onboarding system requiring a unique Username, Email, and Password, secured using backend password hashing (`bcrypt`).
* **B. Session Management:** Implements secure user state persistence across page refreshes via JSON Web Tokens (JWT) or HttpOnly cookies.
* **C. User Profiles:** Dedicated profile spaces showcasing a custom avatar, user bio, aggregated "Karma" score, and a historical feed of public posts and comments.

#### 2. Subreddit Management (Communities)
* **A. Community Creation:** Logged-in users can spin up new subreddits by providing a unique name (e.g., `r/coding`) and setting up custom community rules/topics.
* **B. Join/Leave System:** Users can subscribe to or unsubscribe from communities, which dynamically populates and alters their personalized home feeds.
* **C. Moderation Assignment:** The creator of a subreddit is automatically designated as the head Moderator, possessing foundational management rights over that community.

#### 3. Content Creation & Feed Delivery
* **A. Multi-Format Posting:** Supports rich content generation inside subreddits, including:
    * *i. Text-only posts* (Title + text body)
    * *ii. Link posts* (Title + URL redirect)
    * *iii. Media posts* (Title + Image/Video uploads)
* **B. Dynamic Feeds:** * *i. Home Feed:* A chronological/personalized timeline aggregating posts exclusively from a user's joined subreddits.
    * *ii. All / Popular Feed:* A global timeline displaying trending posts from every public subreddit for maximum platform discovery.
    * *iii. Subreddit Feed:* A localized feed restricted to posts belonging only to that specific community.

#### 4. The Upvote/Downvote & Karma System
* **A. Post & Comment Voting:** Democratic content ranking allowing authenticated users to cast a single upvote or downvote per item.
* **B. Real-Time Score Calculation:** Total scores update dynamically on the interface based on net votes (Upvotes minus Downvotes).
* **C. Karma Tracking:** A profile-wide metric showing combined "Karma", tracking net positive interactions received on a user's content across the platform.

#### 5. Nested Commenting System
* **A. Infinite Threading:** Supports deeply structured discussions where users can reply directly to a post or nest a reply underneath any existing comment. Powered by a specialized hierarchical data schema.
* **B. Collapsible Threads:** A native React UI interaction allowing users to expand or collapse comment sub-trees to keep navigation smooth.

#### 6. Basic Content Organization
* **A. Post Flairs (Tags):** Subreddit moderators can build custom text flairs (e.g., `[News]`, `[Help]`, `[Discussion]`) that authors attach to posts for clear categorization.
* **B. Keyword Search:** A foundational database-driven search bar scanning post titles and text bodies for exact keyword matches.

---

### 🤖 Phase 3: Advanced AI Capabilities (The AI Superpowers)

#### I. Smart Feed & Personalization (Recommendation Engine)
* **a. User Embedding:** Tracks and maps user interactions including upvotes, downvotes, comments, and post view-time to create a distinct behavioral fingerprint.
* **b. Content-Based Filtering:** Runs Natural Language Processing (NLP) over post text to map out specific user interests and surface relevant content from undiscovered subreddits.

#### II. AI-Powered Community "TL;DR" (Auto-Summarization)
* **a. Thread Summarizer:** An LLM-powered feature available at the top of massive comment trees that outputs a bulleted breakdown of arguments, consensus, or highlights.
* **b. Post Preview:** Analyzes lengthy text posts to auto-generate a concise 2-sentence preview snippet for main timelines.

#### III. Advanced Search & Semantic Querying
* **a. Vector Search:** Converts post strings into multi-dimensional mathematical representations (Vector Embeddings) utilizing OpenAI or Hugging Face models.
* **b. Concept Matching:** Leverages **MongoDB Atlas Vector Search** to process contextual search intent, ensuring searches return relevant meanings rather than exact keyword string matching.

#### IV. Automated Subreddit Tagging & Categorization
* **a. Smart Flair Suggestions:** Real-time text analysis running while a user drafts content to instantly suggest relevant category flairs.
* **b. Cross-Posting Prompts:** Contextual analysis that suggests alternate relevant communities for media or links (e.g., prompting an `r/pics` dog photo submission to also cross-post to `r/aww`).

#### V. Intelligent Toxicity & Sentiment Analytics for Mods
* **a. Brigading Alerts:** Real-time sentiment tracking that detects rapid escalations into extreme anger or negativity, sending early warning flags to the moderation team.
* **b. Troll Detection:** Behavioral anomaly mapping that flags coordinated bot networks or potential alternate accounts before community interactions degrade.

#### VI. Native AI "Super Users" / Chatbots
* **a. The Ultimate Wiki Bot:** An opt-in, domain-expert resident bot within subreddits. Triggered by custom text-commands (e.g., `!explainLikeImFive why is closures useful?`), the bot evaluates the conversation context and drops an exact, accurate response.

---

## 🛡️ Security & UX Controls

* **Mandatory Authentication Guard:** To fuel behavioral AI profiling, anonymous browsing is restricted. Every active visitor has a persistent user ID.
* **React Protected Routes:** Unauthenticated traffic hitting internal routes (`/`, `/home`, or `/r/*`) is automatically intercepted at the frontend layer and smoothly redirected to a clean, split-screen landing/auth screen.

---

## 🚀 Getting Started

*(Instructions on how to spin up the local development environment or microservices will be updated as the codebase expands!)*