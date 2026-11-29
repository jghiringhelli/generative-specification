---
layout: default
title: Gate library
parent: The Method
nav_order: 4
permalink: /quality-gates/
description: "The open community library of structured quality gates for Generative Specification: one YAML file per gate, mapped to a rubric property, with a schema and a contribution path."
---

# The gate library

An open, community-contributed library of quality gates: deterministic, non-LLM checks that turn a written rule into something the build can refuse. Each gate is one YAML file, mapped to a [rubric](/method/rubric/) property, validated against a shared schema.

The library now lives in its own repository, [pragma-works/quality-gates](https://github.com/pragma-works/quality-gates), with 103 gates, one schema and a validator. The table at the end of this page is the earlier copy kept on this site and is no longer updated by hand.

- [Browse the gates](https://github.com/pragma-works/quality-gates/tree/master/gates) (one file per gate)
- [The schema](https://github.com/pragma-works/quality-gates/blob/master/schema.json) every gate must satisfy
- [The registry index](https://github.com/pragma-works/quality-gates/blob/master/index.json) (machine-readable)
- [How to contribute a gate](https://github.com/pragma-works/quality-gates/blob/master/CONTRIBUTING.md), by pull request or issue

For how gates fit the method, and the standard tools behind each property, see [Quality gates](/method/gates/).
