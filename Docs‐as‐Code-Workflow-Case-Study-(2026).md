# Purpose / Problem Statement

## Objective

Learn the concepts behind the docs-as-code methodology, and implement end‑to‑end docs‑as‑code practices.

## Motivation

After developing technical content for SaaS/Cloud companies using traditional documentation processes, tools, and workflows for over 20 years, I was intrigued by the idea of producing content like code within a modern documentation ecosystem. 

Professionally, I have often felt like the lone survivor on a content island—working within proprietary, “you can’t touch this” documentation tools—surrounded by a vast ocean of developers sailing smoothly in their state‑of‑the‑art yachts. They build, iterate, and deliver continuously, while the doc team watches from the shoreline, hoping to be invited aboard.

I am a content developer; they are code developers. We should all work together, with aligned tools and workflows, ensuring that the product and the content that enables users to understand and adopt that product evolve as one. When writers and developers share the same ecosystem—Git, branches, PRs, CI/CD, automated checks—reviews, iteration cycles, and deliverables stay synchronized. 

Documentation should evolve at the same pace as code, reviewed and delivered with the same rigor and automation. There’s no reason docs cannot ship on a continuous integration and deployment schedule. There’s no reason developers shouldn’t be able to contribute directly and easily to the docs. And there’s no reason companies should maintain siloed, expensive doc systems that isolate writers from the engineering workflow.

This project is my intentional, hands‑on exploration of documenting in a truly modern way—building documentation with the same tools, workflow, and automation as software, so docs and code can live and evolve together.

## Success Criteria

✔️ Create original technical content in Markdown using a standard editor (Notepad++).<br>
✔️ Implement multiple static site generators (SSGs) to generate doc sites.<br>
✔️ Develop CI and CD pipelines.<br>
✔️ Generate PRs for documentation contributions (to simulate the doc contribution process in a docs-as-code approach).

# Project Scope

## In Scope

* Learn docs-as-code methodology (_Docs Like Code_ by Anne Gentle)<br>
* Learn Git/GitHub workflows (Udemy course, _Git and GitHub for Writers_ by Peter Gruenbaum)<br>
* Build four doc sites using MkDocs, Docusaurus, Hugo, and Jekyll
* Implement CI (build/validate) and CD (deploy to Pages) with GitHub Actions
* Add quality gates: markdown lint, spelling, link checking

## Out of Scope (for now)

* Multi-environment or multi-region deployments
* Containerized builds (Docker)
* Localization 
* Proprietary internal style guides and Vale rulesets
* Role-based access/release branching strategies

# Overview of docs-as-code

_Docs-as-code_ refers to a modern technical documentation methodology where companies treat documentation the same way they treat software—using the same tools, workflows, and automation to produce, review, and publish content. 

## Why docs-as-code?

In a docs-as-code ecosystem, _writing parallels coding_. Writers branch, commit, build, test, and submit PRs, just like developers do. By treating docs as code, you open up possibilities for automation, continuous integration, continuous delivery, and rapid, reliable publishing. Documentation updates can flow automatically to a staging or production environment the moment a PR is merged, ensuring the content stays aligned with the codebase. 

## Alignment with Agile workflows

In modern Agile environments, documentation __must__ be included in the team’s Definition of Done (DOD). Using the same workflows for docs and code makes this possible. When both writers and developers share Git-based workflows, PR reviews, and automated validation, everyone works in sync and documentation naturally evolves alongside the code.

## Breaking down documentation silos

Traditional documentation often lives in isolated systems (“documentation silos”), with proprietary tools that only writers know how to use. Docs-as-code eliminates that divide. Using GitHub or similar platforms lets writers and developers work side-by-side, using shared tools, shared processes, and shared visibility.

When documentation is built through the same CI/CD pipeline as the product itself, using linting, link checking, automated testing, and incremental improvement, teams produce content that matches the technical accuracy, pace, and quality expected by the developers consuming the docs.

# Environment & Terminology

## Docs-as-Code Environment

In a docs-as-code environment, documentation is treated like software:

* Doc source files are stored in a version control system (such as Git).
* Docs are written in a lightweight markup language (such as Markdown, reStructuredText or RST, or AsciiDoc).
* Docs are created and edited using a standard editing tool, such as NotePad++ or a Visual Studio Code extension.
* Docs are reviewed using Pull Requests (PRs).
* Docs are built using:
  * **Continuous Integration (CI)** pipelines, which runs checks (linting, link validation, style rules, and metadata checks) on the content.
  * **Continuous Delivery (CD)** pipelines, which publishes the updated docs to the live site.
  * **Static Site Generators (SSGs)**, tools that turn simple text files into fully structured, styled websites.
* Docs are published automatically with little to no human intervention.

## Docs-as-code terminology

|Term           |Description|
|:--------------|:-----------------------|
|branch         |Parallel version of a repo within the repo that does not affect the primary or main branch. You can freely work in a branch without affecting the live version. After you make changes, you can merge your branch into the main branch to publish your changes.|
|clone          |Copy of a repo that lives on your local drive instead of on a website's server.|
|commit         |Point-in-time snapshot of a repo.|
|Docs-as-code   |Modern technical documentation methodology where companies treat documentation the same way they treat software—using the same tools, workflows, and automation to produce, review, and publish content.              |
|Git            |              |
|Markdown       |   |
|Static Site Generators (SSGs)|   |
|Pull Requests (PRs)|         |
|CI             |
|CD             |
|DocOps         |
|Repo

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