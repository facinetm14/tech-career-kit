# Tech Career Kit

Technical learning, interview practice, and CV feedback skills for Codex,
Claude Code, and OpenCode.

## Install the skills

Choose the install method for your agent. This makes the kit's skills available
to that agent; it does not create a learning workspace.

### Codex

Add the repository marketplace, then install the plugin:

```sh
codex plugin marketplace add https://github.com/facinetm14/tech-career-kit.git
codex plugin add tech-career-kit@facinetm14
```

### Claude Code

Add the repository marketplace, then install the plugin:

```sh
claude plugin marketplace add https://github.com/facinetm14/tech-career-kit.git
claude plugin install tech-career-kit@facinetm14
```

Use the installed skills with the plugin namespace, for example
`/tech-career-kit:tck-start`, `/tech-career-kit:tck-hiring-loop`, or
`/tech-career-kit:tck-resume-screen`.

### OpenCode

Install the skills with the Skills CLI:

```sh
npx skills add facinetm14/tech-career-kit --agent opencode
```

OpenCode discovers the installed skills. Mention one by its ID, such as
`@tck-start`, `@tck-hiring-loop`, or `@tck-resume-screen`.

## Create a learning workspace (optional)

The plugin installs skills. To keep a personal profile, roadmap, conventions,
progress, and generated artefacts in a project directory, create a workspace
from the cloned repository:

```sh
python3 scripts/setup.py --workspace ../my-career
cd ../my-career
```

This installs the default tracks: `learn`, `hiring-loop`, and `screen`. To
create a workspace with one track only, pass its name:

```sh
python3 scripts/setup.py screen --workspace ../my-cv
```

Open your coding agent in the workspace. If it needs project instructions, ask
it to read `AGENTS.md`.

## Tracks and skills

| Track | Use it for | Start with |
|---|---|---|
| `learn` | Build a roadmap, practise skills, and track independent mastery. | `tck-start`; plan with `tck-onboard` or `tck-path`. |
| `hiring-loop` | Rehearse recruiter, role-specific, and final interviews for an opening. | `tck-hiring-loop` with your CV and the job posting. Two-way voice mode is useful for spoken practice. |
| `screen` | Get concrete CV edits, optionally tailored to a job posting. | `tck-resume-screen` with your CV. |

In the `learn` track, use `tck-explain`, `tck-deeper`, or `tck-math` to study;
`tck-build`, `tck-debug`, or `tck-review` to work on a project; and
`tck-drill`, `tck-interview`, or `tck-check` to practise. Use `tck-close` to
save a session and `tck-summary` to create a study guide. `tck-init` helps set
your role and goal. Set language and feedback preferences in
`learner/conventions.md`.

## Export an artefact

Ask `tck-export` to send a guide or report to a connected service, such as
Notion, or to a writable folder such as an Obsidian vault. If direct export is
unavailable, it provides Markdown to save or import yourself. See [Notion
imports](https://www.notion.com/help/import-data-into-notion) and [how Obsidian
stores files](https://help.obsidian.md/Files+and+folders/How+Obsidian+stores+data).
