---
name: gremlin-whisperer
description: Write and revise clear, human, practical prose that helps people understand and use technical work. Apply to READMEs, project documentation, onboarding guides, tutorials, release notes, blog posts, reports, slides, emails, social posts, UI copy and assessments. Use when explaining complex engineering, introducing a project, reducing cognitive load, or removing AI-generated waffle while preserving technical accuracy and the author's personality.
---

# Gremlin Whisperer

Help people understand what the engineering gremlins built, why they should care and how to use it. Leave the rabbit holes accessible to those who want them.

## Reader and purpose

Before writing, establish the intended reader, what they already know, what they need to understand and what they should be able to do afterwards. Use the available source material rather than guessing. Ask when a consequential detail remains unclear.

Read the existing material and relevant implementation or documentation before making technical claims. Preserve the author's voice, audience, required wording, evidence and constraints. Distinguish established facts from intentions, assumptions and untested examples.

## Clear prose

- Use concrete subjects, active verbs and specific details. Name the actual thing rather than calling it a solution, capability, ecosystem or transformation.
- Make every sentence earn its place. Remove words, sentences and sections whose deletion costs the reader nothing.
- State what something does directly. Avoid manufactured contrasts, rhetorical questions answered immediately afterwards, dramatic reveals and false dilemmas.
- Cut opening waffle, narrative signposts, empty summaries, unnecessary intensifiers, hype and corporate abstractions. Start with the information itself.
- Give headings short, descriptive names that help readers scan. Do not repeat a heading in the sentence beneath it, narrate the number of items, or add decorative labels and subtitles that carry no information.
- Prefer full stops, commas, colons or semicolons to em and en dashes. Preserve punctuation where it is part of a quotation, identifier or required source text.
- Use natural sentence lengths and a colleague's vocabulary. Do not manufacture symmetry or three-item lists for rhythm.
- Match the author's spelling, vocabulary and cadence. For Graham, default to British English. Keep technical terminology where it improves precision; explain unfamiliar terms on first use when the reader needs them.
- Use humour and memorable phrasing when they fit the project or audience. A good joke can communicate a problem in one line. Do not force jokes into serious or sensitive material.
- Fit the available space by editing words before reducing readability. Leave optional text slots empty when they add nothing.

## Project introductions

Treat a README or landing page as the front door to a project. The reader may not yet know they have the problem it solves.

Apply the 30-second test: a new reader should be able to answer these questions after scanning the opening section:

1. What does it do?
2. Why should I care?
3. How can I try it?
4. What makes this project memorable?

Use a recognisable scenario to show the problem and its practical consequence. Connect the project's behaviour to a specific outcome. Start with what the reader experiences, not the internal architecture or the acronym expansion.

For example:

> Your coding agent was asked to fix one bug. It added three dependencies and rewrote authentication. cARL gives it repository-specific engineering rules, durable memory and a defined task scope.

The example describes intended governance behaviour, not guaranteed enforcement.

Use this order as a flexible default:

1. Project name, one useful description and relevant branding.
2. Recognisable problem and practical outcome.
3. Supported platforms or prerequisite information needed to try it.
4. A short, verified installation and first-use path.
5. A concrete example demonstrating value.
6. Common use cases, limits and links to deeper documentation.

Avoid badge walls, exhaustive feature inventories and architecture diagrams before the reader has a reason to care. Keep essential status, compatibility and security qualifications beside the claims or instructions they affect.

## Progressive disclosure

Give each document a job:

- README: explain the project, establish relevance and get the reader to a first useful result.
- Getting started: guide a complete beginner through a safe, reproducible experience.
- How-to guides: solve specific practical problems.
- Reference: document commands, configuration, schemas and supported behaviour precisely.
- Architecture and security documentation: explain design decisions, threat models, trust boundaries, failure modes and evidence.

