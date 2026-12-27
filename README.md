# Piccalilli

Piccalilli is to be an engine for infrastructure written in [Pkl](https://pkl-lang.org): it plans a program's changes and applies them through Terraform providers.

> Nothing is implemented yet. Version 0.0.0 holds the crate's name while the design is worked out here.

It would read the programs that [Brinery](https://github.com/radiosilence/brinery) evaluates, and do the part that Pulumi or OpenTofu does otherwise: the dependency graph, the state, and the order in which resources are created, replaced and deleted.

## Why

A provider already works out the difference between what exists and what is wanted. What remains is a graph and a state file, which can be one static binary with no language runtime beside it. Pulumi does this well today, so Brinery and [Halfsour](https://github.com/radiosilence/halfsour) come first.

## Licence

MIT; see [LICENSE](LICENSE).
