# Browser Extension Guide

Complete guide to using the Ada browser extension.

## Installation

See [Getting Started](getting-started.md#option-1-browser-extension-easiest) for installation instructions.

## Features

### 📊 Auto Pattern Detection

Ada automatically monitors your browsing and detects automation opportunities:

- Form submissions
- Login flows
- Search patterns
- Navigation sequences
- Data extraction

### 🎯 One-Click Automation

Replay learned patterns with a single click:

1. Navigate to a saved pattern's domain
2. Click Ada icon
3. Select pattern from list
4. Click "Run"

### 💾 Pattern Management

View, edit, and export saved patterns:

- List all patterns
- Filter by domain
- Export as JSON
- Import patterns from others

### 🌐 Network Participation

Share patterns with the Ada Network:

- Earn rewards for quality patterns
- Access community patterns
- Privacy-preserving sharing

## User Interface

### Popup Window

Click the Ada icon to open:

```
┌─────────────────────────┐
│ 🤖 Ada Extension        │
├─────────────────────────┤
│ Status: Active          │
│ Patterns: 5             │
├─────────────────────────┤
│ [Analyze Current Page]  │
│ [Start Automation]      │
│ [Settings]              │
│ [Reset Patterns]        │
└─────────────────────────┘
```

### Settings Page

Configure extension behavior:

- **Auto-learn**: Automatically detect patterns
- **API Endpoint**: Connect to local or remote API
- **Network**: Enable P2P pattern sharing
- **Privacy**: Control what data is collected

## Recording a Pattern

### Manual Recording

1. Click Ada icon
2. Click "Start Recording"
3. Perform your actions
4. Click "Stop Recording"
5. Name and save the pattern

### Auto-detection

Ada automatically detects patterns. When it finds one:

1. Notification appears
2. Review detected actions
3. Confirm or edit
4. Save pattern

## Running Automations

### From Popup

1. Click Ada icon
2. Click "Start Automation"
3. Select pattern from list
4. Enter any required parameters
5. Click "Run"

### From Context Menu

Right-click on page:
- "Run Ada Pattern" → Select pattern

### Keyboard Shortcuts

- `Ctrl+Shift+A` - Open Ada popup
- `Ctrl+Shift+R` - Run last pattern
- `Ctrl+Shift+S` - Stop automation

## Pattern Examples

### Login Automation

```json
{
  "id": "github-login",
  "domain": "github.com",
  "actions": [
    "click .btn-primary",
    "fill #login {username}",
    "fill #password {password}",
    "click input[type=submit]"
  ],
  "params": ["username", "password"]
}
```

### Form Filling

```json
{
  "id": "contact-form",
  "domain": "example.com",
  "actions": [
    "fill #name {name}",
    "fill #email {email}",
    "fill #message {message}",
    "click button[type=submit]"
  ]
}
```

### Multi-step Navigation

```json
{
  "id": "checkout-flow",
  "domain": "shop.example.com",
  "actions": [
    "click .add-to-cart",
    "wait 1000",
    "click .checkout",
    "fill #shipping-address {address}",
    "click .continue",
    "select #payment-method {method}",
    "click .place-order"
  ]
}
```

## Advanced Features

### Conditional Logic

```json
{
  "actions": [
    "if exists .login-required then",
    "  click .login",
    "  fill #username {username}",
    "end"
  ]
}
```

### Loops and Iteration

```json
{
  "actions": [
    "for each .product-item",
    "  click .details",
    "  extract .price",
    "  navigate back",
    "end"
  ]
}
```

### Error Handling

```json
{
  "actions": [
    "try",
    "  click #submit",
    "catch",
    "  log 'Submit failed'",
    "  screenshot",
    "end"
  ]
}
```

## Debugging

### View Logs

1. Right-click extension icon
2. "Inspect popup"
3. Check Console tab

### Export Debug Info

1. Settings → Advanced
2. "Export Debug Info"
3. Attach to issue report

### Common Issues

**Pattern not working:**
- Check element selectors are still valid
- Website may have changed structure
- Try re-recording the pattern

**Extension not responding:**
- Reload extension
- Check API connection
- Clear extension storage

## Privacy & Security

### What Ada Collects

- DOM structure (anonymized)
- Click/input coordinates
- URL patterns (not full URLs)
- Timing information

### What Ada Does NOT Collect

- Passwords or sensitive data
- Personal information
- Full page content
- Cookies or session data

### Data Storage

- Patterns stored locally in browser
- Optional cloud sync (encrypted)
- Network sharing is opt-in

## Sharing Patterns

### Export Pattern

1. Click pattern in list
2. "Export"
3. Save JSON file

### Import Pattern

1. Settings → Patterns
2. "Import Pattern"
3. Select JSON file

### Share to Network

1. Select pattern
2. "Share to Network"
3. Earns you ADA tokens!

## Keyboard Shortcuts

Customize in Settings → Shortcuts:

- Open popup: `Ctrl+Shift+A`
- Run pattern: `Ctrl+Shift+R`
- Stop: `Ctrl+Shift+S`
- Record: `Ctrl+Shift+D`

## Tips & Tricks

1. **Use descriptive pattern names** - Makes finding patterns easier
2. **Add comments** - Document complex patterns
3. **Test on test sites first** - Avoid breaking important workflows
4. **Keep patterns simple** - Easier to maintain and debug
5. **Share good patterns** - Earn rewards and help others
