# Configuration Guide

This guide covers all configuration options for the Expandable Blocks interface in the Directus Admin Panel.

> **Prerequisites**: Make sure the extension is installed. See [[Installation]] if you haven't installed it yet.

## 🚀 Quick Setup

### Step 1: Create an M2A Field

1. Navigate to **Settings → Data Model → [Your Collection]**
2. Click **"Create Field"**
3. Choose **"Many to Any Relationship (M2A)"**
4. Configure the M2A relationship:
   - **Field Key**: e.g., `content_blocks`
   - **Related Collections**: Select which collections can be used as blocks
   - **Sort Field**: Optional - enable if you want manual sorting

### Step 2: Select the Interface

1. In field settings, go to **"Interface"** tab
2. Select **"Expandable Blocks"** from the dropdown (if not visible, check [[Installation#verify-installation]])
3. Configure the interface options below

## ⚙️ Complete Interface Options

The interface configuration is organized into several groups in the Directus Admin Panel:

### 📊 Display Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Enable Sorting** | Toggle | `true` | Allow drag & drop reordering of blocks |
| **Show Item ID** | Toggle | `true` | Display the actual item ID (not junction ID) in block headers |
| **Show Collection Name** | Toggle | `true` | Display the collection name for each block |
| **Accordion Mode** | Toggle | `false` | Only allow one expanded block at a time |
| **Show Only Specific Fields** | Tags | `null` | Specify which fields to display in the inline editor. Leave empty to show all editable fields |

### 🔒 Limits & Restrictions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Maximum Blocks** | Number | `null` | Maximum number of blocks allowed. Leave empty for unlimited |

### 📁 Collection Configuration
*Note: These options only appear after saving the M2A field*

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Allowed Collections** | Checkboxes | All M2A collections | Select which collections to allow as blocks. Leave empty to use all M2A configured collections |
| **Allowed Collections for Existing Blocks** | Checkboxes | Same as above | Collections that can be linked or duplicated from existing items |
| **Allow Link Existing** | Toggle | `true` | Allow linking to existing blocks from other items |
| **Allow Duplicate Existing** | Toggle | `true` | Allow creating copies of existing blocks |

### 🔐 Permissions & Actions
*Note: These options only appear after saving the M2A field*

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Allow Delete** | Toggle | `true` | Allow users to delete blocks |
| **Allow Duplicate** | Toggle | `true` | Allow users to duplicate blocks within the same item |

### 👥 Role-based Permissions
*Note: Leave empty to allow all roles (default). Administrators always have full access.*

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Roles Can Change Status** | Tags | `null` | Enter role names that can change block status (e.g., editor, moderator) |
| **Roles Can Sort** | Tags | `null` | Enter role names that can reorder blocks |
| **Roles Can Add Blocks** | Tags | `null` | Enter role names that can add new blocks |
| **Roles Can Delete** | Tags | `null` | Enter role names that can delete blocks |
| **Roles Can Duplicate** | Tags | `null` | Enter role names that can duplicate blocks |

### 💾 Cache Configuration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| **Enable Caching** | Toggle | `true` | Enable API response caching for this field. Disable during development for real-time data |

## 🎯 Configuration Examples

### Basic Content Blocks
```javascript
{
  // Display Options
  "enableSorting": true,
  "showItemId": false,
  "showCollectionName": true,
  "accordionMode": false,
  
  // Limits
  "maxBlocks": null,
  
  // Collections
  "allowedCollections": ["content_text", "content_image", "content_video"],
  
  // Permissions
  "isAllowedDelete": true,
  "isAllowedDuplicate": true
}
```

### Restricted Editor Configuration
```javascript
{
  // Display Options
  "enableSorting": false,
  "showItemId": false,
  "accordionMode": true,
  
  // Limits
  "maxBlocks": 10,
  
  // Collections
  "allowedCollections": ["content_text", "content_image"],
  "allowLinkExisting": true,
  "allowDuplicateExisting": false,
  
  // Permissions
  "isAllowedDelete": false,
  "isAllowedDuplicate": false,
  
  // Role Permissions
  "rolesCanChangeStatus": ["editor", "admin"],
  "rolesCanSort": ["editor", "admin"],
  "rolesCanAddBlocks": ["editor", "admin"],
  "rolesCanDelete": ["admin"],
  "rolesCanDuplicate": ["editor", "admin"]
}
```

### Performance-Optimized Configuration
```javascript
{
  // Display Options
  "showFieldsFilter": ["title", "status", "content"],
  "accordionMode": true,
  
  // Limits
  "maxBlocks": 50,
  
  // Cache
  "enableCache": true
}
```

## 🎯 Advanced Features

### Block-Level Actions

Each block supports several actions through the three-dot menu:

1. **Duplicate Block**
   - Creates exact copy with "(Copy)" suffix
   - Maintains all field values
   - Respects `isAllowedDuplicate` permission

2. **Discard Changes**
   - Reverts individual block to saved state
   - Only appears when block has changes
   - Doesn't affect other blocks

3. **Delete Block**
   - Removes block with confirmation
   - Shows usage warnings if referenced elsewhere
   - Respects `isAllowedDelete` permission

4. **Status Change**
   - Quick status updates from header
   - Visual indicators for different states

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

## 🎨 UI/UX Design & Styling

### Design Philosophy
The extension follows Directus' design principles:
- **Consistency**: Uses Directus CSS variables and components
- **Clarity**: Clear visual hierarchy
- **Performance**: Smooth transitions
- **Accessibility**: Keyboard navigation support

### Visual States
- **Empty**: Clear call-to-action
- **Loading**: Skeleton loaders
- **Dirty**: Orange border and indicators (🟠)
- **Expanded**: Elevated shadow
- **Hover**: Subtle highlight
- **Deleted**: Red marking with strikethrough

### Theme Support
- Automatically adapts to light/dark themes
- Respects custom Directus theme settings
- Uses standard Directus spacing and colors
- All styling through CSS variables

### Status Colors
- 🟢 **Published** (green)
- 🟡 **Draft** (yellow)
- 🔴 **Archived** (red)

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
  "allowLinkExisting": true,     // Show "Add Existing" button
  "allowDuplicateExisting": true, // Allow duplicating existing items
  "showFieldsFilter": ["title", "name", "description"], // Fields to search
}
```

### Table View Settings

When using table view in the item selector, users can:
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

## 💾 Cache Configuration

The extension includes a powerful caching system to improve API performance.

> **⚠️ Development Note**: Caching is currently **disabled** in the codebase for testing purposes. Developers can re-enable it by uncommenting line 72 in `src/api/middleware/cache.ts`.

### Cache Status
- **Current Status**: DISABLED (hardcoded in backend)
- **To Enable**: Edit `src/api/middleware/cache.ts` line 72-76
- **Production Ready**: Full caching infrastructure is implemented and tested

### Interface-Level Cache Control

Each M2A field has a cache toggle in settings:
- **Enable Caching**: Toggle to enable/disable caching for this specific field
- Default: `true` (enabled when cache is active)
- Use case: Disable during development for real-time data updates

### Global Cache Configuration

Fine-tune cache behavior using environment variables in your `.env` file:

```bash
# Cache TTL Settings (in minutes)
EXPANDABLE_BLOCKS_CACHE_TTL_METADATA=30    # Collection metadata (default: 30)
EXPANDABLE_BLOCKS_CACHE_TTL_SEARCH=5        # Search results (default: 5)
EXPANDABLE_BLOCKS_CACHE_TTL_DETAIL=10       # Item details with usage (default: 10)
EXPANDABLE_BLOCKS_CACHE_TTL_PATHS=10        # Usage paths (default: 10)

# Default TTL for other cache entries (in milliseconds)
EXPANDABLE_BLOCKS_CACHE_DEFAULT_TTL=600000  # Default: 10 minutes

# Maximum cache size
EXPANDABLE_BLOCKS_CACHE_MAX_SIZE=50000      # Maximum cached items (default: 50000)
```

### Cache Strategy

| Data Type | Default TTL | Description |
|-----------|-------------|-------------|
| Metadata  | 30 minutes  | Collection structure, searchable fields |
| Search    | 5 minutes   | Search results from item selector |
| Detail    | 10 minutes  | Individual item details with usage info |
| Paths     | 10 minutes  | Usage path calculations |

### Example Configurations

**Production (Performance Optimized):**
```bash
EXPANDABLE_BLOCKS_CACHE_TTL_METADATA=60    # 1 hour
EXPANDABLE_BLOCKS_CACHE_TTL_SEARCH=10      # 10 minutes
EXPANDABLE_BLOCKS_CACHE_TTL_DETAIL=15      # 15 minutes
```

**Development (Real-time Updates):**
```bash
EXPANDABLE_BLOCKS_CACHE_TTL_METADATA=5     # 5 minutes
EXPANDABLE_BLOCKS_CACHE_TTL_SEARCH=1       # 1 minute
EXPANDABLE_BLOCKS_CACHE_TTL_DETAIL=2       # 2 minutes
```

## 🐛 Troubleshooting

### Common Issues

1. **"Expandable Blocks" not in interface dropdown**
   - Check [[Installation#verify-installation]]
   - Restart Directus after installation
   - Verify extension is in correct directory

2. **"No collections configured" warning**
   - This appears for new M2A fields
   - Save the field first, then configure the interface options

3. **Collections not appearing in options**
   - Ensure the M2A relationship is properly configured
   - Check that collections are not hidden in Directus
   - Verify collections have proper permissions

4. **Permissions not working**
   - Verify role names are spelled correctly (case-sensitive)
   - Remember: Administrators always have full access
   - Check Directus collection permissions
   - See [[Security]] for more details

5. **Cache issues**
   - Toggle "Enable Caching" off for development
   - Clear browser cache if settings don't update
   - Check environment variables for cache configuration

6. **Migration issues**
   - See [[Installation#migration-from-standard-m2a]]
   - Ensure data structure matches M2A requirements

---

## 📚 Related Documentation

- **[[Installation]]** - Installation and migration guide
- **[[Architecture Overview|Architecture-Overview]]** - Technical details and data flow
- **[[Development]]** - For developers and customization
- **[[Security]]** - Security considerations and best practices
- **[[Roadmap]]** - Future features and enhancements

> **Need Help?** Check the [[Home]] page for quick links or open an issue on [GitHub](https://github.com/smartlabsAT/directus-expandable-blocks/issues).