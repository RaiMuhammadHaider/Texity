# Contributing to Texity AI

Thank you for contributing. Code, documentation, bug reports, and design improvements are all welcome.

## Before You Start

- Search existing issues and pull requests to avoid duplicate work.
- Use an issue to discuss substantial features or architecture changes before implementation.
- Do not commit `.env` files, API keys, tokens, passwords, or other credentials.

## Development Setup

Follow the setup instructions in [README.md](README.md). The application has three services, so start the frontend, AI service, and NestJS API when your change requires end-to-end testing.

## Pull Request Process

1. Fork the repository and create a branch from `main`.
2. Use a descriptive branch name, such as `fix/login-validation` or `feature/document-export`.
3. Keep changes focused and follow the existing TypeScript and component patterns.
4. Run the relevant checks before pushing:

```bash
# frontend
cd frontend
npm run lint
npm run build

# NestJS API
cd ../project-name
npm test
```

5. Explain what changed, why it changed, and how you tested it in the pull request description.
6. Add screenshots for user-interface changes and link relevant issues when applicable.

## Code Guidelines

- Prefer TypeScript types over `any`.
- Keep components and services small, focused, and consistent with nearby code.
- Add or update tests when changing API behavior, authentication, billing, or other shared logic.
- Do not reformat unrelated files in a focused pull request.

## Reporting Security Issues

Please report security vulnerabilities privately to [raimuhammadalihaider@gmail.com](mailto:raimuhammadalihaider@gmail.com). Do not include proof-of-concept secrets in a public issue or pull request.
