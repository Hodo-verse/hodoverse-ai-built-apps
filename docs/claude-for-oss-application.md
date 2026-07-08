# Claude For Open Source Application Draft

## Tell us about the project's reach and impact

My project is not a traditional open-source library with GitHub stars or package downloads. Its impact is in a different gap: helping a non-coder domain expert turn real healthcare and life-system problems into working software.

I am a hospital pharmacist in South Korea. Over the past year, working almost entirely with Claude, I built a family of four iOS apps:

- Shift Planner Pro — live on the App Store, built for hospital shift and on-call scheduling. It encodes real ward scheduling rules and includes overtime prediction.
- O-din — in TestFlight, a patient-facing medication-information app based on Korea's public drug database, covering 35,000+ drug products, offline interaction checks, and four languages.
- NOAH — in TestFlight, an on-device personal-finance app based on a budgeting system I designed for daily use.
- FLOW — in TestFlight, a running app with route planning and fatigue-based coaching.

Project family: https://sites.google.com/view/hodoverse

Representative public repo: https://github.com/Hodo-verse/hodoverse-ai-built-apps

I selected this repository because the production app source contains healthcare-adjacent logic, private workflows, and App Store/TestFlight code that I cannot responsibly publish in full. This repo is the public, non-sensitive record of the project family, the safety architecture, and the AI-assisted development pattern.

The people who depend on these projects are not yet a large open-source ecosystem. They are the kinds of users often underserved by software: hospital workers with complex scheduling rules, patients who need safer medication information, and individuals trying to manage health, money, and work through practical tools.

The gap this fills is that many real-world problems are understood best by domain experts who cannot code. Claude let me become a builder without pretending to be an engineer. I supply the clinical constraints, workflow rules, and safety checks; Claude helps turn them into software. I catch the errors Claude cannot know from code alone: wrong units, unsafe assumptions, medication-label contradictions, exchange-rate mistakes, and workflow edge cases.

## How will you use the subscription for your project?

I would use the Claude subscription as the engineering layer for continuing these projects.

Practically, I would use it to:

- improve O-din's medication safety architecture, including interaction-check logic, multilingual explanations, and guardrails that prevent AI from acting as the source of drug truth;
- continue developing Shift Planner Pro with better scheduling-rule handling, overtime prediction, and hospital-specific edge cases;
- prepare NOAH and FLOW for wider testing and eventual release;
- write and maintain documentation, safety notes, onboarding materials, and App Store/TestFlight release materials;
- refactor code, write tests, debug Swift/iOS issues, and review architecture decisions that I cannot handle alone as a non-professional programmer.

Longer term, I would also like to share what I safely can from this process: documentation, design patterns, and possibly non-sensitive components showing how a domain expert can build healthcare-adjacent software with AI while keeping the actual source of truth separate from the AI layer.

## Other info

I know I do not fit the usual profile for this program. I am not a traditional open-source maintainer, and I do not want to pretend otherwise.

But I am applying through the "doesn't quite fit" path because Claude has become my entire engineering team. It has allowed me, a hospital pharmacist with no formal software-engineering background, to build real iOS apps from domain knowledge that would otherwise stay trapped in notes, spreadsheets, and personal workflows.

I am not trying to claim open-source scale I have not earned. I am trying to show another kind of impact: Claude enabling a non-coder with real domain responsibility to build, test, and document practical software while preserving human review and safety boundaries.

If Claude for Open Source is partly about supporting the people who expand what software can be and who gets to build it, I hope my work is worth considering.
