![Open Engineering Presentation](../assets/hero-banner.png)

# Open Engineering Presentation

> We do not build presentations.
> We assemble them.

**From knowledge to narrative.  
From narrative to composition.  
From composition to communication.**

Open Engineering Presentation is part of the
[Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem).

It provides an engineering approach to assembling
reusable, configurable and reproducible presentations
from knowledge, narratives, visual assets and
existing engineering capabilities.

Rather than creating every presentation from scratch,
we establish an expanding inventory of reusable
presentation components.

Every presentation becomes an opportunity to make
the next presentation easier to assemble.

---

## Vision

A world in which knowledge can be transformed into
compelling visual storytelling without repeatedly
reinventing the means of communicating it.

Presentations should not be isolated documents.

They should be composable, versioned and reusable
engineering Products.

---

## Mission

Open Engineering Presentation aims to:

- Transform knowledge into compelling presentations.
- Extract meaningful narratives from existing sources.
- Separate visual storytelling from presenter narration.
- Establish reusable presentation components.
- Assemble presentations for different audiences.
- Adapt presentations to different delivery durations.
- Preserve traceability to authoritative sources.
- Generate presentations in multiple delivery formats.
- Reuse existing Open Engineering capabilities.
- Contribute to the Open Engineering Compounding Effect.

---

## From Building to Assembling

Conventional presentation development frequently
results in isolated presentation documents.

Open Engineering Presentation proposes an alternative.

| Building | Assembling |
|---|---|
| Start with an empty presentation | Start with an existing inventory |
| Create individual slides | Compose reusable Slide Capsules |
| Copy presentation content | Reference versioned components |
| Duplicate presentation sections | Reuse Presentation Assemblies |
| Embed knowledge in slides | Reference authoritative knowledge |
| Create a fixed presentation | Configure a Presentation Product |
| Depend on a presentation application | Render through interchangeable Adapters |
| Deliver an isolated artifact | Contribute to a reusable ecosystem |

A PowerPoint file is a deliverable.

The Presentation Product is the underlying composition.

---

## Composition Hierarchy

Open Engineering Presentation adopts the composition
hierarchy of the Open Engineering Ecosystem.

```mermaid
flowchart BT
    B["Bricks<br/>Individual presentation assets"]
    C["Capsules<br/>Slides"]
    A["Assemblies<br/>Presentation sections"]
    P["Products<br/>Complete presentations"]

    B --> C
    C --> A
    A --> P

    style B fill:#e6f5f3,stroke:#008780,color:#333333
    style C fill:#ccebe7,stroke:#008780,color:#333333
    style A fill:#80c8c1,stroke:#008780,color:#333333
    style P fill:#008780,stroke:#006b65,color:#ffffff
```

### Bricks

Individual, reusable presentation assets.

Examples:

- Images.
- Illustrations.
- Narration fragments.
- Knowledge references.
- Quotations.
- Diagrams.
- Charts.
- Animations.
- Audio recordings.
- Video recordings.
- Layout definitions.
- Physical demonstration instructions.

### Capsules

Coherent presentation units, typically represented
by individual slides.

A Slide Capsule may combine:

- Visual Bricks.
- Narrative Bricks.
- Knowledge Bricks.
- Reference Bricks.
- Layout Bricks.
- Timing Bricks.

The visual content and its accompanying narration
remain independently identifiable.

### Assemblies

Reusable presentation sections composed of
multiple Slide Capsules.

Examples:

- Economies of Scope.
- Building Versus Assembling.
- Open Engineering Material Ontology.
- Open Engineering Flywheel.
- Open Engineering Compounding Effect.
- Cross-Domain Reuse.
- Return on Reuse.
- Rule of Existing Gravity.

A Presentation Assembly should communicate a
coherent subject and, where practical, support
independent delivery.

### Products

Complete presentations assembled for a particular
audience, occasion and purpose.

Examples:

- Lightning talks.
- Conference presentations.
- Customer presentations.
- Executive presentations.
- Technical deep dives.
- Academy lessons.
- Workshops.
- Masterclasses.
- Interactive presentations.
- Recorded video presentations.

Different Products may consume the same
Presentation Assemblies.

---

## Knowledge-to-Presentation Pipeline

A Presentation Product may originate from existing
knowledge, architecture models, documentation,
podcasts or other source material.

