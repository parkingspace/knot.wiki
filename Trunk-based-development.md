
> ### "Branches create distance between developers and we do not want that"
> — Frank Compagner, Guerrilla Games

# Why and when?

## Why to do trunk based development?

1. Speed up development: With all developers working on the same branch, trunk based development can speed up development cycles, allowing teams to deliver features and bug fixes more quickly.

2. Reduce risk: By integrating code changes frequently, teams can reduce the risk of merge conflicts or issues with dependencies, making it easier to identify issues and fix them quickly.

3. Promote collaboration: Trunk based development encourages collaboration among team members, as all developers work on the same codebase. This can lead to better code quality and faster development cycles.

4. Simplify release management: With a single branch for all code changes, release management becomes simpler and less error-prone. Teams can ensure that the codebase is always in a releasable state, reducing the risk of issues in production.

5. Reduce technical debt: By integrating code changes frequently, teams can prevent technical debt from building up over time. This ensures that the codebase remains clean and maintainable, making it easier to add new features or make changes in the future.

## When to do trunk based development?

Trunk based development is suitable for teams that want to improve their software development process by delivering features and bug fixes more quickly, reducing merge conflicts, promoting collaboration, and simplifying release management. Other factors that make trunk based development a good fit include:

1. Large teams: Trunk based development works well for large teams that have multiple developers working on the same codebase.

2. Agile methodologies: Trunk based development is well-suited to agile methodologies, such as Scrum, Kanban, or Lean.

3. Small code changes: Trunk based development works best when developers make small code changes frequently, rather than large, infrequent changes.

4. Continuous integration and delivery: Trunk based development requires continuous integration and delivery to ensure that code changes are tested and delivered quickly.

# Principles

1. Continuous integration: Trunk based development requires teams to integrate their code frequently, ideally multiple times per day. This helps to reduce the risk of merge conflicts and ensures that the codebase is always in a releasable state.

2. Keep branches short-lived: While teams can create feature branches for specific features or issues, these branches should be kept short-lived and merged back into the trunk branch as soon as possible. Long-lived branches can lead to merge fatigue, making it harder to integrate code into the main branch.

3. Encourage collaboration: With all developers working on the same branch, trunk based development encourages collaboration among team members. Teams can review each other's code, provide feedback, and identify issues more quickly.

4. Automate testing and deployment: With continuous integration in place, it is essential to automate testing and deployment processes to ensure that code changes are tested and delivered quickly.

5. Monitor and measure: Teams should monitor code quality and performance, using tools such as code analysis or observability platforms. This helps to identify issues early and ensures that the codebase remains stable and maintainable.

# Rules to follow

1. Integrate code frequently: Code should be integrated frequently, ideally multiple times per day. This ensures that code changes are small and easy to merge, reducing the likelihood of merge conflicts.

2. Keep the trunk branch releasable: The trunk branch should always be in a releasable state, with all tests passing and any build or deployment issues resolved. This ensures that the codebase is always ready for release.

3. Keep branches short-lived: While teams can create feature branches for specific features or issues, these branches should be kept short-lived and merged back into the trunk branch as soon as possible. Long-lived branches can lead to merge fatigue, making it harder to integrate code into the main branch.

4. Use feature toggles: Feature toggles can be used to enable or disable functionality without having to merge back code changes. This can help to reduce the risk of breaking changes and make it easier to roll back changes if needed.

5. Monitor and measure: Teams should monitor code quality and performance, using tools such as code analysis or observability platforms. This helps to identify issues early and ensures that the codebase remains stable and maintainable.

6. Practice code reviews: Code reviews are an essential part of trunk based development, providing an opportunity for team members to review each other's code, provide feedback, and identify issues more quickly.

7. Automate testing and deployment: With continuous integration in place, it is essential to automate testing and deployment processes to ensure that code changes are tested and delivered quickly.

# Naming branches

