# Documentation & Learning Curve Ranker

A vector function that comparatively ranks candidate software libraries by documentation quality and learning curve.

## Purpose

Software development teams need to evaluate and select between library options. This function provides a systematic, comparative evaluation of how well-documented libraries are and how steep their learning curves are, helping teams make informed decisions about which libraries will provide the best developer experience.

## Inputs

- **context** (string): Description of the project context, team experience level, timeline, domain, and other factors that influence what constitutes good documentation for this scenario.
  - Examples: "Junior team, 2-week deadline", "Senior infrastructure engineers, 5-year project", "Data science exploratory research"

- **items** (array): Candidate libraries to evaluate and rank. Each can be provided as:
  - Text description (library name, overview, documentation quality assessment)
  - Screenshot/image of documentation pages or API reference
  - Tutorial video or recorded getting-started walkthrough
  - Composite array combining multiple formats

## Output

A probability distribution (array of numbers summing to ~1.0) where higher scores indicate superior documentation and easier learning curves. One score per candidate library.

## Evaluation Dimensions

The function evaluates 8 critical dimensions of documentation quality and learning experience:

1. **Getting Started Experience** - Can developers go from zero to working code in minutes?
2. **API Reference Completeness** - Are all public functions documented with types, parameters, and examples?
3. **Examples & Recipes** - Are there practical examples covering common use cases?
4. **Community Resources** - Are there tutorials, forums, Stack Overflow presence, and active community?
5. **Learning Curve Proportionality** - Is the learning investment justified by the value delivered?
6. **Migration Guides & Stability** - Are breaking changes documented? Is versioning stable and predictable?
7. **Searchability & Error Messages** - Can developers find help? Are error codes searchable?
8. **Comprehensive Assessment** - Holistic evaluation synthesizing all dimensions

## Context Sensitivity

Evaluation is context-aware. What constitutes "good documentation" differs by:
- **Team experience**: Junior teams need gentler curves; seniors can handle complexity
- **Timeline**: Tight deadlines prioritize quick getting-started; long projects value comprehensive reference
- **Domain**: Different domains need domain-specific examples and documentation
- **Project lifespan**: Prototypes need different documentation than 5-year enterprise projects

## Example Usage

```json
{
  "context": "Junior web team, 2-week MVP deadline, React project",
  "items": [
    "Axios HTTP client: Mature library with excellent getting-started guide, comprehensive API docs with examples, huge Stack Overflow community, semantic versioning with clear migration guides",
    "Unfetch HTTP client: Minimal documentation, sparse examples, small community, emerging library",
    "SuperAgent HTTP client: Good documentation with practical examples, moderate community presence, stable API"
  ]
}
```

Expected output: Probability distribution favoring libraries with better documentation and faster time-to-productivity for this junior team context.

## Implementation Details

- **Type**: vector.function
- **Strategy**: Default execution
- **Tasks**: 8 comprehensive evaluation tasks
- **Multimodal Input**: Supports text, images, and videos for flexible library description
- **Comparative Ranking**: Libraries are evaluated relative to each other, not in absolute terms

## Use Cases

- **Library selection for new projects**: Teams evaluating between multiple options
- **Technology radar evaluation**: Engineering leadership assessing recommendation opportunities
- **Onboarding planning**: Estimating learning time for teams adopting new libraries
- **Migration planning**: Comparing current library against potential replacements
- **Open source contribution prioritization**: Identifying which libraries would benefit from documentation improvements
