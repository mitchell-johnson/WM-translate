# WM-translate

AI-assisted migration toolkit for translating webMethods Integration Server services to C# .NET microservices.

## Overview

This repository contains comprehensive guidelines and templates for using AI (such as Claude, GPT, etc.) to systematically migrate webMethods packages to modern C# microservices.

## Documentation

- **[WEBMETHODS_TO_CSHARP_MIGRATION_GUIDE.md](./WEBMETHODS_TO_CSHARP_MIGRATION_GUIDE.md)** - Complete migration guide including:
  - Understanding webMethods package structure and export ZIP anatomy
  - Concept mapping from webMethods to C# equivalents
  - AI prompt templates for service translation
  - Step-by-step migration process
  - Code generation patterns and templates
  - Handling common webMethods constructs
  - Testing and validation strategies
  - Best practices and common pitfalls

## Quick Start

1. Export your webMethods package as a ZIP file
2. Extract and analyze the package structure
3. Use the AI prompt templates in the migration guide
4. Follow the step-by-step migration process
5. Validate with the testing strategies provided

## Key Concepts

| webMethods | C# Equivalent |
|------------|---------------|
| Package | .NET Project |
| Flow Service | Async Service Method |
| Java Service | Service Method |
| Document Type | Record/DTO |
| Pipeline | Method Parameters |
| pub.* Services | .NET Standard Library |

## Migration Process

```
1. Extract → Analyze the webMethods export ZIP
2. Inventory → Document all services and dependencies
3. Setup → Create .NET solution structure
4. Translate → Use AI to convert services
5. Validate → Test against original behavior
6. Deploy → Containerize and deploy
```

## Contributing

Contributions to improve the migration guide are welcome. Please submit pull requests with:
- New prompt templates
- Additional webMethods construct mappings
- Better code patterns
- Bug fixes in documentation

## License

MIT
