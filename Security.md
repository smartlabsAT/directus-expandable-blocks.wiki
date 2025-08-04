# Security

## 🔐 Core Security Principles

The extension follows Directus' security model:
- **Permission-based**: All operations respect Directus RBAC
- **No custom API**: Works through native Directus forms
- **Input validation**: Server-side validation by Directus
- **XSS protection**: Vue's automatic escaping

## 🛡️ Permission System

### Directus Integration
- Read permissions required to view blocks
- Create/Update/Delete permissions enforced
- Field-level permissions respected
- Hidden fields not displayed

### Additional Options
```typescript
interface SecurityOptions {
  isAllowedDelete?: boolean;     // Extra delete restriction
  isAllowedDuplicate?: boolean;  // Extra duplicate restriction
  maxBlocks?: number;            // Enforce block limits
}
```

## 🚫 XSS Prevention

### Native DOM Sanitization (v1.1.0)
- **Custom sanitization**: Implemented native DOM-based HTML sanitization
- **No external dependencies**: Uses browser's built-in DOM API for security
- **Removed dangerous elements**: Strips `<script>`, `<link>`, `<meta>`, `<style>` tags
- **Event handler removal**: Removes all `on*` attributes and `javascript:` URLs
- **Safe WYSIWYG rendering**: Secure display of rich text content

### Core Security Measures
- **No v-html without sanitization**: Raw HTML is always sanitized before rendering
- **Text interpolation**: `{{ userInput }}` is auto-escaped by Vue
- **No eval()**: No dynamic code execution
- **CSP compliant**: Follows Content Security Policy

## 🔒 Best Practices

### For Developers
- Always validate input
- Use TypeScript strict mode
- Let Directus handle validation
- Never store sensitive data client-side

### For Administrators
- Configure Directus permissions properly
- Use HTTPS in production
- Keep dependencies updated
- Monitor security advisories

## 🚨 Reporting Security Issues

**Do NOT open public issues for security vulnerabilities**

Email: security@smartlabs.at with:
- Description of vulnerability
- Steps to reproduce
- Potential impact

---

## 📚 Related Documentation

- **[[Configuration]]** - Configure permissions and security settings
- **[[Architecture Overview|Architecture-Overview]]** - Understand the security architecture
- **[[Development]]** - Security best practices for developers
- **[[Installation]]** - Secure installation methods

> **Back to**: [[Home]]