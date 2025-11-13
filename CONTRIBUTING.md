# Contributing to Project Name

First off, thank you for considering contributing to Project Name! It's people like you that make this project such a great tool.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Process](#development-process)
- [How to Contribute](#how-to-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Features](#suggesting-features)
  - [Code Contributions](#code-contributions)
  - [Documentation](#documentation)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Community](#community)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to conduct@yourproject.com.

**Our Pledge:**
- Be respectful and inclusive
- Welcome newcomers and help them get started
- Focus on what is best for the community
- Show empathy towards other community members

## Getting Started

### Prerequisites

Before you begin, ensure you have:

- Node.js >= 18.0.0
- npm >= 9.0.0 or yarn >= 1.22.0
- PostgreSQL >= 15.0
- Redis >= 7.0
- Git >= 2.30.0

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/yourproject.git
   cd yourproject
   ```

3. **Add upstream remote:**
   ```bash
   git remote add upstream https://github.com/original-owner/yourproject.git
   ```

4. **Install dependencies:**
   ```bash
   npm install
   ```

5. **Set up environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your local configuration
   ```

6. **Run database migrations:**
   ```bash
   npm run db:migrate
   ```

7. **Start the development server:**
   ```bash
   npm run dev
   ```

8. **Run tests to verify setup:**
   ```bash
   npm test
   ```

If all tests pass, you're ready to contribute!

## Development Process

We use **Git Flow** for our development workflow:

- `main` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Emergency fixes for production
- `release/*` - Release preparation

### Branch Naming Convention

```
feature/issue-number-short-description
bugfix/issue-number-short-description
hotfix/issue-number-short-description

Examples:
feature/123-add-user-authentication
bugfix/456-fix-payment-validation
hotfix/789-critical-security-patch
```

## How to Contribute

### Reporting Bugs

Before creating a bug report, please check the [existing issues](https://github.com/yourusername/yourproject/issues) to avoid duplicates.

**When filing a bug report, include:**

- **Clear title and description**
- **Steps to reproduce** the problem
- **Expected behavior** vs actual behavior
- **Environment details** (OS, Node.js version, browser, etc.)
- **Screenshots or logs** if applicable
- **Possible solution** if you have one

**Bug Report Template:**

```markdown
## Bug Description
A clear and concise description of what the bug is.

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

## Expected Behavior
What you expected to happen.

## Actual Behavior
What actually happened.

## Environment
- OS: [e.g., macOS 13.1]
- Node.js: [e.g., 18.12.0]
- Browser: [e.g., Chrome 120]
- Version: [e.g., 1.2.3]

## Additional Context
Any other information about the problem.

## Possible Solution
If you have ideas on how to fix it.
```

### Suggesting Features

We love feature suggestions! Before suggesting:

1. **Check existing feature requests** in [GitHub Discussions](https://github.com/yourusername/yourproject/discussions)
2. **Consider if it fits the project's scope**
3. **Think about how it benefits most users**

**Feature Request Template:**

```markdown
## Feature Description
A clear and concise description of the feature.

## Problem It Solves
What problem does this feature solve? Who benefits from it?

## Proposed Solution
How do you envision this working?

## Alternatives Considered
What other approaches did you consider?

## Additional Context
Mockups, examples, or references to similar features.

## Are You Willing to Implement This?
- [ ] Yes, I can submit a PR
- [ ] Yes, but I need guidance
- [ ] No, just suggesting
```

### Code Contributions

#### Finding Something to Work On

- Browse [Good First Issues](https://github.com/yourusername/yourproject/labels/good%20first%20issue)
- Check [Help Wanted](https://github.com/yourusername/yourproject/labels/help%20wanted) label
- Look at the [Project Roadmap](https://github.com/yourusername/yourproject/projects)

**Before starting work:**
1. Comment on the issue to claim it
2. Wait for maintainer approval
3. Discuss your approach if it's complex

#### Development Workflow

1. **Create a branch:**
   ```bash
   git checkout develop
   git pull upstream develop
   git checkout -b feature/123-your-feature
   ```

2. **Make your changes:**
   - Write code following our [coding standards](#coding-standards)
   - Add tests for new functionality
   - Update documentation as needed
   - Run linter and formatter

3. **Test your changes:**
   ```bash
   # Run tests
   npm test

   # Check coverage
   npm run test:coverage

   # Lint code
   npm run lint

   # Type check
   npm run type-check
   ```

4. **Commit your changes:**
   ```bash
   git add .
   git commit -m "feat: add user authentication"
   ```
   Follow our [commit guidelines](#commit-guidelines)

5. **Keep your branch updated:**
   ```bash
   git fetch upstream
   git rebase upstream/develop
   ```

6. **Push to your fork:**
   ```bash
   git push origin feature/123-your-feature
   ```

7. **Create a Pull Request** (see [PR Process](#pull-request-process))

### Documentation

Documentation improvements are always welcome!

**Areas where you can help:**
- Fix typos and grammar
- Improve clarity and examples
- Add missing documentation
- Translate documentation
- Create tutorials and guides

**Documentation Standards:**
- Use clear, simple language
- Provide code examples
- Add screenshots/diagrams where helpful
- Keep it up-to-date with code changes

## Coding Standards

We maintain high code quality standards to ensure maintainability.

### Code Style

We use ESLint and Prettier for consistent code style:

```bash
# Check code style
npm run lint

# Auto-fix style issues
npm run lint:fix

# Format code
npm run format
```

**Key Principles:**
- **Readability over cleverness**
- **Descriptive variable names** (no single-letter variables except loops)
- **Small, focused functions** (max 50 lines)
- **Meaningful comments** for complex logic
- **No commented-out code** in commits

### TypeScript Guidelines

```typescript
// ✅ Good
interface User {
  id: string;
  email: string;
  name: string;
  createdAt: Date;
}

function getUserById(id: string): Promise<User | null> {
  // Implementation
}

// ❌ Bad
function getUser(x: any): any {
  // Implementation
}
```

**Rules:**
- Avoid `any` type (use `unknown` if necessary)
- Define interfaces for all data structures
- Use type guards for runtime checks
- Prefer `interface` over `type` for objects
- Use enums for fixed sets of values

### Error Handling

```typescript
// ✅ Good
try {
  const user = await userService.findById(id);
  if (!user) {
    throw new NotFoundError('User not found', 'USER_NOT_FOUND');
  }
  return user;
} catch (error) {
  logger.error('Failed to fetch user', { id, error });
  throw error;
}

// ❌ Bad
try {
  return await userService.findById(id);
} catch (e) {
  console.log(e);
}
```

**Rules:**
- Use custom error classes
- Include error codes for client errors
- Log errors with context
- Never swallow errors silently
- Return appropriate HTTP status codes

### Testing Standards

```typescript
describe('UserService', () => {
  describe('findById', () => {
    it('should return user when found', async () => {
      // Arrange
      const userId = 'user_123';
      const expectedUser = { id: userId, name: 'John' };
      mockRepository.findById.mockResolvedValue(expectedUser);

      // Act
      const result = await userService.findById(userId);

      // Assert
      expect(result).toEqual(expectedUser);
      expect(mockRepository.findById).toHaveBeenCalledWith(userId);
    });

    it('should return null when user not found', async () => {
      // Test implementation
    });

    it('should throw error when database fails', async () => {
      // Test implementation
    });
  });
});
```

**Rules:**
- **AAA Pattern:** Arrange, Act, Assert
- **One assertion per test** (generally)
- **Test behavior, not implementation**
- **Mock external dependencies**
- **Write tests for edge cases**
- **Minimum 80% coverage** for new code

### Performance Considerations

- Use database indexes for frequently queried fields
- Implement pagination for list endpoints
- Cache expensive computations
- Avoid N+1 queries
- Use connection pooling
- Implement rate limiting

### Security Best Practices

- Never log sensitive data (passwords, tokens, PII)
- Validate and sanitize all inputs
- Use parameterized queries (prevent SQL injection)
- Implement proper CORS configuration
- Use helmet.js for security headers
- Keep dependencies updated

## Commit Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type

Must be one of:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only changes
- `style`: Code style changes (formatting, missing semicolons)
- `refactor`: Code refactoring (no functional changes)
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `build`: Changes to build system or dependencies
- `ci`: Changes to CI configuration
- `chore`: Other changes that don't modify src or test files
- `revert`: Reverts a previous commit

### Scope

Optional. The scope could be anything specifying the place of the commit change:
- `auth`
- `api`
- `db`
- `ui`
- `docs`

### Subject

- Use imperative, present tense: "add" not "added" or "adds"
- Don't capitalize first letter
- No period (.) at the end
- Max 50 characters

### Body

- Explain **what** and **why**, not **how**
- Wrap at 72 characters
- Can have multiple paragraphs

### Footer

- Reference GitHub issues: `Closes #123` or `Fixes #456`
- Note breaking changes: `BREAKING CHANGE: ...`

### Examples

```bash
# Simple commit
feat(auth): add JWT token refresh endpoint

# With body
fix(api): handle null values in user profile endpoint

User profiles were throwing 500 errors when optional fields
were null. Added null checks and default values.

Fixes #234

# Breaking change
feat(api)!: change user ID format to UUID

BREAKING CHANGE: User IDs are now UUIDs instead of integers.
Migration script provided in migrations/0023_uuid_migration.sql

Closes #567
```

## Pull Request Process

### Before Submitting

**Checklist:**
- [ ] Tests pass (`npm test`)
- [ ] Code is linted (`npm run lint`)
- [ ] Coverage meets requirements (80%+)
- [ ] Documentation is updated
- [ ] Commit messages follow convention
- [ ] Branch is rebased on latest `develop`
- [ ] No merge conflicts
- [ ] CHANGELOG.md updated (if applicable)

### PR Template

When you create a PR, fill out the template:

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to change)
- [ ] Documentation update

## Related Issue
Closes #123

## How Has This Been Tested?
Describe the tests you ran and how to reproduce them.

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] My code follows the project's coding standards
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published
```

### Review Process

1. **Automated Checks:** CI runs tests, linting, type checking
2. **Code Review:** At least one maintainer reviews your code
3. **Feedback:** Address any requested changes
4. **Approval:** Once approved, a maintainer will merge

**Tips for Getting PRs Accepted:**
- Keep PRs focused and small (< 400 lines changed)
- Respond to feedback promptly
- Be open to suggestions
- Don't force-push after review starts
- Squash fixup commits before final merge

### After Your PR is Merged

1. **Delete your branch:**
   ```bash
   git branch -d feature/123-your-feature
   git push origin --delete feature/123-your-feature
   ```

2. **Update your fork:**
   ```bash
   git checkout develop
   git pull upstream develop
   git push origin develop
   ```

3. **Celebrate!** 🎉 You're officially a contributor!

## Community

### Communication Channels

- **GitHub Discussions:** General questions and discussions
- **GitHub Issues:** Bug reports and feature requests
- **Discord:** Real-time chat ([Join us](https://discord.gg/yourproject))
- **Stack Overflow:** Tag questions with `yourproject`
- **Twitter:** [@yourproject](https://twitter.com/yourproject)

### Getting Help

- Read the [documentation](https://docs.yourproject.com)
- Search [existing issues](https://github.com/yourusername/yourproject/issues)
- Ask in [GitHub Discussions](https://github.com/yourusername/yourproject/discussions)
- Join our [Discord server](https://discord.gg/yourproject)

### Recognition

Contributors are recognized in:
- [CONTRIBUTORS.md](CONTRIBUTORS.md) file
- [GitHub Contributors](https://github.com/yourusername/yourproject/graphs/contributors) graph
- Monthly shoutouts on Twitter
- "Contributor of the Month" badge

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT License).

---

## Thank You!

Your contributions, whether large or small, make a significant impact. We appreciate your time and effort! ❤️

**Questions?** Reach out to us:
- Email: contributors@yourproject.com
- Discord: [https://discord.gg/yourproject](https://discord.gg/yourproject)

Happy coding! 🚀
