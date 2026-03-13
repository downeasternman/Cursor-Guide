## 1. Getting Started

This section walks through installing Cursor, configuring models, and setting up your first project so you can start using AI help immediately.

### Installation and initial setup

- **Download and install Cursor**
  - Go to `https://www.cursor.com` and download the installer for your OS.
  - Run the installer and launch Cursor.

- **Sign in and basic preferences**
  - Sign in with GitHub, Google, or email.
  - Open the settings panel (`Ctrl+,`) to configure basics:
    - **Theme** (light/dark/high contrast)
    - **Font size** and **tab size**
    - **Format on save** (recommended: on)

- **Open or create a project**
  - **Existing project**: `File → Open Folder…`, choose your repo root.
  - **New project**: create an empty folder, open it in Cursor, then initialize git and your language tooling as usual.

**Example: creating a simple Node project**

```bash
mkdir my-cursor-demo
cd my-cursor-demo
git init
npm init -y
code .   # or open the folder via Cursor's UI
```

Create `index.js`:

```javascript
function add(a, b) {
  return a + b;
}

console.log(add(2, 3));
```

Save the file and run it in your usual terminal. Now you have a minimal project for Cursor to understand and assist with.

### Configuring your AI model

Cursor supports multiple models (e.g., Claude, GPT-4, others). Exact options depend on your account and current product capabilities, but the workflow is similar.

- **Open model settings**
  - Press `Ctrl+,` to open Settings.
  - Search for **“model”** or look for **AI / Provider** sections.

- **Choose default model**
  - Set a **default model** for:
    - **Autocomplete**
    - **Chat / inline edits**
    - **Agent / Composer**

- **Per-feature overrides (where available)**
  - Some setups let you use a faster/cheaper model for autocomplete, and a stronger model for heavy refactors.
  - Example strategy:
    - **Autocomplete**: fast model for low-latency suggestions.
    - **Chat & inline edits**: higher-quality model (e.g., GPT-4 / Claude Opus) for reasoning and refactors.

> **Gotcha:** Stronger models are slower and may cost more (if you’re on a pay-per-usage plan). Use them for complex work (architecture changes, debugging) and lighter models for routine code edits.

### Setting up your first workspace layout

Cursor is a VS Code–style editor with some AI panels added. A good default layout:

- **Left**: Explorer and Source Control panels
- **Center**: Editor tabs
- **Right**: Chat panel (toggle with `Ctrl+L`)
- **Bottom**: Terminal and Problems panel

**How to set this up**

1. Open your project folder.
2. Press `Ctrl+L` to open the chat panel and dock it on the right side.
3. Open the terminal: `Ctrl+` (backtick) or via `View → Terminal`.
4. Open the Source Control view if you use git: `Ctrl+Shift+G`.

Now you can:

- Edit code in the center.
- Talk to AI about your code on the right.
- Run tests and commands at the bottom.

---

## 2. Core AI Features

This section focuses on the day-to-day tools you’ll use: autocomplete, inline edits, chat, agent mode, and `@` context.

### Tab autocomplete: how to use it effectively

Cursor’s autocomplete predicts code as you type and lets you accept suggestions with `Tab`.

**How to use it**

- Start typing as usual. Cursor will show a **ghosted suggestion**.
- Press `Tab` to accept the full suggestion, or keep typing to refine it.
- Use `Esc` to dismiss an unwanted suggestion.

**Example**

Type in a new file `mathUtils.ts`:

```typescript
export function sum(numbers: number[]): number {
  // type "let total = 0;" and Cursor may suggest the rest
}
```

After you type `let total = 0;`, Cursor might suggest:

```typescript
let total = 0;
for (const n of numbers) {
  total += n;
}
return total;
```

Press `Tab` to accept.

**Tips**

- **Guide autocomplete with clear names.**
  - Prefer `calculateInvoiceTotal` over `fn1`.
- **Leverage patterns.**
  - If you implement one helper function cleanly, Cursor will mirror that style in others.

> **Gotcha:** Autocomplete has *no guarantee* of correctness. Always skim suggestions for subtle bugs (off-by-one loops, wrong units, missing null checks) before accepting.

### Inline edits with `Ctrl+K`: when and how

Inline edits let you select a region of code, press `Ctrl+K`, and describe the change you want. Cursor then proposes a patch right in the editor.

**When to use inline edits vs. chat**

