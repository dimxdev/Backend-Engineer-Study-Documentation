**English** | [Bahasa Indonesia](README.id.md)

# Backend Engineer Study Documentation

A set of study notes written while learning backend engineering with Go. Each note is a standalone Markdown file that explains one topic with analogies, tables, and Go code examples, so it can be reread later as a reference. The notes themselves are written in Indonesian.

The notes are grouped into phases of a learning roadmap. Two phases are written so far (8 notes, about 15,000 words in total). This is a documentation repository: there is nothing to build or run, and the Go snippets are examples inside the notes, not a runnable project.

## Contents

### Phase 0: Foundations (`Fase 0 - Fondasi/`)

| Note | Topic |
|---|---|
| Fase 0.1 - Struktur Data Dasar | The six basic data structures (array, linked list, stack, queue, hashmap, tree): an analogy, strengths and weaknesses of each, and where each shows up in Go backends |
| Fase 0.2 - Kompleksitas Big-O | Big-O notation for time and space: O(1), O(log n), O(n), O(n²), a visual comparison, and what Big-O is actually used for |
| Fase 0.3 - Git dan GitHub Workflow | Branching, pull requests, and merge conflicts, including branch naming conventions and how to resolve a conflict |
| Fase 0.4 - OOP dan SOLID | OOP in Go without classes (encapsulation, abstraction, composition, polymorphism) and the five SOLID principles |

### Phase 1: HTTP and REST API Mastery (`Fase 1 - HTTP & REST API Mastery/`)

| Note | Topic |
|---|---|
| Fase 1.1 - HTTP Fundamentals | Methods and idempotency, status codes, headers, body formats, cookies and sessions, plus short bonus sections on GraphQL and the HTTP QUERY method |
| Fase 1.2 - Prinsip Desain REST API | Resource naming, versioning, pagination (offset and cursor), filtering and sorting, with Gin examples |
| Fase 1.3 - Request Validation dan Error Handling | Three levels of validation, a standard error response format, centralized error handling with middleware, custom and cross-field validators, sanitization, and nested structs |
| Fase 1.4 - API Documentation OpenAPI Swagger | OpenAPI versus Swagger, generating docs from comments in Go with `swaggo/swag`, serving Swagger UI in Gin, and a comparison with other frameworks |

## How the notes are organized

Every note follows the same layout: a short description, an overview table, numbered sections with an analogy first and then the technical detail, and a conclusion. The code examples use Go, mostly with the Gin framework.

## How to use

Clone the repository and open the Markdown files in any editor or on GitHub, in the order of the phase numbers (0.1 to 1.4).

```bash
git clone https://github.com/dimxdev/Backend-Engineer-Study-Documentation.git
```

## Context

Personal learning notes, started in September 2026 as part of a backend engineering roadmap.
