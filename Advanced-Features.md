# Advanced Features

This page covers the advanced functionality and capabilities of the Expandable Blocks extension.



## 🎯 Block-Level Actions

Each block supports several actions accessible through the three-dot menu:

### 1. **Duplicate Block**
- Creates an exact copy of the block
- Automatically appends "(Copy)" suffix to the title
- Maintains all field values and relationships
- Respects `isAllowedDuplicate` permission

### 2. **Discard Changes**
- Reverts individual block to its last saved state
- Only appears when the block has unsaved changes
- Maintains block expansion state
- Does not affect other blocks

### 3. **Delete Block**
- Removes block with confirmation dialog
- Respects `isAllowedDelete` permission
- Updates dirty state tracking
- Properly cleans up from state management

### 4. **Status Change**
- Quick status updates directly from the header
- Available when collection has a status field
- Updates without requiring block expansion
- Visual feedback through status indicator

## 🌐 Global Integration

The extension seamlessly integrates with Directus' native form system:

### Save Button State
- Accurately reflects unsaved changes across all blocks
- Considers both content changes and sort order changes
- Updates in real-time as users make edits
- Works with "Save and Stay" functionality

### Discard All Changes
- Global discard resets all blocks to saved state
- Preserves block expansion states for better UX
- Clears all dirty indicators
- Syncs with Directus' native discard functionality

### Form Validation
- Integrates with Directus field validation
- Shows validation errors inline within blocks
- Prevents saving when validation fails
- Highlights blocks with validation errors

## 🚀 Performance Features

### Smart Loading
- Blocks load data only when expanded
- Prevents unnecessary API calls
- Shows loading indicators during fetch
- Caches loaded data for quick re-expansion

### Efficient Rendering
- Accordion mode limits DOM elements
- Compact mode reduces visual overhead
- Virtual scrolling ready for future enhancement
- Optimized re-render cycles

### State Management
- Efficient dirty checking with Maps
- Minimal re-renders on state changes
- Proper cleanup of deleted block states
- Memory-efficient data structures

## 🎨 Customization Options

### Display Modes

#### Accordion Mode
- Only one block expanded at a time
- Automatically collapses others
- Reduces visual clutter
- Ideal for long lists

### Visual Customization

#### Show Item IDs
- Displays database IDs in headers
- Useful for debugging
- Helps identify specific records
- Can be toggled per field

#### Custom Icons
- Uses collection-specific icons
- Falls back to default if not set
- Consistent with Directus UI
- Enhances visual recognition

## 🔄 Advanced Sorting

### Drag & Drop Features
- Visual feedback during drag
- Smooth animations
- Auto-scroll when near edges
- Maintains data integrity

### Sort Order Persistence
- Tracks original positions
- Detects order changes
- Updates sort field on save
- Preserves manual ordering

### Sort Field Configuration
- Automatically detects sort field
- Falls back to manual tracking
- Works with custom sort fields
- Maintains consistency

## 🔍 Item Selector

The Item Selector allows adding existing items from other collections:

### Features
- **Full-Text Search**: Search across all text fields in the target collection
- **Field-Specific Search**: Use syntax like `title:"search term"` to search specific fields
- **Multiple Views**:
  - **Card View**: Visual cards with thumbnails and key information
  - **Table View**: Data grid with sortable columns and field selection
- **Advanced Filtering**:
  - Filter by status
  - Filter by collection type
  - Remember last search query
- **Bulk Operations**: Select and add multiple items at once
- **Permission-Aware**: Only shows items user has permission to read

### Search Syntax
```
// Simple search
marketing

// Field-specific search
title:"Product Launch"

// Combined search
marketing status:published

// Quoted phrases
description:"new features"
```

### Table View Features
- **Column Selection**: Choose which fields to display
- **Column Sorting**: Click headers to sort by any field
- **Sticky Headers**: Keep headers visible while scrolling
- **Field Persistence**: Remember selected fields per collection
- **Responsive Design**: Adapts to different screen sizes

## 🎨 Drawer Customization

### Adjustable Width
- Resize drawer by dragging the edge
- Three preset sizes: Small (600px), Medium (900px), Large (1200px)
- Custom width persists across sessions
- Minimum width: 600px to ensure usability

### Persistent Settings
User preferences are saved locally:
- **Drawer Width**: Custom or preset size
- **View Mode**: Card or Table view
- **Selected Fields**: Table columns per collection
- **Last Search**: Previous search query
- **Filter States**: Active filters

### Visual Enhancements
- **Bold Search Results**: Matching text highlighted in results
- **Sticky Elements**: Search bar and info stay visible on scroll
- **Loading States**: Clear feedback during data fetching
- **Empty States**: Helpful messages when no results found

## 🔐 Permission Integration

### Collection-Level Permissions
- Only shows collections user can access
- Filters out restricted items automatically
- Respects field-level permissions in results
- Handles permission errors gracefully

### Action Permissions
- **Create**: Only if user can create in target collection
- **Read**: Required to see and select items
- **Update**: Required for inline editing
- **Delete**: Required for block deletion