- Use **inline edits** when:
  - The change is **local** to a file or function.
  - You know *where* the change should happen.
  - You want a **concise before/after diff** in place.
- Use **chat** when:
  - You’re not sure where the issue is.
  - You need a **higher-level explanation** or design.

**Example: refactor a function**

1. Select this function:

```python
def get_user_full_name(user):
    return user["first_name"] + " " + user["last_name"]
```

2. Press `Ctrl+K`.
3. Prompt: “Change this to handle missing `first_name` or `last_name` gracefully by returning `None`.”

Cursor will show a proposed replacement. You can accept or tweak it manually.

> **Gotcha:** Inline edits operate **only on the selected code** (or a nearby range). If your change requires updating multiple call sites or related files, prefer Agent mode or a chat-driven multi-file refactor.

### The chat panel (`Ctrl+L`): asking questions about your codebase

The chat panel is where you:

- Ask questions about **existing code**.
- Request **examples** or **explanations**.
- Draft plans before larger refactors.

**How to ask a useful question**

- Reference code explicitly:
  - “Explain how `AuthService` works in `auth/AuthService.ts`.”
  - “Why might this test in `UserRepository.test.ts` be flaky?”
- Use `@codebase` or `@file` (explained later) to anchor context.

**Example: debugging**

In the chat panel (`Ctrl+L`), ask:

> “`@file:src/services/AuthService.ts`  
> Login is randomly failing with a 401. Can you identify non-deterministic behavior or race conditions in the login flow?”

Cursor will read the file, reason about it, and often point to obvious problems (e.g., shared mutable state, non-awaited promises).

### Composer / Agent mode: autonomous multi-file changes

Composer (often just called **Agent mode**) lets Cursor plan and apply changes across multiple files automatically.

Typical uses:

- Large **refactors** (rename a core API, restructure modules).
- **Feature scaffolding** across multiple files.
- **Bulk edits** (logging, metrics, error handling, deprecations).

**How to use Agent mode**

1. Open chat (`Ctrl+L`).
2. Describe the task clearly.
3. Turn on Agent / Composer (depending on UI, often a toggle or specific button).
4. Let Cursor:
   - Analyze your codebase.
   - Propose a multi-step plan.
   - Edit multiple files.
5. Review the diffs before committing.

**Example: adding logging**

Prompt:

> “Add structured logging to the Node backend using our existing `logger` utility.  
> - For each controller in `src/controllers`, log incoming requests (path, user id if available).  
> - Don’t log passwords or secrets.  
> - Keep log messages short and consistent.”

Cursor will search controllers, add logging calls, and show a set of diffs for you to review.

> **Gotcha:** Agent mode can touch many files quickly. Always inspect git diffs and run tests before pushing. Do **not** assume it understood every edge case or existing convention.

### `@` symbols for context: `@file`, `@codebase`, `@docs`, `@web`, `@git`

`@` references tell Cursor **what to look at** when answering your prompt.

- **`@file`**: scope to a specific open file or named file.
  - Example: `@file:src/api/users.ts`
- **`@codebase`**: allow reading the project more broadly.
  - Example: “`@codebase` Where is the main HTTP server initialized?”
- **`@docs`**: reference ingested documentation (framework, internal docs, etc.).
  - Example: “`@docs` Show how our internal pagination helper is supposed to be used.”
- **`@web`**: allow Cursor to fetch and read live web pages.
  - Example: “`@web` Read the latest React Router docs to help me migrate from v5 to v6.”
- **`@git`**: reference git history, diffs, and branches.
  - Example: “`@git` Summarize the changes between `main` and this branch in plain language.”

**Pattern: combine `@` with a specific task**

> “`@file:src/routes/user.ts`  
> Convert this Express route to async/await style and ensure errors propagate to our global error handler.”

---

## 3. Prompt Engineering Inside Cursor

Prompting inside an editor is different from generic chat: Cursor already sees your code. You mainly need to clarify **intent**, **constraints**, and **scope**.

### How to write effective prompts for code generation

Good prompts:

- Specify the **goal**.
- Specify the **scope** (file, module, feature).
- Specify **constraints** (style, patterns, performance).

**Weak prompt**

> “Write an API.”

**Stronger prompt**

