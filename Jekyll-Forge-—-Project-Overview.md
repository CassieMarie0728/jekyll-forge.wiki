Jekyll Forge is a visual Content Management System (CMS) specifically designed for Jekyll-based blogs. It bridges the gap between static site generators and modern user-friendly interfaces by providing a full-featured editor, AI-driven content generation, and multi-platform social media distribution tools directly integrated with GitHub repositories [todo.md3-8](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L3-L8)

The platform is designed as a high-performance, dark-mode-first developer tool [todo.md126-127](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L126-L127) that automates the complexities of Jekyll management—such as YAML front matter editing, asset optimization, and scheduled publishing—while maintaining the core philosophy of git-backed content [todo.md13-116](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L13-L116)

### Core Value Proposition

| Feature                 | Description                                                                                                                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Visual Editing**      | A three-mode system (Visual, Markdown, Split) for managing Jekyll posts [todo.md13-22](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L13-L22)       |
| **AI Orchestration**    | Integrated LLM support for generating titles, SEO meta, and full post drafts [todo.md71-80](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L71-L80)  |
| **Repurposing Engine**  | Automatically transforms blog posts into 8 different social media formats [todo.md150-154](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L150-L154) |
| **Site Management**     | Multi-site workspace switcher and GitHub repository auto-detection [todo.md5-11](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L5-L11)              |
| **Social Distribution** | Native integration with Twitter, LinkedIn, Facebook, and Instagram [todo.md155-160](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L155-L160)        |

---

### Monorepo Structure

Jekyll Forge uses a monorepo architecture managed by `pnpm`[package.json166-167](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/package.json#L166-L167) The system is divided into several logical subsystems that coordinate via a central tRPC API.

**System Logic Map**

<img width="1199" height="437" alt="image" src="https://github.com/user-attachments/assets/a589839a-a13e-4950-92e5-51e161defccf" />

**Sources:**[todo.md135-143](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L135-L143)[server/_core/index.ts34-51](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/index.ts#L34-L51)[package.json18-86](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/package.json#L18-L86)

---

### Major Subsystems

#### 1. Backend Server & API

The backend is a Node.js Express server [server/_core/index.ts35-36](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/index.ts#L35-L36) serving as the orchestration layer. It utilizes tRPC for end-to-end type safety between the server and clients [server/_core/index.ts45-51](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/index.ts#L45-L51) It manages persistent state via Drizzle ORM [todo.md136](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L136-L136) and handles background tasks like token refreshing and scheduled post publishing [server/_core/index.ts69](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/index.ts#L69-L69)

For details, see [Architecture & Technology Stack](/CassieMarie0728/jekyll-forge/1.1-architecture-and-technology-stack).

#### 2. Content Editor & Dashboard

The primary user interface is a React-based web application. It features a sophisticated three-mode editor [todo.md13-16](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L13-L16) with real-time conflict detection that polls the GitHub API for SHA changes [todo.md17](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L17-L17) It also includes a Command Palette (`Cmd+K`) for rapid navigation [todo.md117-123](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L117-L123)

#### 3. AI & Repurposing Engine

The system integrates with LLM providers to provide "writing assistant" features [todo.md71-80](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L71-L80) The repurposing engine can take a single `_posts` entry and generate content for Twitter threads, LinkedIn articles, TikTok scripts, and more [todo.md150-154](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L150-L154)

#### 4. Social Media & Scheduler

Jekyll Forge includes a dedicated scheduling system that allows users to move posts from `_drafts` to `_posts` automatically at a set time [todo.md105-116](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L105-L116) Simultaneously, it can trigger social media distribution across four major platforms [todo.md155-160](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L155-L160)

---

### System Entity Mapping

This diagram maps the high-level system concepts to specific code entities and files within the repository.

<img width="1011" height="529" alt="image" src="https://github.com/user-attachments/assets/01d69127-823b-4c6f-beec-8a92e6a0556c" />

**Sources:**[server/_core/index.ts40-70](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/index.ts#L40-L70)[server/_core/storageProxy.ts1-10](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/storageProxy.ts#L1-L10)[todo.md135-143](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1#L135-L143)

---

### Child Pages

For deeper technical exploration of specific components, refer to the following sections:

- **[Architecture & Technology Stack](/CassieMarie0728/jekyll-forge/1.1-architecture-and-technology-stack)**: Detailed breakdown of the Express/tRPC stack, Drizzle schema relationships, and the S3/OpenAI integration points.
- **[Getting Started & Configuration](/CassieMarie0728/jekyll-forge/1.2-getting-started-and-configuration)**: Instructions for local development, environment variable setup (e.g., `DATABASE_URL`, `GITHUB_CLIENT_ID`), and the `pnpm` workflow.

---

Relevant source files

- [README.md](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/README.md?plain=1)
- [index.html](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/index.html)
- [package.json](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/package.json)
- [pnpm-lock.yaml](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/pnpm-lock.yaml)
- [server/_core/index.ts](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/index.ts)
- [server/_core/logger.ts](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/server/_core/logger.ts)
- [todo.md](https://github.com/CassieMarie0728/jekyll-forge/blob/ff518a02/todo.md?plain=1)
