# Configuration Guide

This guide covers all configuration options for the Expandable Blocks interface.

## 🚀 Quick Setup

### Step 1: Create an M2A Field

1. Navigate to **Settings → Data Model → [Your Collection]**
2. Click **"Create Field"**
3. Choose **"Many to Any Relationship (M2A)"**
4. Configure:
   - **Field Key**: e.g., `content_blocks`
   - **Related Collections**: Select block collections

### Step 2: Select Interface

1. In field settings, go to **"Interface"** tab
2. Select **"Expandable Blocks"** from dropdown
3. Configure interface options (see below)

## ⚙️ Interface Options

### Display Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Enable Sorting** | Boolean | `true` | Allow drag-and-drop reordering |
| **Show Item ID** | Boolean | `true` | Display the actual item ID (not junction ID) |
| **Start Expanded** | Boolean | `false` | Expand all blocks by default when page loads |
| **Accordion Mode** | Boolean | `false` | Only allow one expanded block at a time |
| **Compact Mode** | Boolean | `false` | Reduces height and hides metadata for compact view |

### Permission Controls

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Is Allowed Delete** | Boolean | `true` | Allow users to delete blocks |
| **Is Allowed Duplicate** | Boolean | `true` | Allow users to duplicate blocks |
| **Max Blocks** | Number | `null` | Maximum number of blocks allowed (empty = unlimited) |

### Field Filtering

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Show Fields Filter** | Array | `null` | Specify which fields to display in inline editor |
| **Allowed Collections** | Array | `[]` | Which collections can be used as blocks |
| **Enable Add Existing** | Boolean | `true` | Show "Add Existing" button to select from other collections |
| **Show Search** | Boolean | `true` | Display search functionality in item selector |
| **Default View Mode** | String | `'card'` | Default view in item selector ('card' or 'table') |

## 🎯 Status Management

### Built-in Status Field

Add a status field to your blocks:

```javascript
{
  "field": "status",
  "type": "string",
  "interface": "select-dropdown",
  "options": {
    "choices": [
      { "text": "Draft", "value": "draft" },
      { "text": "Published", "value": "published" },
      { "text": "Archived", "value": "archived" }
    ]
  }
}
```

The interface will show status indicators:
- 🟢 Published (green)
- 🟡 Draft (yellow)
- 🔴 Archived (red)

## 🎨 Styling

The extension uses Directus theme variables for consistent styling:

- Automatically adapts to light/dark themes
- Respects custom Directus theme settings
- Uses standard Directus spacing and colors
- No custom CSS variables needed

## 📱 Responsive Behavior

The interface automatically adapts to screen size:
- **Desktop**: Full features, side-by-side layout
- **Tablet**: Stacked layout, touch-optimized
- **Mobile**: Compact mode, simplified controls

## 🔍 Item Selector Configuration

### Search Options

Configure search behavior for the item selector:

```javascript
{
  "enableAddExisting": true,    // Show "Add Existing" button
  "showSearch": true,           // Enable search functionality
  "searchFields": ["title", "name", "description"], // Fields to search
  "defaultViewMode": "card"     // Default view: 'card' or 'table'
}
```

### Table View Settings

When using table view, users can:
- Select which fields to display
- Sort by any column
- Resize the drawer width
- Settings persist per collection

### Persistent User Preferences

The following settings are saved in browser local storage:
- **Drawer width** (custom or preset)
- **View mode** (card/table)
- **Selected table fields** per collection
- **Last search query**
- **Active filters**

## 🚀 Performance Tuning

### Large Collections

For collections with many items:
- Enable pagination in item selector
- Use table view for faster scanning
- Leverage field-specific search
- Consider setting reasonable limits

### API Configuration

The extension includes an API endpoint that can be configured:

```javascript
// API endpoint available at:
// /expandable-blocks-api/:collection/:action

// Supported actions:
// - search: Full-text search with permissions
// - items: Get items with relations
// - fields: Get available fields for table view
```

---

> **Next**: Learn about the [[Architecture Overview]] or check the [[Development]] guide.