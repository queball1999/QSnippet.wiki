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

   Using the Makefile (creates `.venv` and installs `requirements.txt` in one step):
   ```bash
   make create-venv
   make activate-venv   # prints the platform-specific activation command
   ```

   Or manually:
   ```bash
   # On Windows
   python -m venv venv
   venv\Scripts\activate

   # On Linux/macOS
   python -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies** (skip if you used `make create-venv` above):
   ```bash
   pip install -r requirements.txt
   ```

   `make recreate-venv` wipes and rebuilds `.venv` from scratch if it ever gets into a bad state.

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

See **[[Release Pipeline]]** for the full picture: tag conventions, what runs on a pull request, branch protection, and how releases are signed and published. This section covers a local build.

### Make targets
```bash
make updater      # build the branded updater into output/<platform>
make build        # updater, PyInstaller binary, portable archive, installer
make build-deb    # Linux only, run after make build
make test         # pytest
make lint         # the same two flake8 passes CI runs
```

### The updater comes first
A packaged build ships a branded updater binary beside the application, and QSnippet verifies it against a hash stamped into `config/build_info.py` before launching it. CI builds it in the `build_updater` workflow; locally you build it yourself:

```bash
# Clone QUpdateTool beside this repo, or point at an existing checkout
git clone https://github.com/queball1999/QUpdateTool.git ../QUpdateTool

# Windows
.\tools\build_updater.ps1

# Linux
./tools/build_updater.sh
```

`QSnippet.iss` requires `output\windows\updater.exe` and aborts the Inno Setup compile without it. On Linux the `.deb` still packages, but with no updater in it.

### PyInstaller Build
The build scripts wrap PyInstaller with the correct icon and asset paths and read the version from `config/config.yaml`:

```bash
# On Windows
.\tools\build.ps1

# On Linux
./tools/build.sh
```

Equivalent to running PyInstaller directly with:
```bash
pyinstaller --noconfirm --onefile --windowed --icon "./assets/icons/QSnippet.ico" --add-data "./assets/icons:assets/icons" --add-data "./assets/images:assets/images" --name QSnippet "./QSnippet.py"
```

The executable is written to `output/windows/` (Windows) or the equivalent Linux output directory, not the default `dist/`.

`tools/local_build.ps1` (what `make build` calls on Windows) runs the whole Windows chain: updater, hash stamp, PyInstaller, Inno Setup, optional GPG signing.

## Project Structure

```
QSnippet/
├── QSnippet.py           # Main application entry point
├── main.py               # Alternative entry point
├── ui/                   # User interface components
│   ├── window.py         # Main window
│   ├── theme_manager.py  # Theme, font, and color application
│   ├── widgets/          # Custom widgets (forms, dialogs, vault UI)
│   │   └── settings/     # Settings sidebar pages
│   ├── menus/            # Menu components
│   └── service.py        # Background service
├── utils/                # Utility modules
│   ├── file_utils.py     # File operations
│   ├── snippet_db.py     # Database interface
│   ├── keyboard_utils.py # Keyboard listener
│   ├── vault_manager.py  # Vault encryption
│   └── config_utils.py   # Configuration management
├── tests/                # Test suite
│   ├── conftest.py       # Pytest configuration
│   ├── utils/            # Utility tests
│   ├── service/          # Service tests
│   ├── core/             # Core logic tests
│   └── db/               # Database tests
├── config/               # Configuration templates
├── notices/              # Release notice files, shown after updates
└── assets/               # Icons and images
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

## Architecture & Implementation Details

### Snippet Matching

QSnippet now uses a **reversed suffix trie** for high-performance trigger detection. This is a core optimization that enables instant trigger matching even with thousands of snippets.

#### How It Works

When a user types, QSnippet maintains a buffer of recent keystrokes. For each keystroke, it checks the buffer's end against all enabled snippet triggers to find matches. Instead of naively comparing the buffer suffix against each trigger (O(n) per keystroke), QSnippet builds a **trie data structure indexed in reverse**.

```
Example: Triggers = ["/hello", "/help", "/test"]

Reversed Trie Structure:
{
  'o': {'l', 'l', 'e', 'h': {'__trigger__': '/hello'}},
  'p': {'l', 'e', 'h': {'__trigger__': '/help'}},
  't': {'s', 'e', 't': {'__trigger__': '/test'}}
}
```

When matching, we walk the trie backwards through the buffer, finding the longest matching trigger efficiently.

#### Performance Impact

Benchmark results (2,000 iterations per test):

| Triggers | Naive Matching | Trie Matching | Speedup |
|----------|----------------|---------------|---------|
| 10 | 4.1 ms | 5.0 ms | 0.8x |
| 100 | 23.0 ms | 5.5 ms | **4.2x** |
| 1,000 | 219.7 ms | 6.0 ms | **36.6x** |
| 10,000 | 5,603.7 ms | 22.8 ms | **246x** |
| 25,000 | 30,565.1 ms | 43.0 ms | **711x** |

**Key benefits:**
- **Constant time matching** - O(m) where m is trigger length, not O(n)
- **Scalable** - Performance remains instant even with 25,000+ triggers
- **Fast rebuild** - Rebuilding the trie takes ~115ms for 25,000 triggers

See `tests/utils/benchmark_trie_test.py` for detailed benchmark methodology.

## Single Instance Detection

QSnippet prevents multiple copies of itself from running at the same time using the operating system's built-in locking mechanisms rather than trying to solve it ourselves.

### Implementation Details

**File:** `utils/lock_utils.py`

**Windows (CreateMutex via ctypes):**
```python
kernel32.CreateMutexW(None, False, "Local\\QSnippet.Lock")
```
- Session-scoped (`Local\\` prefix) - allows one instance per user per session
- Kernel-managed resource - auto-releases on process death
- Atomic operation - no race conditions

**Linux/macOS (fcntl.flock):**
```python
fcntl.flock(lock_fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
```
- File-based but kernel-enforced
- Non-blocking attempt - returns immediately if locked
- Auto-releases when file descriptor closes (even on crash)
- Restricted permissions (`0o600`) - user-only access

### Lock Lifecycle

1. **Acquisition**: `LockFile.try_acquire()` > returns True/False
2. **Holding**: Lock held by kernel, application can release or crash
3. **Release**: `LockFile.release()` > explicit cleanup on shutdown
4. **Auto-cleanup**: Kernel auto-releases if process terminates

### Edge Cases Handled

- **Multiple instances**: Second instance detects lock, displays message, exits cleanly
- **Crash recovery**: Kernel auto-releases lock, next launch acquires it immediately
- **Permission errors**: Handled gracefully with user-friendly messaging
- **Concurrent access**: Kernel guarantees mutual exclusion (no shared memory, no race conditions)

### Testing

Comprehensive test coverage in `tests/utils/test_lock_utils.py`:
- Platform-specific tests (Windows mutex, Unix flock)
- Common functionality (context manager, idempotent release)
- Edge cases (permissions, corrupted state, multiple locks)
- Error handling (invalid identifiers, permission denied)

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run tests: `pytest`
5. Commit with clear messages
6. Push to your fork
7. Submit a pull request

Every pull request into `main`, `dev`, or `staging` runs flake8 and the test suite on Ubuntu and Windows. Both must pass before the PR can be merged; see **[[Release Pipeline]]**.

## Support

- **Issues:** [GitHub Issues](https://github.com/queball1999/QSnippet/issues)
- **Discussions:** [GitHub Discussions](https://github.com/queball1999/QSnippet/discussions)
- **Support:** [Ko-fi](https://ko-fi.com/queball1999)

