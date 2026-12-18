# Development Guidelines

## Development Philosophy

Studium is a long-term learning and technical documentation project. Its primary objective is to transform knowledge acquired through practical development, mathematical exploration and independent study into structured, reliable and transferable learning materials.

The development process is valuable in its own right. Understanding, correctness, clarity and maintainability take precedence over publication speed.

Knowledge acquisition is an iterative process. Previously documented material may be revisited whenever new experience, deeper understanding or independent verification reveals opportunities for improvement.

The principles of simplicity, consistency and avoidance of unnecessary complexity apply to both the documentation infrastructure and the learning materials.

## Repository Organization

-   `common/`: shared LaTeX packages and document styles.
-   `modern_cpp/`: modern C++ learning materials.
-   `mathematics/`: mathematical learning materials.
-   `README.md`: project objectives and publication overview.
-   `docs/development.md`: development methodology and quality requirements.
-   `docs/development_howto.md`: practical development and publication procedures.

Each publication shall have a modular LaTeX structure, with separate source files for chapters, illustrations and appendices where appropriate.

Use descriptive, lowercase file and directory names. Maintain consistent naming conventions throughout the repository.

Introduce additional publications and infrastructure only when justified by actual requirements.

## Development Lifecycle

Each substantial documentation task follows a five-stage development cycle. The stages are iterative rather than strictly linear.

### 1. Exploration & Planning

-   Identify the subject, motivation and learning objectives.
-   Establish the relevant prerequisites and existing knowledge.
-   Identify practical or theoretical problems that motivate the investigation.
-   Determine whether the material belongs in an existing chapter or requires a new chapter.
-   Identify relevant authoritative references.

### 2. Study & Understanding

-   Investigate the fundamental concepts and their theoretical foundations.
-   Explore alternative approaches, assumptions and limitations.
-   Develop understanding through practical experiments, mathematical derivations and independent exercises.
-   Distinguish established results from conjectures, observations and unverified assumptions.
-   Identify opportunities for applying the acquired knowledge.

### 3. Documentation & Consolidation

-   Organize the acquired knowledge into a coherent, thematic structure.
-   Explain concepts, terminology, semantics and underlying principles.
-   Include relevant examples, derivations, proofs, illustrations and exercises.
-   Establish connections with previously documented material.
-   Update existing chapters rather than duplicate related explanations.
-   Record relevant references and unresolved questions.

### 4. Verification & Refinement

-   Review technical accuracy and mathematical correctness.
-   Verify code examples, calculations, derivations and proofs.
-   Examine the clarity, consistency and completeness of explanations.
-   Review notation, terminology and cross-references.
-   Compile the affected publications and inspect the resulting documents.
-   Evaluate readability and illustration quality on the intended reading device.
-   Correct identified deficiencies before integration.

### 5. Integration & Publication

-   Review the complete set of changes.
-   Integrate changes through dedicated branches and pull requests.
-   Require successful automated checks before merging.
-   Publish updated documents when appropriate.
-   Record unresolved topics that require further investigation.

Successful publication does not imply that a subject has been exhaustively understood. Existing material remains open to further refinement.

## Chapter Structure

Every chapter shall begin with a brief explanation of its motivation and context.

The introduction should identify the practical or theoretical problems that motivated the study of the subject and explain its potential role in software development, mathematical modeling or scientific exploration.

The following structure serves as a general guideline:

-   **Motivation and Context**
-   **Fundamental Concepts**
-   **Theoretical Foundations**
-   **Worked Examples**
-   **Practical Applications**
-   **Limitations and Pitfalls**
-   **Exercises**
-   **Summary**
-   **Further Reading**

Adapt this structure to the nature of the subject. Sections that provide no meaningful contribution may be omitted.

Exercises should encourage independent reasoning rather than mechanical repetition. Solutions, where provided, should be separated from the exercises.

## Technical and Mathematical Rigor

### Technical Accuracy

-   Identify the language standard, library version or platform requirements relevant to technical explanations.
-   Distinguish standardized behavior from implementation-specific behavior.
-   Explain preconditions, limitations and relevant boundary cases.
-   Verify code examples through compilation and execution where applicable.
-   Distinguish illustrative pseudocode from compilable source code.
-   Avoid presenting speculative performance improvements as established facts.

