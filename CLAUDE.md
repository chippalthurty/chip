# CLAUDE.md

This file provides guidance for AI assistants (e.g., Claude Code) working in this repository.

## Repository Status

This repository is currently empty and in its initial state. This CLAUDE.md will be updated as the project is built out with actual source code, dependencies, and conventions.

**Remote:** `http://local_proxy@127.0.0.1:45137/git/chippalthurty/chip`
**Owner:** chippalthurty

---

## Git Workflow

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Claude-initiated branches: `claude/<task-id>`

### Commit Messages
- Use imperative mood: "Add feature" not "Added feature"
- Keep the subject line under 72 characters
- Separate subject from body with a blank line when additional context is needed

### Development Flow
1. Create a feature branch from `main`
2. Make changes with focused, atomic commits
3. Push the branch and open a pull request
4. Merge after review

---

## General Conventions (update as project grows)

### Code Style
- Follow the language/framework conventions established in the project
- Run linters and formatters before committing
- Do not commit auto-generated files or build artifacts

### Testing
- Write tests alongside new features
- Ensure all tests pass before pushing
- Aim for meaningful coverage over raw percentage targets

### Security
- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Review dependencies for known vulnerabilities before adding them

---

## For AI Assistants

- **Read before editing:** Always read a file before modifying it
- **Minimal changes:** Only change what is necessary to complete the task
- **No speculative improvements:** Do not refactor or add features beyond what is asked
- **Check existing patterns:** Match the conventions already present in the codebase
- **Confirm destructive actions:** Ask before deleting files, force-pushing, or resetting history
- **Update this file:** When significant project structure or conventions are established, update this CLAUDE.md to reflect the current state

---

*This file was auto-generated on repository initialization and should be updated as the project evolves.*
