---
name: ship-real-software
description: Build or complete software as a real, polished, usable product instead of a stub or demo — definition of done in product terms, wired-through settings, manual-user onboarding, honest status ledger, live verification, and separate approval gates for public or irreversible steps. Use whenever building an app or utility, finishing a project left midway, publishing software, delegating build work to another agent, or when an agent keeps producing demos, placeholders, or screenshot-good first passes instead of working products.
license: MIT
---

# Ship Real Software, Not a Stub

## Define done before building

- Turn the request into a checklist of literal requirements before writing code. Form factor words are requirements, so a system tray app, a GUI, an independent tool, a separate repo, and publish each get their own checklist line and none is satisfied by an embedded panel, a CLI, or a local folder.

- Treat integration as an addition, never a substitute. When a tool must also integrate with an existing app, the standalone tool owns its process, entry point, and lifecycle, runs with the host app closed, and keeps one owner for shared surfaces such as a tray icon or notifications.

- Write the definition of done in product terms. Name the core journey working end to end with real data, the first-run path for a stranger, the settings that must change behaviour, the failure states, and the release artefact, then build to that list instead of to a screenshot.

- Audit what already exists before completing a project left midway. Separate what is real from what is stubbed, faked, or only claimed in the README, and put the shippable blockers first even when the interface already looks finished.

- Keep a truthful status ledger as you work. Record what is real, stubbed, broken, and unverified, and update it when the state changes, so the next session does not build on a fake it believes is real.

- Give every delegated agent the same definition of done, the audit-first step, and the proof required. A brief that only names features and looks produces a demo, so name the forbidden shortcuts and the verification loop in the brief itself.

- Default a new Linux desktop app to Tauri 2 with a Rust backend for system integration and React or Svelte with TypeScript for the frontend, unless the existing repo or the user points elsewhere. Inspect first, plan in small milestones, ask before major dependencies or architecture changes, and finish with what changed, what was verified, remaining issues, and the exact Linux setup and build commands.

## Build the whole product

- Wire every control through handler, state, persistence, and visible effect. A settings toggle, profile field, or button that changes nothing is a defect to fix or remove, never a feature to list.

- Build onboarding for a manual user who never met you. A fresh install reaches a working state through its own wizard or setup command, with existing setups adopted rather than forced through first-run again.

- Keep configuration reachable and honest. Settings live in the interface and, where a CLI exists, in typed and validated commands that reject unknown keys, and every option is honoured by the engine rather than stored and ignored.

- Make identity and trust paths real. Sign-in proves the account it claims, privileged actions check the role on the server, default or prefilled secrets are removed, and a backend default that only works on the developer machine is replaced or surfaced as a setup choice.

- Cover the states a demo skips. Empty, loading, offline, permission denied, backend down, second user, and destructive actions each get deliberate behaviour and plain wording instead of raw error codes or silent failure.

- Add observability where the product manages state over time. Status, history with sizes and times, a diff against the previous state, a verify or doctor check, and an exportable report let the user see that the tool is working without reading its internals.

- Finish the release surface when publishing is part of the ask. Install path, store entry, README with install and first-run walkthrough, licence, topics or listing copy, and a tagged release are part of done, and user data that reveals habits or secrets stays in a private place separate from the public code.

- Treat installed as discoverable, not as a binary in a bin folder. A desktop app ships a desktop entry with name, categories, and icon in the standard icon locations, appears in the application menu and search, and launches from there with the right window identity.

- Keep one source of truth for identity and design. Generate every icon size and format from one master, use it in the window, tray, desktop entry, installer, and repo, and carry the same theme and design language into the README and docs so no surface still shows the old look.

- Back up before touching configuration the user already owns, such as agent instruction files or app config. Show a dry-run diff, write inside a clearly marked managed block that preserves the rest, keep a timestamped backup, make reapplying a no-op, provide one undo command, and state the backup location in the delivery report without being asked.

## Polish and prove it

- Look at the running product at real sizes before calling it polished. Capture screenshots of every main page including settings, judge them as the user would rather than as the author, and check for clipped edges, cut-off buttons, overflowing strings, raw timestamps, and settings that are hard to scan, search, or understand. Fix layout so nothing clips at the smallest supported window.

- Check the font as shipped, not as installed on the build machine. Bundle it, fetch it in the installer, or fall back gracefully, because a fallback font on a fresh machine reads as a bug.

- Test like a hostile user, not only like the author. Try impersonation, a second account, denied permissions, a killed backend, and a clean home directory with no git identity, no config, and none of your hand setup.

- Run the gates the project will be judged by. Unit and end-to-end tests, a release build for the target platform, and the store or signing configuration where relevant, with counts reported rather than claimed.

- Verify live on the target machine or service when the user gave access. Confirm the installed build, the running service, the application menu entry and its icon, the tray registration, and the published page itself, and say plainly when the target was asleep, unreachable, or only checked locally.

- Prove claimed effects instead of asserting them. When a product claims to change how an agent or user behaves, such as through instruction files or profiles, test with and without it on real tasks, add a check or gate that catches the old behaviour where one is possible, and report the measured effect and its limits rather than calling installation itself a fix.

- Separate the approval gates. Building, committing, pushing, publishing, signing, and submitting are distinct steps, so show the exact artefact and get the word for each public or irreversible one the user has not already approved.

- Report the finish line honestly. State the version or commit, what was verified and how, what is still uncommitted, unpushed, or undeployed, and the remaining blockers that need the user or an outside service, such as keys, hosting, or store review.

## Alternatives for better results

- Run a codebase or UX review first when the ask is what to change rather than to build, then implement from its prioritised spec.

- Explain the plan and wait when the user asks why agents produce stubs or asks to fix their other agents. Diagnosis first, changes to their setup only after they approve the approach.

- Ship one vertical slice that works end to end over a broad shell of screens when time is short. A narrow real product beats a wide demo, and the ledger names what the next slice adds.

- For Linux desktop apps, pair this with a desktop-integration checklist (icons on every surface, app identity, desktop entry, fonts, theme, tray): a real product that shows a generic icon in alt-tab or is missing from the app menu is not finished. See the companion skill, linux-desktop-details: https://github.com/Ekonop/linux-desktop-details-skill
