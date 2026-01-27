# DesignOps - Codebase Overview

Multi-cloud architecture design platform for designing cloud architectures, estimating costs, and getting AI assistance. Supports AWS, Azure, and GCP (currently AWS-focused).

---

## Tech Stack

**Frontend**

- React 19.2.0 + React Router DOM 7.13.0
- ReactFlow 11.11.4 (diagramming)
- Vite 7.2.4
- @dnd-kit (drag-and-drop)

**Backend**

- Python 3.9+ + FastAPI 0.128.0
- Uvicorn (ASGI server)

**Data Storage**

- JSON files (no database)
- Components: `frontend/src/data/components/aws.json`
- Workspaces: `frontend/src/data/mockWorkspaces.json`

---

## **Project Structure**

### **Frontend** (React Application)

```
frontend/
├── src/
│   ├── app/          # Core app setup
│   │   ├── App.jsx
│   │   ├── Layout.jsx
│   │   └── routes.js
│   ├── pages/        # Page components
│   │   ├── Home/
│   │   └── Workspace/
│   ├── components/   # Reusable UI components
│   │   └── panels/
│   │       ├── ComponentPanel/
│   │       ├── CostPanel/
│   │       ├── NodeConfigPanel/
│   │       ├── AIPanel/
│   │       └── RightSidebar/
│   ├── data/         # Static JSON data files
│   │   ├── components/
│   │   │   └── aws.json
│   │   └── mockWorkspaces.json
│   ├── state/        # State management (empty - no library yet)
│   └── services/     # API calls (empty - inline currently)
└── vite.config.js    # Vite config with API proxy
```

### **Backend** (FastAPI)

```
backend/
├── src/
│   ├── index.py      # FastAPI app initialization
│   ├── routes/       # API route handlers
│   │   ├── components.py
│   │   ├── workspaces.py
│   │   └── cost.py
│   └── services/     # Business logic layer
│       ├── componentService.py
│       ├── workspaceService.py
│       └── costService.py
└── pyproject.toml    # Python dependencies
```

### **Shared**

```
shared/
└── componentSchema.js    # Component data schema
```

---

## **Core Features & Components**

### **1. Workspace Management**

#### **Home Page**

`frontend/src/pages/Home/Home.jsx`

**Functionality:**

- Lists all workspaces
- Create new workspaces
- Navigate to workspace editor
- Fetches from `/api/workspaces`

#### **Workspace Page**

`frontend/src/pages/Workspace/Workspace.jsx`

**Functionality:**

- Main canvas using ReactFlow
- Drag-and-drop components onto canvas
- Connect nodes with edges
- Click nodes to configure
- Auto-saves changes to backend

**Data Flow:**

```
User creates workspace → POST /api/workspaces → WorkspaceService.create_workspace()
User opens workspace → GET /api/workspaces/:id → Loads nodes onto ReactFlow canvas
User adds node → Drag-drop → POST /api/workspaces/:id → Updates JSON file
```

---

### **2. Component Library**

#### **ComponentPanel**

`frontend/src/components/panels/ComponentPanel/ComponentPanel.jsx`

**Features:**

- Left sidebar with cloud components
- Categories: All, API, Compute, Database, Storage, Networking
- Search functionality
- Drag-and-drop to canvas
- Shows estimated cost per component

#### **Component Data**

`frontend/src/data/components/aws.json`

JSON array of AWS components. Each component includes:

- `id`, `name`, `provider`, `category`
- `config` (default configuration)
- `pricing` (pricing model)
- `icon`, `description`

#### **Backend API**

`backend/src/routes/[components.py](http://components.py)`

**Endpoints:**

- `GET /api/components` - List all components (with search/category filters)
- `GET /api/components/{id}` - Get specific component details

---

### **3. Node Configuration**

#### **NodeConfigPanel**

`frontend/src/components/panels/NodeConfigPanel/NodeConfigPanel.jsx`

**Features:**

- Right sidebar when a node is selected
- Component-specific configuration forms
- Delete component button
- Updates propagate to backend

**Configurable Components:**

- **API Gateway**: Requests per month
- **Lambda**: Requests, memory (MB), execution time (ms)
- **EC2**: Instance type, hours per month
- **S3**: Storage (GB), requests, data transfer
- **RDS**: Instance type, storage, hours

---

### **4. Cost Calculation**

#### **CostPanel (Frontend)**

`frontend/src/components/panels/CostPanel/CostPanel.jsx`

**Features:**

- Right sidebar tab (when no node selected)
- Shows total monthly cost
- Component-by-component breakdown
- Category grouping (simplified)

#### **CostService (Backend)**

`backend/src/services/[costService.py](http://costService.py)`

**Endpoint:**

- `POST /api/cost/calculate` - Calculates cost for architecture

**Component Pricing Logic:**

- **API Gateway**: `(requests / 1M) * perMillionRequests`
- **Lambda**: Request cost + compute cost (GB-seconds)
- **EC2**: `hours * hourly_rate`
- **S3**: Storage + requests + transfer costs
- **RDS**: Instance cost + storage cost

---

### **5. AI Assistant**

#### **AIPanel**

`frontend/src/components/panels/AIPanel/AIPanel.jsx`

**Current Status:**

- Right sidebar tab
- Chat interface (currently mocked)
- Simulated AI responses
- Placeholder for future AI integration

#### **RightSidebar**

`frontend/src/components/panels/RightSidebar/RightSidebar.jsx`

**Features:**

- Tab switcher between Costs and AI Assistant
- Shows CostPanel or AIPanel based on selection

