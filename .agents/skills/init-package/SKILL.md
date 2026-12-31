---
name: init-package
description: Initialize a new package under `packages/{name}` using the repository's package templates.
---

# Initialize new package

Use this skill when initializing a package in this repository.

1. Read the package name from the prompt.

2. Create the package directory at `./packages/{name}`, where `{name}` is the package name from the prompt.

3. Initialize the PNPM package:
   - Copy `./.package-init/package.template.json` to the new package as `package.json`.
   - Set the package name to `@libj/{name}`.
   - Ask the user for a description and keywords.
   - Mind a `version` script for changelog generation, using the package-specific scope `@libj/{name}`:
   - Initialize the package with PNPM.

4. Initialize TypeScript:
   - Install `typescript` as a dev dependency.
   - Copy `./.package-init/tsconfig.template.json` to the package as `tsconfig.json`.

5. Initialize `index.ts`:
   - Create `src/index.ts` in the package.
   - Add dummy code using `console.log("{name} package code here ...")`, where `{name}` is the package name.

6. Initialize the README:
   - Create `README.md` in the package with the dummy content `Stay tuned for {name} package`.
   - Set the `homepage` field in `package.json` to a URL pointing to this package's README in the Git repository.
