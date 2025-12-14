# 🛠️ Development

Guide for setting up a development environment and contributing to easiarr.

---

## Prerequisites

| Tool                              | Version | Purpose            |
| --------------------------------- | ------- | ------------------ |
| [Bun](https://bun.sh/)            | 1.0+    | JavaScript runtime |
| [Git](https://git-scm.com/)       | Latest  | Version control    |
| [Docker](https://www.docker.com/) | 20.10+  | Testing containers |

---

## Getting Started

### Clone Repository

```bash
git clone https://github.com/muhammedaksam/easiarr.git
cd easiarr
```

### Install Dependencies

```bash
bun install
```

### Run Development Mode

```bash
bun run dev
```

This starts easiarr with hot-reload enabled.

### Run Production Build

```bash
bun run start
```

---

## 📁 Project Structure

```
easiarr/
├── src/
│   ├── index.ts              # Entry point
│   ├── api/                   # API clients for *arr apps
│   │   ├── arr-api.ts         # Generic *arr API
│   │   ├── prowlarr-api.ts    # Prowlarr specific
│   │   └── ...
│   ├── apps/                  # Application definitions
│   │   ├── registry.ts        # App registry (41 apps)
│   │   └── categories.ts      # Category definitions
│   ├── compose/               # Docker Compose generation
│   │   ├── generator.ts       # Main generator
│   │   └── templates.ts       # Service templates
│   ├── config/                # Configuration management
│   │   ├── manager.ts         # Config file handling
│   │   ├── schema.ts          # TypeScript types
│   │   └── defaults.ts        # Default values
│   ├── docker/                # Docker client
│   │   └── client.ts          # Docker API wrapper
│   ├── migrations/            # Database migrations
│   ├── structure/             # Folder structure management
│   ├── ui/                    # TUI components
│   │   ├── App.ts             # Main application
│   │   ├── components/        # Reusable UI components
│   │   └── screens/           # Individual screens
│   └── utils/                 # Utility functions
├── scripts/                   # Build scripts
├── tests/                     # Test files
├── package.json
├── tsconfig.json
└── eslint.config.ts
```

---

## 🔧 Available Scripts

| Script           | Command                | Description                 |
| ---------------- | ---------------------- | --------------------------- |
| **dev**          | `bun run dev`          | Development mode with watch |
| **start**        | `bun run start`        | Production mode             |
| **typecheck**    | `bun run typecheck`    | TypeScript type checking    |
| **lint**         | `bun run lint`         | ESLint checking             |
| **lint:fix**     | `bun run lint:fix`     | Fix lint issues             |
| **format**       | `bun run format`       | Format code with Prettier   |
| **format:check** | `bun run format:check` | Check formatting            |
| **check**        | `bun run check`        | Run all checks              |
| **fix**          | `bun run fix`          | Fix all auto-fixable issues |
| **test**         | `bun run test`         | Run tests                   |

---

## 🎨 UI Framework

easiarr uses [@opentui/core](https://github.com/opentui/opentui) for the terminal UI.

### Key Concepts

```typescript
import { Screen, List, TextNode } from "@opentui/core"

// Create a screen
const screen = new Screen({
  title: "My Screen",
  children: [
    new TextNode({ text: "Hello World" }),
    new List({
      items: ["Item 1", "Item 2"],
      onSelect: (item) => console.log(item),
    }),
  ],
})
```

### Component Examples

See `src/ui/components/` for reusable components:

- `PageLayout.ts` - Standard page layout with header/footer
- `ApplicationSelector.ts` - Multi-select app picker
- `FooterHint.ts` - Keyboard hints

---

## 📦 Adding a New Application

### 1. Add to Registry

Edit `src/apps/registry.ts`:

```typescript
newapp: {
  id: "newapp",
  name: "New App",
  description: "Description of the app",
  category: "utility",
  defaultPort: 8080,
  image: "image/name:latest",
  puid: 13000,
  pgid: 13000,
  volumes: (root) => [
    `${root}/config/newapp:/config`,
    `${root}/data:/data`,
  ],
  environment: {
    SOME_VAR: "value",
  },
  apiKeyMeta: {
    configFile: "config.json",
    parser: "json",
    selector: "apiKey",
  },
  homepage: {
    icon: "newapp.png",
    widget: "newapp",
  },
},
```

### 2. Add Type Definition

Update `src/config/schema.ts`:

```typescript
export type AppId =
  | "radarr"
  | "sonarr"
  // ...
  | "newapp" // Add your app
```

### 3. Test

```bash
bun run start
# Add the app via App Manager
# Verify docker-compose.yml is generated correctly
```

---

## 🔌 API Integration

### Generic \*arr API

For \*arr apps, use the base API client:

```typescript
import { ArrApi } from "./api/arr-api"

const api = new ArrApi("radarr", "http://localhost:7878", apiKey)
await api.getRootFolders()
await api.getQualityProfiles()
```

### Custom API Client

For non-\*arr apps, create a new client:

```typescript
// src/api/newapp-api.ts
export class NewAppApi {
  constructor(
    private baseUrl: string,
    private apiKey: string
  ) {}

  async getStatus() {
    const response = await fetch(`${this.baseUrl}/api/status`, {
      headers: { "X-Api-Key": this.apiKey },
    })
    return response.json()
  }
}
```

---

## 🧪 Testing

### Run All Tests

```bash
bun run test
```

### Run Specific Test

```bash
bun test tests/config.test.ts
```

### Test Structure

```
tests/
├── config.test.ts      # Configuration tests
├── compose.test.ts     # Docker Compose generation
└── api.test.ts         # API client tests
```

---

## 📝 Code Style

### TypeScript

- Use strict TypeScript
- Prefer `const` over `let`
- Use explicit return types for public functions
- Document complex functions with JSDoc

### Formatting

```bash
# Format all files
bun run format

# Check formatting
bun run format:check
```

### Linting

```bash
# Check for issues
bun run lint

# Auto-fix issues
bun run lint:fix
```

---

## 🔄 Migrations

### Creating a Migration

```bash
bun run scripts/create-migration.ts my-migration-name
```

This creates `src/migrations/{timestamp}_my-migration-name.ts`.

### Migration Template

```typescript
import { Migration } from "./types"

export const migration: Migration = {
  name: "my-migration-name",
  async up(context) {
    // Perform migration
    const envContent = await context.readEnv()
    const newContent = envContent.replace("OLD_VAR", "NEW_VAR")
    await context.writeEnv(newContent)
  },
}
```

---

## 🚀 Building for Release

### Type Check

```bash
bun run typecheck
```

### Build

```bash
bun run build
```

### Test Build Locally

```bash
npm pack
bunx ./muhammedaksam-easiarr-x.x.x.tgz
```

---

## 🔗 Related

- [[Contributing]] - Contribution guidelines
- [[Configuration]] - Configuration reference
- [OpenTUI Documentation](https://github.com/opentui/opentui)
