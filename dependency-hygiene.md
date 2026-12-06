# Standard: Dependency hygiene

1. **Lockfiles must be committed** for every language in use that supports
   them:
   - JavaScript/TypeScript: `package-lock.json`, `yarn.lock`, or
     `pnpm-lock.yaml`
   - Python: `poetry.lock`, `Pipfile.lock`, `requirements.txt` (pinned), or
     `uv.lock`
   - Rust: `Cargo.lock`
   - Go: `go.sum`

2. **No floating ranges** in production dependency declarations where
   avoidable. Prefer exact versions or caret ranges resolved by a committed
   lockfile; never use `latest`.

3. **Supply-chain scanning stays enabled.** The `security-guardrails`
   reusable workflow runs:
   - Trivy vulnerability and license scanning (with Software Composition
     Analysis / SBOM generation)
   - Dependency Review on pull requests
   - CycloneDX SBOM emission where the scan pipeline produces one

4. **License compliance** is audited by the existing Trivy license checks;
   do not disable license scanning in `.trivyignore` except with a documented
   reason in that file.

5. **Dependency cooldown** (Garret's rule, Dec 5, 2026). A minimum release
   age must pass before a new package version can be installed, currently
   **7 days**. Configure it natively where the ecosystem supports it —
   `min-release-age=7` in `.npmrc`, Dependabot `cooldown`, uv
   `exclude-newer`, or similar — and when a repository does not configure
   it, apply the 7-day default before adopting new versions. Fixing a
   vulnerability must not bypass the cooldown: use the newest patched
   version already past the cooldown, or schedule the bump for the date
   the recommended version becomes eligible. Automation that tracks
   security fixes (for example the GitHub Security Issues routine) should
   state the earliest fix date so the work is not done early.

## Audit checks

```bash
gh api repos/OWNER/REPO --jq '.security_and_analysis.dependency_graph.status'
```

Expect `enabled`. Lockfile presence is a filesystem check on the default
branch; a repository using a language above must show the corresponding
lockfile in `gh api repos/OWNER/REPO/git/trees/HEAD?recursive=1`.

```bash
grep -nE 'min-release-age|exclude-newer' .npmrc pyproject.toml
```

Expect a release-age setting of 7 days or more in repositories using npm
or uv; other ecosystems rely on the default or on Dependabot `cooldown`.
