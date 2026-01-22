# Contributing to clarity-xbtc-send-many

Thank you for your interest in contributing to this project! We welcome contributions from the community.

## How to Contribute

### Reporting Bugs

If you find a bug, please open an issue on GitHub with:

- A clear, descriptive title
- Steps to reproduce the issue
- Expected vs actual behavior
- Any relevant transaction IDs or error messages

### Suggesting Enhancements

We welcome feature requests! Please open an issue describing:

- The problem you're trying to solve
- Your proposed solution
- Any alternatives you've considered

### Pull Requests

1. **Fork the repository** and create your branch from `main` (for production changes) or `dev` (for work in progress).

2. **Set up your development environment:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/clarity-xbtc-send-many.git
   cd clarity-xbtc-send-many
   ```

3. **Make your changes:**
   - Write clear, readable Clarity code
   - Add comments for complex logic
   - Follow existing code style

4. **Test your changes:**
   ```bash
   clarinet check
   clarinet test
   ```

5. **Commit your changes:**
   - Use clear, descriptive commit messages
   - Reference any related issues (e.g., "Fixes #123")

6. **Push and create a Pull Request:**
   - Provide a clear description of your changes
   - Link any related issues

## Development Guidelines

### Clarity Code Style

- Use descriptive function and variable names
- Add comments explaining the purpose of each public function
- Keep functions focused and single-purpose
- Handle errors explicitly with meaningful error codes

### Testing

- Write tests for new functionality
- Ensure all existing tests pass before submitting
- Test edge cases (empty lists, max list sizes, etc.)

### Branches

- `main` - Production code deployed to mainnet
- `dev` - Work in progress and testnet deployments

## Code of Conduct

Please be respectful and constructive in all interactions. We're all here to build great software together.

## Questions?

Feel free to open an issue if you have questions about contributing.

## License

By contributing, you agree that your contributions will be licensed under the GPL-3.0 License.
