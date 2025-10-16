Guide to help onboarding new students

## Git hygiene

1. **Always start from an issue.** Every task (e.g., fixing a bug, updating a dependency, adding a feature) should have a corresponding GitHub issue. Create one if it doesn’t exist.

2. **Use consistent branch names:** using the format: `<your-name>/<work>`

```bash
# Examples:
# Filipe is working in issue #42:
git switch -c filipe/issue-42
# Joao is updating the README
git switch -c joao/update-readme
# Jose is adding a new section to the paper
git switch -c jose/add-section6
```

3. **Commit clearly:** When you can reference the issue number in your commit message.

```bash
git commit -m "Bump smtml 0.7.0 -> 0.8.0 (#42)"
```

4. **Keep PRs small, link the issue, and ask for feedback**