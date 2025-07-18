# Architecture Overview

The Expandable Blocks extension is a Vue 3 interface for Directus that enables inline editing of M2A (Many-to-Any) relationships while integrating seamlessly with Directus' native save system.

## 🎯 Core Concept

Unlike traditional block editors that use custom API calls, this extension works **entirely within Directus' native form system**:

```mermaid
graph LR
    subgraph "Traditional Block Editors"
        A1[User Edits] --> A2[Custom Save Logic]
        A2 --> A3[Custom API Calls]
        A3 --> A4[Manual State Sync]
    end
    
    subgraph "Expandable Blocks"
        B1[User Edits] --> B2[Emit to Directus]
        B2 --> B3[Native Form State]
        B3 --> B4[Standard Save Flow]
    end
```

**Key Benefits:**
- ✅ No custom API calls needed
- ✅ Native save/discard functionality
- ✅ Proper dirty state detection
- ✅ Works with all Directus save options

## 🏗️ Composables Architecture

The extension uses a modular composables pattern for better maintainability:

```mermaid
graph TB
    subgraph "Components"
        IV[interface.vue<br/>Orchestrator]
        BL[BlockList.vue]
        BI[BlockItem.vue]
        BH[BlockHeader.vue]
    end
    
    subgraph "Composables"
        UEB[useExpandableBlocks<br/>Main Logic]
        BS[useBlockState<br/>State]
        BA[useBlockActions<br/>CRUD]
        M2A[useM2AData<br/>Transform]
        BW[useBlockWatchers<br/>Reactivity]
        UI[useUIHelpers<br/>UI Logic]
    end
    
    subgraph "Directus Integration"
        FS[Field Store]
        RS[Relations Store]
        PS[Permissions Store]
    end
    
    IV --> UEB
    UEB --> BS & BA & M2A & BW & UI
    BS & BA & M2A --> FS & RS & PS
    BL & BI & BH --> UEB
```

### Key Composables

1. **useExpandableBlocks** - Main orchestrator that combines all functionality
2. **useBlockState** - Manages reactive state and dirty tracking
3. **useBlockActions** - Handles CRUD operations (add, update, delete, reorder)
4. **useM2AData** - Transforms data between storage and display formats
5. **useBlockWatchers** - Manages reactive side effects and save detection
6. **useUIHelpers** - Provides computed properties for UI rendering

## 💡 The M2A Challenge

Directus stores M2A relationships differently than it displays them:

**Storage**: `[57, 58, 59]` (junction IDs)  
**Display**: `[{ id: 57, collection: "content_text", item: {...} }]` (full objects)

Our solution: **Selective Emitting**
- Clean blocks → emit ID only
- Dirty blocks → emit full object
- Result: Minimal payload size & accurate dirty detection

## 🔄 Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant Composables
    participant Directus
    
    User->>Component: Edit Block
    Component->>Composables: Update State
    Composables->>Composables: Track Dirty State
    Composables->>Component: Emit Changes
    Component->>Directus: Native Form Update
    
    Note over Directus: User clicks Save
    Directus->>Directus: Process M2A Data
    Directus->>Component: Return Saved Data
    Component->>Composables: Detect Save
    Composables->>Composables: Reset Dirty States
```

## 📁 Project Structure

```
src/
├── interface.vue          # Main orchestrator (~124 lines)
├── components/           # Modular UI components (7 files)
├── composables/          # Business logic (6 composables)
├── utils/                # Helper functions
└── types/                # TypeScript definitions
```

The refactored architecture reduced complexity from ~1400 lines in a single file to a modular structure with clear separation of concerns.

---

> **Next**: Learn about the [[Data Flow]] or explore [[Development]] guide