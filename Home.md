

Welcome to the agentic-todoist-lit wiki!

This wiki serves as a comprehensive resource for understanding and
utilizing the agentic-todoist-lit project. Here, we will find detailed
documentation, guides, and examples to help you get started and make the
most of this project.

Some Ideas for the wiki:

1.  document the codebase and architecture of the project using mermaid
    charts and diagrams generated using a new agentic skill
2.  discover how to generate api documentation like in the starter kit
    but based on `quarto` markdown rather than elevent
3.  learn about linting tools and prettier tool to format the codebase
    and maintain a uniform code standard across the project.
4.  Manage the project and the wiki using a monorepo.
5.  Use copilot to document and test the codebase and generate
    documentation for the wiki.
6.  use a skill for security audit and for code review to ensure the
    codebase is secure and follows best practices.

------------------------------------------------------------------------

## Front End Features:

1.  lit + vite
2.  typescript
3.  

------------------------------------------------------------------------

## Agentic Features:

> [!TIP]
>
> there are some themes I want to highlight in agentic coding
>
> 1.  **The \#1 rule of agentic coding is Don’t** use it when there is a
>     better option. Agentic coding introduces many possiblity of
>     defects. It is based restricted to use cases where its benefits
>     outweigh its risks. <!-- TODO: More on this latter.-->
> 2.  **Context engineering** - working with prompts and code that fit
>     into the model’s context window. This is the main reason why I
>     like using the wiki as a sidecar to the codebase - it allows me to
>     keep a lot of information about the project and the codebase in
>     the wiki, which should be excluded from the from the model’s
>     context when coding, yet could be easily used if needed. The wiki
>     can be structured into RAG friendly chunks that can neatly fit
>     into the context window. This can be aided by quarto transclusion
>     features that allow to split long documents into smaller parts.
>     Context engineering requires more and more attention as the
>     codebase grows. [^1]
> 3.  **Steering** - steering is very central. While agentic coding can
>     speed up a project intially it can also create a lot of technical
>     debt and defects effectively digging the project into a hole it
>     can never get out of. And the same goes for the vibe coder if s/he
>     isn’t careful. Steering is all about finding the many
>     opportunities to keep the model on track and the coder at the
>     steering wheel, on the highway to a successful project and on an
>     arc to personal growth.
>     - This includes steering the model to not get stuck in loops, to
>       work faster, to elicit input in the corrcect moment, to get back
>       on track when things go wrong.
>       <!-- TODO: More on this latter.-->
> 4.  **RAG** - retrieval augmented generation is a powerful technique
>     that allows to use external knowledge sources to augment the
>     model’s capabilities. In the context of agentic coding, RAG can be
>     used to retrieve relevant information from the wiki,
>     documentation, codebase, etc. This can help the model to generate
>     more accurate and relevant code. Most people note that RAG is
>     often unsatisfactory.

### Current Agentic Features + related learning goals

1.  copilot-instructions.md - a markdown file that serves as a guide for
    using copilot to generate code and documentation for the project. It
    includes instructions on how to use copilot effectively, best
    practices, and examples of prompts to use with copilot.
2.  use the ask agents about proposed patches before accepting them.
3.  use of steering to guide the agent to keep it out of loops etc.
4.  frequent use of git commits to support rollbacks.
5.  use of copilot to generate detailed commit messages
6.  prompts files
7.  skills folders
8.  subagents files

### Future Agentic Features:

1.  using feature branch to isolate agentic coding work and to support
    rollbacks.
2.  use of a skill for security audit and for code review to ensure the
    codebase is secure and follows best practices.
3.  use of a skill to generate mermaid charts and diagrams to document
    the codebase and architecture of the project.
4.  use of a skill to generate api documentation like in the starter kit
    but based on `quarto` markdown rather than elevent.
5.  use apis to restrict the context from a long file to just parts the
    model needs to see.
6.  use of contracts to create mocks
7.  use of patterns in testing.
8.  creation of dashboards
9.  using agent to create issues to track bugs and their resolution and
    regressions.
10. create dashboards to track the project’s progress and health.
11. ensure we 20 of tests cover the happy path while 80% of tests cover
    edge cases and paths less traveled. [^2] [^3]

- [Todo App wanted features](Features.qmd):
- [Lessons Learned](Lessons.qmd):

[^1]: TODO: More on this latter

[^2]: can we use a Bayesian optimization approach to explore/exploit the
    codebase to identify find edge cases to test? Think orthogonal
    arrays

[^3]: aren’t there methodologies for discovering and detecting
    combinations of edge cases that create bugs?
