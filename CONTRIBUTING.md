# Contributing Guidelines

Thank you for considering contributing to this project! Here's how you can help:

## Getting Started

1. **Fork the repository**
2. **Create a feature branch:** `git checkout -b feature/your-feature`
3. **Make your changes**
4. **Test thoroughly:** `npm run build && npm run type-check`
5. **Commit with clear messages:** `git commit -m "feat: description"`
6. **Push to your fork:** `git push origin feature/your-feature`
7. **Open a Pull Request**

## Contribution Types

### 🐛 Bug Reports
- Use GitHub Issues with clear description
- Include error message, steps to reproduce
- Attach screenshots if UI-related

### ✨ Feature Requests
- Check existing issues first
- Clearly describe the use case
- Include mockups if UI-related

### 📝 Documentation
- Fix typos, improve clarity
- Add examples or guides
- Update outdated information

### 🎨 UI/UX Improvements
- Test on multiple devices
- Ensure accessibility (WCAG 2.1 AA)
- Include before/after screenshots

### 🔧 Code Improvements
- Follow TypeScript strict mode
- Add comments for complex logic
- Ensure no console errors

## Code Standards

### TypeScript
- Use strict mode (`"strict": true`)
- Add proper type annotations
- Avoid `any` type

### Component Structure
```tsx
// ✅ Good
import { FC } from 'react';

interface Props {
  title: string;
  onClick: () => void;
}

export const Component: FC<Props> = ({ title, onClick }) => {
  return <button onClick={onClick}>{title}</button>;
};

// ❌ Avoid
export default function Component(props: any) {
  return <button onClick={props.onClick}>{props.title}</button>;
}
```

### Tailwind CSS
- Use utility classes (not custom CSS unless necessary)
- Follow responsive design principles
- Use semantic color tokens

```tsx
// ✅ Good
<div className="flex items-center gap-4 p-4 md:p-6 lg:p-8">

// ❌ Avoid inline styles
<div style={{ display: 'flex', padding: '16px' }}>
```

## Testing

Before submitting:

```bash
# Type checking
npm run type-check

# Linting
npm run lint

# Build
npm run build

# Local testing
npm run dev
```

## Pull Request Process

1. **Update documentation** if adding features
2. **Add tests** for bug fixes
3. **Reference related issues** (e.g., "Closes #123")
4. **Provide clear description** of changes
5. **Wait for review** before merging

## Questions?

- Check [README.md](README.md) first
- Review [CLAUDE.md](CLAUDE.md) for project context
- Open an issue to discuss ideas

**Thank you for contributing!** 🙏
