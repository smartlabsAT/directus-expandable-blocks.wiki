# Changelog

All notable changes to the Directus Expandable Blocks extension are documented here.

## [Unreleased]

### Added
- **Composables Architecture**: Complete refactoring to modular composables architecture
  - `useExpandableBlocks` - Main orchestrator composable
  - `useBlockState` - Core state management
  - `useBlockActions` - CRUD operations and block manipulation
  - `useBlockWatchers` - Reactive watchers and side effects
  - `useM2AData` - M2A data transformation and handling
  - `useUIHelpers` - UI computed properties and helpers
- **Component Modularization**: Split interface.vue into focused components
  - `BlockList.vue` - Main list container with drag & drop
  - `BlockItem.vue` - Individual block rendering
  - `BlockHeader.vue` - Block header with controls
  - `BlockActions.vue` - Action buttons (duplicate, delete)
  - `BlockStatus.vue` - Status indicator and changer
  - `AddBlockButton.vue` - Add new block interface
- **Enhanced Type System**: New type organization
  - `composable-context.ts` - Composable context types
  - `options.ts` - Configuration option types
  - `props.ts` - Component prop types
  - `relations.ts` - Relationship types
- **Improved Utilities**
  - `state-helpers.ts` - State management utilities
  - `emit-helpers.ts` - Event emission helpers
  - `logger-wrapper.ts` - Logger configuration wrapper
  - `notifications.ts` - User feedback utilities
  - `validation.ts` - Input validation helpers
- **M2A Support Enhancements**: Better nested block rendering and data management
- **Dirty State Tracking**: Enhanced dirty indicators with visual feedback
- **Global Discard Functionality**: Reset blocks to saved state with detailed logging
- **Test Infrastructure**: Comprehensive unit and E2E test coverage for all components and composables

### Changed
- **Architecture**: From monolithic interface.vue (~1400 lines) to modular architecture
  - Main interface.vue reduced to ~124 lines (orchestrator only)
  - Logic distributed across 6 focused composables
  - UI split into 7 reusable components
- **State Management**: Improved with dedicated composable and better TypeScript support
- **Performance**: Better render optimization with conditional component loading
- **Developer Experience**: 
  - Cleaner code organization
  - Better separation of concerns
  - Easier testing and debugging
  - Enhanced TypeScript support

### Fixed
- **Console Warnings**: Replaced all console.warn with proper logger utility
- **Type Safety**: Fixed all TypeScript strict mode issues
- **Memory Management**: Proper cleanup in composables unmount lifecycle

## [1.0.8] - Unreleased

### Fixed
- **Deep Equality Checking**: Implemented deepEqual function for proper object comparison in dirty state detection
- **isDirty State Persistence**: Fixed bug where isDirty state persisted after reverting changes
- **Paste Detection**: Fixed incorrect paste detection when adding new blocks
- **Sorting State After Save**: Blocks no longer incorrectly remain dirty after saving when only positions changed
- **Deleted Blocks Position**: Removed deleted blocks from originalItemOrder to prevent false position change detections
- **TypeError Prevention**: Added type check before using 'in' operator in extractItemTitle helper
- **Internal Update Handling**: Added isInternalUpdate flag to all functions that emit changes to prevent watch conflicts

### Added
- **Visual NEW Indicator**: New unsaved blocks now display a green pulsing dot instead of the blue dirty indicator
- **Disabled State for Discard**: "Discard Changes" option now appears disabled when no changes are present

