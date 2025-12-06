# Getting Started with Ada

This guide will help you install and start using Ada for browser automation.

## Prerequisites

- **For Extension**: Chrome, Edge, or Firefox browser
- **For CLI**: Rust toolchain (1.70+)
- **For API**: Rust toolchain + Cargo
- **For SDKs**: Node.js 18+ or Python 3.8+

## Installation Options

### Option 1: Browser Extension (Easiest)

1. **Download the extension**:
   ```bash
   git clone https://github.com/ada-intelligence/ada-extension.git
   cd ada-extension
   npm install
   npm run build
   ```

2. **Load in browser**:
   - Chrome/Edge: Navigate to `chrome://extensions/`
   - Enable "Developer mode"
   - Click "Load unpacked"
   - Select the `ada-extension` folder

3. **Start using**:
   - Click the Ada icon in your toolbar
   - Navigate to any website
   - Perform actions you want to automate
   - Ada learns and can replay them

### Option 2: Command-Line Tool

1. **Install from source**:
   ```bash
   git clone https://github.com/ada-intelligence/ada-cli.git
   cd ada-cli
   cargo install --path .
   ```

2. **Verify installation**:
   ```bash
   ada --version
   ```

3. **Run your first automation**:
   ```bash
   ada analyze https://example.com
   ```

### Option 3: Use SDKs

**JavaScript/TypeScript**:
```bash
npm install @ada-intelligence/sdk
```

**Python**:
```bash
pip install ada-intelligence
```

## Your First Automation

### Using the Extension

1. Open a website (e.g., GitHub login)
2. Click the Ada extension icon
3. Perform your login steps
4. Click "Analyze Current Page"
5. Ada saves the pattern
6. Next time, click "Start Automation"

### Using the CLI

```bash
# Analyze a page
ada analyze https://github.com/login

# Save the pattern
ada analyze https://github.com/login --save github-login

# Execute it later
ada run github-login --param username=myuser
```

### Using JavaScript SDK

```javascript
import Ada from '@ada-intelligence/sdk';

const ada = new Ada({ apiUrl: 'http://localhost:8080' });

// Analyze
const result = await ada.analyze('https://github.com/login');
console.log('Patterns:', result.patterns);

// Save pattern
await ada.savePattern({
  id: 'github-login',
  domain: 'github.com',
  actions: ['click .btn-primary', 'fill #login', 'fill #password']
});

// Execute
await ada.automate('github-login', {
  username: 'myuser',
  password: process.env.GITHUB_PASS
});
```

### Using Python SDK

```python
from ada import Ada, Pattern

ada = Ada()

# Analyze
result = ada.analyze('https://github.com/login')
print(f"Found patterns: {result.patterns}")

# Save pattern
pattern = Pattern(
    id='github-login',
    domain='github.com',
    actions=['click .btn-primary', 'fill #login', 'fill #password']
)
ada.save_pattern(pattern)

# Execute
ada.automate('github-login', {
    'username': 'myuser',
    'password': os.getenv('GITHUB_PASS')
})
```

## Running the API Server

To use the SDKs, you need to run the Ada API server:

```bash
# Clone the API repo
git clone https://github.com/ada-intelligence/ada-api.git
cd ada-api

# Build and run
cargo run --release
```

The API will start on `http://localhost:8080`.

## Configuration

### Extension Settings

Click the Ada icon → Settings to configure:
- Enable/disable auto-learning
- Set API endpoint
- Manage saved patterns

### CLI Configuration

Create `~/.ada/config.toml`:

```toml
[api]
url = "http://localhost:8080"

[network]
enabled = true

[patterns]
storage = "~/.ada/patterns"
```

### SDK Configuration

**JavaScript**:
```javascript
const ada = new Ada({
  apiUrl: process.env.ADA_API_URL || 'http://localhost:8080',
  apiKey: process.env.ADA_API_KEY
});
```

**Python**:
```python
from ada import Ada, AdaConfig

config = AdaConfig(
    api_url=os.getenv('ADA_API_URL', 'http://localhost:8080'),
    api_key=os.getenv('ADA_API_KEY')
)
ada = Ada(config)
```

## Next Steps

- Read the [Architecture Guide](architecture.md)
- Explore the [API Reference](api-reference.md)
- Join the [Ada Network](network-guide.md)
- Learn about [Advanced Features](extension-guide.md)

## Troubleshooting

### Extension not loading
- Make sure you've run `npm install` and `npm run build`
- Check browser console for errors

### API connection failed
- Verify the API server is running: `curl http://localhost:8080/health`
- Check firewall settings

### CLI command not found
- Make sure `~/.cargo/bin` is in your PATH
- Re-run `cargo install --path .`

## Getting Help

- GitHub Issues: Report bugs
- Discussions: Ask questions
- Documentation: Read the guides
