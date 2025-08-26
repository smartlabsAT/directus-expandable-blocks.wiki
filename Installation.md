# Installation Guide

This guide covers all installation methods for the Directus Expandable Blocks extension.

## 📋 Prerequisites

- **Directus**: Version 11.0.0 or higher
- **Node.js**: Version 16.x or higher (for npm installation)
- **Database**: Any Directus-supported database

## 📦 Installation Methods

### Via NPM (Recommended)

The easiest way to install is through npm:

```bash
# Install the interface extension (required)
npm install directus-extension-expandable-blocks

# Install the API extension (optional, for usage tracking)
npm install directus-extension-expandable-blocks-api
```

After installation, restart your Directus instance:

```bash
npx directus start
```

> **Note**: The API extension is optional. It enables advanced usage tracking features like seeing where items are used before deletion. The interface works perfectly without it.

### Manual Installation

1. **Download the Extension**
   - Visit [GitHub Releases](https://github.com/smartlabsAT/directus-expandable-blocks/releases)
   - Download the latest `directus-extension-expandable-blocks.zip`

2. **Extract to Extensions Directory**
   ```bash
   # Navigate to your Directus project
   cd /path/to/directus-project
   
   # Create bundles directory if it doesn't exist
   mkdir -p extensions/bundles
   
   # Extract the downloaded file
   unzip directus-extension-expandable-blocks.zip -d extensions/bundles/
   ```

3. **Restart Directus**
   ```bash
   npx directus start
   ```

### Docker Installation

For Docker-based Directus installations:

#### Option 1: Using Dockerfile

```dockerfile
FROM directus/directus:latest

# Install the interface extension (required)
RUN npm install directus-extension-expandable-blocks

# Install the API extension (optional, for usage tracking)
RUN npm install directus-extension-expandable-blocks-api
```

#### Option 2: Using Docker Compose

```yaml
version: '3'
services:
  directus:
    image: directus/directus:latest
    volumes:
      - ./extensions:/directus/extensions
    # ... other configuration
```

Then install locally and mount:
```bash
# Install in local extensions directory
npm install --prefix ./extensions directus-extension-expandable-blocks
```

#### Option 3: Custom Docker Image

Create a custom Dockerfile:
```dockerfile
FROM directus/directus:latest

# Install extension globally
RUN npm install -g directus-extension-expandable-blocks

# Copy to extensions directory
RUN mkdir -p /directus/extensions/bundles && \
    cp -r /usr/local/lib/node_modules/directus-extension-expandable-blocks \
    /directus/extensions/bundles/
```

### Development Installation

For development or customization:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/smartlabsAT/directus-expandable-blocks.git
   cd directus-expandable-blocks
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Build the Extension**
   ```bash
   npm run build
   ```

4. **Link to Directus**
   ```bash
   npm run link
   ```

5. **Start Development Mode**
   ```bash
   npm run dev
   ```

## 🔌 API Extension (Optional)

The Expandable Blocks API is a **separate, optional extension** that adds advanced usage tracking capabilities.

### What the API Extension Provides

- 🔍 **Usage Tracking**: See where each item is used across your entire Directus instance
- ⚠️ **Safe Deletion**: Get warnings before deleting items that are referenced elsewhere
- 🔗 **Junction Support**: Properly track M2A relationships with junction tables
- 📊 **Reference Counting**: See how many times an item is used

### Installing the API Extension

```bash
# Via NPM
npm install directus-extension-expandable-blocks-api

# Via Docker
RUN npm install directus-extension-expandable-blocks-api
```

### Do You Need the API Extension?

**You should install it if:**
- You want to prevent accidental deletion of referenced content
- You need to track where items are used
- You work with complex content relationships

**You can skip it if:**
- You only need basic block editing functionality
- You don't need usage tracking
- You're comfortable managing references manually

> **Important**: The interface works perfectly without the API extension. When the API is not installed, you'll see a warning when deleting items that usage cannot be verified.

## ✅ Verify Installation

1. **Check Admin Interface**
   - Log into Directus Admin Panel
   - Navigate to Settings → Extensions
   - Look for "Expandable Blocks" in the Interfaces section
   - If API is installed, look for "expandable-blocks-api" in the Endpoints section

2. **Next Steps**
   - Ready to configure? See the [[Configuration]] guide for setting up your first M2A field
   - The "Expandable Blocks" interface should appear when creating M2A fields

## 🔧 Troubleshooting

### Extension Not Appearing

1. **Clear Directus Cache**
   ```bash
   npx directus cache clear
   ```

2. **Check Extension Directory**
   ```bash
   ls -la extensions/interfaces/
   # Should show: directus-extension-expandable-blocks
   ```

3. **Verify Permissions**
   ```bash
   chmod -R 755 extensions/
   ```

### Docker-Specific Issues

- Ensure volumes are properly mounted
- Check container logs: `docker logs <container-name>`
- Verify extension is in the container: `docker exec <container> ls /directus/extensions/interfaces/`

### Build Errors

If building from source:
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
npm run build
```

## 🔄 Updating

### NPM Update
```bash
npm update directus-extension-expandable-blocks
# Restart Directus
```

### Manual Update
1. Download the latest release
2. Replace the existing extension directory
3. Restart Directus

### Docker Update
Rebuild your Docker image with the latest version.

## 🔀 Migration from Standard M2A

### Quick Migration Steps

Migrating from Directus' standard M2A interface requires **no data changes**:

1. **Install the Extension** (see above)
2. **Change the Interface Type**
   - Navigate to Settings → Data Model → Your Collection
   - Find your M2A field
   - Change interface from `list-m2a` to `expandable-blocks`
   - Save changes
3. **Configure the Interface**
   - See [[Configuration#complete-interface-options]] for all available options
   - Set permissions, limits, and display preferences
4. **Done!** All existing data is preserved

### Feature Comparison

| Feature | Standard M2A | Expandable Blocks | Requires API |
|---------|--------------|-------------------|---------------|
| **Inline Editing** | ❌ | ✅ | No |
| **Usage Tracking** | ❌ | ✅ | **Yes** |
| **Add Existing Items** | Limited | ✅ Advanced | No |
| **Expand/Collapse** | ❌ | ✅ | No |
| **Dirty State Tracking** | Limited | ✅ Full | No |
| **Permission Controls** | Basic | ✅ Advanced | No |
| **Quick Status Updates** | ❌ | ✅ | No |
| **Safe Deletion** | ❌ | ✅ | **Yes** |

## 📊 Compatibility

### Directus Versions
- **Directus 11.x**: ✅ Fully supported (recommended)
- **Directus 10.x**: ✅ Fully supported
- **Directus 9.x**: ❌ Not supported (requires Vue 3)

### Browser Requirements
- Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- Mobile: iOS Safari 14+, Chrome Android 90+

---

## 📚 What's Next?

- **[[Configuration]]** - Set up your M2A fields and configure all interface options
- **[[Architecture Overview|Architecture-Overview]]** - Understand how the extension works
- **[[Development]]** - For developers who want to customize or contribute

> **Quick Start**: Most users should continue with the [[Configuration]] guide to set up their first expandable blocks field.

## 🗑️ Uninstallation

### NPM
```bash
npm uninstall directus-extension-expandable-blocks
```

### Manual
```bash
rm -rf extensions/interfaces/directus-extension-expandable-blocks
```

Then restart Directus.

---

> **Next Steps**: After installation, proceed to [[Configuration]] to set up your first expandable blocks field.