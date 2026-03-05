# HashPay

HashPay is a hybrid financial application blending traditional payment solutions with blockchain capabilities on the **Sui Network**. It features a modern, responsive frontend and a robust backend API for managing users, transactions, contacts, and secure escrows.

## Architecture Overview

The application is structured into three main components:
1. **Frontend:** A React/Vite-based Single Page Application handling UI, local state, and Sui wallet interactions.
2. **Backend:** A Node.js/Express REST API using Sequelize ORM to manage user data, notifications, and off-chain transaction logging.
3. **Smart Contracts:** Move smart contracts deployed on the Sui blockchain for decentralized logic.

```mermaid
graph TD
    classDef frontend fill:#3b82f6,stroke:#1d4ed8,stroke-width:2px,color:#fff
    classDef backend fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff
    classDef blockchain fill:#8b5cf6,stroke:#6d28d9,stroke-width:2px,color:#fff
    classDef db fill:#f59e0b,stroke:#b45309,stroke-width:2px,color:#fff

    subgraph Client [📱 Frontend APP]
        UI[UI & Visuals\nReact, Framer Motion]
        Context[WalletContext\nState Management]
        UI <--> Context
    end

    subgraph Server [⚙️ Backend API]
        API[Express Router]
        Auth[Auth & JWT Middleware]
        Services[Business Logic & Exchange]
        API <--> Auth
        Auth <--> Services
    end

    subgraph Data [🗄️ Databases]
        SQL[(SQL Database\nSequelize)]
    end

    subgraph Network [🌐 Sui Blockchain]
        SmartContracts[Move Smart Contracts]
    end

    %% Connections
    Context --"HTTP/REST"--> API:::backend
    Services --"Read/Write"--> SQL:::db
    Context --"RPC Calls"--> SmartContracts:::blockchain
    
    %% Styling Assignment
    class UI,Context frontend;
    class API,Auth,Services backend;
    class SQL db;
    class SmartContracts blockchain;
```

## Technology Stack

### Frontend
- **Framework:** React 19 + TypeScript
- **Build Tool:** Vite
- **Styling:** CSS (`index.css`)
- **Animations:** Framer Motion
- **Blockchain SDK:** `@mysten/sui`

### Backend
- **Runtime:** Node.js + Express
- **Language:** TypeScript
- **Database ORM:** Sequelize (Supports SQLite, MySQL, PostgreSQL)
- **Authentication:** JWT & bcrypt

### Smart Contracts (Sui)
- **Language:** Move

## Getting Started

### Prerequisites
- Node.js (v20+)
- npm or yarn

### 1. Frontend Setup
Navigate to the root directory and install dependencies:
```bash
npm install
```

Start the local development server:
```bash
npm run dev
```

### 2. Backend Setup
Navigate to the `server` directory and install dependencies:
```bash
cd server
npm install
```

Start the backend API server:
```bash
npm run dev
```

### 3. Smart Contracts (Move)
The smart contracts are located in the `move/` directory. Deploying them requires the Sui CLI toolkit.

```bash
cd move
sui move build
sui client publish --gas-budget 100000000
```