> “In `src/routes/users.ts`, add an Express route `POST /users/:id/tags` that:  
> - Expects a JSON body `{ tags: string[] }`.  
> - Validates that tags are non-empty strings.  
> - Calls `UserService.updateTags(userId, tags)`.  
> - Returns 400 on validation error, otherwise 200 with updated user JSON.  
> Use the same error-handling pattern as the existing `PUT /users/:id` route in this file.”

### Being specific about constraints

You can and should constrain:

- **Language/version**: “Use TypeScript 5, no decorators.”
- **Libraries**: “Use React Query, not SWR.”
- **Style**: “Functional React components, no classes.”
- **Performance**: “Avoid O(n²) loops; use a map instead.”

**Example**

> “`@file:src/components/UserList.tsx`  
> Implement the `loadUsers` function using React Query.  
> - Use `useQuery`.  
> - Fetch from `/api/users`.  
> - Handle loading/error states using the same pattern as `PostList.tsx`.  
> - Do **not** introduce any new dependencies.”

### Telling the AI what NOT to do

Negative instructions reduce unwanted behavior.

Common patterns:

- “Do **not** change any exports.”
- “Don’t rename existing public APIs.”
- “Do not modify tests in this file.”
- “Don’t introduce new third-party libraries.”

**Example**

> “Improve the error handling in `src/services/payment.ts`.  
> - Add more descriptive error messages and wrap low-level errors.  
> - Log failures using our existing `logger`.  
> - **Do not** change any function signatures or exports.  
> - **Do not** modify callers; all changes must be internal to this file.”

> **Gotcha:** If you forget to specify what not to touch, the AI may “helpfully” refactor related code. Add guardrails explicitly when working near fragile or public interfaces.

### Iterating on AI output instead of starting over

Treat AI like a junior dev: **review, then iterate**.

**Pattern**

1. Ask for an implementation.
2. Skim and accept with local edits.
3. Follow up with **targeted prompts**:
   - “Now add input validation.”
   - “Optimize this for large lists.”
   - “Simplify the error messages.”

**Example sequence**

1. Initial prompt:

   > “`@file:src/utils/report.ts`  
   > Implement `generateMonthlyReport` based on the existing `generateDailyReport` function.”

2. After review, follow-up:

   > “This implementation is good, but we need:  
   > - To cache results for 10 minutes using the existing `cache` helper.  
   > - To include a `totalUsers` field similar to the daily report.  
   > Update only `generateMonthlyReport`.”

This approach keeps the AI grounded in the current implementation and avoids constant rewrites.

---

## 4. Context Management

To get good answers, Cursor needs the **right** context. This section covers how indexing works and how you can steer it.

### How Cursor indexes your codebase

When you open a folder, Cursor:

- Scans the project structure.
- Indexes source files for quick semantic search.
- Uses `.cursorignore` to skip irrelevant paths (see next subsection).

Cursor then uses this index to:

- Answer `@codebase` questions.
- Find related files for refactors.
- Provide more relevant autocomplete.

> **Gotcha:** If you just pulled a huge change or generated a lot of files, it may take a moment for indexing to catch up. If Cursor seems “unaware” of new code, wait a bit or reopen the workspace.

### `.cursorignore`: keeping irrelevant files out of context

`.cursorignore` works like `.gitignore`: it tells Cursor which files/folders **not** to index or include in context.

Common entries:

```bash
node_modules
dist
build
.next
.turbo
*.log
coverage
```

**How to add `.cursorignore`**

1. Create a file named `.cursorignore` in your project root.
2. Add ignore patterns similar to `.gitignore`.
3. Save; Cursor will re-index excluding those paths.

This improves both **performance** and **relevance** of AI answers.

### Pinning files and symbols to keep context focused

Cursor typically lets you **pin** files, tabs, or code snippets so they stay top-of-mind for the AI.

Use pins for:

- Core abstractions (e.g., `AuthService`, `DatabaseClient`).
- Critical interfaces and types.
- Key config files.

**Example workflow**

1. Open `AuthService.ts` and your current feature file.
2. Pin both (check your UI for a pin icon or context menu action).
3. In chat, ask:

   > “Using the pinned `AuthService`, add a `refreshToken` method and wire it into the pinned `LoginPage.tsx`. Don’t modify any other components.”

The AI will prioritize pinned context when planning changes.

### Cursor Rules (`.cursorrules`): standing instructions for your project

Cursor Rules (or similar configuration files, depending on current product version) store **project-wide guidance** for the AI.

Typical contents:

- Language and framework versions.
- Architectural constraints.
- Naming conventions.
- Security/privacy policies.

