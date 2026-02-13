# Documentation & Learning Curve Ranker: Evaluation Tasks

This document defines the key evaluation tasks that the **documentation-learning-ranker** function must perform. Each task corresponds to a critical dimension of documentation quality and learning experience, as defined in ESSAY.md. The tasks are designed to be executed comparatively across all candidate libraries, with results combined into a probability distribution.

---

## Task 1: Getting Started Experience Assessment

**Objective**: Evaluate how quickly and smoothly a developer can go from zero to a working example.

**Evaluation Focus**:
- Is there a clear, accessible getting-started guide or quickstart tutorial?
- Can a developer achieve a working example in minutes (not hours)?
- Are code examples copy-pasteable and functional without modification?
- Are prerequisites, dependencies, and environment setup clearly documented?
- Does the first example demonstrate the library's core value proposition?
- Are common errors anticipated with troubleshooting guidance?
- Is there a playground, REPL, or sandbox for immediate experimentation?

**Context Sensitivity**:
- Calibrate time-to-productivity expectations based on library complexity and team experience level
- For junior teams or time-constrained projects, weight speed and simplicity heavily
- For senior teams evaluating complex infrastructure, accept longer but thorough onboarding

**Scoring Guidance**: Rate each library from POOR to EXCELLENT based on the friction between installation and first productive use. Libraries with missing, broken, or overly complex getting-started experiences should score poorly regardless of other strengths.

---

## Task 2: API Reference Completeness and Quality

**Objective**: Evaluate whether the API reference documentation is complete, accurate, and practically useful.

**Evaluation Focus**:
- Is every public class, method, function, and type documented?
- Do parameters include types, descriptions, default values, and constraints?
- Are return values and exceptions/errors documented?
- Are there usage examples for API methods (not just signatures)?
- Is the documentation current and matching the actual API?
- Is the reference searchable, navigable, and well-organized?
- Does auto-generated documentation include human-written enrichment, or is it bare extraction?

**Context Sensitivity**:
- For small APIs (10-20 functions), expect near-complete documentation
- For large APIs (hundreds of endpoints), prioritize documentation of commonly-used functions
- For long-term enterprise projects, weight completeness and accuracy highly

**Scoring Guidance**: Rate from POOR to EXCELLENT based on completeness, clarity, and usability. Incomplete or auto-generated-only documentation should score poorly. Documentation with examples and cross-references should score highly.

---

## Task 3: Conceptual Guides and Mental Model Clarity

**Objective**: Evaluate whether the documentation explains the library's mental model, architecture, and design philosophy.

**Evaluation Focus**:
- Are the library's core abstractions and concepts explained clearly?
- Are there architectural diagrams, data flow explanations, or lifecycle documentation?
- Does the documentation explain *why* the library works this way, not just *how*?
- Is there a glossary defining library-specific terminology?
- Are design trade-offs and implications discussed?
- Does the documentation compare to alternative approaches or frameworks?
- Is the conceptual documentation written from a learner's perspective or expert's perspective?

**Context Sensitivity**:
- Simple utility libraries need minimal conceptual documentation
- Frameworks, ORMs, state managers, and architectural libraries require extensive conceptual guides
- Adjust expectations based on library complexity and paradigm novelty

**Scoring Guidance**: Rate from POOR to EXCELLENT based on whether a developer can understand *how the library thinks* rather than just memorizing API signatures. Libraries with no conceptual documentation should score poorly if they impose complex mental models.

---

## Task 4: Examples, Recipes, and Practical Use Cases

**Objective**: Evaluate the breadth, depth, and realism of practical code examples.

**Evaluation Focus**:
- Are there examples covering common use cases (not just one trivial example)?
- Are examples complete, runnable, and tested (not fragmentary snippets)?
- Do examples progress from simple to complex?
- Is error handling demonstrated, not just happy-path scenarios?
- Are there cookbook/recipe sections organized by task ("How to...")?
- Do examples integrate with commonly paired libraries or frameworks?
- Are examples relevant to the project context?

**Context Sensitivity**:
- Evaluate example relevance based on the stated project context (REST API vs CLI vs embedded system)
- For teams under time pressure, prioritize immediately applicable examples
- For exploratory projects, value breadth of examples over depth

**Scoring Guidance**: Rate from POOR to EXCELLENT based on example quality and coverage. Libraries with only toy examples or broken code snippets should score poorly. Libraries with comprehensive, realistic, tested examples should score highly.

---

## Task 5: Migration Guides and Version Documentation Quality

**Objective**: Evaluate how well the library handles version changes, deprecations, and breaking changes.

**Evaluation Focus**:
- Are there detailed changelogs distinguishing breaking changes, additions, and fixes?
- Do major versions include step-by-step migration guides?
- Are there automated migration tools (codemods, upgrade scripts)?
- Do deprecation warnings appear in code before removal?
- Does the library follow semantic versioning conventions?
- Do migration guides explain *why* changes were made?
- Is there a history of careful backward compatibility management?

