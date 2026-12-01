# Meal Planner

## Environment Files

In order to build this application, you will need to create a `.env` file with the following data in it:

```
# Obtain the appropriate information from the Firebase console.
VITE_FIREBASE_API_KEY=your-dev-api-key-here
VITE_FIREBASE_MESSAGING_SENDER_ID=your-dev-sender-id-here
VITE_FIREBASE_APP_ID=your-dev-app-id-here
VITE_FIREBASE_MEASUREMENT_ID=your-measurement-id  # optional — omit to disable Analytics

# Optional. Stable App Check debug token for local development.
# Omit to let the SDK print a new token in the browser console.
# VITE_APPCHECK_DEBUG_TOKEN=your-debug-token
```

## Build and Deploy

This application uses [pnpm](https://pnpm.io/) with [changesets](https://pnpm.io/using-changesets). The general workflow is:

1. Create a branch from the Jira task.
1. `pnpm changeset` - describe in a sentence what you will be doing
1. Test, Code, Commit, Test, Code, Commit, etc.
1. Pull request, move Jira task to in-review
1. When reviewing the PR, be sure to also perform the following:
   1. `pnpm build`
   1. `pnpm test`
   1. `pnpm lint`
1. Merge pull request via BitBucket, moving Jira task to done
1. Repeat

Once enough has been done to justify releasing, then from the fully merged `main` branch:

1. Create a branch. Ex: `git checkout -b release`
1. `pnpm bump`
1. Review and commit using a message such as "release vX.Y.Z"
1. Create a pull request (`gh pr create -t "release vX.Y.Z"`)
1. Note the number, use the PR to double check your changes
1. Merge the pull request (`gh pr merge -r`)
1. Switch back to `main` and make sure local is up to date: `git pull`
1. `git tag -a vX.Y.Z -m "release vX.Y.Z"`
1. `git push --tags`
1. `pnpm release`

## 🛠️ Tooling Notes

### Agent / Cursor

Install the [agent-skills](https://github.com/kensodemann/agent-skills) Cursor plugin at **user** scope (Customize → From GitHub Repository) for shared workflows: GitHub issues (`/create-bug`, `/create-feature`, `/create-task`, `/create-subtasks`), PR review (`/review-pull-request`), and Vitest workflows (`/create-tests`, `/create-tdd-test-plan`, `/create-tdd-tests`).

Project rules in [`.cursor/rules/`](.cursor/rules/) cover meal-planner architecture ([`meal-planner.mdc`](.cursor/rules/meal-planner.mdc)) and the Vitest harness ([`testing.mdc`](.cursor/rules/testing.mdc)); they apply automatically or when editing specs and `PLAN.md`.

### Agent Skills

Agent skills are installed at the project level with the [`skills`](https://skills.sh/) CLI so that every agent working in this repo (Claude Code, Grok Build, etc.) shares the same workflows. The skills currently in use come from [kensodemann/my-skills](https://github.com/kensodemann/my-skills).

#### How it is laid out

- `.agents/skills/<name>/` - the actual skill files (`SKILL.md` plus any references).
- `.claude/skills/<name>`, `.grok/skills/<name>` - symlinks into `.agents/skills/` so each agent finds the skills where it expects them.
- `skills-lock.json` - records the source repo, commit, and content hash for each installed skill.

All of these are committed so that a fresh clone has the skills without any extra steps.

#### Installing more skills

1. Create a branch, as with any other change.
1. Find skills to install:
   - `npx skills find <keyword>` - search the registry (or browse [skills.sh](https://skills.sh/)).
   - `npx skills add <owner>/<repo> --list` - list the skills a repository provides without installing anything.
1. Install them:
   - `npx skills add <owner>/<repo>` - interactive; prompts for which skills and which agents.
   - `npx skills add <owner>/<repo> --skill <name> [<name> ...]` - install only specific skills.
   - `npx skills add <owner>/<repo> --agent claude-code grok` - target specific agents.
   - Do **not** pass `-g`; that installs at the user level instead of into this project.
1. Review the changes (`git status`, `git diff`), including the new entries in `skills-lock.json`.
1. Commit the new `.agents/skills/`, agent symlink directories, and `skills-lock.json` together.

#### Checking for and installing updates

1. Create a branch.
1. `npx skills list` - show the skills installed in this project.
1. `npx skills update -p` - pull the latest version of every project skill from its source repository. To update just one or a few: `npx skills update -p <name> [<name> ...]`.
1. Check what changed:
   - `git diff --stat` - if nothing under `.agents/skills/` or `skills-lock.json` changed, everything was already up to date.
   - `git diff .agents/skills/` - read the actual changes to the skill instructions before accepting them.
1. Commit the updates (e.g. "update agent skills") and open a pull request as usual.

#### Other useful commands

- `npx skills experimental_install` - restore the skills recorded in `skills-lock.json` (useful if the skill directories are deleted or a symlink breaks). Add `--dry-run` to preview.
- `npx skills remove <name>` - uninstall a skill from the project and all agent directories.
- `npx skills --help` - full list of commands and options.

### Components

Vue template files in the `src/components` folder (and sub-folders) are automatically imported.

#### 🚀 Usage

Importing is handled by [unplugin-vue-components](https://github.com/unplugin/unplugin-vue-components). This plugin automatically imports `.vue` files created in the `src/components` directory, and registers them as global components. This means that you can use any component in your application without having to manually import it.

The following example assumes a component located at `src/components/MyComponent.vue`:

```vue
<template>
  <div>
    <MyComponent />
  </div>
</template>

<script lang="ts" setup>
//
</script>
```

When your template is rendered, the component's import will automatically be inlined, which renders to this:

```vue
<template>
  <div>
    <MyComponent />
  </div>
</template>

<script lang="ts" setup>
import MyComponent from '@/components/MyComponent.vue';
</script>
```

#### Notes

- This works for subfolders without a namespace on the component. The subfolders are just organizational within the `src/components` directory.
- I am not using a prefix on the components, but they _do_ all have multi-word names by convention.

### Pages

Vue components created in the `src/pages` folder will automatically be converted to navigatable routes.

#### 🚀 Usage

Full documentation for this feature can be found in the Official [unplugin-vue-router](https://github.com/posva/unplugin-vue-router) repository.

#### Notes

- Subfolders are expressed in the navigation. That is, items under `src/pages/foods` will be under `foods/` in the URL navigation of the app.
- Pages often have single-name files beginning with lower-case letters, breaking from Vue standards and best-practices in general. This is done because they affect the paths in the URL, which are public. While breaking from best-practice, it does not cause problems. These components are never rendered outside of the router.
- The folder structure itself is very similar to how the router works in NextJS, so directory or file names like `[id]` denote a parameter (`id` in this case) that is replaced at run-time and is accessible via the `params` object.

### Plugins

Plugins are a way to extend the functionality of your Vue application. Use the `src/plugins` folder for registering plugins that you want to use globally.

### Layouts

Layouts are reusable components that wrap around pages. They are used to provide a consistent look and feel across multiple pages. For the base layouts used in this project, see `src/layouts`.

#### 🚀 Usage

Full documentation for this feature can be found in the Official [vite-plugin-vue-layouts-next](https://github.com/loicduong/vite-plugin-vue-layouts-next) repository.

#### Notes

- The `default` layout is used by most screens and it wraps the pages in a menu structure.
  - The `DefaultMobileLayout` is used for viewport sizes consistent with tablets or smaller. It uses a mobile friendly "hamburger" menu.
  - The `DefaultDesktopLayout` is used for larger viewports. It uses a hover expanding side menu.
- The `standalone` layout is used for pages such as the login page that are not wrapped by a menu.

### Changesets

The `.changeset/` folder was automatically generated by `@changesets/cli`, a build tool that works with multi-package repos, or single-package repos to help you version and publish the code.

#### 🚀 Usage

Full documentation for changesets exists [in its repository](https://github.com/changesets/changesets).

A quick list of common questions to get started engaging with this project [also exists](https://github.com/changesets/changesets/blob/main/docs/common-questions.md).

#### Notes

- See the [build notes](#build-and-deploy) for details on how this tool is used within this project.

## Authentication

If using the emulator, log in using the configured test user credentials (for example, `test.user@example.com` / `password123`). Refer to your emulator seed configuration for the actual values.

## ❗️ Important Links

- 📄 [Vuetify Docs](https://vuetifyjs.com/)
- 🚨 [Vuetify Issues](https://issues.vuetifyjs.com/)
- 💬 [Vuetify Discord](https://community.vuetifyjs.com)
  🔥 [Firebase Console](https://console.firebase.google.com/project/kws-meal-planner/overview)
  📑 [Firebase Docs](https://firebase.google.com/docs)