**Example `.cursorrules` (conceptual)**

```markdown
## Languages and frameworks
- Backend: Node 20, TypeScript 5, Express.
- Frontend: React 18 with React Router 6.

## Conventions
- Prefer functional React components.
- Use `async/await`, no `.then` chains.
- Use `zod` for schema validation.

## Constraints
- Do not introduce new third-party libraries without explicit instructions.
- Never log secrets, passwords, or tokens.
```

Once present, Cursor will treat these rules as **standing instructions**, so you don’t need to repeat them in every prompt.

> **Gotcha:** Rules are guidance, not a hard contract. For especially sensitive or unusual constraints, still restate them in important prompts (“Do **not** log any PII in this change.”).

---

## 5. Workflow Patterns

This section covers practical patterns for using Cursor in real development workflows.

### Review-and-accept vs. full autopilot modes

There are two extremes:

- **Review-and-accept**: You treat AI as a helper, but **you** approve every change.
- **Full autopilot**: Agent mode makes sweeping changes that you only lightly skim.

For most teams and production code:

- Prefer **review-and-accept** by default.
- Reserve **full autopilot** for:
  - Experimental branches.
  - Non-critical code.
  - Simple, repetitive transformations.

**Example review flow**

1. Use inline edits (`Ctrl+K`) or Agent mode to generate changes.
2. Inspect each hunk in the diff view.
3. Run tests.
4. Stage and commit changes manually.

> **Gotcha:** Never allow AI changes to auto-merge into `main` or production branches without human review, especially in regulated or safety-critical environments.

### Using git diffs to audit AI changes

Git is your safety net.

**Basic audit flow**

1. After AI changes, open the Source Control view (`Ctrl+Shift+G`).
2. Click on each changed file to see **before/after** diffs.
3. Look for:
   - Unintended renames or deletions.
   - Logic changes in unrelated areas.
   - New dependencies or APIs.

**Terminal example**

```bash
git diff
```

Scan for anything unexpected before staging:

```bash
git add .
git commit -m "Refactor user routes with Cursor"
```

### When to use Agent mode vs. inline edits vs. chat

**Use inline edits (`Ctrl+K`) when:**

- A change is **local** to a function or file.
- You have a **clear selection** to transform.
- Example: “Make this function pure and return a new array instead of mutating in place.”

**Use chat (`Ctrl+L`) when:**

- You’re exploring or debugging.
- You need **design help** or explanations.
- Example: “Explain the flow of a request from `server.ts` to `UserController`.”

**Use Agent mode when:**

- A change spans **multiple files** or layers.
- You want AI to search and update related code.
- Example: “Rename the `UserSession` concept to `AccountSession` across the backend and update all references.”

### Combining Cursor with terminal commands

Cursor doesn’t replace your terminal–they work together.

Common pattern:

1. Use AI to **implement** or **refactor**.
2. Use the terminal to:
   - Run tests (`npm test`, `pytest`, `go test`, etc.).
   - Run formatters or linters.
   - Build and run the app.

**Example workflow**

1. Ask Cursor (chat):  
   > “Update the `UserService` to cache user profiles for 5 minutes, using our existing Redis client.”
2. After accepting changes, run:

```bash
npm test -- user-service
```

3. If tests fail, paste the error into chat and ask:
   > “Here’s the failing test output. What’s likely wrong with the new caching logic?”

---

## 6. Advanced Topics

These features are for teams that want deeper integration and scale.

### MCP (Model Context Protocol) server integrations

MCP (Model Context Protocol) lets Cursor connect to external tools and data sources (e.g., databases, APIs, internal services) as **first-class context providers**.

Potential uses:

- Query a database directly from Cursor for debugging.
- Fetch internal API schemas.
- Integrate with issue trackers or runbooks.

**Conceptual example**

You might configure an MCP server that exposes a `getUserById` tool. In chat, you could then say:

> “Use the MCP `getUserById` tool to inspect user 123’s data, then explain why their last login failed according to our logs.”

The details depend on your MCP setup, but Cursor can orchestrate calls and incorporate results into its reasoning.

### Custom docs ingestion for unknown libraries

If Cursor doesn’t “know” a library well (internal SDKs, private APIs), you can often:

- Add documentation files under a `docs/` folder.
- Or use any built-in doc ingestion features (varies by version).

**Example**

