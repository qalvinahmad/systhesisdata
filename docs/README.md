# Synthetic Data Factory documentation

A tool for people who build training data with language models: you describe a pipeline as a typed graph, run it under a hard budget, have an AI judge the results, and keep every dataset as a version with its full origin. It is written in Rust and runs on your own computer. The live site is a demo that replays recorded runs against a simulated provider, not an AI model and not the full program.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://synthetic-data-factory-gamma.vercel.app) in a browser.
- Watch the [promo video](https://synthetic-data-factory-gamma.vercel.app/showcase/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Visual pipeline editor and TOML file that stay in sync
- Typed connections checked before anything runs
- Hard budget reserved before each paid request
- Stop and continue without paying for the same answer twice
- AI judging with rubric scores and position bias measurement
- Dataset versions with diff, origin and restore
- Quality report with duplicates, text variety and test data overlap
- Works with Anthropic, OpenAI-compatible and Ollama providers, tested only against a simulated one
- Editor usable from the keyboard, in Indonesian and English

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | Developer Tools |
| Platforms | Web, Linux |
| Built with | Rust, WebAssembly, leptos, axum, Tokio, SQLite, toml, Playwright |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
