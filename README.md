# AutoRune Dashboard

A modern React-based web application for remote monitoring and control of the AutoRune client. The dashboard provides real-time communication via WebSocket (Socket.IO) to manage game instances, accounts, and scripts from any web browser.

## Technology Stack

| Category | Technology |
|----------|------------|
| UI Framework | React 16.11.0 |
| State Management | Redux 4.0.4 + React-Redux 7.1.1 |
| Async Middleware | Redux-Thunk 2.3.0 |
| Real-time Communication | Socket.IO Client 2.3.0 |
| UI Components | Material-UI 4.3.2 |
| Immutable State | Immer 4.0.2 |
| Routing | React Router 5.1.2 (MemoryRouter) |
| Notifications | React Notifications Component 2.2.4 |
| Charts | Chartist 0.11.4 |
| Build Tool | Create React App 3.1.1 |
| Styling | SCSS with Node-sass |

## Architecture

```
src/
├── actions/           # Redux action creators
├── reducers/          # Redux reducers (with Immer)
├── states/            # Initial Redux state definitions
├── constants/         # Event types and enums
├── services/          # Socket connection and emitters
│   └── emitters/      # Socket.IO event emitters
├── components/        # React components
│   ├── Account/       # Account management UI
│   ├── Instance/      # Instance control UI
│   ├── Navigation/    # Sidebar navigation
│   ├── Overview/      # Dashboard KPI cards
│   ├── Script/        # Script management
│   └── Socket.js      # Socket event listener
├── screens/           # Full-page screen components
├── helpers/           # Utility functions
└── stylesheets/       # CSS organized by feature
```

## Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Unidirectional Data Flow                      │
├─────────────────────────────────────────────────────────────────┤
│  UI Components → Dispatch Actions → Thunk Middleware             │
│        ↓                                                         │
│  Actions → Emit Socket.IO Events → Client                        │
│        ↓                                                         │
│  Reducers → Update Redux State (Immer) → Components Re-render    │
│        ↑                                                         │
│  Socket.IO Listener → Receive Events → Dispatch Actions          │
└─────────────────────────────────────────────────────────────────┘
```

## Screens

### 1. Overview Screen (`/`)
- **CardBar** - KPI metrics display (Used Instances, Used Accounts, Bots Running, Credits)
- **ConnectionBar** - IP/Port input with Connect/Test/Disconnect buttons
- **GraphBar** - Data visualization charts

### 2. Accounts Screen (`/accounts`)
- **AccountTable** - Full account management with CRUD operations
- Display: Email, Password, PIN, Status
- Edit/Delete inline actions

### 3. Instances Screen (`/instances`)
- **Manager** - Instance selection dropdown
- **ControlBar** - Add/Remove instance buttons
- **ScriptBar** - Script Start/Pause/Stop controls
- **AccountBar** - Account Set/Login/Logout controls
- **StatusBar** - Real-time status display

### 4. Script Info Screen (`/scripts`)
- **Terminal** - Script output display
- **Info** - Script information panel

## Socket.IO Communication

### Connection
```javascript
ServicesConnection.connect(ip, port)
// Creates socket.io connection to "http://{ip}:{port}"
// Returns Promise with error handling
```

### Event Types
| Event | Description |
|-------|-------------|
| `INITIAL_SYNC` | Synchronize data on connection |
| `INSTANCE_CONTROL` | Instance management events |
| `ACCOUNT_CONTROL` | Account management events |
| `SCRIPT_CONTROL` | Script execution events |
| `SCREENSHOT` | Screenshot capture requests |

### Incoming Events (Client → Dashboard)

**Account Control:**
- `ACCOUNT_SELECT` - Update selected account
- `ACCOUNT_LOGIN` - Update login status
- `ACCOUNT_LOGOUT` - Update logout status

**Instance Control:**
- `INSTANCE_SELECT` - Select instance for management
- `INSTANCE_ADD` - Add new instance
- `INSTANCE_REMOVE` - Remove instance

**Script Control:**
- `SCRIPT_SELECT` - Select script for instance
- `SCRIPT_START` - Script started
- `SCRIPT_PAUSE` - Script paused
- `SCRIPT_STOP` - Script stopped

### Outgoing Events (Dashboard → Client)

**Emitter Payloads:**
```javascript
// Instance Control
{ command, instance_id }

