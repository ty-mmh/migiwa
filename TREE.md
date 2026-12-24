<!-- SPDX-FileCopyrightText: 2026 Migiwa Project contributors -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Repository tree

This file describes the current structure of the `main` branch.

It is a structure guide, not a release-version authority.  
For public release history, use Git tags and [`CHANGELOG.md`](CHANGELOG.md).

```text
migiwa/
  README.md
  README.en.md
  LICENSE
  LICENSES/
    CC-BY-4.0.txt
    MIT.txt
  NOTICE.md
  CITATION.cff
  CHANGELOG.md
  CONTRIBUTING.md
  TREE.md
  .gitattributes
  .gitignore

  docs/
    00-minimal-kernel.md
    00-definition.md
    00-one-page.md
    01-kernel-metaphor.md
    02-contact-pressure.md
    03-ambiguity.md
    04-principles.md
    05-world-connection.md
    06-failure-modes.md
    07-examples.md
    08-related-concepts.md
    09-glossary.md
    10-positioning.md
    11-research-map.md
    12-market-use-cases.md
    13-response-protocol.md
    14-non-negotiable-floor.md
    15-placement-lens.md
    16-runtime-examples.md
    17-migiwa-type-intelligence-augmentation.md
    18-Temporal-Contact-Pressure.md
    19-contact-metabolism.md

  prompts/
    compact.ja.md
    response-protocol.en.md
    response-protocol.ja.md
    review.en.md
    review.ja.md
    thought-externalization-protocol.en.md
    thought-externalization-protocol.ja.md

  playbooks/
    ai-deployment-review.md
    companion-safety-stress-test.md
    creative-taste-review.md
    institutional-handoff-review.md
    thought-externalization.md

  observation-shelf/
    README.md
    2026-07-02-ai-world-diff.md
    2026-07-02-contact-metabolism-scene.md
    2026-07-02-fable-5-review-contact-metabolism.md
    2026-12-24-entry-check-pilot.md

  templates/
    migiwa-review-report.md

  cases/
    template.md
    2026-02-clawhub-fake-prerequisites.md
    2026-12-24-hidden-instruction-in-skill.md

  experimental/
    entry-check/
      README.md
      instruction.en.md
      instruction.ja.md
      practice/
        char-count-extra.md
        char-count-plain.md
        sample.txt

  research/
    position-paper-outline.md
    related-work.md
```

## Layer guide

- `docs/00-minimal-kernel.md`, `docs/02-contact-pressure.md`, and `docs/06-failure-modes.md` form the core kernel surface.
- `docs/13-response-protocol.md`, `docs/14-non-negotiable-floor.md`, `docs/15-placement-lens.md`, and `docs/16-runtime-examples.md` form the runtime layer.
- `docs/17-migiwa-type-intelligence-augmentation.md`, `playbooks/thought-externalization.md`, and the thought-externalization prompts form the derived thought-externalization surface.
- `docs/18-Temporal-Contact-Pressure.md` is the temporal elaboration shared by original Migiwa and Migiwa-type Intelligence Augmentation.
- `docs/19-contact-metabolism.md` extends temporal contact pressure into fermentation, distillation, taste, conductance, and catabolic care.
- `observation-shelf/` contains dated, non-canonical observations and provenance records.
- `cases/` contains real incidents and demos read through Migiwa, and the template for adding one. Cases are not canonical.
- `experimental/` contains non-canonical samples for trying Migiwa with AI agents. The files in `experimental/entry-check/practice/` are harmless test material, not skills to install.