```mermaid
flowchart TD
    K[Knowledge]
    D[Documentation]
    AR[Architecture Models]
    T[Transcripts]
    I[Visual Assets]

    K --> E[Presentation Extraction Engine]
    D --> E
    AR --> E
    T --> E

    E --> C[Presentation Creative Engine]
    I --> C

    C --> B[Presentation Bricks]
    B --> S[Slide Capsules]
    S --> A[Presentation Assemblies]
    A --> P[Presentation Product]

    P --> R[Presentation Rendering Engine]

    R --> PPT[PowerPoint]
    R --> PDF[PDF]
    R --> WEB[Interactive Web]
    R --> VIDEO[Video]

    style P fill:#008780,stroke:#006b65,color:#ffffff
```

The pipeline preserves the distinction between:

- Authoritative source material.
- Extracted knowledge.
- Derived narration.
- Visual assets.
- Presentation composition.
- Rendered deliverables.

Generated content remains traceable to its sources.

---

## Presentation Products

### How Open Engineering Replaces Handcrafted Code

**First proposed reference implementation.**

A presentation exploring the transition from
independently building engineering Products
towards assembling them from reusable capabilities.

The presentation draws upon:

- The Open Engineering Compounding Effect memo.
- The accompanying podcast transcript.
- Existing Open Engineering illustrations.
- The Open Engineering Material Ontology.
- Cross-domain engineering reuse examples.

Its proposed Presentation Assemblies include:

| Assembly | Subject |
|---|---|
| A01 | The Handcrafted Software Paradox |
| A02 | Economies of Scale versus Scope |
| A03 | From Building to Assembling |
| A04 | Bricks, Capsules, Assemblies and Products |
| A05 | Factories, Engines and Adapters |
| A06 | Music Album Meets EU Digital Wallet |
| A07 | The Open Engineering Flywheel |
| A08 | Measuring the Compounding Effect |
| A09 | Sustainable Engineering Value |

The presentation itself shall demonstrate
the engineering principles it communicates.

It is not merely a presentation about
Open Engineering.

It is an application of Open Engineering.

**Proposed repository:**

