# API Integration

This extension integrates seamlessly with Directus APIs and stores through a composables architecture.

## 🔌 Native Integration Principle

Instead of custom API calls, the extension works **within** Directus' native form system:

```typescript
// ❌ Traditional approach - bypass Directus
await api.post('/items/blocks', blockData)

// ✅ Our approach - emit to Directus
emit('input', preparedData)
```

**Benefits:**
- Automatic validation and permissions
- Native save/discard functionality
- Consistent error handling
- No custom API endpoints needed

## 🏗️ Store Integration

The extension accesses Directus stores through a context pattern:

```mermaid
graph TB
    subgraph "Composables"
        BA[useBlockActions]
        M2A[useM2AData]
        UI[useUIHelpers]
    end
    
    subgraph "Directus Stores"
        FS[Fields Store<br/>Field configs]
        RS[Relations Store<br/>M2A structure]
        PS[Permissions Store<br/>Access control]
        CS[Collections Store<br/>Metadata]
        NS[Notifications Store<br/>User feedback]
    end
    
    BA --> PS & NS
    M2A --> RS & FS
    UI --> CS
```

### Key Store Interactions

1. **Relations Store** - Get M2A structure and sort fields
2. **Fields Store** - Retrieve field configurations
3. **Permissions Store** - Check CRUD permissions
4. **Collections Store** - Get icons and display templates
5. **Notifications Store** - Show success/error messages

## 📊 Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant Composables
    participant Stores
    participant Directus
    
    User->>Component: Add/Edit Block
    Component->>Composables: Update State
    Composables->>Stores: Check Permissions
    Stores-->>Composables: Permission Result
    Composables->>Component: Emit Changes
    Component->>Directus: Native Form Update
    
    Note over Directus: Save Process
    Directus->>Component: Return Saved Data
    Component->>Composables: Process Response
    Composables->>Stores: Show Notification
```

## 🔧 Implementation Examples

### Adding a Block

```typescript
// In useBlockActions composable
const addBlock = async (collection: string) => {
  // Check permissions
  if (!permissionsStore.hasPermission(collection, 'create')) {
    notify({ type: 'error', text: 'Permission denied' });
    return;
  }
  
  // Create new block with temporary ID
  const newBlock = {
    id: 'new_' + Date.now(),
    collection,
    item: {},
    sort: getNextSort()
  };
  
  // Update state and emit
  state.items.push(newBlock);
  emit('input', prepareItemsForEmit());
};
```

### Selective Emitting

```typescript
// In useM2AData composable
const prepareItemsForEmit = () => {
  return state.items.map(item => {
    const isDirty = isBlockDirty(item.id);
    // Only send full object if changed
    return isDirty ? item : item.id;
  });
};
```

## 🎯 Best Practices

1. **Always emit arrays** - Even for single items
2. **Preserve junction IDs** - Don't create new IDs for existing blocks
3. **Check permissions** - Before showing actions
4. **Handle loading states** - Show feedback during async operations
5. **Use native validation** - Let Directus handle field validation

## 🔌 Backend API Endpoint

The extension includes a backend API endpoint for advanced functionality:

### Endpoint Structure

```
/expandable-blocks-api/:collection/:action
```

### Available Actions

#### 1. Search Items
```typescript
GET /expandable-blocks-api/content_text/search?q=marketing&limit=20

// Response
{
  items: [...],
  totalCount: 150,
  filteredCount: 20
}
```

#### 2. Get Fields
```typescript
GET /expandable-blocks-api/content_text/fields

// Response
{
  fields: [
    { field: 'title', type: 'string', name: 'Title' },
    { field: 'description', type: 'text', name: 'Description' }
  ]
}
```

### API Services

The backend includes several services:

1. **ItemLoader** - Loads items with proper relations and permissions
2. **RelationAnalyzer** - Analyzes M2A relationships
3. **TranslationFieldAnalyzer** - Detects translation fields
4. **PermissionsGuard** - Enforces access control

### Integration with Frontend

```typescript
// In useItemSelector composable
const searchItems = async (query: string) => {
  const response = await api.get(
    `/expandable-blocks-api/${collection}/search`,
    { params: { q: query, limit: 100 } }
  );
  
  return response.data;
};
```

---

> **Next**: Explore the [[Development]] guide