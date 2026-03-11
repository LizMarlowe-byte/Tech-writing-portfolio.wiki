# Purpose

Learn the concepts behind the docs-as-code methodology, and implement end‑to‑end docs‑as‑code practices.

# Plan of Action

**_Learning_**:

✔️ To learn the concepts behind the docs-as-code methodology, read _Docs Like Code_ by Anne Gentle.<br>
✔️ To learn Git/GitHub workflows, took the Udemy course, _Git and GitHub for Writers_ by Peter Gruenbaum.<br>
✔️ To implement the docs-as-code step-by-step workflows, developed prompts for MS 365 Co-Pilot.

**_Implementation_**:

✔️ Created original technical content in Markdown using a standard editor (Notepad++).<br>
✔️ Implemented multiple static site generators (SSGs) to generate doc sites.<br>
✔️ Developed CI and CD pipelines.<br>
✔️ Generated PRs for documentation contributions (to simulate the doc contribution process in a docs-as-code approach).

# What is Docs-as-Code?

Docs-as-Code refers to a modern technical documentation methodology where companies treat documentation like code, using the same tools and processes to manage their documentation as they do their code.

In a docs-as-code environment, documentation is treated like software:

* Doc source files are stored in a version control system (such as Git).
* Docs are written in a lightweight markup language, such as Markdown, RST, or  and created and edited using a standard, free or inexpensive editing tool.
* Doc artifacts are bulit automatically.
* Automated tests (such as linters) run on the docs, checking and fixing broken links, spelling, style issues, etc.
* A trusted set of reviewers reviews the docs.
* Docs are published automatically with little to no human intervention.


# Why Docs-as-Code?

The main concept behind the docs-as-code methodology is that _writing parallels coding_. 

To treat docs as code, you use developer tools and workflows. Contributors create and review source content in a Git-based repository, automatically run tests and build artifacts, and publish the artifacts without little to no human intervention. Collaborative docs-as-code processes and tools work for both open source and enterprise docs. By treating docs as code, you open up possibilities for automation, continuous integration, deployment to web servers, and around-the-clock updated documentation support.

## Developer and writer collaboration

The docs-as-code ecosystem brings developers and writers closer together. You dissolve any real or imagined boundaries between the two roles. 

In a software world where Agile is often the way product teams produce software, the docs _must_ be included in the definition of done. To get to that definition, it makes sense to use the same tools and workflows to develop and build both the documentation and the code.

GitHub and similar code systems avoid _documentation ghettos_ because writers use the same tools that developers use. By adopting software techniques, such as continuous integration, automated testing, and incremental improvement for docs, you get docs that are on par with the code itself. In addition, you gain respect from those who value technical accuracy above all else, such as app developers who consume your API docs. Keeping docs and code together also saves time and keeps context-switching to a minimum.

## Docs-as-code framework

In a docs-as-code framework:



## Docs-as-code goals

When you treat docs as code, you accomplish the following goals:

|Goal           |Description|
|:--------------|:-----------------------|
|Distribute contributions |              |
|Developer                |              |
|Professional   |   |
|Expert         |   |
|Enterprise     |  |

# At-a-Glance

* **What I built**: Four separate documentation sites using MkDocs, Docusaurus, Hugo, and Jekyll:
   * **MkDocs** → <https://lizmarlowe-byte.github.io/docs-as-code-portfolio-mkdocs/>
   * **Docusaurus** → <https://lizmarlowe-byte.github.io/docs-as-code-portfolio-docusaurus/>
   * **Jekyll** → <https://lizmarlowe-byte.github.io/docs-as-code-portfolio-jekyll/>
   * **Hugo** → <https://lizmarlowe-byte.github.io/docs-as-code-portfolio-hugo/>
* **Automation**: 
  * GitHub Actions for CI (build/validate)
  * CD (deploy to Pages)
  * Quality gates (markdown lint, spelling, link check).
* **Outcome**: Fully automated pipelines per repo (green builds and deployments)

**Main portfolio site**: <https://lizmarlowe-byte.github.io/Tech-writing-portfolio/><br>
**Portfolio repository**: <https://github.com/LizMarlowe-byte/Tech-writing-portfolio>



# Architecture (End-to-End)

# Repos & Pipelines