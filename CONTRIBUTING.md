# Contributing

## Formatting

```bash
# Format all C# code (REQUIRED before committing)
dotnet format

# Verify formatting (used in CI)
dotnet format --verify-no-changes
```

All PRs must pass `dotnet format --verify-no-changes` in CI or they will be rejected.

### Anti-Patterns to Avoid

- Don't commit code that fails `dotnet format`
- Don't use real credentials or organization names in examples/docs
- Don't add features without updating documentation
- Don't use tabs for indentation
- Don't ignore logger warnings

## Branching Strategy

This project uses Git Flow with version-specific branches. The current line is `v4`, which supports Umbraco 17 to 19. The `v3` line (`develop/v3`, `release/v3`) is maintained for Umbraco 13 to 19.

### Main Branches

- **`develop/v4`** - Main development branch (protected, default branch)
- **`release/v4`** - Stable release branch for production releases (protected)
- **`beta/v4`** - Beta releases (protected, created only once actually needed)

### Supporting Branches

- **`feature/v4/<feature-name>`** - New features
  - Branch from: `develop/v4`
  - Merge back into: `develop/v4`
  - Example: `feature/v4/add-thing`

- **`hotfix/v4/<fix-name>`** - Urgent production fixes
  - Branch from: `release/v4`
  - Merge back into: `release/v4` and `develop/v4`
  - Example: `hotfix/v4/fix-null-reference`

### Branching Workflow

```bash
# Create a feature branch
git checkout develop/v4
git pull origin develop/v4
git checkout -b feature/v4/my-new-feature

# Work on your feature, commit regularly
git add .
git commit -m "feat: add new feature"

# Push your branch
git push -u origin feature/v4/my-new-feature

# Create a pull request to develop/v4
```

## Testing

Integration tests run against several Umbraco majors:

```bash
dotnet test tests/Crumpled.RobotsTxt.Tests.Integration                       # Umbraco 17
dotnet test tests/Crumpled.RobotsTxt.Tests.Integration.V18                   # Umbraco 18
dotnet test tests/Crumpled.RobotsTxt.Tests.Integration.V19                   # Umbraco 19 (needs .NET 11 SDK)
```

## Commit Messages

This project uses [Conventional Commits](https://www.conventionalcommits.org/) for automated versioning and
changelog generation via semantic-release.

Format: `<type>[optional scope]: <description>`

Common types: `feat` (minor bump), `fix` (patch bump), `chore`/`refactor`/`style`/`test`/`build`/`ci`/`docs`/`perf`/`deps`
(patch bump). A `BREAKING CHANGE:` footer (or `!` after the type) triggers a major bump.
