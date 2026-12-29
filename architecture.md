# Mars Tools — Architecture Overview

## 1. Project Vision
**Mars Tools** is a free, open‑source collection of online developer utilities (JSON formatting, Base64 encode/decode, UUID generation, cryptographic tools, etc.). The goal is to provide lightweight, client‑side tools that respect user privacy by keeping data local whenever possible.

---

## 2. Technology Stack

| Layer | Technology | Role |
|-------|------------|------|
| **Framework** | **Next.js 16** (React 19) | Server‑rendered pages, static generation, API routes, and routing. |
| **Styling** | **Tailwind CSS v4** + **tailwind-merge** | Utility‑first styling, theming (light/dark) via `next-themes`. |
| **Component Library** | Radix UI primitives (`@radix-ui/react-*`) + custom UI components (`button`, `card`, `input`, etc.) | Accessible, unstyled primitives that are then styled with Tailwind. |
| **Code Editors** | **@codemirror** language modules + **uiw/react‑codemirror** UI wrapper | Rich code editing for JSON, XML, HTML/CSS/JS, SQL, etc. |
| **Lazy Loading** | React `lazy` + dynamic imports (see **Tool System**) | Code‑splitting: each tool is loaded on‑demand only when the user navigates to it. |
| **Icons** | **lucide-react** | Consistent, tree‑shakable icon set. |
| **SEO / Meta** | Per‑tool `fullDescription` + generated `metadata` in `app/tools/[toolId]/page.tsx` | Open Graph, Twitter cards, and per‑tool description. |
| **Deployment** | Vercel (default) or Docker / NGINX (see `Dockerfile`, `nginx.conf`) | Static‑first Next.js output; can be behind a reverse proxy. |
| **Utilities** | `date-fns`, `js-beautify`, `fast-xml-parser`, `exifr`, `sql-formatter`, `mermaid` | Specific data‑processing tasks per tool. |

---

## 3. Directory Structure (high‑level)

```
.
├─ app/                     # Next.js 13+ App Router
│  ├─ layout.tsx           # Global layout (theme provider, nav)
│  ├─ page.tsx             # Home page – tool grid
│  ├─ tools/
│ │  ├─ [toolId]/          # Dynamic route per tool
│ │  │  ├─ page.tsx        # Tool UI
│ │  │  ├─ page-client.tsx # Client‑only component (rich editor)
│  │  │  ├─ loading.tsx    # Skeleton while code loads
│  │  │  └─ layout.tsx
│  ├─ loading.tsx          # Global loading skeleton
│  ├─ globals.css
│  ├─ robots.ts, sitemap.ts
│  └─ ...
├─ components/
│  ├─ tools/                # Individual tool UI components
│  ├─ ui/                   # Radix‑based reusable UI (button, card, etc.)
│  └─ …
├─ lib/
│  ├─ tools-config.ts      # Tool definitions (id, name, icon, lazy component, categories)
│  ├─ site-config.ts       # Site‑wide config (title, description, socials)
│  ├─ md5.ts, utils.ts
│  └─ …
├─ components.json         # Component catalogue (for Tailwind‑CSS JIT)
├─ tailwind.config.mjs / postcss.config.mjs
├─ next.config.mjs
├─ package.json
├─ Dockerfile
├─ nginx.conf
└─ …
```

### Key Points
- **`app/tools/[toolId]`** is a *dynamic route*: the `toolId` matches an `id` from `lib/tools-config.ts`. Next.js automatically code‑splits the tool’s lazy component.
- **`page-client.tsx`** is rendered only on the client (it contains heavy CodeMirror editors). It uses `loading.tsx` to show a skeleton while the lazy import resolves.
- **`lib/tools-config.ts`** exports a `Tool` interface and a static array `tools` that describes every utility. It also provides helpers `getToolById` and `getToolsByCategory`.

---

## 4. Tool System

1. **Definition** – Each tool is a plain object in `tools[]` containing:
   - `id` (unique string, used in URL)
   - `name`, `icon` (Lucide component)
   - `component` – a React component wrapped via `React.lazy`
   - `description` (short, used in list view)
   - `fullDescription` (long, used for SEO meta)
   - `category` (maps to the category list)
   - optional `color` (Tailwind gradient), `keywords` (SEO)

2. **Lazy Loading** – The `component` field is a `lazy` import, e.g.
   ```ts
   const JsonFormatter = lazy(() => import('@/components/tools/json-formatter').then(m => ({ default: m.JsonFormatter })));
   ```
   This ensures only the visited tool’s bundle is downloaded.

