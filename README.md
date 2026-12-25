# TooHak — TypeScript quiz backend

[Project overview](https://ammarhannun.github.io/projects/toohak.html) · [Portfolio](https://ammarhannun.github.io/)

A source-code snapshot of a collaborative Node.js/Express backend for a multiplayer quiz application.

## What's implemented in the published source

- Account registration, login, profile updates and token/session helpers.
- Creating and editing quizzes, questions and answer choices.
- Quiz-session lifecycle, player participation, results and chat handlers.
- REST routes and structured API errors.
- Data-store helpers, Redis integration and selected echo tests.

## Repository status

The published files are a **partial source snapshot**. A package manifest, dependency lockfile, TypeScript configuration and the `swagger.yaml` referenced by `server.ts` are not included. It cannot currently be installed and launched from this checkout alone.

Restore those files from the original team repository to make it reproducible. The code includes JWT helpers and session logic; their presence is not a claim that this historical snapshot is ready for production deployment.
