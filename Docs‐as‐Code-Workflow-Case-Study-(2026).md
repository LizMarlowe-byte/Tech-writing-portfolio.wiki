# Purpose / Problem Statement

## Objective

Learn the concepts behind the docs-as-code methodology, and implement end‑to‑end docs‑as‑code practices.

## Motivation

After developing technical content for SaaS/Cloud companies using traditional documentation processes, tools, and workflows for over 20 years, I was intrigued by producing content like code in a modern documentation ecosystem. 

Professionally, I have often felt like the sole survivor on my own content island with my doc group's own, proprietary, "you can't touch these" tools, surrounded by a vast ocean of developers hammering and sculpting away on their masterpieces in their state-of-the-art yachts, while we try to catch a glimpse now and again and remind them that we're here and need to be invited sometimes to the party.

I am a content developer; they are code developers. Let all of us developers work together, in a similar way, making sure that the product and the content that enables and empowers users to use the product are one. Let's use the same tools, processes, and workflows so we can synchronize reviews, iterations, and deliverables. 

Documentation should evolve at the same pace as the code, reviewed and delivered using the same workflows, tools, and automation. There’s no reason docs cannot ship on a continuous integration and deployment schedule. There’s no reason developers shouldn’t be able to contribute directly and easily to the documentation. And there’s no reason companies should maintain siloed, expensive documentation systems that isolate writers from the teams they work with most closely.

This project is my intentional, hands‑on exploration of documenting in a truly modern way—building documentation with the same rigor, tools, and automation as software, so docs and code can live and evolve together.

## Success Criteria

✔️ Creat original technical content in Markdown using a standard editor (Notepad++).<br>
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

# Overview

Docs-as-code refers to a modern technical documentation methodology where companies treat documentation like code, using the same tools and processes to manage their documentation as they do their code. In docs-as-code, _writing parallels coding_. Collaborative docs-as-code processes and tools work for both open source and enterprise docs. 

## Docs-as-code Environment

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

## Why docs-as-code?

By treating docs as code, you open up possibilities for automation, continuous integration, deployment to web servers, and around-the-clock updated documentation support.

The docs-as-code ecosystem brings developers and writers closer together. Any real or imagined boundaries are dissolved between the two roles. 

In a software world where Agile is often the way product teams produce software, the docs _must_ be included in the definition of done. To get to that definition, it makes sense to use the same tools and workflows to develop and build both the documentation and the code.

GitHub and similar code systems avoid _documentation ghettos_ because writers use the same tools that developers use. By adopting software techniques, such as continuous integration, automated testing, and incremental improvement for docs, you get docs that are on par with the code itself. In addition, you gain respect from those who value technical accuracy above all else, such as app developers who consume your API docs. Keeping docs and code together also saves time and keeps context-switching to a minimum.

## Docs-as-code goals

When you treat docs as code, you accomplish the following goals:

|Goal           |Description|
|:--------------|:-----------------------|
|Distribute contributions |              |
|Developer                |              |
|Professional   |   |
|Expert         |   |
|Enterprise     |  |

## Docs-as-code terminology

|Term           |Description|
|:--------------|:-----------------------|
|Docs-as-code   |              |
|Git            |              |
|Markdown       |   |
|Static Site Generators (SSGs)|   |
|Pull Requests (PRs)|         |
|CI             |
|CD             |
|DocOps         |
|Repo

# Environment & Key Concepts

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