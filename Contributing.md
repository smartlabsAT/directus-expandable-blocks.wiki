# Contributing Guide

Thank you for your interest in contributing to Directus Expandable Blocks!

## 🤝 How to Contribute

### Getting Started

1. **Fork the Repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/directus-expandable-blocks
   cd directus-expandable-blocks
   ```

2. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-number
   ```

3. **Install Dependencies**
   ```bash
   npm install
   ```

4. **Start Development**
   ```bash
   npm run dev
   ```

## 📋 Development Standards

### Code Style
- **TypeScript**: Use strict mode
- **Vue 3**: Composition API with `<script setup>`
- **Composables**: Follow the modular pattern
- **Testing**: Add tests for new features

### Commit Messages
```
feat: add accordion mode
fix: resolve drag-and-drop issue in Safari
docs: update installation guide
test: add tests for dirty state detection
```

### Before Submitting
```bash
npm run test         # Run tests
npm run type-check   # Check types
```

## 🔄 Pull Request Process

### PR Checklist
- [ ] Tests pass
- [ ] Types check
- [ ] Documentation updated
- [ ] Related issue referenced

### PR Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update

## Testing
How has this been tested?

## Related Issues
Fixes #123
```

## 🐛 Reporting Issues

### Bug Reports Should Include:
- Directus version
- Extension version
- Steps to reproduce
- Expected vs actual behavior
- Error messages/screenshots

### Example:
```
**Environment:**
- Directus: v11.0.0
- Extension: v1.0.7
- Browser: Chrome 120

**Steps to Reproduce:**
1. Create M2A field
2. Add expandable-blocks interface
3. [Specific action that causes bug]

**Expected:** [What should happen]
**Actual:** [What actually happens]
```

## 🧪 Testing

### Unit Tests
```typescript
import { describe, it, expect } from 'vitest';
import { useBlockState } from '../src/composables/useBlockState';

describe('useBlockState', () => {
  it('should initialize with empty items', () => {
    const state = useBlockState(mockContext);
    expect(state.items.value).toEqual([]);
  });
});
```

### E2E Tests
```typescript
import { test, expect } from '@playwright/test';

test('should add new block', async ({ page }) => {
  // Test implementation
});
```

## 📦 Release Process

Maintainers use:
```bash
npm run release:patch  # 1.0.0 → 1.0.1
npm run release:minor  # 1.0.0 → 1.1.0
npm run release:major  # 1.0.0 → 2.0.0
```

## 💬 Community

- **GitHub Issues**: Bug reports and features
- **GitHub Discussions**: Questions and ideas
- **Twitter**: [@smartlabsAT](https://twitter.com/smartlabsAT)

---

> **Questions?** Open a [Discussion](https://github.com/smartlabsAT/directus-expandable-blocks/discussions)