
> ### "Branches create distance between developers and we do not want that"
> — Frank Compagner, Guerrilla Games

# How

## How to build a trunk based development workflow?

Building a trunk based development workflow involves several key steps, such as identifying the trunk branch, ensuring automated testing and build processes, and determining code review and deployment processes. Teams should also consider tooling options for monitoring and detecting issues such as code quality and performance.

## How to branch with trunk based development?

While all developers work on the trunk branch, it is important to have a branching strategy for feature development or issue tracking. Branches should be kept short-lived and merged back into the trunk branch as soon as possible to avoid conflicts.

## How to do trunk based development with turborepo?

TurboRepo is a tool designed to make managing monorepos easier. It provides features such as high performance indexing and search, dependency analysis, and code review integrations.

## How to do trunk based development with gitflow?

Gitflow is a branching model that can be adapted to work with trunk based development. It involves using a permanent "develop" branch instead of a master branch and maintaining feature or issue branches from it.

## How to mono-repo with trunk based development?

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