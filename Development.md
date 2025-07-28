# Development Guide

## 🛠️ Development Setup

### Prerequisites
- Node.js 16+
- Directus instance
- TypeScript knowledge

### Getting Started
```bash
# Clone and install
git clone https://github.com/smartlabsAT/directus-expandable-blocks.git
cd directus-expandable-blocks
npm install

# Start development
npm run dev
```

### Development Commands
```bash
npm run build        # Build the extension (required for API testing)
npm run test -- --run # Run unit tests (use --run to avoid watcher)
npm run test:ui      # Vitest UI interface
npm run test:coverage # With coverage reports
npm run type-check   # TypeScript checks

# Docker
docker compose restart directus # Restart after build
```

**Note**: 
- For interface development, an automatic watcher rebuilds changes
- For API testing, you MUST run `npm run build` manually
- E2E tests have been removed from the project

## 🐛 Debugging

### Enable Debug Mode
```json
{
  "options": {
    "debugMode": true
  }
}
```

This logs:
- State changes
- Dirty detection
- Save/discard events
- Watcher triggers

### Common Issues

| Issue | Solution |
|-------|----------|
| Blocks not loading | Check if `props.value` exists in watcher |
| Sort not saving | Verify `sort_field` in relation settings |
| Always dirty | Use `deepClone()` for original states |
| Props timing | Process data in watchers, not `onMounted` |

## 📁 Project Structure

```
src/
├── interface.vue          # Main orchestrator
├── components/           # UI components
│   ├── BlockList.vue
│   ├── BlockItem.vue
│   ├── ItemSelectorDrawer.vue
│   ├── ItemSelectorTable.vue
│   └── ...
├── composables/          # Business logic
│   ├── useExpandableBlocks.ts
│   ├── useBlockState.ts
│   ├── useBlockActions.ts
│   ├── useBlockWatchers.ts
│   ├── useM2AData.ts
│   ├── useUIHelpers.ts
│   └── useItemSelector.ts
├── api/                  # Backend API
│   ├── api.ts           # Main endpoint
│   ├── services/        # Business services
│   └── utils/           # API helpers
├── utils/                # Helpers
└── types/                # TypeScript types
```

## 🧪 Testing

### Unit Tests
```typescript
describe('useBlockState', () => {
  it('should track dirty state', () => {
    const state = useBlockState(context);
    // Test implementation
  });
});
```

### Integration Tests
```typescript
// Test API services
describe('ItemLoader Service', () => {
  it('should load items with permissions', async () => {
    // Test implementation
  });
});
```

## 💡 Key Concepts

### 1. Timing is Critical
```typescript
// ❌ Wrong
onMounted(() => {
  processData(props.value); // Often null!
});

// ✅ Correct
watch(() => props.value, (newValue) => {
  if (newValue) processData(newValue);
}, { immediate: true });
```

### 2. Composables Pattern
Each composable has a specific responsibility:
- `useBlockState` - State management
- `useBlockActions` - CRUD operations
- `useBlockWatchers` - Reactive effects
- `useM2AData` - Data transformation
- `useUIHelpers` - UI logic
- `useItemSelector` - Item selection logic

### 3. Dirty State Tracking
The extension tracks both:
- Content changes (deep comparison)
- Position changes (order tracking)

### 4. Logging System
```typescript
// ❌ Never use console.log directly!
console.log('Debug:', data);

// ✅ Always use the logger wrapper
import { logDebug } from '../utils/logger-wrapper';
logDebug('Debug data', { data });
```

## 🚀 Performance Tips

1. **Debounce Updates** - Prevent excessive emits
2. **Selective Emitting** - Only send changed blocks
3. **Lazy Loading** - Load block content on expand
4. **Cleanup** - Clear watchers and state on unmount

## 🔒 Security

- Always validate input
- Check permissions before actions
- Never use `v-html` with user content
- Let Directus handle validation

---

> **Next**: Check the [[Contributing]] guide