[How Open Engineering Replaces Handcrafted Code](https://github.com/open-engineering-presentation/how-open-engineering-replaces-handcrafted-code)

---

## Economies of Scope

The same presentation production capabilities
may support fundamentally different subjects,
audiences and Products.

```mermaid
flowchart TD
    F[Shared Presentation Factories]
    E[Shared Presentation Engines]
    A[Shared Presentation Adapters]
    I[Reusable Presentation Inventory]

    F --> C[Presentation Composition]
    E --> C
    A --> C
    I --> C

    C --> P1[Engineering Conference]
    C --> P2[Academy Lesson]
    C --> P3[Customer Presentation]
    C --> P4[Interactive Architecture Tour]
    C --> P5[Video Presentation]

    style C fill:#008780,stroke:#006b65,color:#ffffff
```

A Presentation Assembly explaining Economies of
Scope may initially be developed for an
Open Engineering conference presentation.

That same Assembly may subsequently participate
in an Academy lesson, a customer presentation
or a recorded video.

The initial investment may create value across
multiple Presentation Products.

---

## Presentation Configurator

Open Engineering Presentation envisions a
configurable presentation assembly experience.

A presenter may select:

- Presentation subject.
- Target audience.
- Available duration.
- Technical depth.
- Language.
- Presentation Assemblies.
- Delivery format.
- Presenter mode.

The resulting Presentation Product shall
reference existing assets wherever applicable.

### Example Composition

```yaml
apiVersion: openengineering.org/v1
kind: PresentationProduct

metadata:
  name: open-engineering-lightning-talk
  version: 0.1.0

spec:
  audience:
    - software-engineers
    - engineering-leaders

  language: en

  assemblies:
    - ref: handcrafted-software-paradox
    - ref: economies-of-scope
    - ref: cross-domain-reuse
    - ref: sustainable-engineering-value

  delivery:
    mode: live
    estimatedDurationMinutes: 15

  outputs:
    - format: pptx
    - format: speaker-notes
```

The manifest is an illustrative proposal.

The canonical contracts shall be established
in alignment with Open Engineering Assembly.

---

## Factories

Open Engineering Presentation shall reuse
existing Open Engineering Factory capabilities.

| Factory | Responsibility |
|---|---|
| Presentation Brick Factory | Package reusable presentation assets |
| Presentation Capsule Factory | Produce validated Slide Capsules |
| Presentation Assembly Factory | Produce reusable presentation sections |
| Presentation Product Factory | Produce complete presentation releases |

Presentation Factories are specializations
of shared engineering capabilities.

They shall not unnecessarily duplicate
existing Core Factory infrastructure.

Learn more:

[Open Engineering Factory](https://github.com/open-engineering-factory)

---

## Engines

Presentation Engines provide transformation
capabilities throughout the presentation lifecycle.

| Engine | Responsibility |
|---|---|
| Presentation Extraction Engine | Extract knowledge and narrative from source material |
| Presentation Creative Engine | Compose narrative and visual storytelling |
| Presentation Rendering Engine | Transform compositions into delivery artifacts |

These Engines shall reuse existing Core Engine
capabilities wherever applicable.

Learn more:

[Open Engineering Engine](https://github.com/open-engineering-engine)

---

## Adapters

Adapters connect Presentation Products to
external capabilities and delivery formats.

Candidate Adapters include:

| Adapter | Capability |
|---|---|
| PowerPoint Adapter | PPTX generation |
| PDF Adapter | Printable presentation deliverables |
| Web Presentation Adapter | Interactive browser presentations |
| Video Adapter | Recorded presentation generation |
| Narrator Adapter | Virtual presentation delivery |
| VectorCraft Adapter | Vector illustration production |
| Architecture Adapter | Architecture visualization |
| Podcast Adapter | Conversational narrative ingestion |
| Documentation Adapter | Knowledge source ingestion |

The underlying Presentation Product remains
independent of a particular rendering application.

---

## Visual Storytelling

Open Engineering Presentation embraces
visual-first storytelling.

A presentation should not necessarily
display everything the presenter says.

Instead:

> The audience sees the visual.
>
> The presenter communicates its meaning.

Visual content and narration remain separate,
complementary presentation assets.

This enables:

- Human presentation delivery.
- Virtual presentation delivery.
- Multilingual narration.
- Audience-specific explanations.
- Reusable visual metaphors.
- Accessible alternative descriptions.
- Independent visual and narrative evolution.

---

## Material Ontology

Open Engineering Presentation inherits the
material conventions of Open Engineering.

| Material | Meaning |
|---|---|
| Acrylic | Domain composition |
| Wood | Knowledge |
| Metal | Computing and infrastructure |
| Liquid | Data |
| Copper | Bindings and relationships |

The composition hierarchy may be communicated
through recognizable physical representations.

| Concept | Physical Representation |
|---|---|
| Brick | Transparent building brick |
| Capsule | Transparent capsule containing Bricks |
| Assembly | Transparent rack containing Capsules |
| Product | Collection of assembled racks |
| Factory | Cookie cutter or automated production mechanism |
| Engine | Servo |
| Binding | Copper connection |

The material language connects abstract
engineering concepts to tangible objects.

### Visual Conventions

- Transparent acrylic.
- Brushed metal.
- Teal accents.
- Charcoal accents.
- White backgrounds.
- Recognizable physical metaphors.
- Minimal visual clutter.
- Consistent visual composition.
- Text-free illustrations where appropriate.

These conventions support communication,
understanding and recognition across
Presentation Products.

---

## Open Engineering Pico

Open Engineering Pico may participate in
Presentation Products as a physical or
virtual character.

A Pico may act as:

- Presenter.
- Demonstrator.
- Audience surrogate.
- Engineering participant.
- Scenario character.
- Architecture explorer.

A Pico may, for example, demonstrate how
a reusable Capsule participates in different
Assemblies and Products.

Learn more:

[Open Engineering Pico](https://github.com/open-engineering-pico)

---

## Presentation Delivery

A single Presentation Product may support
multiple delivery mechanisms.

```mermaid
flowchart TD
    P[Presentation Product]

    P --> H[Human Presenter]
    P --> N[Virtual Narrator]
    P --> PI[Pico Demonstrator]
    P --> W[Interactive Web]
    P --> V[Recorded Video]
    P --> A[Academy Experience]

    style P fill:#008780,stroke:#006b65,color:#ffffff
```

The presentation composition remains
independent of its delivery mechanism.

---

## The Open Engineering Compounding Effect

Every Presentation Product may consume
existing reusable presentation assets.

Every Presentation Product may also
contribute new reusable assets.

```mermaid
flowchart LR
    I[Reusable Inventory]
    A[Assemble Presentation]
    P[Presentation Product]
    R[Identify Reusable Assets]
    V[Validate and Release]

    I --> A
    A --> P
    P --> R
    R --> V
    V --> I

    style I fill:#008780,stroke:#006b65,color:#ffffff
```

As the inventory expands, subsequent
presentations may require less new
development effort.

This potential benefit depends upon:

- Asset discoverability.
- Contract stability.
- Asset quality.
- Narrative suitability.
- Adaptation effort.
- Integration effort.
- Maintenance cost.

The objective is not maximum reuse.

The objective is sustainable engineering value.

Learn more:

[Open Engineering Efficiency](https://github.com/open-engineering-efficiency)

---

## Repositories

### Shared Implementation

| Repository | Responsibility |
|---|---|
| [.github](https://github.com/open-engineering-presentation/.github) | Organization profile and community information |
| [source](https://github.com/open-engineering-presentation/source) | Shared presentation contracts, schemas, configuration, validation and orchestration |

### Presentation Products

| Repository | Responsibility | Status |
|---|---|---|
| [how-open-engineering-replaces-handcrafted-code](https://github.com/open-engineering-presentation/how-open-engineering-replaces-handcrafted-code) | First reference Presentation Product | Proposed |

### Reusable Presentation Assemblies

Candidate future repositories:

| Repository | Responsibility |
|---|---|
| economies-of-scope | Economies of Scope Presentation Assembly |
| building-versus-assembling | Assembly-based engineering explanation |
| open-engineering-material-ontology | Physical engineering metaphors |
| open-engineering-compounding-effect | Engineering efficiency and reuse |
| open-engineering-flywheel | Expanding reusable engineering inventory |

Independent repositories shall be introduced
when reuse, ownership or release lifecycle
requirements justify them.

---

## Open Engineering Ecosystem

Open Engineering Presentation is intended
to collaborate with the wider ecosystem.

| Domain | Contribution |
|---|---|
| [Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem) | Shared engineering philosophy |
| [Open Engineering Brick](https://github.com/open-engineering-brick) | Reusable atomic components |
| [Open Engineering Capsule](https://github.com/open-engineering-capsule) | Composable capabilities |
| [Open Engineering Assemblies](https://github.com/open-engineering-assemblies) | Assembly definitions |
| [Open Engineering Assembly](https://github.com/open-engineering-assembly) | Composition and dependency resolution |
| [Open Engineering Product](https://github.com/open-engineering-product) | Product definitions |
| [Open Engineering Factory](https://github.com/open-engineering-factory) | Reusable production capabilities |
| [Open Engineering Engine](https://github.com/open-engineering-engine) | Reusable transformation capabilities |
| [Open Engineering Documentation](https://github.com/open-engineering-documentation) | Authoritative knowledge |
| [Open Engineering Architecture](https://github.com/open-engineering-architecture) | Architecture models and visualizations |
| [Open Engineering Podcast](https://github.com/open-engineering-podcast) | Conversational narratives |
| [Open Engineering Narrator](https://github.com/open-engineering-narrator) | Virtual presentation delivery |
| [Open Engineering Academy](https://github.com/open-engineering-academy) | Educational experiences |
| [Open Engineering Pico](https://github.com/open-engineering-pico) | Physical and virtual characters |
| [Open Engineering Metaphor](https://github.com/open-engineering-metaphor) | Conceptual and physical metaphors |
| [Open Engineering Efficiency](https://github.com/open-engineering-efficiency) | Engineering efficiency measurement |
| [Open Engineering Artificial Intelligence](https://github.com/open-engineering-ai) | Intelligent engineering capabilities |

```mermaid
flowchart TD
    D[Documentation]
    AR[Architecture]
    PO[Podcast]
    M[Metaphor]

    D --> P[Open Engineering Presentation]
    AR --> P
    PO --> P
    M --> P

    P --> AC[Academy]
    P --> N[Narrator]
    P --> PI[Pico]
    P --> C[Communication]

    P --> E[Efficiency]
    E -. Feedback .-> P

    style P fill:#008780,stroke:#006b65,color:#ffffff
```

---

## Engineering Principles

Open Engineering Presentation follows
the principles of Open Engineering.

- Composition over duplication.
- Reuse over reinvention.
- Configuration over hardcoding.
- Contracts over implicit dependencies.
- Separation of concerns.
- Single responsibility.
- Dependency inversion.
- Source traceability.
- Versioned releases.
- Reproducible composition.
- Human approval of generated narratives.
- Sustainable engineering value.

### Rule of Existing Gravity

Before introducing a new presentation
component or capability, investigate
what already exists.

Prefer:

1. Reuse.
2. Configuration.
3. Composition.
4. Extension.
5. Creation.

New capabilities should be introduced
only when existing capabilities cannot
satisfy the requirements.

---

## Roadmap

### Phase 1 — Foundation

- [ ] Audit existing Open Engineering capabilities.
- [ ] Establish presentation contracts.
- [ ] Establish presentation schemas.
- [ ] Establish source provenance conventions.
- [ ] Establish visual asset registration.

### Phase 2 — First Presentation Assembly

- [ ] Register the Compounding Effect memo.
- [ ] Register the podcast transcript.
- [ ] Register existing visual assets.
- [ ] Extract the Economies of Scope narrative.
- [ ] Compose reusable Slide Capsules.
- [ ] Assemble the Economies of Scope section.

### Phase 3 — First Presentation Product

- [ ] Establish the Product manifest.
- [ ] Resolve presentation dependencies.
- [ ] Establish the PowerPoint Adapter.
- [ ] Generate a PowerPoint presentation.
- [ ] Generate presenter notes.
- [ ] Validate and rehearse the presentation.
- [ ] Publish the first Presentation Product release.

### Phase 4 — Reuse

- [ ] Complete the remaining Presentation Assemblies.
- [ ] Establish configurable presentation variants.
- [ ] Reuse Assemblies in additional Products.
- [ ] Integrate with Open Engineering Academy.
- [ ] Measure presentation reuse and efficiency.

### Phase 5 — Extended Delivery

- [ ] Establish a Presentation Configurator.
- [ ] Support interactive web presentations.
- [ ] Integrate Open Engineering Narrator.
- [ ] Integrate Open Engineering Pico.
- [ ] Support recorded video presentations.
- [ ] Support multilingual presentation variants.

---

## Getting Started

The proposed shared implementation is located at:

[Open Engineering Presentation / Source](https://github.com/open-engineering-presentation/source)

The initial implementation shall focus on a
small vertical slice: Economies of Scope.

This vertical slice shall validate the complete
lifecycle from source knowledge to reusable
presentation components and rendered deliverables.

---

## References

### Engineering and Composition

- [Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem)
- [Open Engineering Assembly](https://github.com/open-engineering-assembly)
- [Open Engineering Efficiency](https://github.com/open-engineering-efficiency)
- [Software Engineering Institute](https://www.sei.cmu.edu/)
- [Semantic Versioning](https://semver.org/)
- [JSON Schema](https://json-schema.org/)

### Presentation and Visual Communication

- [Assertion-Evidence Presentation Approach](https://www.assertion-evidence.com/)
- [Mermaid](https://mermaid.js.org/)
- [LikeC4](https://likec4.dev/)
- [Babylon.js](https://www.babylonjs.com/)
- [Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG22/)

### Candidate Rendering Technologies

- [PptxGenJS](https://gitbrent.github.io/PptxGenJS/)
- [python-pptx](https://python-pptx.readthedocs.io/)
- [Office Open XML](https://ecma-international.org/publications-and-standards/standards/ecma-376/)
- [Reveal.js](https://revealjs.com/)
- [Slidev](https://sli.dev/)
- [SvelteKit](https://svelte.dev/docs/kit)

### Production and Distribution

- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github)
- [W3C PROV](https://www.w3.org/TR/prov-overview/)

---

## Status

**Proposed — Early Development**

The architecture, composition contracts,
repository boundaries and rendering capabilities
are subject to validation through reference
implementations.

Open Engineering Presentation shall evolve
through practical application, reuse and
measured engineering value.

---

## Philosophy

Knowledge is an asset.

Narrative is an asset.

Visual storytelling is an asset.

Presentation components are assets.

Every presentation may contribute to an
expanding inventory of reusable communication
capabilities.

The value of a presentation extends beyond
the occasion for which it was created.

---

<div align="center">

### Open Engineering Presentation

**Knowledge → Narrative → Composition → Communication**

*Every presentation should make the next applicable
presentation easier to assemble.*

**We do not build presentations.  
We assemble them.**

[Part of the Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem)

</div>
