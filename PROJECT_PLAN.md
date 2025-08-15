# GoGetGit Application - Project Plan

## Overview
GoGetGit is a Git repository management application with a Python backend and React frontend. The application provides a simple interface to run git commands, see responses, and manage git repositories efficiently.

## Technical Stack
- **Backend**: Python with FastAPI
- **Frontend**: React with Vite
- **Styling**: Bootstrap 5 only (no custom CSS)
- **Icons**: Bootstrap Icons (`<i class="bi bi-icon-name"></i>` format)
- **JavaScript**: Bootstrap JS included via CDN
- **Target OS**: Windows

## Design Constraints
- Use only Bootstrap classes for styling (no custom CSS)
- Minimal HTML tags (avoid excessive div nesting)
- Single reusable notification component for all notifications
- Bootstrap Icons only (no SVG format)
- Components should contain all necessary Bootstrap classes

## Architecture

### Backend (Python FastAPI)
- **Directory Management**: APIs to list drives and directories on Windows
- **Git Detection**: Validate if directory is a git repository
- **Git Configuration**: Handle local/global/system git config operations
- **Command Execution**: Execute git commands via subprocess
- **Repository Management**: Store/retrieve repository data in `Repositories.json`
- **Live Logging**: Server-Sent Events (SSE) for real-time command output
- **CORS**: Enabled for React dev server communication

### Frontend (React)
- **Directory Selection**: Interface for choosing local paths
- **Configuration Modal**: Tabbed interface for git config (local/global/system)
- **Repository Management**: Dropdowns for local and remote repositories
- **Command Interface**: Action cards, input forms, command preview
- **Live Logs**: Real-time display of git command output
- **Notifications**: Single Bootstrap Toast/Alert component system

## User Experience Flow

### 1. Initial Setup
1. User selects a directory
2. If not a git repository:
   - Show configuration modal with tabs (Local, Global, System)
   - Collect git config information (user.name, user.email, etc.)
   - Run git config commands and confirm success
   - Offer `git init` option
3. If git repository exists, proceed to main interface

### 2. Main Interface
- **Top Bar**: 
  - Repository dropdowns (Local/Remote)
  - Gear icon for configuration access
  - Notification bell
- **Action Cards**: Simple buttons for git operations
  - Status, Add, Commit, Branch (create/switch)
  - Pull, Push, Log, Stash, Tag
  - Remote, Clone, Init
- **Input Area**: Context-specific form fields
- **Command Preview**: Shows exact commands to be executed
- **Run Button**: Executes command sequence
- **Log Area**: Live output and final status

### 3. Repository Management
- Store multiple local and remote repositories
- Save to `Repositories.json` with fields:
  - id, name, type (local|remote)
  - url, hostname, defaultBranch
  - localPath (for local), remoteName (for remote)

## Command Sequence System

### Schema Structure
```json
{
  "variables": {
    "variableName": {
      "type": "string|enum",
      "required": false,
      "label": "Display Label",
      "default": "defaultValue",
      "options": ["option1", "option2"] // for enum type
    }
  },
  "actions": {
    "actionName": {
      "label": "Display Name",
      "inputs": ["variable1", "variable2"],
      "pre": [{"cmd": "command", "when": "condition"}],
      "steps": [{"cmd": "main command"}],
      "confirm": [{"cmd": "verification command"}]
    }
  }
}
```

### Command Dependencies
- **Pre-steps**: Commands that run before main action (e.g., status check before push)
- **Main steps**: Primary git commands
- **Confirmation**: Verification commands to confirm success
- **Conditional execution**: Commands with "when" conditions

## API Endpoints

### Directory & Repository Management
- `GET /api/drives` - List available drives
- `GET /api/directory?path=...` - List directory contents
- `POST /api/repository/validate` - Check if directory is git repo
- `POST /api/repository/init` - Initialize git repository
- `GET /api/repositories` - Get saved repositories
- `POST /api/repositories` - Save repository configuration

### Git Configuration
- `GET /api/config?scope=local|global|system` - Read git config
- `POST /api/config` - Write git config values

### Git Operations
- `POST /api/git/preview` - Preview command sequence
- `POST /api/git/execute` - Execute git commands
- `GET /api/git/logs/{runId}` - Stream live logs (SSE)

## Data Storage

### Repositories.json Structure
```json
{
  "repositories": [
    {
      "id": "unique-id",
      "name": "display-name",
      "type": "local|remote",
      "url": "git-url",
      "hostname": "server-hostname",
      "localPath": "C:\\path\\to\\repo",
      "remoteName": "origin",
      "defaultBranch": "main"
    }
  ]
}
```

## Security Considerations
- No credential storage in application
- Rely on existing git credential helpers
- Use Windows Credential Manager/SSH agent
- Validate all file paths and git commands
- Sanitize user inputs

## Component Structure

### Backend Components
- `main.py` - FastAPI application entry point
- `routers/` - API route handlers
  - `directory.py` - Directory operations
  - `git.py` - Git command operations
  - `config.py` - Git configuration
  - `repositories.py` - Repository management
- `services/` - Business logic
  - `git_service.py` - Git command execution
  - `config_service.py` - Configuration management
  - `repository_service.py` - Repository data management
- `models/` - Data models and schemas
- `data/` - JSON storage files

### Frontend Components
- `App.jsx` - Main application component
- `components/`
  - `DirectorySelector.jsx` - Directory selection interface
  - `ConfigModal.jsx` - Git configuration modal
  - `RepositoryDropdown.jsx` - Repository selection
  - `ActionCard.jsx` - Git action buttons
  - `CommandForm.jsx` - Input form for git commands
  - `CommandPreview.jsx` - Command preview display
  - `LogViewer.jsx` - Live log output
  - `Notification.jsx` - Reusable notification component
- `services/`
  - `api.js` - API communication
  - `gitService.js` - Git operation handling

## Development Phases

### Phase 1: Core Infrastructure
- [ ] Setup FastAPI backend with basic structure
- [ ] Setup React frontend with Vite and Bootstrap
- [ ] Implement directory selection and git detection
- [ ] Create reusable notification system

### Phase 2: Configuration System
- [ ] Implement git configuration modal with tabs
- [ ] Add git config read/write operations
- [ ] Create repository management system
- [ ] Implement Repositories.json storage

### Phase 3: Command System
- [ ] Implement commandSequence.json schema
- [ ] Create command preview functionality
- [ ] Add git command execution with subprocess
- [ ] Implement live logging with SSE

### Phase 4: User Interface
- [ ] Create action cards for git operations
- [ ] Implement context-specific input forms
- [ ] Add repository dropdown management
- [ ] Polish UI with Bootstrap components

### Phase 5: Testing & Polish
- [ ] Test all git operations
- [ ] Validate Windows compatibility
- [ ] Error handling and user feedback
- [ ] Documentation and README

## File Structure
```
GoGetGit/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── routers/
│   ├── services/
│   ├── models/
│   └── data/
│       └── Repositories.json
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   └── services/
│   └── public/
├── commandSequence.json
├── Git Commands
└── PROJECT_PLAN.md
```

## Success Criteria
- [ ] Successfully detect git repositories
- [ ] Configure git settings through UI
- [ ] Execute git commands with live feedback
- [ ] Manage multiple repositories
- [ ] Bootstrap-only styling throughout
- [ ] Single notification component used everywhere
- [ ] Minimal HTML tag usage
- [ ] Windows compatibility confirmed
