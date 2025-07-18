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
npm run dev          # Start development with watcher
npm run build        # Production build
npm run test         # Run unit tests
npm run test:e2e     # Run E2E tests
npm run type-check   # TypeScript checks
```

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
├── composables/          # Business logic
│   ├── useExpandableBlocks.ts
│   ├── useBlockState.ts
│   ├── useBlockActions.ts
│   ├── useBlockWatchers.ts
│   ├── useM2AData.ts
│   └── useUIHelpers.ts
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

### E2E Tests
```typescript
test('drag and drop blocks', async ({ page }) => {
  // Test implementation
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

### 3. Dirty State Tracking
The extension tracks both:
- Content changes (deep comparison)
- Position changes (order tracking)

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