### Changed
- **Add Block Button Style**: Updated button design to match Directus M2A interface style
- **Status Dropdown Behavior**: Fixed immediate API save on status changes (Issue #6) - changes now wait for global save

## [1.0.7] - 2025-07-16

### Fixed
- **Issue #7**: Removed confusing "No collections configured" warning when creating new M2A fields
  - The "Allowed Collections" field is now hidden for new M2A fields until after saving
  - Collections are automatically detected from the M2A configuration
  - Improved user experience when setting up new fields
- **Issue #9**: Fixed empty "Allowed Collections" selection preventing all collections
  - Empty selection now correctly means "no restrictions" (all collections allowed)
  - When no specific collections are selected, the interface detects available collections from the junction table
  - Resolves issue where users couldn't add any blocks when "Allowed Collections" was empty

### Changed
- Temporarily disabled "Start Expanded" and "Compact Mode" options in the interface configuration
  - These options are commented out pending future UI improvements
  - Functionality remains in the codebase for future re-enabling


## [1.0.6] - 2025-07-16

### Fixed
- Removed unnecessary preview property from interface definition
  - The preview property was causing display issues
  - Interface now relies on default Directus preview generation

## [1.0.5] - 2025-07-15

### Fixed
- Changed interface icon from `view_stream` to `dashboard_customize` for better visibility
  - Previous icon was not displaying correctly in Directus interface
  - Updated to match the layout-blocks interface for consistency

## [1.0.4] - 2025-07-15

### Added
- Type definitions for toggle and activator components
- Comprehensive test documentation
- Improved CI/CD test infrastructure

### Fixed
- TypeScript TS2339 errors in composables  
- Missing component type definitions

### Changed
- Updated GitHub Actions from v3 to v4
- Enhanced debugging capabilities

## [1.0.3] - 2025-07-14

### Fixed
- Sorting persistence issues - blocks now maintain order correctly
- "Save and Stay" functionality - proper state management after save
- Global discard functionality - correctly reverts all changes
- Position-based dirty state tracking - accurate change detection

### Added
- Enhanced debugging with detailed console logging
- Improved position change detection

## [1.0.2] - 2025-07-13

### Fixed
- Foreign key default values for PostgreSQL compatibility
- Error handling for content block creation
- Type consistency issues with foreign keys

### Changed
- Improved error messages for better debugging

## [1.0.1] - 2025-07-12

### Fixed
- Props watcher for primaryKey changes
- Foreign key type consistency between string and number
- Data persistence issues when switching between items

### Added
- Better type checking for junction records

## [1.0.0] - 2025-07-11

### Added
- Initial release of Directus Expandable Blocks
- Inline expandable editing for M2A relationships
- Drag & drop sorting with visual feedback
- Native Directus save integration
- Smart dirty state detection
- Status management with visual indicators
- Compact and full view modes
- Accordion mode for single block editing
- Maximum block limits configuration
- Custom field filtering
- Comprehensive TypeScript support
- Full test coverage (Unit + E2E)

### Features
- No custom API calls - uses Directus native save
- Proper dirty state - save button only shows when needed
- Global discard support
- Permission controls
- Nested M2A display support
- Template system ready
- Keyboard navigation
- Mobile responsive

## Development History

### Pre-1.0.0 Development

The extension was developed to solve the challenge of inline editing for M2A relationships in Directus. Key development milestones:

1. **Initial Concept** - Identified need for better M2A editing
2. **Architecture Design** - Two-component system for edit/display
3. **Native Integration** - Decision to use Directus form system
4. **Dirty State Solution** - Smart tracking of individual block changes
5. **Testing Implementation** - Comprehensive test suite
6. **Documentation** - Extensive technical documentation

## Version Naming

We follow semantic versioning:
- **Major** (X.0.0): Breaking changes
- **Minor** (0.X.0): New features, backwards compatible
- **Patch** (0.0.X): Bug fixes

## Deprecations

### Planned for v2.0.0
- None currently planned

## Migration Guides

### From Other Block Editors

If migrating from other M2A editors:

1. **Data Structure**: Our extension uses standard Directus M2A structure
2. **No Custom Tables**: Works with existing junction tables  
3. **API Compatible**: Same data format as native M2A

### Upgrading

To upgrade between versions:

```bash
npm update directus-extension-expandable-blocks
```

Then restart Directus.

---

> **Note**: For detailed migration instructions for specific versions, see the [GitHub Releases](https://github.com/smartlabsAT/directus-expandable-blocks/releases) page.