**Context Sensitivity**:
- For prototypes and short-lived projects, weight this dimension minimally
- For long-lived enterprise applications, weight this dimension heavily
- Consider the project's expected lifespan when evaluating

**Scoring Guidance**: Rate from POOR to EXCELLENT based on migration documentation quality and version stability. Libraries with frequent breaking changes and no migration guides should score poorly for long-term projects, but may be acceptable for prototypes.

---

## Task 6: Community Resources and Ecosystem Vitality

**Objective**: Evaluate the breadth and quality of community-generated documentation and support resources.

**Evaluation Focus**:
- Is there an active Stack Overflow tag with answered questions?
- Are there blog posts, tutorials, and articles from community members?
- Are there video tutorials, conference talks, or courses available?
- Is there an active community forum, Discord, or Slack with responsive help?
- Are there third-party books or educational materials?
- Is the community welcoming and helpful to beginners?
- Are community resources current and in relevant languages?

**Context Sensitivity**:
- Prioritize community resources relevant to the project domain and team language
- For niche use cases, evaluate whether community resources address similar scenarios
- Newer libraries may have sparse community resources but compensate with excellent official docs

**Scoring Guidance**: Rate from POOR to EXCELLENT based on community vibrancy and resource quality. Libraries with dead or hostile communities should score poorly. Libraries with thriving, helpful communities should score highly.

---

## Task 7: Searchability, Discoverability, and Error Experience

**Objective**: Evaluate how easily developers can find answers when they encounter problems.

**Evaluation Focus**:
- Are documentation pages well-indexed by search engines?
- Do error messages include searchable error codes or clear explanations?
- Is there effective internal documentation search?
- Are function names and concepts unique enough to be searchable?
- Are there dedicated troubleshooting or FAQ pages for common issues?
- Can developers find what they need within seconds of searching?
- Is critical information accessible (not locked behind authentication or in unsearchable formats)?

**Context Sensitivity**:
- Large, complex libraries require excellent searchability
- Small, focused libraries may rely more on browsability than search
- Consider whether the team's typical search patterns align with documentation structure

**Scoring Guidance**: Rate from POOR to EXCELLENT based on discoverability. Libraries with cryptic errors and unsearchable documentation should score poorly. Libraries with clear errors and excellent search should score highly.

---

## Task 8: Learning Curve Proportionality and Progressive Disclosure

**Objective**: Evaluate whether the learning investment required is proportionate to the value delivered and context.

**Evaluation Focus**:
- Can basic use cases be accomplished quickly without understanding advanced features?
- Is complexity opt-in (progressive disclosure) or forced upfront?
- Is there a "plateau of productivity" where developers become effective without full mastery?
- Does the library require learning new paradigms, and are those paradigms justified?
- Is the learning-investment-to-capability ratio favorable?
- Are simple things simple and complex things possible?
- Does documentation force developers through unnecessary complexity before productivity?

**Context Sensitivity**:
- Senior teams tolerate steeper curves than junior teams
- Time-constrained projects need gentle curves; long-term projects can invest in steeper curves
- Complex problems justify complex libraries; simple problems do not

**Scoring Guidance**: Rate from POOR to EXCELLENT based on learning curve appropriateness. Libraries with steep curves delivering modest value should score poorly. Libraries with proportionate learning curves and progressive disclosure should score highly.

---

## Task 9: Holistic Documentation Quality and Developer Experience

**Objective**: Provide a comprehensive assessment integrating all dimensions and catching factors individual tasks might miss.

**Evaluation Focus**:
- What is the overall impression of documentation quality and developer experience?
- Are there fatal flaws that would dominate the experience regardless of strengths?
- How fresh, consistent, and well-maintained does the documentation appear?
- Is the tone welcoming, professional, and accessible?
- Does the documentation treat developers as intelligent people who simply haven't learned this library yet?
- Given this project context, would an experienced developer recommend this library based on documentation?
- Do strengths in critical dimensions outweigh weaknesses in less important ones?

**Context Sensitivity**:
- Weight dimensions according to project context (prototype vs enterprise, junior vs senior team)
- Identify whether any dimension has a fatal flaw that should dominate scoring
- Consider whether relative strengths align with project priorities

**Scoring Guidance**: Rate from POOR to EXCELLENT based on holistic assessment. This task should synthesize all previous tasks while catching anything they might have missed. The final score should reflect: "Given this context, how confident would I be recommending this library based purely on documentation and learning experience?"

---

## Implementation Notes

### Comparative Evaluation
All tasks must evaluate libraries **comparatively**, not in isolation. A library with mediocre documentation may be the best choice if alternatives are worse.

### Context Sensitivity
Every task must internalize the provided `context` and modulate its evaluation accordingly. Team experience, project lifespan, time pressure, and domain all affect what constitutes "good documentation."

### Probability Distribution Output
Task outputs should be combined into a normalized probability distribution where scores sum to ~1.0. Higher scores indicate better documentation/learning experience for the given context.

### Multimodal Support
Tasks must handle text descriptions, images (screenshots of docs), videos (tutorials), and composite inputs effectively.
