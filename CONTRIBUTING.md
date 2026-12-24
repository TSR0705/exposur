# Contributing to Exposur

Thank you for your interest in contributing to **Exposur**!

For detailed setup instructions, unit testing guidelines, and service extension notes, please refer to our [Contributor Onboarding Guide](docs/contributing.md).

## Workflow

1. **Fork** the repository on GitHub.
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Commit** your changes using concise Conventional Commits style (e.g., `feat:`, `fix:`, `docs:`, `chore:`).
4. **Push** your branch to your fork:
   ```bash
   git push origin feat/your-feature-name
   ```
5. **Open a Pull Request** targeting `main`.

## Pull Request Checklist

- [ ] Code builds cleanly and passes existing lint/test checks.
- [ ] No secrets, API keys, or environment files are committed.
- [ ] Documentation is updated if behavior or setup steps changed.
- [ ] Changes are scoped and clearly described in the PR summary.
