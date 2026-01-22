# Developer Self-Sufficiency Plan

## Phase 1: The "Discovery" Engine

**Objective:** Learn where the "Source of Truth" lives so you never have to wait for an answer.

- **The Go Philosophy:** Read the "Go Resources" section of the README. Don't just learn syntax; internalize the why behind "The Zen of Go" and "Effective Go." This allows you to predict how the codebase should look before you write a line.
- **The Command Line as a Teacher:** Explore graxctl. Run `go run ./cmd/graxctl` without arguments to see the help menu. Your goal is to use this tool to query Salesforce independently without asking for a UI walkthrough.
- **Environment Parity:** Follow the "Local Setup" guide. If you hit a snag, look at the `.env.sample` and the `Makefile`/GitHub Actions workflows. The CI/CD configuration is the ultimate documentation for how the app is built.

## Phase 2: Mastering the "Small Bite" Workflow

**Objective:** Transition from writing code to managing the lifecycle of a change.

- **PR Anatomy:** Study the **Go Contribution Guidelines**. Your task is to find three closed PRs in the grax repo and identify:
  - Why they were "Squash Merged."
  - How the developer responded to "nit:" comments vs. architectural feedback.
- **The "Bias for Fixing Code":** When you receive a review comment you don't understand, follow the README protocol: Bias toward fixing the code so it's self-documenting. If a reviewer is confused, the code is the problem, not the reviewer.
- **Linting as a Mentor:** Set up `golangci-lint` in VS Code. Treat linting errors as a real-time coach. If the linter flags something, research the specific rule on the **golangci-lint docs** to understand the underlying best practice.

## Phase 3: Architectural Independence

**Objective:** Navigate complex systems (Database, API, and Errors) without supervision.

- **Traceability & Error Handling:** Locate the `errutil` package. Practice converting a "naked error" to an annotated one. Understand that in this team, logging is for final handling, not for every error.
- **The API Contract:** Use Scalar to explore the API. Before changing a backend route, regenerate the API bits using `go run ./cmd/genspec -update-test`. This teaches you how the frontend and backend are tethered together via code generation.
- **Testing as Documentation:** To understand how a feature works (e.g., Table Storage), don't read the implementation first—read the `_test` packages. Follow the "Testing Pyramid" rule: if you want to know how a specific backup works, run `go test ./backup/auto`.

## The "Self-Service" Checklist

Before asking a teammate a question, a mid-level developer should be able to check these boxes:

1. Did I check `graxctl`? (Can this be done via the CLI?)
2. Did I check the `_test` files? (How is this feature intended to be used?)
3. Did I check the Scalar docs? (What is the API contract?)
4. Is my change a "Small Bite"? (Am I making this too complex for review?)

## How to Manage Your Own Growth

- **Identify Patterns:** If you see a code pattern you don't recognize, search the repo for other instances of that package (e.g., `hashutil`).
- **Read the PR Template:** Every time you open a PR, use the template as a self-audit. If you can't fill out the "Why" section clearly, you haven't finished the discovery phase yet.
- **Feature Flags:** When in doubt about a deployment, find the "Feature Flag" implementation in the code. Learn how to wrap your changes so they are "dark" until ready.