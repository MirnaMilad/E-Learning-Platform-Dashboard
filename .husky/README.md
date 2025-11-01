# 🎣 Git Hooks Quick Reference

## Active Hooks

| Hook              | Trigger                     | What it does                                              |
| ----------------- | --------------------------- | --------------------------------------------------------- |
| **pre-commit**    | Before `git commit`         | ✅ Lints & formats staged files with ESLint + Prettier    |
| **commit-msg**    | After typing commit message | ✅ Validates commit message format (Conventional Commits) |
| **pre-push**      | Before `git push`           | ⛔ Prevents direct pushes to main/master                  |
| **post-checkout** | After `git checkout`        | ℹ️ Reminds to run `npm install` if deps changed           |

## Commit Message Format

```
type(scope): subject
```

### Valid Types

✅ `feat` `fix` `docs` `style` `refactor` `perf` `test` `build` `ci` `chore` `revert`

### Examples

```bash
git commit -m "feat(auth): add login page"
git commit -m "fix(ui): correct navbar spacing"
git commit -m "docs: update installation guide"
```

## Quick Commands

```bash
# Format code
npm run format

# Check linting
npm run lint

# Fix linting errors
npm run lint:fix

# Check formatting
npm run format:check

# Bypass hooks (emergency only!)
git commit --no-verify -m "message"
```

## Workflow

1. **Create feature branch**: `git checkout -b feat/my-feature`
2. **Make changes**: Edit your files
3. **Stage changes**: `git add .`
4. **Commit**: `git commit -m "feat(scope): description"`
   - ✅ Pre-commit hook runs (ESLint + Prettier)
   - ✅ Commit-msg hook validates message format
5. **Push**: `git push origin feat/my-feature`
   - ✅ Pre-push hook allows (not main/master)

## Troubleshooting

### "Invalid commit message format"

→ Use format: `type(scope): subject`

### "Direct commits to main are not allowed"

→ Create a feature branch: `git checkout -b feat/your-feature`

### ESLint errors on commit

→ Run `npm run lint:fix` to auto-fix
→ Or fix manually and re-stage files

### Hook not executing

→ Run `chmod +x .husky/*` to make hooks executable

---

📖 For detailed documentation, see [HOOKS.md](./HOOKS.md)
