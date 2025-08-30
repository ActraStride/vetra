# Vetra

**Vetra** is a command-line tool and TUI (Terminal User Interface) for managing **development workflows, coding sessions, and Git issue handling** in an organized and productive manner.

Built with Clean Architecture and Domain-Driven Design principles, Vetra separates business logic, infrastructure, and user interface layers for maximum maintainability and extensibility.

## 🎯 Features

- **Development Session Management**: Track and organize your coding sessions with automatic time logging
- **Git Integration**: Seamless workflow with branches, issues, and commit management
- **Flexible Interfaces**: Both CLI and interactive TUI modes available
- **Export Capabilities**: Generate reports and documentation from your development sessions
- **Clean Architecture**: Modular design following DDD principles for easy extension and maintenance

## 📂 Project Structure

```bash
vetra/
├── src/vetra/
│   ├── main.py              # Entry point (CLI/TUI launcher)
│   ├── cli/                 # CLI interface with Typer
│   ├── tui/                 # Terminal User Interface components
│   ├── domain/              # Business logic and domain models
│   ├── infrastructure/      # Persistence, exporters, and database
│   ├── config/              # Configuration and settings
│   └── utils/               # Shared utilities
├── tests/                   # Unit and integration tests
├── docs/                    # Documentation
├── pyproject.toml           # Project configuration
├── README.md
└── Dockerfile
```

## 🛠️ Installation

### Prerequisites
- Python 3.8+
- Poetry (recommended) or pip
- Git

### Install with Poetry
```bash
git clone https://github.com/ActraStride/vetra.git
cd vetra
poetry install
```

### Install with pip
```bash
git clone https://github.com/ActraStride/vetra.git
cd vetra
pip install -e .
```

## 🚀 Usage

### Command Line Interface
```bash
# Start a development session for a specific issue
vetra start --issue 123

# List active sessions
vetra list

# End current session
vetra stop

# Export session data
vetra export --format markdown --output report.md
```

### Terminal User Interface
```bash
# Launch interactive TUI
vetra tui
```

### Configuration
```bash
# Initialize configuration
vetra config init

# Set default Git repository
vetra config set repository /path/to/repo

# Configure export preferences
vetra config set export.format markdown
```

## 🏗️ Architecture

Vetra follows **Clean Architecture** and **Domain-Driven Design** principles:

- **Domain Layer**: Core business logic independent of external concerns
- **Infrastructure Layer**: Database persistence, Git integration, file system operations
- **Application Layer**: Use cases and application services
- **Interface Layer**: CLI and TUI implementations

This separation ensures:
- ✅ **Testability**: Easy unit testing of business logic
- ✅ **Maintainability**: Clear separation of concerns
- ✅ **Extensibility**: Simple to add new interfaces or storage backends
- ✅ **Independence**: Business rules don't depend on frameworks or databases

## 🧪 Development

### Running Tests
```bash
# Run all tests
poetry run pytest

# Run with coverage
poetry run pytest --cov=src/vetra

# Run specific test category
poetry run pytest tests/unit/
```

### Code Quality
```bash
# Format code
poetry run black src/ tests/

# Lint code
poetry run flake8 src/ tests/

# Type checking
poetry run mypy src/
```

## 📋 Roadmap

### Phase 1 - Core Functionality
- [x] Project structure and architecture setup
- [ ] Basic session management (start/stop/list)
- [ ] Git branch integration
- [ ] SQLite persistence layer

### Phase 2 - Enhanced Features
- [ ] Issue tracking integration (GitHub/GitLab/Jira)
- [ ] Advanced TUI dashboard with real-time updates
- [ ] Session analytics and productivity insights
- [ ] Markdown export with customizable templates

### Phase 3 - Advanced Integration
- [ ] PostgreSQL support for team environments
- [ ] Plugin system for custom exporters
- [ ] REST API for external integrations
- [ ] Team collaboration features

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](docs/CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- **Documentation**: [docs.vetra.dev](https://docs.vetra.dev)
- **Issue Tracker**: [GitHub Issues](https://github.com/ActraStride/vetra/issues)
- **Discussions**: [GitHub Discussions](https://github.com/ActraStride/vetra/discussions)

---

Built with ❤️ 