### Mathematical Accuracy

-   Define mathematical objects and notation before using them.
-   State assumptions and the domains of definitions and results explicitly.
-   Distinguish definitions, theorems, propositions, conjectures and examples.
-   Provide rigorous proofs or appropriate references for mathematical results.
-   Distinguish mathematical proof from computational verification.
-   Maintain consistent notation within and across publications.

### References and Sources

Prefer authoritative sources, including language standards, official documentation, established textbooks and original research publications.

Clearly distinguish established knowledge, original derivations and interpretations.

Provide appropriate attribution for externally sourced material and respect applicable licensing requirements.

AI-generated explanations do not constitute independent authoritative references.

## Typography and Illustrations

Publications shall use a shared LaTeX style package to ensure consistent typography and page layout.

The primary reading environment is a portrait-oriented electronic paper display with a width-to-height ratio of 3:4, particularly the reMarkable 2 tablet.

The following principles apply:

-   Prefer a single-column layout.
-   Maintain comfortable reading sizes for text, mathematical expressions and code listings.
-   Provide adequate margins for handwritten annotations.
-   Use high-contrast grayscale illustrations.
-   Prefer scalable vector graphics wherever practical.
-   Do not rely exclusively on color to distinguish information.
-   Use consistent line styles, symbols, patterns and labels.
-   Avoid unnecessary visual complexity.
-   Ensure that illustrations and their labels remain readable without excessive zooming.
-   Provide navigable tables of contents, PDF bookmarks and cross-references.

The shared LaTeX style package is the authoritative source of concrete typographic parameters.

Changes to the shared layout shall be evaluated across all affected publications.

## Verification and Review

Verification shall address both the content and the presentation of learning materials.

Successful LaTeX compilation is necessary but does not establish mathematical correctness, technical accuracy or readability.

Review shall consider:

-   Correctness of technical and mathematical statements.
-   Validity of examples, calculations and proofs.
-   Consistency of terminology and notation.
-   Completeness of references and attribution.
-   Correctness of internal links and cross-references.
-   Readability of text, equations, tables and code listings.
-   Legibility and explanatory value of illustrations.
-   Unintended changes to previously reviewed material.

Use independent verification methods wherever practical.

Identified errors shall be corrected rather than preserved for historical reasons. Git provides the historical record of previous document versions.

## AI-Assisted Development

Studium uses OpenAI's ChatGPT as a collaborative educational and documentation tool.

The following principles govern AI assistance:

-   **Transparency.** Acknowledge the role of AI in learning and documentation.
-   **Human ownership.** The author retains responsibility for editorial decisions and published content.
-   **Critical evaluation.** Review AI-generated explanations, examples and conclusions rather than accepting them on authority.
-   **Independent verification.** Verify technical and mathematical claims using appropriate independent methods and references.
-   **Knowledge acquisition.** AI assistance shall support understanding rather than substitute for it.
-   **Creative autonomy.** Preserve opportunities for independent reasoning, mathematical discovery and experimentation.

Documentation tasks may be delegated, but understanding and responsibility cannot.

## Continuous Integration and Publication

Continuous integration shall provide reproducible verification of LaTeX document builds.

Automated checks should detect compilation failures, unresolved references and other relevant document build problems.

The build environment and its dependencies shall be documented. Changes to shared LaTeX packages shall be verified against all affected publications.

Development takes place on dedicated branches. Changes enter `main` through pull requests after the required checks and reviews have been completed.

Compiled PDF documents may be distributed through GitHub Releases. Published documents should be traceable to their corresponding source revisions.

Detailed commands, configuration instructions and publication procedures belong in the development handbook.

## Documentation Maintenance

Learning materials shall be organized thematically rather than chronologically.

New knowledge acquired through CubeX or other development projects shall be incorporated into the appropriate existing publications. Create new publications only when their subject matter justifies an independent document.

Studium complements rather than replaces project-specific specifications, architectural documentation and mathematical foundations.

Write documentation and commit messages in English.

Maintain this document as the methodological reference and the [development handbook](development_howto.md) as the operational reference. Avoid unnecessary duplication between them.

> Explore independently. Understand deeply. Document clearly. Verify rigorously. Refine continuously.
