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

---

> **Next**: Check the [[Security]] guide or [[Development]] documentation