# 🤖 AI Agent Coding Guide for MetaGPT

Welcome, AI Coding Assistant! This guide provides context and standards to help you contribute effectively to the MetaGPT repository.

## 🏗️ Architecture Overview
MetaGPT is a multi-agent framework based on the concept of "Software Company as a Service".
- **Roles**: Located in `metagpt/roles/`. Each role (Product Manager, Architect, Engineer, etc.) has specific behaviors.
- **Actions**: Located in `metagpt/actions/`. Atomic tasks performed by roles.
- **Environment**: Located in `metagpt/environment/`. Manages role interactions and message bus.
- **Memory**: Located in `metagpt/memory/`. Handles role-specific and shared message history.

## 🛠️ Coding Standards
- **Pydantic V2**: We use Pydantic for data validation and settings.
- **Async/Await**: MetaGPT is fully asynchronous. Use `asyncio` for I/O operations.
- **Logging**: Use `metagpt.logs.logger` instead of standard `print()`.
- **Type Hinting**: Mandatory for all new functions and classes.

## 🧪 Testing
- Tests are located in `tests/`.
- Use `pytest` for running tests.
- Always include unit tests for new actions or roles.

## 📚 Documentation
- Docstrings should follow the **Google Style**.
- Update `docs/` if you change core logic or add new features.

## 🎯 Key Focus Areas
- **Reliability**: Ensure agents handle API failures gracefully.
- **Extensibility**: Follow the Role/Action abstraction for new capabilities.
- **Performance**: Minimize unnecessary LLM calls and token usage.

---
*This guide was initiated to support the collaborative growth of MetaGPT with AI assistance. (Resolves #2045)*
