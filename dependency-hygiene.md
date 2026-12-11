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
   **7 days**. A repository that resolves dependencies from a registry must
   enforce it at the project level, not only through a user-level setting:
   - npm: commit a project-root `.npmrc` with `min-release-age=7` (unit:
     days). Every directory with a `package.json` (root or nested, e.g.
     `.github/actions/`) needs a covering `.npmrc`.
   - Cargo (1.100+): commit `.cargo/config.toml` with
     `[registry] global-min-publish-age = "7 days"`.
   - uv: commit `uv.toml`, or `exclude-newer` under `[tool.uv]` in
     `pyproject.toml`.
   - bare pip has no project-level configuration (`pip.conf` levels are
     global, user, and `$VIRTUAL_ENV/pip.conf` only); pinned, committed
     lockfiles are the project-level control there, and release-age
     filtering relies on the user-level `uploaded-prior-to` setting.

   Update bots, when enabled, must match the window: Dependabot `cooldown`
   (`default-days: 7`); Renovate `minimumReleaseAge: "7 days"`. Fixing a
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
grep -nE 'min-release-age' .npmrc
grep -nE 'global-min-publish-age' .cargo/config.toml
grep -nE 'exclude-newer' uv.toml pyproject.toml
```

Expect each check only where the ecosystem is in use, and each setting at
7 days or more:

- npm: wherever a `package.json` exists (root or nested, e.g.
  `.github/actions/`), that directory needs a covering `.npmrc` with
  `min-release-age=7`.
- Cargo: wherever a `Cargo.toml` exists, the repository needs a committed
  `.cargo/config.toml` with `global-min-publish-age`.
- uv: wherever `pyproject.toml` or `uv.lock` exists, the repository needs
  `exclude-newer` in `uv.toml` or `pyproject.toml`.
- pip has no project-level configuration; there is nothing to grep for.
  Its release-age control stays at the user level, with pinned committed
  lockfiles as the anchor.

Repositories that use none of these ecosystems have no cooldown files to
show.
