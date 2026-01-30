# Contributing to AKS Key Vault CSI Driver Integration

Thank you for your interest in contributing to this project! This document provides guidelines and information about contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Submitting Changes](#submitting-changes)
- [Style Guidelines](#style-guidelines)

## Code of Conduct

This project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Getting Started

1. Fork the repository
2. Clone your fork
3. Create a feature branch
4. Set up your development environment

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates. When creating a bug report, include:

- **Clear description** of the issue
- **Steps to reproduce** the behavior
- **Expected behavior** description
- **Environment details**:
  - AKS cluster version
  - CSI driver version
  - Azure CLI version
  - Operating system

### Suggesting Enhancements

Enhancement suggestions are welcome! Please provide:

- **Clear description** of the enhancement
- **Use case** explaining why this would be useful
- **Possible implementation** if you have ideas

### Pull Requests

1. **Fork** the repository
2. **Create** a feature branch from `main`
3. **Make** your changes
4. **Test** thoroughly
5. **Update** documentation as needed
6. **Submit** a pull request

## Development Setup

### Prerequisites

Ensure you have the following installed:
- Azure CLI (2.30.0+)
- kubectl (1.19+)
- PowerShell (5.1+)
- Git

### Local Development

```bash
# Clone your fork
git clone https://github.com/your-username/aks-keyvault-demo.git
cd aks-keyvault-demo

# Create feature branch
git checkout -b feature/your-feature-name

# Test your changes
# ... make your changes ...

# Test the configuration
kubectl apply -f secretproviderclass-v2.yaml
kubectl apply -f pod-fixed.yaml
```

### Testing

Before submitting changes:

1. **Test configurations** work as expected
2. **Validate YAML** syntax
3. **Check** against different AKS versions if possible
4. **Update documentation** reflecting your changes

## Submitting Changes

### Pull Request Process

1. **Update** the README.md with details of changes if needed
2. **Update** version numbers in examples if applicable
3. **Ensure** any install or build dependencies are removed
4. **Test** your changes thoroughly
5. **Request review** from maintainers

### Pull Request Guidelines

- **Title**: Use a clear, descriptive title
- **Description**: Explain what and why, not just how
- **Changes**: List the main changes made
- **Testing**: Describe how you tested the changes
- **Documentation**: Note any documentation updates

### Commit Messages

Use clear, descriptive commit messages:

```
feat: add support for multiple Key Vault secrets

- Allow mounting multiple secrets in a single SecretProviderClass
- Update examples to demonstrate multi-secret usage
- Add documentation for multi-secret configuration

Fixes #123
```

Format: `type(scope): description`

Types:
- `feat`: New features
- `fix`: Bug fixes
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Test additions/modifications
- `chore`: Maintenance tasks

## Style Guidelines

### Documentation

- Use clear, concise language
- Include code examples where helpful
- Update table of contents when adding sections
- Use consistent markdown formatting
- Test all command examples

### YAML Files

- Use 2 spaces for indentation
- Include descriptive comments
- Follow Kubernetes resource naming conventions
- Validate syntax before committing

### PowerShell Scripts

- Use approved PowerShell verbs
- Include comment-based help
- Use proper error handling
- Test on different PowerShell versions

### File Organization

- Keep related files together
- Use descriptive filenames
- Update README when adding new files
- Remove unused files

## Review Process

1. **Automated checks** must pass
2. **Manual review** by maintainers
3. **Approval** from at least one maintainer
4. **Merge** to main branch

## Recognition

Contributors will be acknowledged in:
- Release notes for significant contributions
- README acknowledgments section
- GitHub contributor statistics

## Getting Help

- **Issues**: Create an issue for bugs or feature requests
- **Discussions**: Use GitHub discussions for questions
- **Documentation**: Check existing documentation first

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT License).

## Additional Resources

- [Azure AKS Documentation](https://docs.microsoft.com/en-us/azure/aks/)
- [Azure Key Vault CSI Driver](https://azure.github.io/secrets-store-csi-driver-provider-azure/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

Thank you for contributing! 🚀