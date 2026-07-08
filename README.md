# Hodoverse AI-Built Apps

This repository is a public documentation hub for a family of iOS apps built by a non-professional programmer working with Claude.

I am a hospital pharmacist in South Korea. I do not work as a software engineer. My role in these projects is to supply the domain knowledge: clinical workflow rules, medication-safety constraints, scheduling edge cases, and the judgment needed to verify whether software behavior is actually useful and safe.

Claude has acted as the engineering layer that turns that domain knowledge into working software.

## Project Family

### Shift Planner Pro

An iOS app for hospital shift and on-call scheduling.

- Encodes real hospital ward scheduling rules.
- Helps reason about duty distribution and overtime.
- Designed around the actual constraints of clinical staff scheduling.
- Status: live on the App Store.

### O-din

A patient-facing medication-information app built around Korea's public drug database.

- Covers 35,000+ drug products.
- Supports offline drug-interaction checks.
- Supports four languages.
- Uses a safety architecture where AI never acts as the source of medication truth.
- Status: TestFlight.

### NOAH

An on-device personal-finance app based on a budgeting system I designed for daily life.

- Focuses on personal cash-flow discipline.
- Keeps the user's financial logic local and practical.
- Status: TestFlight.

### FLOW

A running app for route planning and fatigue-aware coaching.

- Includes hand-drawn route planning.
- Uses fatigue-based coaching ideas.
- Status: TestFlight.

Project family page: https://sites.google.com/view/hodoverse

GitHub repository: https://github.com/Hodo-verse/hodoverse-ai-built-apps

## Why This Repository Exists

The production app source is not fully public because some projects involve healthcare safety, private workflows, App Store/TestFlight code, and personal systems. This repository documents the public, non-sensitive part of the work:

- the project family,
- the development process,
- the safety model,
- and the pattern of a domain expert building software with AI assistance.

The gap this work explores is simple: many real-world problems are understood best by domain experts who cannot code. Claude let me become a builder without pretending to be a professional engineer.

## Claude For Open Source Fit

This is not submitted as a conventional open-source dependency with downloads, stars, or dependent repositories.

It is a representative public repository for the "doesn't quite fit" path of the Claude for Open Source program: a maintained, non-sensitive record of how Claude enables a domain expert to turn real healthcare-adjacent knowledge into working software while keeping safety-critical facts outside the AI layer.

The public value of this repository is the documented pattern:

- domain expert as product owner and reviewer,
- Claude as engineering layer,
- public/official data as source of truth,
- AI assistance bounded by safety rules,
- and healthcare-adjacent software built without exposing private clinical or personal code.

## Claude's Role

I do not simply prompt and paste. I provide the rules and constraints, then verify the result.

In practice, that means catching problems such as:

- wrong medication units,
- unsafe assumptions,
- label contradictions,
- bad exchange rates,
- scheduling-rule edge cases,
- and workflows that look correct in code but fail in real life.

Claude provides the engineering capacity. I provide the domain judgment.

## Repository Contents

- [O-din safety architecture](docs/odin-safety-architecture.md)
- [Claude-assisted builder case study](docs/claude-assisted-builder-case-study.md)
- [Project impact summary](docs/project-impact-summary.md)
- [Claude for Open Source application draft](docs/claude-for-oss-application.md)

## License

Documentation in this repository is shared under CC BY 4.0 unless otherwise noted.
