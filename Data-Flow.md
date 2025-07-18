# Data Flow & State Management

Understanding how data flows through the Expandable Blocks extension is crucial for development and debugging.

## 🧩 The M2A Challenge

Directus stores M2A relationships differently than it displays them:

**Storage Format**: `[57, 58, 59]` (junction IDs)
**Display Format**: `[{ id: 57, collection: "content_text", item: { id: 1, title: "..." } }]` (full objects)

This mismatch causes issues with dirty state detection - Directus compares the stored IDs with the displayed objects, always seeing them as different.

### Solution: Selective Emitting with Order Preservation

The `useM2AData` composable implements intelligent selective emitting:

```typescript
// In useM2AData composable
export function useM2AData(
  context: ExpandableBlocksContext,
  state: BlockStateReturn
) {
  const prepareValueForEmit = (items: BlockDataItem[]) => {
    return items.map((item, index) => {
      const isDirty = state.isDirtyBlock(item.id);
      const positionChanged = state.hasPositionChanged(item.id, index);
      
      // Smart emission logic
      if (isDirty || positionChanged || isTemporaryId(item.id)) {
        // Emit full object for changed blocks
        return prepareFullEmitValue(item);
      } else {
        // Emit ID only for unchanged blocks
        return item.id;
      }
    });
  };
}
```

```mermaid
graph TD
    A[useM2AData.prepareValueForEmit] --> B{Is Block Dirty?}
    B -->|Yes| C[Emit Full Object]
    B -->|No| D{Position Changed?}
    D -->|Yes| C
    D -->|No| E{Is Temp ID?}
    E -->|Yes| C
    E -->|No| F[Emit ID Only]
```

**Benefits:**
- ✅ Minimal payload size through selective emission
- ✅ Accurate dirty detection via state tracking
- ✅ Proper save state tracking with position awareness
- ✅ Maintains order integrity throughout operations

## 🌊 Component Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant Watchers
    participant Directus
    
    Note over Component: Mount Phase
    Component->>Watchers: Setup watchers
    
    Note over Directus: Data Arrival
    Directus->>Component: props.value
    Component->>Watchers: Process data
    Watchers->>Component: Store original state
    
    Note over User: Interaction
    User->>Component: Edit block
    Component->>Component: Update state
    Component->>Component: Mark dirty
    Component->>Directus: Emit changes
    
    Note over User: Save
    User->>Directus: Click save
    Directus->>Directus: Process M2A
    Directus->>Component: Return saved data
    Component->>Watchers: Detect save
    Watchers->>Component: Reset dirty state
```

## 💾 State Management

The extension tracks several critical states through composables:

### useBlockState
- **items**: Current blocks data
- **blockOriginalStates**: Map of original states for dirty detection
- **originalItemOrder**: Track position changes
- **expandedBlocks**: UI expansion state

### useBlockWatchers
- Monitors props changes
- Detects save completion
- Handles discard operations
- Manages timing and synchronization

### useM2AData
- Transforms between storage and display formats
- Prepares data for emission
- Handles selective emitting based on dirty state

## ⚡ Critical Timing

The most important aspect is **timing** - data must be processed in watchers, not in mount. The composables architecture handles this automatically:

```typescript
// ❌ Wrong - Manual timing management
onMounted(() => {
  processData(props.value); // Often null!
});

// ✅ Correct - Handled by useBlockWatchers composable
export function useBlockWatchers(
  context: ExpandableBlocksContext,
  state: BlockStateReturn,
  actions: BlockActionsReturn
) {
  // Automatic data processing with proper timing
  watch(() => context.deps.props.value, (newValue) => {
    if (newValue) {
      // Process data with all edge cases handled
      actions.processInitialData(newValue);
    }
  }, { immediate: true });
}

// Component usage - timing is handled for you
const expandableBlocks = useExpandableBlocks(context);
```

## 🔄 Save & Discard Detection

The extension detects save and discard operations through multiple signals:

1. **Save Detection**
   - New IDs appear in response
   - Save button state transitions
   - All temp IDs become integers

2. **Discard Detection**
   - Props revert to ID-only array
   - Store values reset
   - Original data restored

## 🔍 Debugging

The composables architecture includes comprehensive debugging support:

```json
{
  "options": {
    "debugMode": true
  }
}
```

Debug output is now organized by composable:

```typescript
// useUIHelpers provides structured debug logging
const { debugDataFlow, debugState } = useExpandableBlocks(context);

// Debug helpers available:
- debugDataFlow() - Shows complete data flow state
- debugState() - Displays current state snapshot
- Auto-logging in development mode for:
  - State transitions
  - Dirty state calculations  
  - Save/discard detection
  - Watcher triggers
  - Composable lifecycle events
```

Each composable logs its specific domain:
- **useBlockState**: State changes and dirty tracking
- **useBlockWatchers**: Watcher triggers and timing
- **useM2AData**: Data transformations
- **useBlockActions**: CRUD operations

---

> **Next**: Learn about [[API Integration]] or explore [[Development]] guide