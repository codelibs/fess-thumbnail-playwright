# Fess Thumbnail Playwright Plugin

[![Java CI with Maven](https://github.com/codelibs/fess-thumbnail-playwright/actions/workflows/maven.yml/badge.svg)](https://github.com/codelibs/fess-thumbnail-playwright/actions/workflows/maven.yml)
[![Maven Repository](https://img.shields.io/badge/Maven-maven.codelibs.org-blue)](https://maven.codelibs.org/release/org/codelibs/fess/fess-thumbnail-playwright/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A thumbnail generation plugin for [Fess](https://fess.codelibs.org/) that uses Microsoft Playwright to take screenshots of web pages for search result thumbnails.

## Features

- **Browser Rendering**: Generates thumbnails from web pages rendered in a real browser
- **Multi-Browser Support**: Supports Chromium, Firefox, and WebKit engines
- **Content Filtering**: Only HTML content gets a thumbnail
- **Configurable Viewport**: Customizable browser viewport dimensions for consistent thumbnail sizing
- **Thread-Safe Operations**: Synchronized screenshot generation for reliable concurrent processing
- **Image Processing**: Automatic resizing and cropping to fit specified dimensions while maintaining aspect ratio
- **Resource Management**: Browser resources are closed with a timeout

## Requirements

- **Java**: 21 or higher
- **Fess**: use the plugin release with the same major.minor version as your Fess (for example 15.10.x for Fess 15.10)
- **Maven**: 3.6 or higher (for building from source)

## Installation

From Fess 15.9 the distribution no longer bundles Playwright. This plugin is self-contained: it
carries the Playwright API and its JS driver, so it does not need `fess-crawler-playwright`
(installing both is fine as long as they come from the same Fess release, because both carry the
same Playwright). What it leaves out is the Node.js binary that runs the driver:

```
$ bin/fess-setup install plugin fess-thumbnail-playwright
$ bin/fess-setup install nodejs
```

`bin/fess.in.sh` finds an installed Node.js and sets `PLAYWRIGHT_NODEJS_PATH`, which the thumbnail
job inherits; point that variable at your own Node.js (20 or later) if you would rather not install
one here. Browsers are separate again, and Playwright downloads them on first use. Restart Fess
afterwards: the components this plugin contributes are read when the DI container is built.

Or install the jar by hand:

### Method 1: Download from the CodeLibs Maven Repository

1. Download the JAR that matches your Fess version from [maven.codelibs.org](https://maven.codelibs.org/release/org/codelibs/fess/fess-thumbnail-playwright/)

2. Place the JAR file in your Fess plugins directory:
   ```bash
   cp fess-thumbnail-playwright-*.jar $FESS_HOME/app/WEB-INF/plugin/
   ```

3. Restart Fess

### Method 2: Build from Source

```bash
# Clone the repository
git clone https://github.com/codelibs/fess-thumbnail-playwright.git
cd fess-thumbnail-playwright

# Build the project
mvn clean package

# Copy the generated JAR to Fess
cp target/fess-thumbnail-playwright-*.jar $FESS_HOME/app/WEB-INF/plugin/
```

## Configuration

The plugin supports the following system properties for customization:

| Property | Description | Default Value |
|----------|-------------|---------------|
| `thumbnail.playwright.viewport.width` | Browser viewport width in pixels | `960` |
| `thumbnail.playwright.viewport.height` | Browser viewport height in pixels | `960` |
| `thumbnail.playwright.navigation.timeout` | Page load timeout in milliseconds | `30000` |

### Example Configuration

Add these properties to your Fess system configuration:

```properties
# Set custom viewport dimensions
thumbnail.playwright.viewport.width=1280
thumbnail.playwright.viewport.height=720

# Set navigation timeout to 45 seconds
thumbnail.playwright.navigation.timeout=45000
```

## Usage

Once installed, the plugin automatically integrates with Fess's thumbnail generation system. No additional configuration is required for basic usage.

### Browser Selection

The plugin supports three browser engines:

- **Chromium** (default)
- **Firefox**: Alternative rendering engine
- **WebKit**: Safari-based rendering

### Thumbnail Generation Process

1. **Content Filtering**: Only HTML content (`text/html` MIME type) is processed
2. **Browser Launch**: A headless browser is started once, when the thumbnail job starts, and reused
3. **Page Navigation**: Loads the target URL with specified timeout
4. **Screenshot Capture**: Takes a full-page or viewport screenshot
5. **Image Processing**: Resizes and crops the image to fit thumbnail dimensions
6. **Resource Cleanup**: Deletes the temporary screenshot; the browser is closed when the job shuts down

## Architecture

### Core Components

#### `PlaywrightThumbnailGenerator`
- **Purpose**: Main thumbnail generation engine
- **Features**: Browser management, screenshot capture, image processing
- **Thread Safety**: Synchronized operations for concurrent access

#### `CustomFessXpathTransformer`
- **Purpose**: Content filtering for thumbnail generation
- **Optimization**: Skips non-HTML content to improve performance

### Key Features

- **Single Browser**: One browser instance is reused for all thumbnails
- **Configurable Load States**: Wait for different page load conditions
- **Resource Cleanup**: Each close runs in a separate thread with a timeout
- **Error Handling**: Failures are logged and the document's thumbnail field is cleared

## Testing

Run the tests:

```bash
# Run all tests
mvn test

# Run tests with coverage report
mvn jacoco:prepare-agent test jacoco:report
```

### Test Coverage

- **CustomFessXpathTransformer**: MIME type filtering and edge cases
- **PlaywrightThumbnailGenerator**: browser management, screenshot generation, and configuration

## Contributing

We welcome contributions! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add some amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/fess-thumbnail-playwright.git
cd fess-thumbnail-playwright

# Install dependencies (required for first-time setup)
git clone https://github.com/codelibs/fess-parent.git
cd fess-parent
mvn install -Dgpg.skip=true
cd ..

# Build and test
mvn clean compile
mvn test
```

### Code Style

The project uses automated code formatting. Format your code before committing:

```bash
mvn formatter:format
```

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Issues and Support

- **Bug Reports**: Please use the [GitHub Issues](https://github.com/codelibs/fess-thumbnail-playwright/issues) page
- **Feature Requests**: Submit them as GitHub Issues with the "enhancement" label
- **Questions**: Use [Discussions](https://discuss.codelibs.org/c/fessen/) for general questions

## Related Projects

- [Fess](https://github.com/codelibs/fess) - Full-text search server
- [Microsoft Playwright](https://github.com/microsoft/playwright-java) - Browser automation library

