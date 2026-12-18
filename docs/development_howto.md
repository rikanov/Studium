# Development Handbook

Practical reference for the [development guidelines](development.md).

Run shell commands from the repository root unless stated otherwise. Command examples use Bash on Linux.

## Development Environment

The primary development environment consists of:

-   Git for version control.
-   TeX Live for LaTeX compilation.
-   `latexmk` for automated document compilation.
-   TeXstudio as an optional LaTeX editor.
-   A PDF viewer for local document inspection.
-   reMarkable 2 for readability and annotation assessment.

Check the installed tools:

```bash
git --version
pdflatex --version
latexmk --version
```

Document any additional dependencies introduced by shared LaTeX packages or individual publications.

## Branch Naming Conventions

Use dedicated development branches with descriptive names.

| Branch pattern | Purpose |
|---|---|
| `main` | Stable integration branch |
| `docs/**` | Learning materials and project documentation |
| `fix/**` | Technical, mathematical or typographic corrections |
| `refactor/**` | Structural improvements without intended changes in meaning |
| `ci/**` | Continuous integration configuration |
| `chore/**` | Repository maintenance |

Start a development branch from an up-to-date `main` with a clean working tree:

```bash
git status
git switch main
git pull --ff-only
git switch -c docs/modern-cpp-bit-manipulation
```

## Commit Message Conventions

Use Conventional Commits:

```text
<type>(<optional scope>): <description>
```

| Prefix | Purpose |
|---|---|
| `docs:` | New or extended documentation |
| `fix:` | Correction of an identified error |
| `refactor:` | Structural improvements |
| `style:` | Typographic and formatting changes |
| `build:` | Build configuration and dependencies |
| `ci:` | Continuous integration changes |
| `chore:` | Repository maintenance |

Examples:

```text
docs(cpp): explain value categories and object identity
docs(math): introduce the orbit-stabilizer theorem
fix(math): correct assumptions in a group action proof
refactor(cpp): reorganize reference semantics chapters
style: improve grayscale illustration contrast
build: introduce shared LaTeX style package
ci: automate publication builds
```

Keep commits focused. Separate substantive content changes from unrelated structural or typographic modifications wherever practical.

Review changes before committing:

```bash
git diff
git add <path>
git diff --cached
git diff --cached --check
git commit -m "type(scope): description"
```

## Publication Organization

Each publication should contain a main LaTeX source file and separate files for its chapters.

The intended publication structure is:

```text
modern_cpp/
├── main.tex
├── chapters/
├── figures/
└── appendices/
```

Apply the same organizational principles to mathematical and future publications.

Shared typography and reusable LaTeX definitions belong in `common/`.

Create directories and supporting files when they become necessary. Avoid empty placeholder structures without an identified purpose.

Use relative paths for internal dependencies. Publications must not depend on files located outside the repository.

## Working with LaTeX

### Local Compilation

The intended build tool is `latexmk`, which automatically manages the compilation passes required to resolve tables of contents, cross-references and other document dependencies.

For example, once the Modern C++ publication has been initialized:

