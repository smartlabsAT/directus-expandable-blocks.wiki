# UI/UX Design

## 🎨 Design Philosophy

The extension follows Directus' design principles:
- **Consistency**: Uses Directus CSS variables and components
- **Clarity**: Clear visual hierarchy
- **Performance**: Smooth transitions
- **Accessibility**: Keyboard navigation support

## 📐 Key UI Elements

### Block Header
- **Drag Handle**: Visual affordance for sorting
- **Collection Icon**: With dirty state indicator (orange dot)
- **Title & Info**: Primary identifier and collection chip
- **Status Display**: Color-coded status with quick change
- **Actions Menu**: Contextual options (duplicate, delete)

### Visual States
- **Empty**: Clear call-to-action
- **Loading**: Skeleton loaders
- **Dirty**: Orange border and indicators
- **Expanded**: Elevated shadow
- **Hover**: Subtle highlight

## 🎨 Styling Architecture

The extension uses **SCSS** for styling with Directus CSS variables:

```scss
// interface.scss
.block-item {
  background: var(--background-normal);
  border: 2px solid var(--border-normal);
  border-radius: var(--border-radius);
  transition: all 0.3s ease;
  
  &.is-dirty {
    border-color: var(--theme--warning);
  }
  
  &.expanded {
    border-color: var(--primary);
    box-shadow: 0 4px 12px -4px rgba(var(--primary-rgb), 0.2);
  }
}

// Status colors using Directus theme
.status {
  &-published { color: var(--theme--success); }
  &-draft { color: var(--theme--warning); }
  &-archived { color: var(--theme--danger); }
}
```

## 🎬 Animations

- **Expand/Collapse**: Smooth height transitions
- **Drag & Drop**: Scale and shadow effects
- **Loading**: Skeleton pulse animation
- **Hover Effects**: Subtle state changes

## 📱 Responsive Design

- **Mobile**: Stacked layout, larger touch targets
- **Tablet**: Optimized spacing
- **Desktop**: Full features

## 🌓 Theme Support

Works seamlessly with:
- Light theme (default)
- Dark theme
- Custom themes
- All styling through CSS variables

## 🎯 Item Selector Drawer

### Design Elements

#### Drawer Header
- **Collection Selector**: Dropdown to switch between allowed collections
- **Close Button**: Standard Directus drawer close
- **Resize Handle**: Drag to adjust drawer width

#### Search Area
- **Search Input**: Full-text search with field-specific syntax support
- **View Toggle**: Switch between Card and Table views
- **Filter Buttons**: Quick filters for status and other attributes
- **Search Info Bar**: Shows current filters and result count (sticky on scroll)

#### Card View
- **Visual Cards**: Thumbnail, title, description preview
- **Status Indicator**: Color-coded status badge
- **Hover State**: Elevation and highlight
- **Selection**: Checkbox overlay on hover/select

#### Table View
- **Column Headers**: Sortable with direction indicators
- **Field Selection**: Dropdown to choose visible columns
- **Row Selection**: Checkbox in first column
- **Sticky Headers**: When fields are selected, headers stay visible
- **Actions Column**: Always aligned right, contains selection checkbox

### Visual Feedback

#### Loading States
- **Initial Load**: Full skeleton loader
- **Search**: Progress indicator in search bar
- **Adding Items**: Button shows loading state

#### Empty States
- **No Results**: Clear message with search tips
- **No Items**: Helpful message about creating new items
- **Permission Denied**: Explanation of access restrictions

### Drawer Width

#### Preset Sizes
- **Small**: 600px (minimum)
- **Medium**: 900px (default)
- **Large**: 1200px (for table view)
- **Custom**: Any width via drag (persisted)

#### Responsive Behavior
- Minimum width enforced for usability
- Content adapts to available space
- Table view adjusts column widths
- Card view adjusts grid columns

## 🎨 New Visual Components

### SearchTagInput Component
- **Tag Display**: Selected search filters as removable tags
- **Autocomplete**: Suggestions for field names
- **Syntax Highlighting**: Different colors for operators and values
- **Clear Button**: Remove all search filters at once

### Settings Menu
- **Grouped Options**: Logical grouping with icons
- **Keyboard Shortcuts**: Displayed for quick access
- **Visual Indicators**: Current state clearly shown
- **Smooth Transitions**: Animated open/close

### Enhanced Table Features
- **Bold Search Results**: Matching text highlighted in bold
- **Column Resize**: Planned for future release
- **Row Height Options**: Compact/normal/comfortable
- **Export Options**: Planned CSV/JSON export

---

> **Next**: Check the [[Security]] guide or [[Development]] documentation