# Publishing

Releases are manual. The examples release 4.1.0.

1. Collect the work on a version branch, such as `v4.1`, with a pull request into `main`. CI has to pass.

2. Add a `## 4.1.0 (2026-12-15)` section at the top of `CHANGELOG.md` and commit it on the branch:

   ```bash
   git commit -m "Write the 4.1.0 changelog" CHANGELOG.md
   ```

3. Merge the pull request, then `git switch main && git pull`.

4. Set `version` in `packages/hono-inertia/package.json` and commit it on `main`:

   ```bash
   git commit -m "4.1.0" packages/hono-inertia/package.json
   git push
   ```

5. Publish. `pnpm pack --dry-run` lists the files first. `pnpm publish` runs the tests, the type check and the build before the upload.

   ```bash
   cd packages/hono-inertia
   pnpm pack --dry-run
   pnpm publish
   ```

   Use pnpm, not npm. Only pnpm replaces the `catalog:` versions in `package.json`.

6. Tag the version commit:

   ```bash
   git tag -a v4.1.0 -m "4.1.0"
   git push origin v4.1.0
   ```

7. Create the GitHub release from the changelog section:

   ```bash
   awk '/^## /{on = ($2 == "4.1.0")} on && !/^## /' CHANGELOG.md > /tmp/notes.md
   gh release create v4.1.0 --title v4.1.0 --notes-file /tmp/notes.md
   ```

8. Check `npm view @brachkow/hono-inertia version`. The docs deploy on a push to `main` that touches `docs/`. Otherwise run `gh workflow run docs.yml`.

If a broken version reaches npm, publish a patch release and run `npm deprecate` on the broken one. Don't unpublish.