// Account Control
{ command, instance_id, account_info }

// Script Control
{ command, instance_id, script_id }
```

## Redux State Structure

```javascript
{
  Navigation: {
    isOpen: boolean,
    currentScreen: string
  },
  Connection: {
    ipAddress: string,
    port: string,
    connectionState: enum,
    connectionResponse: enum
  },
  Instances: {
    maxInstances: number,
    usedInstances: number,
    runningBots: number,
    instanceToEdit: number,
    instanceData: [{
      instanceStatus: string,
      scriptSelected: string,
      scriptStatus: string,
      accountSelected: string,
      accountStatus: string
    }]
  },
  Account: {
    maxAccounts: number,
    usedAccounts: number,
    accountToEdit: number,
    accountData: [[id, email, password, pin, status]],
    accountDataToDisplay: [[id, email, status]]
  },
  Script: {},
  Overview: {
    userCredits: number
  }
}
```

## Action Types

### Connection Actions
- `CONNECT_REQUEST` / `CONNECT_SUCCESS` / `CONNECT_FAILURE`
- `DISCONNECT_REQUEST` / `DISCONNECT_SUCCESS` / `DISCONNECT_FAILURE`
- `TEST_REQUEST` / `TEST_SUCCESS` / `TEST_FAILURE`

### Instance Actions
- `SELECT`, `ADD`, `REMOVE`, `RESET`
- `SCRIPT_SELECT`, `SCRIPT_START`, `SCRIPT_PAUSE`, `SCRIPT_STOP`
- `ACCOUNT_SELECT`, `ACCOUNT_LOGIN`, `ACCOUNT_LOGOUT`

### Account Actions
- `ADD`, `EDIT`, `SAVE`, `DELETE`

### Navigation Actions
- `TOGGLE`, `SWITCH_SCREEN`

## Components

### Navigation
- Collapsible sidebar with 4 main pills
- Responsive design (hidden when width < 270px)
- MemoryRouter for client-side routing

### Overview Cards
- Real-time KPI display
- Grid layout with Material-UI Cards

### Connection Bar
- IP address and port inputs
- Connect/Test/Disconnect buttons
- Connection state indicators

### Custom Components
- **ARModal** - Reusable modal for selections
- **ARTable** - Responsive data table with actions

## Notification System

Using `react-notifications-component`:
- **SUCCESS** - Green success notifications
- **DANGER** - Red error notifications
- **WARNING** - Yellow warning notifications
- **INFO** - Blue informational notifications

Triggered automatically on action success/failure.

## Auto-Reconnect

The dashboard implements automatic reconnection on disconnect:
1. Detects socket disconnection
2. Resets instance state
3. Attempts reconnection with stored IP/Port
4. Notifies user of disconnection status

## Getting Started

### Prerequisites
- Node.js 12+
- npm or yarn

### Installation
```bash
npm install
```

### Development
```bash
npm start
```

### Production Build
```bash
npm run build
```

### Lint
```bash
npm run lint
```

## Key Files

| File | Purpose |
|------|---------|
| `src/index.js` | Entry point, Redux store setup |
| `src/components/Socket.js` | Socket event handling |
| `src/services/Connection.js` | Socket connection service |
| `src/actions/*.js` | Redux action creators |
| `src/reducers/*.js` | Redux reducers |
| `src/screens/*.js` | Page components |

## Design Patterns

- **Immutable State Updates** - Immer's `produce()` for clean mutations
- **Async Action Pattern** - Redux Thunk for API calls
- **Component Composition** - Reusable UI components
- **PropTypes Validation** - Runtime type checking
- **Separation of Concerns** - Actions, reducers, services, components
