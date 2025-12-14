# 🤝 Contributing

Thank you for your interest in contributing to easiarr! This guide will help you get started.

---

## Ways to Contribute

### 🐛 Report Bugs

Found a bug? Please [open an issue](https://github.com/muhammedaksam/easiarr/issues/new) with:

- **easiarr version** (`bunx @muhammedaksam/easiarr --version`)
- **Steps to reproduce**
- **Expected behavior**
- **Actual behavior**
- **Relevant logs**

### 💡 Suggest Features

Have an idea? Open an issue with:

- **Clear description** of the feature
- **Use case** - why is it needed?
- **Proposed implementation** (optional)

### 📖 Improve Documentation

Documentation improvements are always welcome:

- Fix typos or unclear explanations
- Add examples
- Update outdated information
- Translate to other languages

### 💻 Submit Code

Ready to code? Follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

## Setting Up Development

### Prerequisites

- [Bun](https://bun.sh/) 1.0+
- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/) (for testing)

### Setup

```bash
# Fork and clone
git clone https://github.com/YOUR_USERNAME/easiarr.git
cd easiarr

# Install dependencies
bun install

# Create feature branch
git checkout -b feature/my-feature

# Start development
bun run dev
```

See [[Development]] for detailed setup instructions.

---

## Pull Request Guidelines

### Before Submitting

1. **Run all checks**:

   ```bash
   bun run check
   ```

2. **Fix any issues**:

   ```bash
   bun run fix
   ```

3. **Test your changes** manually

4. **Write clear commit messages**

### Commit Messages

Use clear, descriptive commit messages:

```
feat: add support for new application X
fix: resolve API key extraction for Bazarr
docs: update VPN configuration guide
refactor: simplify docker compose generation
test: add tests for config manager
```

Prefixes:

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `refactor:` - Code refactoring
- `test:` - Test changes
- `chore:` - Maintenance tasks

### Pull Request Template

```markdown
## Description

Brief description of changes.

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring

## Testing

- [ ] Tested locally
- [ ] Added/updated tests
- [ ] All checks pass

## Screenshots (if applicable)

Add screenshots for UI changes.
```

---

## Code Standards

### TypeScript

- Use strict TypeScript
- Explicit types for function parameters and returns
- Avoid `any` where possible
- Use interfaces for complex objects

```typescript
// ✅ Good
function processApp(app: AppDefinition): ProcessedApp {
  return { ...app, processed: true }
}

// ❌ Avoid
function processApp(app: any): any {
  return { ...app, processed: true }
}
```

### Formatting

We use Prettier for formatting:

```bash
bun run format
```

Configuration is in `.prettierrc`.

### Linting

We use ESLint for code quality:

```bash
bun run lint
```

Configuration is in `eslint.config.ts`.

---

## Adding Applications

To add a new application:

1. **Add to registry** (`src/apps/registry.ts`)
2. **Update type definitions** (`src/config/schema.ts`)
3. **Add tests** if applicable
4. **Update documentation**

See [[Development#adding-a-new-application]] for details.

---

## Testing

### Run Tests

```bash
bun run test
```

### Write Tests

Add tests in the `tests/` directory:

```typescript
import { describe, it, expect } from "bun:test"
import { ConfigManager } from "../src/config/manager"

describe("ConfigManager", () => {
  it("should load config", async () => {
    const manager = new ConfigManager()
    const config = await manager.load()
    expect(config).toBeDefined()
  })
})
```

---

## Documentation

### Wiki Updates

The wiki is in `easiarr.wiki/`. To update:

1. Edit markdown files
2. Test locally (preview markdown)
3. Commit changes

### In-Code Documentation

Use JSDoc for complex functions:

```typescript
/**
 * Generates Docker Compose configuration for selected apps.
 *
 * @param config - The user's configuration
 * @param apps - List of app IDs to include
 * @returns Generated docker-compose.yml content
 * @throws Error if config validation fails
 */
export function generateCompose(config: EasiarrConfig, apps: AppId[]): string {
  // ...
}
```

---

## Review Process

1. **Automated checks** run on PR submission
2. **Maintainer review** for code quality
3. **Discussion** if changes are needed
4. **Approval and merge**

### What We Look For

- ✅ Code follows project style
- ✅ Tests pass
- ✅ Documentation is updated
- ✅ Changes are focused and well-scoped
- ✅ No breaking changes (or clearly documented)

---

## Getting Help

- **Questions**: Open a [discussion](https://github.com/muhammedaksam/easiarr/discussions)
- **Bugs**: Open an [issue](https://github.com/muhammedaksam/easiarr/issues)
- **Ideas**: Open a [feature request](https://github.com/muhammedaksam/easiarr/issues/new)

---

## Code of Conduct

Be respectful and constructive. We're all here to make easiarr better!

---

## Recognition

Contributors are recognized in:

- Release notes
- Contributors list
- GitHub insights

Thank you for contributing! 🎉

---

## 🔗 Related

- [[Development]] - Development setup
- [[FAQ]] - Frequently asked questions
- [GitHub Repository](https://github.com/muhammedaksam/easiarr)