3. **Routing** – `app/tools/[toolId]/page.tsx` resolves the tool:
   ```ts
   import { getToolById } from '@/lib/tools-config';
   import { Tool } from '@/lib/tools-config';

   export default function ToolPage({ params }: { params: { toolId: string } }) {
     const tool: Tool | undefined = getToolById(params.toolId);
     if (!tool) return <p>Tool not found</p>;
     return <tool.component {.../* pass any required props */} />;
   }
   ```
   The page also sets `metadata` using `tool.fullDescription`.

4. **Category Filtering** – `lib/tools-config.ts` exports `getToolsByCategory` and a `categories` enum, enabling the home page to group tools.

5. **State & Local Processing** – Most tools operate **entirely on the client**; no server round‑trip is required. Data stays in the browser, which satisfies the privacy goal.

---

## 5. UI & Experience

- **Home Grid** (`app/page.tsx`) renders a responsive grid of tool cards using the `tools` array. Clicking a card navigates to `/tools/{id}`.
- **Theme** – `next-themes` toggles light/dark mode; Tailwind colors are defined per‑tool for consistent accent colors.
- **Accessibility** – All interactive components use Radix primitives, ensuring keyboard navigation and ARIA compliance.
- **Responsive** – Tailwind's mobile‑first breakpoints give a clean single‑column layout on small screens and a multi‑column grid on larger viewports.
- **Feedback** – `sonner` toast notifications for actions (e.g., “Copied to clipboard”).

---

## 6. Data Flow (example: JSON Formatter)

1. User clicks **JSON 格式化** on the home grid.  
2. Navigation goes to `/tools/json`. Next.js prefetches the lazy component `JsonFormatter`.  
3. `ToolPage` fetches the tool config, verifies the `id`, and renders `<JsonFormatter />`.  
4. The user pastes JSON → the component’s internal state processes the text (using `js-beautify` or `@codemirror/lang-json`).  
5. Result displayed; optional “Copy” button triggers `navigator.clipboard.writeText`.  
6. No network request leaves the browser.

---

## 7. SEO & Metadata

- Each tool page generates **dynamic metadata** in `app/tools/[toolId]/page.tsx` (or via `next/head`):
  ```ts
  export const metadata = {
    title: `${tool.name} - Mars Tools`,
    description: tool.fullDescription || tool.description,
    openGraph: {
      title: tool.name,
      description: tool.fullDescription,
      images: [{ url: '/logo.png' }],
    },
    twitter: {
      card: 'summary',
      title: tool.name,
      description: tool.fullDescription,
    },
  };
  ```
- The home page has a global `metadata` object from `lib/site-config.ts`.

---

## 8. Deployment

| Target | Command | Notes |
|--------|---------|-------|
| **Vercel (default)** | `pnpm build && pnpm start` | Vercel automatically detects the Next.js output and serves it as a static SPA. |
| **Self‑hosted (Docker)** | `docker build -t mars-tools . && docker run -p 80:80 mars-tools` | `Dockerfile` uses `next build` and serves with `next start`; `nginx.conf` can sit in front for custom domains, HTTPS, or load‑balancing. |
| **Static export** | `next export` (if needed) | Not the default; the app uses server‑side rendering for per‑tool metadata. |

---

## 9. Future Extensibility

- **Add a new tool**: simply add a new object to the `tools` array in `lib/tools-config.ts` and create the corresponding component under `components/tools/`. No routing changes required beyond the automatic `[toolId]` mapping.
- **Category evolution**: extend the `categories` enum and assign new `category` values to tools.
- **Server‑side processing**: if a tool needs heavier computation, add an API route under `app/api/` and fetch from the client; keep the default client‑only path for privacy.
- **Theming customization**: add new Tailwind color palettes per tool or allow user‑defined themes.

---

## 10. Summary

- **Next.js 16 + React 19** provides a fast, SEO‑friendly framework with automatic code splitting.
- **Tool‑centric architecture**: each utility is a self‑contained, lazily‑loaded React component described declaratively in `tools-config.ts`.
- **Client‑side first** ensures data privacy; all processing happens in the browser.
- **Tailwind CSS + Radix UI** give a modern, accessible, and themable UI.
- **Deployable anywhere**: Vercel, Docker, or any Node‑compatible host.

*Generated on 2025‑08‑24 for the Mars Tools repository.*