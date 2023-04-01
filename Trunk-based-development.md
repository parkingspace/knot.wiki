
> ### "Branches create distance between developers and we do not want that"
> — Frank Compagner, Guerrilla Games
# Summary

This article explains why trunk based development with monorepos is becoming a popular approach in software development. It will also detail the steps to building a trunk based development workflow, from branching strategies to tooling.

# Why

## mono-repo?

A monorepo is a software development concept where all the code for an organization is stored in a single repository. It can provide several benefits over a multi-repo approach, such as simplified dependency management, easier code reuse, and improved code visibility across teams.

## trunk based development?

Trunk based development is a software development approach where all developers work on the same branch, known as the "trunk". This approach promotes continuous integration and delivery, reduces merge conflicts, and encourages collaboration among team members.
# How

## build a trunk based development workflow

Building a trunk based development workflow involves several key steps, such as identifying the trunk branch, ensuring automated testing and build processes, and determining code review and deployment processes. Teams should also consider tooling options for monitoring and detecting issues such as code quality and performance.

## branch with trunk based development

While all developers work on the trunk branch, it is important to have a branching strategy for feature development or issue tracking. Branches should be kept short-lived and merged back into the trunk branch as soon as possible to avoid conflicts.

## trunk based development with turborepo?

TurboRepo is a tool designed to make managing monorepos easier. It provides features such as high performance indexing and search, dependency analysis, and code review integrations.

## trunk based development with gitflow?

Gitflow is a branching model that can be adapted to work with trunk based development. It involves using a permanent "develop" branch instead of a master branch and maintaining feature or issue branches from it.

## mono-repo with trunk based development?

Combining a monorepo with trunk based development requires careful planning and execution. Teams should establish consistent coding styles and architecture to avoid conflicts or issues with dependencies. Tooling options such as IDEs or automation pipelines should be chosen to ensure high performance and ease of use.

Here's a sample diagram of a monorepo workflow with trunk based development:

```mermaid
graph LR
A[Monorepo] --> B[Trunk branch]
A --> C[Feature/Issue branches]
C --> D{Develop on feature branches}
D --> B
```

# References

[trunkbaseddev](https://trunkbaseddevelopment.com)

# TL;DR

Trunk based development with monorepos is a software development approach that encourages collaboration and continuous integration. Building a trunk based development workflow involves identifying the trunk branch, implementing automated testing and build processes, and determining code review and deployment processes. Teams should use branching strategies to track features or issues, and choose tooling options to ensure high performance and ease of use.