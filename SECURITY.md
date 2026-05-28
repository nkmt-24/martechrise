# Security Policy

## Reporting Security Vulnerabilities

If you discover a security vulnerability in this project, please **DO NOT** open a public issue. Instead:

1. Email: security@martechrise.ai with details of the vulnerability
2. Include: severity level, affected components, and suggested fix (if known)
3. Allow 48 hours for initial response
4. We will work with you to coordinate disclosure

## Security Best Practices

### For Users

- Always use HTTPS in production
- Keep your `.env.local` file secure (never commit to git)
- Use strong, unique passwords
- Enable 2FA on admin accounts
- Keep dependencies updated
- Review access logs regularly

### For Developers

- Never commit secrets to git
- Use environment variables for sensitive data
- Validate all user inputs
- Sanitize HTML output (we use isomorphic-dompurify)
- Use HTTPS for all external APIs
- Review security headers in next.config.mjs
- Follow OWASP guidelines

## Dependency Security

We regularly audit dependencies for vulnerabilities:

```bash
# Check for vulnerabilities
npm audit

# Fix known vulnerabilities
npm audit fix

# Check outdated packages
npm outdated
```

## Data Protection

- All user data is encrypted in transit (HTTPS)
- MongoDB connections are secured
- Admin panel requires authentication
- Implement rate limiting on forms
- Regular backups recommended

## Compliance

- GDPR: User data handling, right to deletion
- CCPA: Privacy policy required
- HIPAA: Health data handling (if applicable)

---

Thank you for helping keep this project secure! 🔒
