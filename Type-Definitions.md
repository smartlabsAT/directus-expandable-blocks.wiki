# Type Definitions

This extension is built with TypeScript in strict mode for maximum type safety. All types are available in the `src/types/` directory.

## 📁 Type Organization

```
src/types/
├── index.ts              # Main exports
├── composable-context.ts # Composable context interfaces
├── data.ts              # Data structure types
├── directus.ts          # Directus-specific types
├── options.ts           # Configuration options
├── props.ts             # Component props
└── relations.ts         # Relationship types
```

## 🔑 Key Interfaces

### Core Data Types

```typescript
// The main junction record structure
interface JunctionRecord {
  id: string | number;
  collection: string;
  item: string | number | ItemRecord;
  sort?: number;
  [foreignKey: string]: any;
}

// Composable context passed to all composables
interface ExpandableBlocksContext {
  props: Ref<ExpandableBlocksProps>;
  emit: (event: string, ...args: any[]) => void;
  stores: DirectusStores;
  // ... other context properties
}
```

### Configuration Options

```typescript
interface ExpandableBlocksOptions {
  enableSorting?: boolean;
  showItemId?: boolean;
  startExpanded?: boolean;
  accordionMode?: boolean;
  compactMode?: boolean;
  debugMode?: boolean;
  maxBlocks?: number;
  allowedCollections?: string[];
  // ... and more
}
```

## 💡 Type Safety Benefits

1. **IDE Support** - Full IntelliSense and autocomplete
2. **Compile-time Checking** - Catch errors before runtime
3. **Self-documenting** - Types serve as inline documentation
4. **Refactoring Safety** - Rename and restructure with confidence

## 🔍 Where to Find Types

- **Component Props**: `src/types/props.ts`
- **Data Structures**: `src/types/data.ts`
- **Directus Integration**: `src/types/directus.ts`
- **Composable Contexts**: `src/types/composable-context.ts`

For detailed type definitions, refer directly to the source files in the codebase.

---

> **Next**: Check the [[API Integration]] or [[Development]] guide