---

## Backend Architecture

### API Structure

`backend/src/[index.py](http://index.py)`

- FastAPI app initialization
- CORS middleware ([[localhost:5173](http://localhost:5173/)](http://localhost:5173), [[localhost:3000](http://localhost:3000/)](http://localhost:3000))
- Three routers: `/api/components`, `/api/workspaces`, `/api/cost`
- Health check: `GET /health`

### Services (Business Logic)

#### ComponentService

`backend/src/services/[componentService.py](http://componentService.py)`

- Loads components from `aws.json`
- Caches components in memory
- Methods: `get_all_components()`, `get_component_by_id()`, `search_components()`

#### WorkspaceService

`backend/src/services/[workspaceService.py](http://workspaceService.py)`

- Manages workspaces in `mockWorkspaces.json`
- CRUD: `get_all_workspaces()`, `create_workspace()`, `get_workspace_by_id()`, `update_workspace()`, `delete_workspace()`

#### CostService

`backend/src/services/[costService.py](http://costService.py)`

- Methods: `calculate_node_cost()`, `calculate_total_cost()`
- Returns per-component cost breakdown

### API Routes

**Components** (`backend/src/routes/[components.py](http://components.py)`)

- `GET /api/components` - List with search/category filters
- `GET /api/components/{id}` - Get one

**Workspaces** (`backend/src/routes/[workspaces.py](http://workspaces.py)`)

- `GET /api/workspaces` - List all
- `POST /api/workspaces` - Create
- `GET /api/workspaces/{id}` - Get one
- `PUT /api/workspaces/{id}` - Update
- `DELETE /api/workspaces/{id}` - Delete

**Cost** (`backend/src/routes/[cost.py](http://cost.py)`)

- `POST /api/cost/calculate` - Calculate architecture cost

---

## Frontend Architecture

### Routing

`frontend/src/app/App.jsx`

- `/` - Home page
- `/workspace/:id` - Workspace editor
- `*` - Redirects to home

### Layout

`frontend/src/app/Layout.jsx`

- App-wide header with "DesignOps" title
- Export/Save buttons (not implemented)

### State Management

No global state library yet. State managed locally:

- `Home.jsx` - Workspace list
- `Workspace.jsx` - ReactFlow nodes/edges, selected node
- Panels - Component state

### Data Flow

**Component Selection:**

```
ComponentPanel → Drag → Workspace.onDrop → Create node → saveWorkspace() → PUT /api/workspaces/:id
```

**Node Configuration:**

```
Click node → setSelectedNode → NodeConfigPanel → Update config → PUT /api/workspaces/:id
```

**Cost Calculation:**

```
Nodes change → CostPanel.useEffect → POST /api/cost/calculate → Display breakdown
```

### ReactFlow Integration

`frontend/src/pages/Workspace/Workspace.jsx`

- `useNodesState`, `useEdgesState` - State management
- `onDrop`, `onDragOver` - Drag-and-drop
- `onConnect` - Connect nodes
- `onNodeClick` - Select for configuration
- `Background`, `Controls`, `MiniMap` - UI helpers

---

## Data Models

### Component Schema

`shared/componentSchema.js`

```jsx
{
  id: String,              // "aws-api-gateway"
  name: String,            // "API Gateway"
  provider: String,        // "AWS", "Azure", "GCP"
  category: String,        // "Networking", "Compute"
  config: Object,          // Default configuration
  pricing: Object,         // Pricing model
  icon: String,
  description: String
}
```

### Workspace Schema

```jsx
{
  "id": "workspace-{uuid}",
  "name": "Workspace Name",
  "createdAt": "ISO8601 timestamp",
  "updatedAt": "ISO8601 timestamp",
  "nodes": [
    {
      "nodeId": "node-{id}",
      "componentId": "aws-api-gateway",
      "componentName": "API Gateway",
      "position": { "x": 100, "y": 100 },
      "configOverrides": {}
    }
  ]
}
```

---

## Key Implementation Details

**API Proxy:** Vite proxies `/api/*` to [`[localhost:8000](http://localhost:8000/)`](http://localhost:8000)

**File-Based Storage:** Backend reads/writes JSON files directly (development only)

**Component Caching:** ComponentService caches in memory

**Auto-Save:** Workspace changes trigger `saveWorkspace()` → `PUT /api/workspaces/:id`

**Cost Calculation:** Server-side using component pricing models + user config

---

## Development Workflow

### Starting the Application

**Backend:**

```bash
cd backend
uv sync
uv run uvicorn src.index:app --reload
# Runs on localhost:8000
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
# Runs on localhost:5173
```

### Adding New Components

1. Add to `frontend/src/data/components/aws.json`
2. Add pricing logic in [`[costService.py](http://costservice.py/)`](http://costService.py) → `calculate_node_cost()`
3. Add config UI in `NodeConfigPanel.jsx`
4. Appears in ComponentPanel automatically

### Adding New Providers

1. Create `frontend/src/data/components/{provider}.json`
2. Update `ComponentService._load_components()`
3. Update ComponentPanel filter

---

## Areas for Enhancement

- **State management:** Zustand/Redux
- **Database:** PostgreSQL/MongoDB
- **Authentication:** User accounts and workspace ownership
- **AI integration:** Connect AIPanel to LLM API
- **Export:** Diagram export (PNG/SVG/PDF)
- **Multi-provider:** Expand beyond AWS
- **Edge management:** Save/load connections
- **Validation:** Input validation
- **Error handling:** Better error messages
- **Testing:** Unit/integration tests