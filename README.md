# Categorical Knowledge Engineering

A production knowledge graph system in which seven category-theoretic constructions serve as the formal foundation for real engineering problems — not as post-hoc metaphor, but as the design tools that resolved seven distinct engineering failures.

**Submitted to**: [Applied Category Theory 2026](https://actconf2026.github.io/) — Software Demonstrations track
**Author**: Tzvika Besor
**Status**: Active development

---

## The System

A personal knowledge graph managing 1,187 vertices across 11 ontological domains — code, engineering, work, personal needs, planning, capabilities, dev-practice, system, collaboration, and more — backed by 6,000+ logged operations.

The graph is queried via Cypher (PuppyGraph, Bolt protocol) over PostgreSQL. A Python categorical layer implements the constructions described below.

---

## Seven CT Constructions in Production

| Engineering Problem | CT Construction | What It Resolves |
|---|---|---|
| What *is* an ontology, formally? | **Category** | Entity types as objects, relationship types as morphisms, path traversal as composition |
| How do data sources connect to the graph? | **Functor** | Structure-preserving map from source category to ontology category. Functor laws enforce relationship preservation. |
| How do scoped views work? | **Functorial embedding** | Bounded sub-graph views with formal inclusion, preserving categorical structure |
| How do you merge the same entity from multiple sources? | **Colimit** | Universal construction over the diagram of candidate representations. Preserves all source information without duplication. |
| How do you merge two graph instances? | **Pushout** | Merge over shared entities with deduplication guarantees from the universal property |
| How do you evolve a schema without breaking data? | **Natural transformation** | v1 → v2 migration with compatibility verified by checking naturality squares commute |
| How do you score across fundamentally different algebraic structures? | **Enriched category** | Morphisms carry values from domain-specific semirings: multiplicative for risk, additive for opportunity |
| Why does "every domain has the same shape" work? | **Cat** | The engine operates on categories-as-objects via functors-as-operations. The meta-schema *is* Cat. |

---

## The Architecture

```
Source (Slack, Jira, Git, ...)
        |
        | Functor (structure-preserving adapter)
        ↓
Ontology Category (entity types = objects, relationships = morphisms)
        |
        | Colimit (entity resolution across sources)
        ↓
Unified Graph (11 domains, 1,187 vertices)
        |
        | Natural transformation (schema migration)
        ↓
Evolved Graph (v2 ontology, backward compatible)
        |
        | Enriched composition (scoring across domains)
        ↓
Cross-domain query results (with algebraically correct scores)
```

The **context router** is a functor from the category of entity-type-sets to the category of active domain lenses. When a query mentions entity types, the router activates all ontological domains that contain those types — automatically, by categorical structure.

---

## Ontology Format

Each ontology is expressed as a JSON schema derived from categorical axioms:

```json
{
  "entityTypes": [
    {
      "name": "...",           // Object in the category
      "properties": [...]      // Attributes of the object
    }
  ],
  "relationshipTypes": [
    {
      "name": "...",           // Morphism in the category
      "source": "...",         // Domain of the morphism
      "target": "..."          // Codomain of the morphism
    }
  ]
}
```

Composition is path traversal. Identity morphisms are self-references. The categorical laws are enforced by the engine at ingestion time.

---

## Domain Ontologies (this repo)

| Domain | What it models | CT notes |
|--------|----------------|----------|
| `capabilities` | Tools, workflows, practices, actors | CAN_PERFORM, CONTAINS_STEP, INVOKES as morphisms |
| `dev-practice` | Patterns, conventions, decisions, root causes | APPLIES_TO, EVOLVED_FROM as morphisms |
| `planning` | Plans, blockers, areas, projects | PARENT_OF, BLOCKS as morphisms with natural hierarchy |
| `system` | Areas, projects, rules, review cadences | SYS_CHECKS, SYS_DEFINED_IN as morphisms |
| `sv2-self` | The system mapping itself | System as its own category — self-referential |
| `thought-leadership` | Pillars, angles, proofs, posts, signals | Content strategy as a category |
| `work` | People, tasks, projects | ASSIGNED_TO, BELONGS_TO as morphisms |

---

## The Key Insight

The system did not start with category theory. It arrived at CT because the engineering problems kept having categorical answers.

Seven distinct production failures — schema composition, entity resolution, source adaptation, scope formalization, cross-graph merge, schema migration, and scoring abstraction — were each resolved by identifying the correct categorical construction.

**CT constructions are prescriptive, not descriptive.** They anticipate engineering problems and provide their solutions in advance. The formalization is the design tool, not the post-hoc justification.

---

## LLM Role

LLMs are not the structure — they fill it.

> Category theory provides the skeleton (what's valid, what composes, what transforms correctly). LLMs provide the flesh (what's there, resolving ambiguity, generating narrative, natural language interface).

The categorical layer validates that LLM output is well-typed: entity belongs to declared type, relationship connects valid source/target, scoring respects algebraic structure.

---

## Related

- [ACT 2026 Conference](https://actconf2026.github.io/) — Tallinn, July 2026
- [Applied Category Theory](https://www.appliedcategorytheory.org/)
- Bartosz Milewski, *Category Theory for Programmers*
- David Spivak, *Category Theory for the Sciences*
