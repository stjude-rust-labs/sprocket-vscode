# Release

- [ ] Create the release commit:
  - Bump the release number in `package.json`.
  - Update the `CHANGELOG.md` with the new date (don't forget to add a new `##
Unreleased` section).
  - Commit the changes with the message: `release: bumps the version to vX.Y.Z`.
- [ ] Tag this commit: `git tag vX.Y.Z && git push --tags`
- [ ] Go to the Releases page in GitHub, create a Release for this tag, and
      copy the notes from the `CHANGELOG.md` file.
- [ ] Ensure that the [Visual Studio Marketplace publishing workflow] succeeds
      and the new version appears on [the public download page].
- [ ] Ensure that the [Open VSX publishing workflow] succeeds and the new version
      appears in the [Open VSX registry].

## Visual Studio Marketplace Trusted Publishing

Publishing to the Visual Studio Marketplace uses GitHub Actions OpenID Connect
(OIDC) Trusted Publishing (global Azure DevOps PATs were retired on December 1,
2026). To configure or verify the one-time policy:

1. Sign in to the [Visual Studio Marketplace publisher management page].
2. Open the `stjude-rust-labs` publisher and select **Trusted Publishing**.
3. Expand **Create** and configure the policy:
   - **Policy name**: e.g. `GitHub Release`
   - **Repository owner**: `stjude-rust-labs`
   - **Repository**: `sprocket-vscode`
   - **Workflow**: `publish-marketplace.yml`
   - **Environment**: leave empty
4. Click **Create**.
5. Run the **Publish to Visual Studio Marketplace** workflow manually on `main`
   within 48 hours (via **Actions → Run workflow**) to complete the first OIDC
   token exchange and permanently activate the policy (existing versions are
   safely skipped via `--skip-duplicate`).

If you need to publish a VSIX manually without the workflow, run
`pnpm exec vsce package --no-dependencies` and upload the generated `.vsix` file
from the [Visual Studio Marketplace publisher management page].

[the public download page]: https://marketplace.visualstudio.com/items?itemName=stjude-rust-labs.sprocket-vscode
[visual studio marketplace publishing workflow]: .github/workflows/publish-marketplace.yml
[visual studio marketplace publisher management page]: https://marketplace.visualstudio.com/manage
[open-vsx-publishing-workflow]: .github/workflows/publish-open-vsx.yml
[open-vsx-registry]: https://open-vsx.org/extension/stjude-rust-labs/sprocket-vscode
