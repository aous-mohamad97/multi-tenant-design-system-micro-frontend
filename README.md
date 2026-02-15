# multi-tenant-design-system-micro-frontend

A **multi-tenant** frontend architecture combining a shared **design system** with **micro-frontends** (Module Federation). Built for scenarios where multiple clients (e.g. insurance companies) share the same platform while keeping custom branding, features, and independent deployment.

---

## Table of contents

- [The problem](#the-problem)
- [The solution](#the-solution)
- [How per-tenant features work (Customer A vs Customer B)](#how-per-tenant-features-work-customer-a-vs-customer-b)
- [How independent deployment works](#how-independent-deployment-works)
- [Architecture & design (UML / diagrams)](#architecture--design-uml--diagrams)
- [Technologies used](#technologies-used)
- [Prerequisites](#prerequisites)
- [How to run](#how-to-run)
- [Using the design system](#using-the-design-system)
- [Releasing packages](#releasing-packages)

---

## The problem

You're designing the frontend architecture for a **multi-tenant insurance platform** with these requirements:

| Requirement | Description |
|-------------|-------------|
| **Multiple clients** | Many insurance companies (e.g. 10) use the **same** platform. |
| **Custom branding** | Each client has its own logo, colors, and fonts. |
| **Custom policy search** | Different clients need different table columns (e.g. Client A: "additional driver", Client B: "line of business"). |
| **Different quote CTAs** | Quote detail page primary action varies (e.g. Client A: "Send Email", Client B: "Bind Quote"). |
| **Five main modules** | Claims, Policies, Billing, Reports, Parties — each can be a separate app or area. |
| **Independent deployment** | Modules must be deployable on their own (e.g. update Claims without redeploying the whole platform). |
| **Proactive alerts & monitoring** | Foundation for observability and health checks (to be extended). |

The frontend must support **one codebase**, **one platform**, and **per-tenant configuration** so each client gets a tailored experience without maintaining separate applications.

---

## The solution

This repository implements that vision with three main techniques:

### 1. Multi-tenancy

- **Tenant configuration** is centralized in `@design-system/tenant-config`.
- Each tenant has: **branding** (theme, logo, fonts), **policy search columns**, **quote detail CTA**, and optional **feature flags**.
- Tenant ID is resolved at runtime (e.g. from subdomain or first path segment); the shell loads the right config and passes it into the app and remotes.
- The design system stays **tenant-agnostic**; the shell and tenant-config layer apply tenant-specific values (theme, columns, CTAs).

### 2. Shared design system

- A single **design system** lives in shared packages: tokens, components, hooks, and utilities.
- **Theming** is token-based (e.g. `@design-system/core`); tenant branding is merged with default tokens and applied via CSS variables and `ThemeProvider`.
- All apps and micro-frontends consume the same components and tokens so the UI is consistent and branding is controlled in one place.

### 3. Micro-frontends (Module Federation)

- The **platform shell** is the host app (routing, layout, tenant and theme setup).
- **Module Federation** (Vite plugin) loads remotes (e.g. Claims) at runtime; each remote is a separate build and can be deployed independently.
- Remotes receive **tenant config** (and optionally tenant ID) from the host so they can render tenant-specific columns, CTAs, and features without duplicating config logic.

Together, this gives you: **one platform**, **many tenants**, **shared design system**, and **independently deployable modules**.

---

## How per-tenant features work (Customer A vs Customer B)

You need some features **on** for one client and **off** for another (e.g. “Claims export” for Customer A only). That is done with **per-tenant feature flags** in the tenant config — no separate codebase per customer.

### Where it’s defined

Each tenant’s config has an optional `features` object: keys are feature IDs (e.g. `claimsExport`, `advancedReports`), values are booleans. If a key is `true`, the feature is enabled for that tenant; if `false` or missing, it’s disabled.

**Example (from this repo’s mock config):**

| Feature           | Customer A | Customer B |
|-------------------|------------|------------|
| `claimsExport`     | ✅ `true`  | ❌ `false` |
| `advancedReports`  | ✅ `true`  | ✅ `true`  |

So: **Customer A** gets both “Claims export” and “Advanced reports”; **Customer B** gets only “Advanced reports”.

### How it flows at runtime

1. **Shell** resolves the tenant (e.g. from URL/subdomain) and loads that tenant’s config (from a map or API).
2. **TenantProvider** puts that config (including `config.features`) in React context.
3. **Shell and remotes** use `useTenant()` to read the config.
4. **UI** checks the flag and only then shows the feature:

   ```tsx
   const { config } = useTenant();
   const canExportClaims = config.features?.claimsExport === true;

   return (
     <>
       {canExportClaims && <ExportClaimsButton />}
       {/* Customer A sees the button; Customer B does not */}
     </>
   );
   ```

So “feature on for Customer A, off for Customer B” is **only a config change**: set `claimsExport: true` in Customer A’s config and `claimsExport: false` (or omit it) in Customer B’s config. The same code runs for both; the flag controls visibility or behavior.

### Summary

- **Add a feature for Customer A only:** set that feature’s flag to `true` in Customer A’s config and to `false` (or omit) in Customer B’s config.
- **Enable for everyone later:** set the flag to `true` in every tenant’s config (or in the default config).
- No new deployment is required to flip a flag if config is loaded from an API; if config is build-time or static, you only redeploy the shell (or whatever serves the config), not each remote.

```mermaid
flowchart LR
  subgraph ConfigA["Customer A config"]
    AFeatures["features: { claimsExport: true, advancedReports: true }"]
  end
  subgraph ConfigB["Customer B config"]
    BFeatures["features: { claimsExport: false, advancedReports: true }"]
  end
  subgraph App["Same app code"]
    Check["if (config.features?.claimsExport)"]
    Show["Show Export button"]
    Hide["Hide Export button"]
  end
  ConfigA --> Check
  ConfigB --> Check
  Check -->|true| Show
  Check -->|false| Hide
```

---

## How independent deployment works

Modules (e.g. Claims, Policies) must be **deployable on their own**: you fix a bug in Claims and ship it without redeploying the whole platform. That’s achieved by **Module Federation**: the shell and each module are **separate builds** and **separate deployments**; the shell loads modules at **runtime** from URLs.

### Build and deploy are separate per app

- **Platform shell** is one Vite app. It builds to its own output (e.g. `apps/platform-shell/dist/`). You deploy that to one URL (e.g. `https://platform.example.com`).
- **Claims** is another Vite app. It builds to its own output (e.g. `apps/claims/dist/`) and exposes a **remote entry** file (`remoteEntry.js` plus chunks). You deploy that to a **different** URL (e.g. `https://claims.example.com` or a path like `https://static.example.com/claims/`).
- **Policies, Billing, Reports, Parties** would each be their own app and their own deploy in the same way.

The shell’s JavaScript **does not bundle** the Claims code. It only stores the **URL** where the Claims remote is served (e.g. `https://claims.example.com/assets/remoteEntry.js`). At runtime, when the user navigates to “Claims”, the shell **fetches** that URL and runs the Claims code in the same page. So:

- Deploy **only Claims** → update the Claims server; the next time the shell loads the remote, users get the new Claims version. Shell and other remotes are unchanged.
- Deploy **only the shell** → update routing, layout, or tenant config; remotes stay as they are.

### How the shell loads a remote

1. Shell’s build is configured with **remotes** (in Vite: `vite-plugin-federation` with `remotes: { claims: 'https://claims.example.com/assets/remoteEntry.js' }`).
2. At runtime, the shell uses dynamic `import()` (or the federation runtime) to load that URL.
3. The remote server serves `remoteEntry.js`, which exposes the remote’s modules (e.g. `ClaimsApp`).
4. The shell renders the exposed component (e.g. `<ClaimsApp />`) and can pass props (e.g. `config`, `tenantId`).

So **independent deployment** means: each app has its own CI/CD pipeline and release. You can ship Claims v2 while the shell and other remotes stay on their current versions.

### What you need in production

- **Remote URL per environment:** The shell must know the **base URL** of each remote (dev: `http://localhost:5002`, prod: `https://claims.example.com`). That is usually set via environment variables or build-time config so the same shell build can point to different remote URLs per environment.
- **CORS:** The server that hosts `remoteEntry.js` must allow requests from the shell’s origin (CORS headers).
- **Compatibility:** Shared dependencies (e.g. `react`, `react-dom`) are marked as “shared” in federation; host and remote should use compatible versions so the runtime doesn’t load duplicate React. This repo already shares `react`, `react-dom`, and `react-router-dom` between shell and remotes.

### Summary

- **Independent deployment** = each module is a separate build and deploy; the shell loads remotes by URL at runtime.
- **Deploy only Claims** → only the Claims app is redeployed; shell and other remotes keep running as before.
- **No full platform redeploy** is needed to release a single module.

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant CI as CI/CD
  participant ShellServer as Shell server
  participant ClaimsServer as Claims server
  participant User as User browser

  Note over Dev,ClaimsServer: Deploy only Claims (e.g. bug fix)
  Dev->>CI: Push to claims app
  CI->>CI: Build claims app
  CI->>ClaimsServer: Deploy claims dist/ only
  ShellServer->>ShellServer: No change

  User->>ShellServer: Load platform
  ShellServer->>User: Shell HTML/JS
  User->>User: Navigate to /claims
  User->>ClaimsServer: GET remoteEntry.js (new version)
  ClaimsServer->>User: New Claims code
  User->>User: Renders new Claims
```

---

## Architecture & design (UML / diagrams)

### High-level architecture (component view)

```mermaid
flowchart TB
  subgraph Shell["Platform Shell (Host)"]
    Router[Router]
    Layout[Layout / Nav]
    TenantProvider[TenantProvider]
    ThemeProvider[ThemeProvider]
    Router --> Layout
    TenantProvider --> ThemeProvider
    ThemeProvider --> Layout
  end

  subgraph Remotes["Micro-frontends (Remotes)"]
    Claims[Claims App]
    Policies[Policies App]
    Billing[Billing App]
    Reports[Reports App]
    Parties[Parties App]
  end

  subgraph Packages["Shared packages"]
    Core["@design-system/core"]
    Components["@design-system/components"]
    Hooks["@design-system/hooks"]
    Utils["@design-system/utils"]
    TenantConfig["@design-system/tenant-config"]
    DesignSystem["@design-system/design-system"]
  end

  Layout --> Claims
  Layout --> Policies
  Core --> Components
  Utils --> Components
  DesignSystem --> Core
  DesignSystem --> Components
  DesignSystem --> Hooks
  DesignSystem --> Utils
  Shell --> TenantConfig
  Shell --> DesignSystem
  Claims --> DesignSystem
  Claims --> TenantConfig
```

### Design system package structure

```mermaid
flowchart LR
  subgraph Apps["Apps"]
    Shell[platform-shell]
    Claims[claims]
    Storybook[storybook]
  end

  subgraph DesignSystemPackages["Design system packages"]
    DS["@design-system/design-system"]
    Core["@design-system/core"]
    Components["@design-system/components"]
    Hooks["@design-system/hooks"]
    Utils["@design-system/utils"]
    TenantConfig["@design-system/tenant-config"]
  end

  DS --> Core
  DS --> Components
  DS --> Hooks
  DS --> Utils
  Components --> Core
  Components --> Utils
  TenantConfig --> Core
  Shell --> DS
  Shell --> TenantConfig
  Claims --> DS
  Claims --> TenantConfig
  Storybook --> DS
```

### Tenant configuration model (simplified class diagram)

```mermaid
classDiagram
  class TenantConfig {
    +string tenantId
    +TenantBranding branding
    +PolicySearchColumn[] policySearchColumns
    +QuoteDetailCta quoteDetailCta
    +TenantFeatures features
  }
  class TenantBranding {
    +TenantTheme theme
    +string logoUrl
    +string[] fontUrls
  }
  class PolicySearchColumn {
    +string id
    +string label
    +string field
    +boolean sortable
  }
  class QuoteDetailCta {
    +string label
    +QuoteDetailCtaAction action
  }
  TenantConfig --> TenantBranding : has
  TenantConfig --> PolicySearchColumn : many
  TenantConfig --> QuoteDetailCta : has
```

### Tenant resolution and theming flow (sequence)

```mermaid
sequenceDiagram
  participant User
  participant Shell
  participant TenantProvider
  participant ThemeProvider
  participant Remote

  User->>Shell: Visit (subdomain or path)
  Shell->>TenantProvider: resolveTenantId()
  TenantProvider->>TenantProvider: Load config (mock or API)
  TenantProvider->>ThemeProvider: config.branding.theme
  ThemeProvider->>ThemeProvider: createTheme() + inject CSS vars
  Shell->>Remote: Render with config + tenantId
  Remote->>User: Tenant-specific UI (columns, CTA, branding)
```

### Module Federation (host vs remotes)

```mermaid
flowchart LR
  subgraph Host["Host - platform-shell :5173"]
    HostEntry[remoteEntry.js]
    HostApp[Shell App]
    HostEntry --> HostApp
  end

  subgraph Remote1["Remote - claims :5002"]
    RemoteEntry[remoteEntry.js]
    ClaimsApp[ClaimsApp]
    RemoteEntry --> ClaimsApp
  end

  Host -->|load at runtime| RemoteEntry
  HostApp --> ClaimsApp
```

### Monorepo layout

```mermaid
flowchart TD
  Root["multi-tenant-design-system-micro-frontend"]
  Root --> Apps["apps/"]
  Root --> Pkgs["packages/"]
  Apps --> Shell["platform-shell"]
  Apps --> Claims["claims"]
  Apps --> Storybook["storybook"]
  Pkgs --> Core["core"]
  Pkgs --> Components["components"]
  Pkgs --> Hooks["hooks"]
  Pkgs --> Utils["utils"]
  Pkgs --> TenantConfig["tenant-config"]
  Pkgs --> DesignSystem["design-system"]
```

---

## Technologies used

| Area | Technology |
|------|------------|
| **Language** | TypeScript |
| **UI** | React 18 |
| **Routing** | React Router v6 |
| **Styling** | Tailwind CSS, PostCSS, Autoprefixer |
| **Components** | shadcn/ui (Radix UI, CVA, tailwind-merge, Lucide) |
| **Build** | Vite 5 |
| **Micro-frontends** | Module Federation (`@originjs/vite-plugin-federation`) |
| **Monorepo** | pnpm workspaces |
| **Versioning & releases** | Changesets |
| **Documentation** | Storybook 8 (React + Vite) |
| **Linting / formatting** | ESLint, Prettier |

---

## Prerequisites

- **Node.js** >= 18.0.0  
- **pnpm** >= 8.0.0  

Install pnpm if needed: `npm install -g pnpm`

---

## How to run

### 1. Clone and install

```bash
git clone <repository-url>
cd multi-tenant-design-system-micro-frontend
pnpm install
```

### 2. Run Storybook (design system development)

```bash
pnpm dev
```

- Opens **Storybook** at **http://localhost:6006**  
- Use this to develop and document components (Button, Card, Input, Badge, etc.)

### 3. Run the platform shell (host app)

```bash
pnpm --filter platform-shell dev
```

- **Shell** runs at **http://localhost:5173**  
- Shell uses **tenant config** (mock map) and **theme**; it will load the Claims remote if that remote is running (see below).

### 4. Run the Claims app (remote) – required for full shell experience

In a **second terminal**:

```bash
pnpm --filter claims dev
```

- **Claims** runs at **http://localhost:5002**  
- The shell’s Module Federation config points at `http://localhost:5002` for the claims remote.  
- With both shell and claims running, open **http://localhost:5173**, go to **Claims**, and you’ll see the remote loaded with tenant-aware UI.

### 5. Build and preview (production-like)

**Packages (design system):**

```bash
pnpm build
```

**Claims remote (standalone):**

```bash
pnpm --filter claims build
pnpm --filter claims preview
```

**Platform shell:**

```bash
pnpm --filter platform-shell build
pnpm --filter platform-shell preview
```

For the shell to load the remote in production, configure the remote URL (e.g. environment or build-time config) to point to the deployed claims `remoteEntry.js`.

### 6. Other useful commands

| Command | Description |
|--------|-------------|
| `pnpm type-check` | Type-check all workspaces |
| `pnpm lint` | Lint (where configured) |
| `pnpm clean` | Remove build artifacts and root `node_modules` |

---

## Using the design system

Consumers should use the aggregated **`@design-system/design-system`** package:

```tsx
import {
  Button,
  Card,
  Input,
  ThemeProvider,
  useTheme,
} from '@design-system/design-system';
import '@design-system/design-system/styles';

function App() {
  return (
    <ThemeProvider>
      <Card>
        <Input placeholder="Enter text" />
        <Button>Click me</Button>
      </Card>
    </ThemeProvider>
  );
}
```

For **tenant-aware** apps (e.g. shell or remotes), also use **`@design-system/tenant-config`**:

```tsx
import { TenantProvider, useTenant, createTheme, ThemeProvider } from '@design-system/design-system';
// use tenant config.branding.theme with createTheme() and pass to ThemeProvider
```

Use individual packages (`@design-system/core`, `@design-system/components`, etc.) only when you need a subset and want to avoid pulling the full aggregate.

---

## Releasing packages

This repo uses [Changesets](https://github.com/changesets/changesets) for versioning and publishing.

```bash
pnpm changeset           # create a changeset for your changes
pnpm version-packages   # apply version bumps and update changelogs
```

Publishing to npm is typically handled by CI after the version-bump PR is merged to the main branch.

---

## License

MIT
