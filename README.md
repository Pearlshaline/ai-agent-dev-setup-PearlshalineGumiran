# AI Agent Developer Setup Repository

**Name:** Pearlshaline E. Gumiran 
**Cohort:** Full Stack and Agent AI Developer

## Development Environment Checklist

### Node.js Installed
Verification using the `node --version` command.
![Node Version](./screenshots/node_version.png) 

### Git Installed
Verified using the `git --version` command.
![Git Version](./screenshots/git_version.png)  


### VS Code Insider Running with GitHub Copilot Enabled
Running the Insiders build with Copilot active. 
![VS Code with Copilot](./screenshots/vscode_proof.png)  


### Claude Desktop Open with All 4 MCP Servers Connected
Claude Desktop successfully connected to 4 MCP servers.  
![Claude Desktop MCP](./screenshots/claude_desktop_mcp_proof.png)  


## MCP Servers Overview

### 1. Rolldice Server
**Purpose:** Provides random dice rolling functionality for games, simulations, or decision-making.  
**Functionality:** Supports various dice configurations (e.g., 1d6, 2d10) and returns random results.

### 2. Bootcamp AI Agent Server
**Purpose:** Enables secure filesystem access for AI agents to manage project files.  
**Functionality:** Allows reading, writing, and manipulating files within the designated bootcamp directory.

### 3. Calendar Booking Server
**Purpose:** Handles time-related operations and scheduling assistance.  
**Functionality:** Provides timezone conversions, current time information, and scheduling tools.

### 4. GitHub Server
**Purpose:** Integrates GitHub functionality directly into AI conversations.  
**Functionality:** Enables searching repositories, reading issues/PRs, and interacting with GitHub API.

## Troubleshooting Notes

- **Issue:** MCP servers not connecting  
  **Problem:** Outdated Node.js or npm versions  
  **Solution:** I would update Node.js and npm, then restart Claude Desktop.

- **Issue:** Claude Desktop not recognizing servers  
  **Problem:** Config changes not applied or syntax errors  
  **Solution:** I would restart Claude Desktop and validate the JSON config file.

- **Issue:** VS Code Copilot not working  
  **Problem:** Wrong VS Code version or extension not set up  
  **Solution:** I would use VS Code Insider and ensure the Copilot extension is installed and signed in.

