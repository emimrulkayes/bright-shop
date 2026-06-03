# Bright Shop

[![GitHub](https://img.shields.io/badge/GitHub-emimrulkayes%2Fbright--shop-blue?logo=github)](https://github.com/emimrulkayes/bright-shop)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?color=informational)](/.github/CONTRIBUTING.md)

[Overview](#overview) |
[Project documentation](../bright-shop-overview.md) |
[Features](#features) |
[Getting started](#getting-started) |
[Developer tools](#developer-tools) |
[Community](#community) |
[Contributing](#contributing) |
[Code of conduct](#code-of-conduct) |
[License](#license)

Bright Shop is a modern, open-source Shopify theme built on HTML-first principles with a JavaScript-only-as-needed approach. It prioritizes performance, flexibility, and Online Store 2.0 features, serving as a reference implementation for building high-quality Shopify themes.

## Overview

Bright Shop embodies modern web development best practices:

* **Web-native design:** Built on [evergreen web](https://www.w3.org/2001/tag/doc/evergreen-web/) standards, leveraging modern browsers' capabilities with progressive enhancement for older browsers.
* **Performance-first:** Every feature is evaluated on performance merit. We ship lean, fast code built with intentionality—no unnecessary bloat.
* **Server-rendered HTML:** Business logic is handled server-side with Shopify Liquid. Client-side functionality is used sparingly and strategically.
* **Semantic & functional:** Using semantic markup and progressive enhancement, Bright Shop remains functional across all browsers without pixel-perfection requirements.

## Features

- ✨ Modern, clean design
- ⚡ Optimized performance
- 📱 Fully responsive layout
- ♿ Accessibility-focused
- 🔧 Customizable sections
- 🌍 Internationalization support
- 🎨 Asset optimization

## Getting started

To get started with Bright Shop:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/emimrulkayes/bright-shop.git
   cd bright-shop
   ```

2. **Install Shopify CLI** - Follow the [quick start guide for theme developers](https://shopify.dev/docs/themes/tools/cli) to set up your development environment.

3. **Connect to your Shopify store:**
   ```bash
   shopify theme develop
   ```

4. **Start building** - Edit template files, sections, and snippets to customize the theme for your needs.

## Developer tools

Bright Shop is configured with tools to help you build better themes:

### Shopify CLI

[Shopify CLI](https://github.com/Shopify/shopify-cli) helps you build Shopify themes faster and automates your local development workflow. It provides commands for:
- Creating and publishing themes
- Local theme development and testing
- Pushing changes to your store
- And more!

### Theme Check

We recommend using [Theme Check](https://github.com/shopify/theme-check) to validate and lint your Shopify theme code.

```bash
shopify theme check
```

If you're using VS Code, install the [Theme Check VS Code extension](https://marketplace.visualstudio.com/items?itemName=Shopify.theme-check-vscode) for real-time linting.

## Project Structure

```
bright-shop/
├── assets/           # CSS, JavaScript, and image assets
├── config/           # Theme configuration
├── layout/           # Liquid layout files
├── locales/          # Translation files
├── sections/         # Theme sections
├── snippets/         # Reusable code snippets
└── templates/        # Page templates
```

## Community

Open issues and pull requests are welcome. If you have an idea, bug report, or improvement suggestion, please start the conversation on GitHub first.

## Contributing

We welcome contributions of all kinds! Read our [contributing guide](/.github/CONTRIBUTING.md) to learn how to:
- Open issues and feature requests
- Submit pull requests
- Run local tests
- Follow our project style and review workflow

## Code of conduct

All contributors are expected to follow our [Code of Conduct](/.github/CODE_OF_CONDUCT.md).

## License

Copyright (c) 2024-present. See [LICENSE](/LICENSE.md) for further details.