1. Create `docs/internal-payments.md` with usage examples, edge cases, and API contracts.
2. In chat, ask:

   > “`@docs` Using our internal payments library, implement a function `chargeCustomer` that respects the idempotency rules described in the docs.”

Cursor will treat your docs as ground truth for that library.

### Multi-cursor + AI: editing patterns at scale

Multi-cursor editing (standard VS Code feature) combines well with Cursor for repetitive patterns.

**Example: adding types to many functions**

Suppose you have many JS functions like:

```javascript
function getUser(id) {
  // ...
}
```

You want to convert them to TypeScript with `id: string`.

1. Use search (`Ctrl+Shift+F`) for `function getUser(id)`.
2. Place multiple cursors at the parameter lists.
3. Type `id: string` once; all cursors update.
4. Use inline edits (`Ctrl+K`) on each function body to:
   > “Add explicit return type annotations based on the implementation.”

This lets you combine human pattern recognition with AI’s refactoring ability.

### Working with large files and chunking strategies

Large files can exceed what the model can see in one go. Use **chunking**:

- Operate on **one section at a time**.
- Provide **local context** in prompts.
- Avoid “change this whole 3000-line file” requests.

**Example strategy**

1. Focus on a single class or function.
2. Select it, press `Ctrl+K`, and request the change.
3. Move to the next section and repeat.

> **Gotcha:** If you ask Cursor to reason about a huge file all at once, it may only “see” part of it, leading to inconsistent or incomplete changes. Chunk your work and be explicit about which part you’re editing.

---

## 7. Tips and Gotchas

### Common failure modes and how to recover

- **Hallucinated APIs or types**
  - Symptom: AI calls functions or uses types that don’t exist.
  - Fix: Ask it to base changes **only on existing code**:
    > “Redo this using only functions and types that already exist in this repo. Don’t invent new ones.”

- **Over-eager refactors**
  - Symptom: AI renames or restructures more than you expected.
  - Fix: Use `git diff` to see the full blast radius. Revert unwanted changes or reset the branch.

- **Silent logic changes**
  - Symptom: Existing tests or behavior subtly break.
  - Fix: Keep good test coverage, run tests often, and review edits line by line in critical areas.

### When to distrust the AI and verify manually

Be extra skeptical when:

- Doing **security-sensitive** work (auth, crypto, payments).
- Handling **compliance** or legal logic (taxes, GDPR, HIPAA).
- Working on **performance-critical** hot paths.

In these areas:

- Treat AI output as **suggestions**, not final code.
- Manually review algorithms, boundary conditions, and error handling.
- Consider pair-review with a human teammate.

### Context window limits and what happens when you hit them

Models have a finite **context window**: a maximum number of tokens (roughly words/characters) they can consider at once.

What this means in practice:

- Cursor chooses a subset of:
  - Your prompt.
  - Relevant files.
  - Rules and docs.
- If the prompt is too large:
  - Some files or portions may be dropped.
  - The model may “forget” earlier parts of a long conversation.

**Mitigation strategies**

- Be concise in prompts; remove unrelated details.
- Use `@file` and pins to limit scope.
- Split large tasks into smaller steps.

> **Gotcha:** If the AI starts contradicting earlier instructions or seems to “forget” something you said, you may have hit the context limit. Restate the key constraints in a fresh prompt with a smaller scope.

### Privacy considerations for sensitive codebases

Before using Cursor on sensitive code:

- Understand your organization’s policies about:
  - Source code leaving the network.
  - Use of third-party AI providers.
  - Data retention and training.
- Check Cursor’s documentation and settings for:
  - Where data is processed.
  - Whether prompts/code are stored or used for training.
  - Any available **“no-training”** or **on-prem** options, if applicable.

**Practical precautions**

- Avoid pasting **secrets** (API keys, passwords, private tokens) into prompts.
- Ensure `.gitignore` and `.cursorignore` exclude:
  - `.env` files.
  - Secret config files.
  - Large production data dumps.

**Example**

Add to `.cursorignore`:

```bash
.env
.env.*
secrets/
*.pem
```

This reduces the risk of sensitive data being accidentally swept into AI context.

---

Cursor is most effective when you:

- Keep prompts **specific and scoped**.
- Use `@` references and pins to guide context.
- Review changes via **git diffs** and tests.
- Establish **project rules** so the AI understands your conventions.

Use it as a fast, capable assistant—not an infallible authority—and you’ll get the most value with the least risk.

