# Contributing to Overchat

Thanks for your interest in contributing! This document describes how to set up the project, follow its conventions, and submit changes.

## Getting started

1. Fork and clone the repository.
2. Make sure you have the prerequisites listed in the [README](README.md): .NET SDK 11, Node.js LTS, and Docker Desktop (WSL2).
3. Start the local infrastructure:

   ```bash
   docker compose up -d
   docker compose ps
   ```

4. Wait for all services to become `healthy` before running anything against them.

## Project conventions

- **Central Package Management:** add NuGet versions to `Directory.Packages.props`, never directly in individual `.csproj` files.
- **Shared build settings:** common properties live in `Directory.Build.props` (nullable reference types, implicit usings, warnings as errors, analyzers).
- **Formatting:** follow `.editorconfig`. Run `dotnet format` before committing.
- **Architecture decisions:** record any relevant technical decision as an ADR in `docs/adr/` using the existing template.
- **Documentation:** update the README when your change affects setup, behavior, or architecture.

## Development workflow

1. Create a branch from `main` with a descriptive name (e.g., `feat/chat-command-endpoint`).
2. Keep changes focused and consistent with the existing style.
3. Add or update tests that cover the new behavior.
4. Make sure the build and tests pass locally:

   ```bash
   dotnet build
   dotnet test
   ```

5. Update documentation and ADRs when applicable.
6. Open a pull request describing what changed, why, and how it was validated.

## Commit messages

Follow standard Git style:

- Separate the subject from the body with a blank line.
- Limit the subject line to about 50 characters.
- Capitalize the subject line.
- Do not end the subject line with punctuation.
- Use the imperative mood (e.g., "Add message endpoint", not "Added").
- Wrap the body at 72 characters and keep it short and useful.

## Definition of done

A change is ready when:

- Build and tests pass in the pipeline.
- Tests cover the new behavior (unit and, when applicable, integration).
- Logs, metrics, and traces exist for the new flow.
- Relevant decisions are recorded in an ADR.
- README or documentation is updated.

## Reporting issues

When opening an issue, include:

- A clear description of the problem or suggestion.
- Steps to reproduce (for bugs).
- Expected versus actual behavior.
- Environment details (.NET SDK version, Docker version, OS).
