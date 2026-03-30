# Intent CLI

Command-line tool for the Intent Interview Platform.

## Install

```bash
npm install -g intent-cli
```

Or install from GitHub:

```bash
npm install -g Ommsharravana/intent-cli
```

## Setup

```bash
# Login with your API key (get from admin panel)
intent login iip_YOUR_API_KEY

# Verify
intent whoami
```

## Commands

```bash
intent list                        # All client solutions
intent status "Client Name"        # Health dashboard
intent build start "Client Name"   # Trigger build
intent build status "Client Name"  # Check progress
intent build cancel "Name" <jobId> # Cancel build
intent validate "Client Name"      # Spec-to-code validation
intent compliance "Client Name"    # View compliance report
intent review send "Client Name"   # Send preview to client
intent review amendments "Name"    # Send amendment questions
intent learnings                   # Cross-project patterns
intent learnings:activate <id>     # Activate a pattern
intent learnings:extract "Name"    # Extract from compliance
```

## For JICATE Team

See [JICATE MCP Setup Guide](https://github.com/Ommsharravana/jicate-intent-platform/blob/main/docs/JICATE-MCP-SETUP-GUIDE.md) for full documentation.