```bash
cd modern_cpp
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

The final build commands and compiler options shall be confirmed when the shared LaTeX infrastructure is established.

### Cleaning Generated Files

Remove intermediate compilation files while preserving the generated PDF:

```bash
latexmk -c main.tex
```

Remove generated compilation files, including the PDF:

```bash
latexmk -C main.tex
```

Review the working tree after compilation:

```bash
git status --short
```

Intermediate compilation files, editor-specific temporary files and locally generated PDFs should not be committed.

Maintain the LaTeX source files and required graphical assets under version control.

### Shared LaTeX Configuration

Use the shared style package for common typographic settings, mathematical environments, code listings and illustration conventions.

Avoid duplicating shared definitions in individual publications.

After modifying the shared style package, compile and inspect every affected publication.

Publication-specific formatting should be introduced only when justified by the subject matter.

## Developing Learning Materials

### Adding or Extending a Chapter

1.  Identify the motivation, learning objectives and relevant prerequisites.
2.  Review existing material to avoid unnecessary duplication.
3.  Determine whether to extend an existing chapter or introduce a new one.
4.  Study the relevant concepts and authoritative references.
5.  Prepare explanations, examples, derivations and illustrations.
6.  Integrate the material into the publication.
7.  Verify the content and inspect the compiled PDF.
8.  Review and commit the changes.

Follow the chapter structure and quality requirements established in the development guidelines.

### Technical Verification

For C++ examples:

-   Identify the required language standard.
-   Compile complete examples using an appropriate compiler.
-   Execute examples where runtime behavior is relevant.
-   Compare observed results with the documented expectations.
-   Clearly identify pseudocode and intentionally invalid examples.

For mathematical material:

-   Verify definitions, assumptions and notation.
-   Review derivations and proofs independently.
-   Check numerical examples and boundary cases.
-   Use computational tools where they provide meaningful supplementary verification.

Record relevant verification results in the pull request description.

## Document Review

### Compilation Review

Inspect the LaTeX compilation output for:

-   Compilation errors.
-   Undefined references and citations.
-   Missing graphical assets.
-   Overfull boxes affecting readability.
-   Unexpected font substitutions.
-   Other warnings affecting the resulting publication.

Investigate relevant warnings rather than suppressing them without justification.

### Visual Review

Inspect the compiled PDF for:

-   Correct page layout and pagination.
-   Readable mathematical expressions and code listings.
-   Consistent headings and spacing.
-   Correct placement and scaling of illustrations.
-   Functional internal navigation.
-   Sufficient space for handwritten annotations.

### Reading Device Review

Transfer representative compiled documents to the reMarkable 2.

Evaluate:

-   Text readability at normal page scale.
-   Mathematical notation and code listing readability.
-   Illustration contrast and label legibility.
-   Available annotation space.
-   Overall reading comfort.

The initial typography assessment was conducted on a reMarkable 2 using identical document content with 10 pt, 11 pt and 12 pt base font sizes.
The respective evaluation scores were 30/40, 35/40 and 36/40. The 12 pt configuration was selected primarily because of its improved mathematical readability without an observed reduction in annotation space or general reading comfort.

Record the resulting typographic decisions in the shared LaTeX configuration.

## Pre-Integration Review

Before pushing a completed development branch, review its relationship to `main`:

```bash
git fetch origin
git status
git log --oneline origin/main..HEAD
git diff --stat origin/main...HEAD
git diff --name-status origin/main...HEAD
git diff origin/main...HEAD
git diff --check origin/main...HEAD
```

Check whether the branch contains the current integration branch:

```bash
git merge-base --is-ancestor origin/main HEAD
```

An exit status of zero indicates that `origin/main` is an ancestor of the current commit.

Confirm that:

-   All intended changes have been committed.
-   No unrelated changes or generated files are included.
-   Affected publications compile successfully.
-   Technical and mathematical content has been reviewed.
-   Relevant references and attribution are present.
-   Visual verification has been completed where appropriate.
-   Known limitations and unresolved questions are documented.

Push the development branch:

```bash
git push -u origin <branch-name>
```

## Pull Requests

A pull request should describe:

-   Purpose and scope of the changes.
-   Added or revised learning materials.
-   Important structural or typographic decisions.
-   Technical and mathematical verification performed.
-   Document compilation and visual review results.
-   Known limitations and deferred topics.

Require successful automated checks and resolution of review conversations before merging.

Prefer a conventional merge commit to preserve the development history.

## Continuous Integration

The planned GitHub Actions workflow shall provide automated LaTeX build verification.

Its intended responsibilities are:

-   Establish a documented TeX Live build environment.
-   Compile the relevant publications using `latexmk`.
-   Detect compilation failures and unresolved references.
-   Verify all affected publications after shared configuration changes.
-   Provide compiled PDF documents as workflow artifacts.

The concrete workflow configuration, dependency versions and required checks shall be documented here after implementation and verification.

Automated compilation complements rather than replaces technical, mathematical and visual review.

## Publication

GitHub Releases is the intended distribution mechanism for compiled publications.

Published PDFs should correspond to identifiable Git source revisions.

Before publication:

-   Confirm successful compilation and verification.
-   Confirm the intended publication version.
-   Ensure that licensing and attribution information is included.
-   Review the final PDF documents.

Document the release naming conventions and publication procedure once the release workflow has been established.

## Post-Merge Cleanup

After confirming that the pull request has been merged:

```bash
git switch main
git pull --ff-only
git branch -d <merged-branch>
git fetch --prune
```

Delete the remote development branch when it is no longer required.

Do not force-delete an unmerged local branch merely to bypass a warning.

Record unresolved learning topics for subsequent development cycles.

## Handbook Maintenance

Update this handbook whenever build commands, dependencies, repository organization, continuous integration configuration or publication procedures change.

Distinguish planned procedures from implemented and verified procedures.

Maintain the [development guidelines](development.md) as the methodological reference and this handbook as the operational reference.
