# Development Guide

This guide covers setting up your development environment, running tests, and contributing to QSnippet.

## Prerequisites

- Python 3.13 or higher
- Git
- Virtual environment (recommended)

## Setting Up Your Development Environment

1. **Clone the repository:**
   ```bash
   git clone https://github.com/queball1999/QSnippet
   cd QSnippet
   ```

2. **Create and activate a virtual environment:**
   ```bash
   # On Windows
   python -m venv venv
   venv\Scripts\activate

   # On Linux/macOS
   python -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Running Tests

### Standard Tests (CI/CD Recommended)
Run unit tests without benchmark tests (recommended for automated pipelines):
```bash
pytest
```

### Benchmark Tests
Run only database benchmark tests:
```bash
pytest --benchmark -m benchmark
```

### All Tests
Run complete test suite including benchmarks:
```bash
pytest --benchmark
```

### Test with Verbose Output
See detailed test output:
```bash
pytest -v
```

### Test Specific Files
Run tests from a specific module:
```bash
pytest tests/utils/test_file_utils.py
```

## Running the Application

### From Source
```bash
python QSnippet.py
```

### With Main Entry Point
```bash
python main.py
```

## Building a Release

### PyInstaller Build
Create a standalone executable:

```bash
# On Windows
pyinstaller --noconfirm --onefile --windowed --icon ".\images\QSnippet.ico" --add-data ".\images:images" ".\QSnippet.py"

# On Linux
pyinstaller --noconfirm --onefile --windowed --icon "./images/QSnippet.ico" --add-data "./images:images" "./QSnippet.py"
```

The executable will be created in the `dist/` directory.

## Project Structure

```
QSnippet/
├── QSnippet.py           # Main application entry point
├── main.py               # Alternative entry point
├── ui/                   # User interface components
│   ├── window.py         # Main window
│   ├── widgets/          # Custom widgets
│   ├── menus/            # Menu components
│   └── service.py        # Background service
├── utils/                # Utility modules
│   ├── file_utils.py     # File operations
│   ├── snippet_db.py     # Database interface
│   ├── keyboard_utils.py # Keyboard listener
│   └── config_utils.py   # Configuration management
├── tests/                # Test suite
│   ├── conftest.py       # Pytest configuration
│   ├── utils/            # Utility tests
│   ├── service/          # Service tests
│   ├── core/             # Core logic tests
│   └── db/               # Database tests
├── config/               # Configuration templates
└── images/               # Application assets
```

## Code Guidelines

### Testing
- Write tests for new features and bug fixes
- Run `pytest` before committing
- Aim for high code coverage for critical modules

### Code Style
- Follow PEP 8 conventions
- Use meaningful variable and function names
- Add docstrings to public functions and classes

### Commits
- Write clear commit messages
- Reference issue numbers when applicable
- Keep commits focused on a single change

## Troubleshooting

### Import Errors with Display
If you see `ImportError: failed to acquire X connection` on Linux:
- This is normal in headless environments (CI/CD, SSH)
- Standard test suite handles this automatically
- Use `pytest --benchmark` only in graphical environments

### Missing Dependencies
If imports fail:
```bash
pip install -r requirements.txt --upgrade
```

### Qt/PySide6 Issues
PySide6 GUI libraries require system dependencies on Linux. If you encounter issues:
- Install: `sudo apt-get install libxkbcommon-x11-0 libxkbcommon0` (Debian/Ubuntu)

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run tests: `pytest`
5. Commit with clear messages
6. Push to your fork
7. Submit a pull request

## Support

- **Issues:** [GitHub Issues](https://github.com/queball1999/QSnippet/issues)
- **Discussions:** [GitHub Discussions](https://github.com/queball1999/QSnippet/discussions)
- **Support:** [Ko-fi](https://ko-fi.com/queball1999)

