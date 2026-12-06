# Building and deploying services with two monorepos

@zekramu proposes keeping every microservice in one Git repository and the platform’s deployment configuration and infrastructure as code in another. The interesting part is how a change crosses that boundary. A service can be built once, then an automated Git change can record which version an environment should run. The earlier post frames this as a design choice for teams building a platform and cautions against creating more services than the team needs. [Source and context](../raw/zekramu-platform-architecture.md)

## Follow one release

Imagine fixing a rounding error in a billing service. In this wiki example, the application repository holds the fix and its tests. Once the checks pass, the build publishes a container image to an internal registry. Promotion updates the staging configuration in the infrastructure repository with the image’s digest, an identifier for those exact contents. A GitOps controller reads that configuration and brings staging into line with it. Later, production can reference the same digest. The Git history can now answer two different questions: which change fixed rounding, and when did production request the fixed version?

```mermaid
flowchart TD
    App["Billing fix in application repo"] --> CI["Test and build affected code"]
    CI --> Store["Publish image to artifact store"]
    Store --> Promote["Record image digest in infrastructure repo"]
    Promote --> Sync["GitOps controller reads desired version"]
    Sync --> Env["Staging runs the image"]
    Store -->|Image contents| Env
```

## What makes the layout workable

- **Fast feedback.** The author puts formatting, custom lint rules, and policy checks written in Rego close to the developer, before commit. CI then selects checks based on what changed. A billing-only edit may need a narrow test run. A shared library edit can affect several services, so selection needs to account for dependencies.
- **Reusable builds.** Local and remote caches let developers and CI reuse work when build inputs match. Nix, Bazel, and Buck2 are examples the author gives. Caching and change detection solve different problems: one reuses a result, and the other decides which results are needed.
- **A common artifact store.** The post proposes an internal proxy for software supply-chain management. For example, routing package downloads through one internal endpoint gives a team a place to track which dependencies its builds consume. Registry layout and promotion approval rules are implementation choices the post leaves open.
- **Tools for recurring edits.** Repository utilities give agents a predictable way to perform common tasks. In the billing example, a command that updates a service’s image digest can encode where each environment keeps that setting. This is a platform-scale application of Cred’s advice to give an agent the tools and context for its job. [Related wiki entry](agent-workspace.md)
