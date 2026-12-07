# Onde Monitor

A Python-based monitoring tool that automatically detects trips in "Auto Search" status on operator.onde.app and sends SMS alerts via ClickSend.

## Overview

Onde Monitor is designed to automate the process of monitoring Onde's operator dashboard for trips that need drivers. When a trip enters the "Auto Search" state, it sends an SMS alert to configured recipients with trip details.

## Features

- **Automated Monitoring**: Continuously checks operator.onde.app for new trips
- **AppleScript Integration**: Reads page content from running Chrome without Selenium
- **SMS Alerts**: Sends notifications via ClickSend with configurable Alpha tag ("PickMe")
- **State Tracking**: Prevents duplicate alerts for the same trip
- **Logging**: Comprehensive logging to file and console

## Requirements

- Python 3.7+
- macOS (for AppleScript functionality)
- Google Chrome browser (already running)
- ClickSend API credentials
- Phone numbers in E.164 format (e.g., +61490140489)

## Setup

### 1. Clone Repository
```bash
git clone <repository-url>
cd onde_monitor
```

### 2. Configure Environment Variables
Create a `.env` file based on the example:
```bash
cp .env.example .env
# Edit .env with your credentials and phone numbers
```

### 3. Make Scripts Executable
```bash
chmod +x run_onde_monitor.applescript
```

## Configuration

### Environment Variables (.env)
- `CLICKSEND_USERNAME`: Your ClickSend email address
- `CLICKSEND_API_KEY`: Your ClickSend API key
- `SMS_RECIPIENTS`: Comma-separated list of phone numbers in E.164 format
- `SMS_FROM`: Alpha tag (defaults to "PickMe")

### Example .env file:
```bash
CLICKSEND_USERNAME=your-email@example.com
CLICKSEND_API_KEY=your-api-key-here
SMS_RECIPIENTS=+61490140489,+61490140490
```

## Usage

### Running the Monitor
The main script can be run directly:
```bash
python onde_monitor.py
```

Or via AppleScript:
```bash
osascript run_onde_monitor.applescript
```

## How It Works

1. The script periodically checks operator.onde.app (every 30 seconds by default)
2. Uses AppleScript to read the page content from Chrome
3. Parses the trip list for entries in "Auto Search" state
4. Sends SMS alerts for new trips that haven't been alerted about yet
5. Tracks already-alerted trips to prevent duplicates

## Security

- Credentials are stored in environment variables, not in source code
- The script doesn't log sensitive information like API keys
- Phone numbers are validated before sending

## Troubleshooting

### Common Issues
1. **AppleScript permission errors**: Ensure Chrome is running and allow AppleScript access
2. **SMS delivery failures**: Check ClickSend credentials and account balance
3. **No alerts**: Verify Chrome is running with the correct page open

### Logging
Logs are written to: `~/Library/Logs/onde_monitor.log`

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE) for details.