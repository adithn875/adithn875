<h1 align="center">Adith N K</h1>

<p align="center">
  <b>Functional programmer · OCaml contributor · Building tools that find work worth doing</b><br/>
  Bengaluru, India · Open to remote and India-based roles
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/adith-nk/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white" /></a>
  <a href="https://x.com/adithnk07"><img src="https://img.shields.io/badge/X-000000?logo=x&logoColor=white" /></a>
  <a href="mailto:adithnk07@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white" /></a>
</p>

---

## About

I'm a 2026 AI & Data Science graduate who found functional programming and made OCaml my focus. I care about software where **correctness matters as much as shipping**: small, typed, well-specified systems that are easy to reason about and hard to break.

I work in public. My OCaml contributions are merged or reviewable upstream, my projects are open, and I write about the climb under **#OCamlJourney**.

## What I'm building

### [`ocaml-opportunity-agent`](https://github.com/adithn875/ocaml-opportunity-agent)
An agent that finds OCaml jobs, internships, gigs and contracts, scores each one for relevance, and sends me a daily digest. The OCaml ecosystem is small and its opportunities are scattered, so I built the tool to find them instead of refreshing a dozen sites.

```mermaid
flowchart LR
    A[Scheduled run<br/>GitHub Actions] --> B[Collectors<br/>Python]
    B --> C[(SQLite<br/>dedupe + history)]
    C --> D[Relevance scorer<br/>OCaml, deterministic]
    D --> E[LLM scoring<br/>OpenAI-compatible API]
    E --> F[Daily digest<br/>Telegram]
```

**Design choices**
- **Deterministic core, LLM at the edge.** A pure OCaml scorer does the first pass, so results are reproducible and testable. The LLM only refines what the scorer lets through.
- **Boring, durable infrastructure.** SQLite for state and GitHub Actions for scheduling, so there are no servers to babysit.
- **Built to be read.** The collection layer is separate from the scoring layer, and each part can be swapped or tested alone.

## Open-source contributions

| Repo | PR | Change |
|---|---|---|
| `ocaml/ocaml` | [#15446](https://github.com/ocaml/ocaml/pull/15446) | Fixed a toplevel bug where `#remove_directory "+dir"` did not remove the expanded path from the load path |
| `ocaml/ocaml` | [#14851](https://github.com/ocaml/ocaml/pull/14851) | Clarified the `List.find_opt` / `ListLabels.find_opt` docs and examples |
| `ocaml/ocaml` | [#14855](https://github.com/ocaml/ocaml/pull/14855) | Fixed a documentation typo in `Option.is_some` |
| `ocaml/odoc` | [#1533](https://github.com/ocaml/odoc/pull/1533) | Documented running `odoc_driver` through `dune exec` |
| `ocaml/ocaml.org` | [#3681](https://github.com/ocaml/ocaml.org/pull/3681) | Added AWS and its use of OCaml-based HOL Light to the industrial users listing |

I'm working through "good first issue" backlogs across the compiler, dune, opam, odoc and ocaml.org, and moving from documentation fixes toward compiler and tooling changes.

## Earlier work

- **[`road-to-jane-street`](https://github.com/adithn875/road-to-jane-street)**: a spec-first verified limit order book in OCaml 5.3. The matching spec, invariants, ADRs and CI are in place, and the design centers on a pure functional core with price-time priority and conservation properties checked by QCheck.
- **Data work**: a global income inequality analysis (R² = 0.82) and a stock data pipeline.

## How I work

- **Specify before I implement.** I write the invariants down first, then the tests, then the code.
- **Small, reviewable changes.** My upstream PRs are narrow and easy to merge.
- **Make illegal states unrepresentable.** I use types and pure functions so the compiler catches what reviewers shouldn't have to.
- **Document decisions.** If a choice mattered, it gets an ADR or a commit message that explains why.

## Teaching

I've taught OCaml to students from the **University of Pennsylvania** and the **Colorado School of Mines**, building intuition first (recursion, pattern matching, data types, modules) and syntax second. Explaining a concept clearly is the fastest way to find out whether I understand it.

## Stack

![OCaml](https://img.shields.io/badge/OCaml-EC6813?logo=ocaml&logoColor=white)
![Dune](https://img.shields.io/badge/Dune-EC6813)
![QCheck](https://img.shields.io/badge/QCheck-EC6813)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

## Activity

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=adithn875&show_icons=true&theme=transparent&hide_border=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=adithn875&layout=compact&theme=transparent&hide_border=true" />
</p>

## Looking for

A team where correctness is part of the culture. That means OCaml and functional-programming shops first, such as Tarides and Jane Street, plus software and data roles where careful engineering is valued. If you're hiring, or you maintain something in the OCaml ecosystem and want a hand, my inbox is open: **adithnk07@gmail.com**
