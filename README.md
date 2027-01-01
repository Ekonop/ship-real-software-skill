# ship-real-software-skill

![Type](https://img.shields.io/badge/type-Agent%20Skill-0284c7?style=flat-square) ![Compatible](https://img.shields.io/badge/works%20with-Claude%20%7C%20Cursor%20%7C%20Gemini-1f2937?style=flat-square) ![Focus](https://img.shields.io/badge/focus-Production%20Quality-0f766e?style=flat-square)


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-light.svg" />
    <img src="docs/assets/architecture-dark.svg" width="900" alt="Agent skill enforcing real, polished, usable software delivery through definition of done, wired settings, onboarding, and honest verification." />
  </picture>
  <br />
  <sub>Generated from <a href="diagrams/architecture.motion"><code>diagrams/architecture.motion</code></a> using <a href="https://github.com/Ekonop/readme-motion">readme-motion</a>.</sub>
</p>

An agent skill for building software as a real, polished, usable product —
not a stub, demo, or screenshot-good first pass.

It exists because of a recurring failure mode: an agent builds something that
looks finished, reports done, and the user finds settings that change
nothing, onboarding that only works on the build machine, fake data presented
as real, and no honest account of what is unverified. This skill is the
product standard that prevents that:

- **Define done before building** — literal requirements as a checklist,
  definition of done in product terms, audit what already exists, a truthful
  status ledger (real / stubbed / broken / unverified), and the same
  definition of done handed to every delegated agent.
- **Build the whole product** — every control wired through handler, state,
  persistence, and visible effect; onboarding for a manual user who never met
  you; real identity/trust paths; the states demos skip (empty, loading,
  offline, permission denied, second user); observability; the release
  surface; discoverable installs; one source of truth for identity/design;
  backups before touching user configuration.
- **Polish and prove it** — look at the running product at real sizes, check
  the font as shipped, test like a hostile user on a clean home directory,
  run the real gates, verify live on the target machine, prove claimed
  effects instead of asserting them, keep approval gates separate for public
  or irreversible steps, and report the finish line honestly.

## Install

```sh
# Cross-agent installers (Claude Code, Codex, Cursor, Copilot, ...):
npx skills add Ekonop/ship-real-software-skill
gh skill install Ekonop/ship-real-software-skill ship-real-software

# Claude Code plugin marketplace:
#   /plugin marketplace add Ekonop/ship-real-software-skill
#   /plugin install ship-real-software@ship-real-software-skill

# Or clone and use the installer:
git clone https://github.com/Ekonop/ship-real-software-skill.git
cd ship-real-software-skill
./install.sh            # auto-detect: installs where agent dirs exist
./install.sh --all      # Claude Code, Codex, and Muse locations
./install.sh --claude   # ~/.claude/skills/ship-real-software
./install.sh --codex    # ~/.codex/skills/ship-real-software
./install.sh --muse     # ~/workspace/custom-skills/ship_real_software
./install.sh --dest DIR # anywhere else (skill lands in DIR/ship-real-software)
```

Re-running `install.sh` updates the installed copy in place. For any other
agent harness, copy `skills/ship-real-software/SKILL.md` into whatever
directory it loads skills or instructions from — the skill is plain Markdown
with standard `name`/`description` frontmatter and no dependencies.

## Use

The skill triggers on building an app or utility, finishing a project left
midway, publishing software, delegating build work to another agent, or
complaints that agents make stubs and demos instead of real products. You can
also invoke it explicitly, e.g. "use the ship-real-software skill and write
the definition of done before building".

## Companion skill

Pair it with
[linux-desktop-details](https://github.com/Ekonop/linux-desktop-details-skill),
which covers the Linux desktop-integration details agents forget — icons in
alt-tab/taskbar/app menu/tray, Wayland `app_id` identity, desktop entries,
fonts, theme, and a verification gate. This skill sets the product standard;
that one covers the desktop last mile.

## Licence

MIT — see [LICENSE](LICENSE).
