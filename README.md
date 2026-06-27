# Angular v22 + TypeScript — Project Guide

> A comprehensive guide to scaffolding, configuring, and running modern Angular v22 applications with TypeScript.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installing Node.js](#installing-nodejs)
  - [macOS & Linux — NVM](#macos--linux--nvm)
  - [Windows — NVM for Windows](#windows--nvm-for-windows)
  - [Direct Installer Method](#direct-installer-method)
  - [Verify Installation](#verify-installation)
- [Quick Initialization](#quick-initialization)
- [Step-by-Step CLI Setup](#step-by-step-cli-setup)
  - [1. Verify Prerequisites](#1-verify-prerequisites)
  - [2. Install Angular CLI](#2-install-angular-cli)
  - [3. Scaffold the New Project](#3-scaffold-the-new-project)
  - [4. Serve the Application](#4-serve-the-application)
- [New Default Behaviors in Angular v22](#new-default-behaviors-in-angular-v22)
  - [OnPush by Default](#onpush-by-default)
  - [Stable Signal Forms](#stable-signal-forms)
  - [Route Parameter Inheritance](#route-parameter-inheritance)
- [TypeScript Configuration](#typescript-configuration)
- [Project Structure](#project-structure)
- [Useful Commands](#useful-commands)
- [Uninstalling Node.js and Angular](#uninstalling-nodejs-and-angular)
  - [Step 1: Remove Angular CLI](#step-1-remove-angular-cli)
  - [Step 2: Uninstall Node.js](#step-2-uninstall-nodejs)
  - [Step 3: Verify Removal](#step-3-verify-removal)
- [Resources](#resources)

---

## Prerequisites

Before getting started, make sure your environment meets the following requirements:

| Tool | Minimum Version | Recommended |
|------|----------------|-------------|
| **Node.js** | `v20.19.0` | Latest LTS |
| **npm** | `v10+` | Latest |
| **TypeScript** | `v5.4+` | Bundled with CLI |
| **Angular CLI** | `v22+` | Latest |

---

## Installing Node.js

Angular v22 requires **Node.js v20.19.0 or newer**. The most efficient and recommended approach is to use a **Node version manager**, which lets you install, upgrade, and switch between Node versions without permission issues.

> **Why a version manager?** Direct installers overwrite your existing Node.js version and often require elevated privileges. Version managers keep multiple versions side-by-side and let you switch instantly.

### macOS & Linux — NVM

[NVM (Node Version Manager)](https://github.com/nvm-sh/nvm) is the go-to solution on Unix-based systems.

**Step 1 — Run the NVM installer script:**

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.5/install.sh | bash
```

**Step 2 — Restart your terminal** (or source your shell profile):

```bash
# For bash
source ~/.bashrc

# For zsh
source ~/.zshrc
```

**Step 3 — Install Node.js:**

```bash
# Latest release (bleeding edge)
nvm install node

# OR latest LTS (recommended for production)
nvm install --lts
```

**Step 4 — Set a default version for new terminal sessions:**

```bash
nvm alias default node
```

---

### Windows — NVM for Windows

On Windows, use [nvm-windows](https://github.com/coreybutler/nvm-windows) — a separate project maintained by the community.

1. Download and run **`nvm-setup.exe`** from the [official nvm-windows releases page](https://github.com/coreybutler/nvm-windows/releases).
2. Open **PowerShell** or **Command Prompt** as Administrator.
3. Install the latest Node.js version:

```powershell
nvm install latest
```

4. Activate the installed version (replace `<version_number>` with the version printed by the install command):

```powershell
nvm use <version_number>
```

> **Note:** On Windows, always run PowerShell or Command Prompt as **Administrator** when using `nvm use`, as it creates a symlink that requires elevated permissions.

---

### Direct Installer Method

If you prefer not to use a version manager, you can install Node.js directly:

1. Go to the official **[Node.js Download Page](https://nodejs.org/en/download)**.
2. Select your operating system: **Windows**, **macOS**, or **Linux**.
3. Choose your release type:

| Release | Best For |
|---------|----------|
| **LTS** (Long-Term Support) | Production projects, teams, stability |
| **Current** | Newest features, experimentation |

4. Run the downloaded installer and follow the setup wizard.

---

### Verify Installation

After installing via either method, **restart your terminal** and confirm everything is working:

```bash
node -v
# Expected: v20.19.0 or newer (e.g., v22.x.x)

npm -v
# Expected: v10.0.0 or newer
```

Both commands should print a version number without errors. If they do, you're ready to install the Angular CLI.

---

## Quick Initialization

Bootstrap a brand new Angular v22 workspace instantly — **no global install required** — using your preferred package manager:

```bash
# Using npm
npm init @angular@latest my-angular22-app

# Using yarn
yarn create @angular my-angular22-app

# Using pnpm
pnpm create @angular my-angular22-app
```

This single command handles everything: workspace creation, dependency installation, and initial configuration.

---

## Step-by-Step CLI Setup

For full control over the Angular CLI going forward, follow the steps below.

### 1. Verify Prerequisites

Ensure Node.js is installed and meets the minimum version requirement:

```bash
node -v
# Expected: v20.19.0 or newer

npm -v
# Expected: v10.0.0 or newer
```

### 2. Install Angular CLI

Install the latest Angular CLI globally on your system:

```bash
npm install -g @angular/cli
```

Confirm the installation was successful:

```bash
ng version
```

### 3. Scaffold the New Project

Run the `ng new` command followed by your desired project name:

```bash
ng new my-angular22-app
```

The interactive prompt will ask you to choose:

- **Stylesheet format** — `CSS`, `SCSS`, `Sass`, or `Less`
- **Server-Side Rendering (SSR)** — enable prerendering for improved SEO and performance

### 4. Serve the Application

Navigate into your project directory and start the local development server:

```bash
cd my-angular22-app
npm start
```

Open your browser and go to:

```
http://localhost:4200
```

Your Angular v22 application is now live and hot-reloading on every file change.

---

## New Default Behaviors in Angular v22

Angular v22 introduces several key behavioral changes designed for modern reactivity and performance. Be aware of these when starting a new project.

### OnPush by Default

Components generated with the CLI now default to the high-performance **OnPush** change detection strategy.

```typescript
@Component({
  selector: 'app-example',
  changeDetection: ChangeDetectionStrategy.OnPush, // new default
  template: `...`,
})
export class ExampleComponent {}
```

This reduces unnecessary re-renders and significantly improves performance in large applications.

### Stable Signal Forms

**Signal Forms** are fully stabilized in v22 and ready for production use. They provide fine-grained reactivity without the overhead of traditional reactive forms:

```typescript
import { signal } from '@angular/core';

export class LoginComponent {
  email = signal('');
  password = signal('');

  onSubmit() {
    console.log(this.email(), this.password());
  }
}
```

### Route Parameter Inheritance

The Angular Router now **automatically inherits parameters from all parent routes** by default, simplifying deeply nested route configurations:

```typescript
// No additional configuration needed —
// child routes automatically see parent route params
const routes: Routes = [
  {
    path: 'users/:userId',
    children: [
      { path: 'posts/:postId', component: PostDetailComponent }
      // PostDetailComponent can now access both :userId and :postId
    ]
  }
];
```

---

## TypeScript Configuration

Angular v22 ships with a pre-configured `tsconfig.json`. Key compiler options to be aware of:

```jsonc
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "lib": ["ES2022", "dom"],
    "strict": true,           // enforces strict type-checking
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "moduleResolution": "bundler",
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

> **Tip:** Keep `strict: true` enabled. Angular's new signal-based APIs are designed with strict TypeScript in mind and will give you much better type inference when strict mode is on.

---

## Project Structure

A freshly scaffolded Angular v22 project follows this structure:

```
my-angular22-app/
├── src/
│   ├── app/
│   │   ├── app.component.ts       # Root component
│   │   ├── app.component.html
│   │   ├── app.component.scss
│   │   ├── app.config.ts          # Application configuration
│   │   └── app.routes.ts          # Route definitions
│   ├── assets/
│   ├── index.html
│   ├── main.ts                    # Application bootstrap
│   └── styles.scss                # Global styles
├── public/
├── angular.json                   # CLI workspace config
├── tsconfig.json                  # TypeScript base config
├── tsconfig.app.json              # App-specific TS config
└── package.json
```

---

## Useful Commands

| Command | Description |
|---------|-------------|
| `npm start` | Start the dev server at `localhost:4200` |
| `npm run build` | Build for production |
| `npm test` | Run unit tests via Karma |
| `ng generate component <name>` | Scaffold a new component |
| `ng generate service <name>` | Scaffold a new service |
| `ng generate guard <name>` | Scaffold a route guard |
| `ng lint` | Lint the project |
| `ng update` | Update Angular and dependencies |

---

## Uninstalling Node.js and Angular

To completely remove Node.js and Angular from your system, uninstall the Angular CLI **before** removing Node.js — npm must still be available to execute the removal commands.

### Step 1: Remove Angular CLI

```bash
npm uninstall -g @angular/cli   # removes the current global package
npm uninstall -g angular-cli    # removes legacy versions if present
npm cache clean --force         # clears cached files
```

### Step 2: Uninstall Node.js

Choose the instructions that match your operating system.

#### Windows

1. Open **Settings → Apps → Installed Apps**.
2. Search for **Node.js** and click **Uninstall**.
3. Delete the following residual folders to prevent version conflicts:
   - `C:\Program Files\nodejs`
   - `C:\Users\<Your-Username>\AppData\Roaming\npm`
   - `C:\Users\<Your-Username>\AppData\Roaming\npm-cache`

#### macOS

**If you used Homebrew:**

```bash
brew uninstall node
```

**If you used the official installer**, remove the directories manually:

```bash
sudo rm -rf /usr/local/bin/node
sudo rm -rf /usr/local/lib/node_modules
sudo rm -rf /usr/local/include/node
```

#### Linux (Ubuntu / Debian)

```bash
sudo apt-get remove nodejs
sudo apt-get remove npm
sudo apt-get autoremove
```

### Step 3: Verify Removal

Restart your terminal and confirm both tools are gone:

```bash
node -v   # expected: "command not found"
ng version  # expected: "command not found"
```

> **Tip:** If you plan to reinstall Node.js, consider using a version manager like [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux) or [nvm-windows](https://github.com/coreybutler/nvm-windows) (Windows) to avoid permission issues and make future version switches easier. See [Installing Node.js](#installing-nodejs) above.

---

## Resources

- [Angular Official Docs](https://angular.dev)
- [Angular CLI Reference](https://angular.dev/tools/cli)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Angular Signals Guide](https://angular.dev/guide/signals)
- [Angular v22 Release Notes](https://github.com/angular/angular/blob/main/CHANGELOG.md)

---

<div align="center">
  Built with Angular v22 + TypeScript
</div>