Naming branches is an important part of trunk based development, as it helps to identify the purpose of each branch and its relation to the trunk branch. Here are some guidelines for naming branches in a trunk based development environment:

1. Use descriptive names: Branch names should be descriptive and easy to understand, so that team members can quickly identify the purpose of each branch. Use names that convey information about the feature or issue being addressed.

2. Follow a consistent naming convention: Consistency is important when naming branches, as it helps to make the branch structure easier to follow. Consider using a naming convention that includes information such as the type of branch (feature or bugfix), the ID of the issue being addressed, and the name of the developer working on the branch.

3. Avoid long branch names: While descriptive names are important, it's also important to keep branch names concise. Avoid using overly long names that may be difficult to remember or type.

4. Use slashes to show hierarchy: If your project has a complex branch structure with multiple levels of branching, consider using slashes to show the hierarchy of branches. For example, a feature branch for a specific feature may be named "feature/add-new-functionality", indicating that it is a feature branch and that it is related to a specific functionality.

5. Don't use special characters: Avoid using special characters, such as spaces, underscores, or hyphens, in branch names. These can cause issues when working with some tools and can make branch names difficult to read.

# Workflow

```mermaid
%%{ init: { 'flowchart': { 'curve': 'basis' } } }%%
flowchart TD;
  classDef devColor fill:#bfd6ff,stroke:#bfd6ff;
  classDef ciColor fill:#dce8e0,stroke:#dce8e0;
  classDef opColor fill:#f7eeb7,stroke:#f7eeb7;
  classDef feColor fill:#f5e0ff,stroke:#f5e0ff;

  subgraph Development
    A1[Create Branch]:::devColor --> A2(Checkout):::devColor;
    A2 --> A3(Code Changes):::devColor;
    A3 --> A4{fas:fa-vial Unit Tests}:::devColor;
    A4 -->|Pass| A5[Create Pull Request]:::devColor;
    A4 -->|Fail| A3;
    A5 --> A6{fas:fa-code-branch Code Review}:::devColor;
    A6 -->|Approved| A7(Merge to Main):::devColor;
    A6 -->|Changes Requested| A5;
    A7 --> A8[Build & Deploy to Dev]:::devColor;
  end

  subgraph CI/CD
    B1[Github Actions: Build & Test]:::ciColor --> B2{Pass or Fail?}:::ciColor;
    B2 -->|Pass| B3[Deploy to Staging];
    B2 -->|Fail| B4[Notify Developers];
    B3 --> B5[Manual Testing]:::devColor;
    B5 --> B6{Pass or Fail?}:::ciColor;
    B6 -->|Pass| B7[Deploy to Production];
    B6 -->|Fail| B4;
   
    style B3 fill:#ceebd9;
    style B4 fill:#ffa09e;
    style B5 fill:#6CB6FF;
    style B7 fill:#b7f7ad;
  end

  subgraph Operations
    C1[fas:fa-chart-line Monitor Performance]:::opColor --> C2[fas:fa-comments Collect Feedback]:::opColor;
    C2 --> C3[fas:fa-wrench Make Improvements]:::opColor;
  end

  subgraph Feedback Loop
    D1[fas:fa-user User Feedback]:::feColor --> D2[fas:fa-clipboard-list Product Backlog]:::feColor;
    D2 -->|Prioritize| D3{fas:fa-calendar-alt Sprint Planning}:::feColor;
    D3 --> D4[Development]:::devColor;
  end

  A8 --> B1;
  B4 --> C1;
  C3 --> D1;
```
# TL;DR

Trunk based development with monorepos is a software development approach that encourages collaboration and continuous integration. Building a trunk based development workflow involves identifying the trunk branch, implementing automated testing and build processes, and determining code review and deployment processes. Teams should use branching strategies to track features or issues, and choose tooling options to ensure high performance and ease of use.

# References

[trunkbaseddev](https://trunkbaseddevelopment.com)
