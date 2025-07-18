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

- **No v-html**: Never render raw HTML
- **Text interpolation only**: `{{ userInput }}` is auto-escaped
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

> **Next**: Check the [[Development]] guide or [[Contributing]] guidelines