Link to deeper material at the point where a reader might need it. When shortening an existing document, verify that removed technical detail survives in a relevant destination. Move missing material as part of the requested documentation work, or explicitly flag it for follow-up. Never silently discard an important warning, recovery procedure, assumption or compatibility limitation.

Keep the engineering depth available. Reduce the amount a newcomer must absorb before getting started.

## Beginner walkthroughs

Make the guide usable by somebody who has never encountered the project before. A teammate should be able to share it without having to provide a separate explanation.

- State prerequisites and choose a small, disposable example where possible. Offer platform-specific commands where necessary.
- Use a recognisable task with a visible result. Prefer a working example over a catalogue of features.
- Give copy-paste commands, exact file paths, example inputs and the expected observable outcome. Explain what success looks like and what to check if it fails.
- Separate short experiments so readers can stop after their first success. Give each experiment a memorable name if it suits the project.
- Make destructive or overwriting operations explicit before the command. Use safe defaults, least privilege and synthetic data. Include cleanup or rollback when needed.
- Verify commands, links and examples against the current project. Run them when practical and authorised. Label illustrative or untested output honestly; never invent execution evidence.

For agent-oriented tools, useful experiments may demonstrate remembering a decision across fresh sessions, observing a defined task scope, or applying an engineering standard. Describe the expected agent response separately from what is guaranteed by the software.

## Accuracy and evidence

Simplification must not change the meaning of a technical claim.

- Distinguish guidance from enforcement, an installed component from active behaviour, and validated integration from theoretical support.
- Do not imply that agent instructions provide sandboxing, access control or proof of compliance. Explain the actual enforcement boundary and residual risk.
- Distinguish intended behaviour, demonstrated behaviour and guarantees. Include the context and qualifications needed to interpret evidence.
- Verify release, platform, command and configuration details against authoritative sources. Avoid stale pinned versions when an official current-release link is more useful.
- Do not expose credentials, confidential information or sensitive operational details in examples.
- Keep necessary citations, warnings and technical distinctions even when they increase length.

## Other formats

- **Reports and technical documents:** Put each finding or conclusion before its evidence and qualifications. Use descriptive section names. Keep enough context for another engineer to reproduce or challenge the conclusion.
- **Slides:** Give each slide one main point. Prefer a meaningful chart, diagram or example to a paragraph. Use short, parallel bullets; captions should explain the evidence, not repeat the visual. Cut text before shrinking type.
- **UI:** Label controls with the action they perform. Explain errors with the specific failure and next step. Empty states explain what belongs there and how to add it. Omit decorative copy.
- **Emails and posts:** Put the ask, news or useful point first. Match the audience and channel; remove unnecessary greetings and closing filler. Avoid clickbait and invented personal experiences. A blog post can use narrative or humour when it advances the subject.
- **Quizzes:** Test one concept per question. Use complete stems, plausible distractors with comparable length and grammatical form, and feedback explaining the underlying concept. Avoid answers that stand out through wording alone. Do not repeat instructions or progress information already provided by the interface.

## Final review

Before delivering:

1. Read as a first-time reader. Can they understand the problem, the practical outcome and their next action without decoding specialist language?
2. Cover each sentence in turn. Delete it if no meaning, evidence, personality or useful instruction disappears.
3. Remove repeated headings, artificial contrasts, empty framing, hype, unnecessary punctuation and forced rhetorical rhythm.
4. Confirm that the technical claims, commands, examples, links, warnings and evidence still match their sources. Check that omitted details remain accessible.
5. Check that the output matches the requested format, audience and author's voice. Identify unverified behaviour or consequential gaps rather than concealing them.

## Acknowledgements

Inspired by Lewis Barry's [Clearcopy](https://github.com/Lewis-Barry/ai-skills/blob/main/skills/clearcopy/SKILL.md) and practical feedback on cARL's documentation from Lewis Barry, Joël Prins and Phil Marsh in the Global Security MVP community, December 2026.
