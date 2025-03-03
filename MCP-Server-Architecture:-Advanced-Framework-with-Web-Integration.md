This document outlines a comprehensive architecture for building robust Model Context Protocol (MCP) servers with integrated web capabilities. It provides a flexible, maintainable framework that can be adapted to a wide range of implementations while incorporating essential web functionality.

## 1. System Overview

The MCP server architecture follows a layered design with clear separation of concerns, modular components, and standardized interfaces. It extends the core MCP functionality with web capabilities for broader integration options.

```mermaid
flowchart TD
    Client[MCP Client\ne.g., Claude Desktop] <--> EntryPoint[Entry Point Layer]
    WebUI[Web UI\ne.g., React App] <--> WebAPILayer[Web API Layer]
    WebUI <-.WebSocket.-> WebSocketServer[WebSocket Layer]
    
    subgraph Server Architecture
        EntryPoint <--> MCPLayer[MCP Protocol Layer]
        MCPLayer <--> ServiceLayer[Service Layer]
        ServiceLayer <--> DataLayer[Data Access Layer]
        WebAPILayer <--> ServiceLayer
        WebSocketServer <--> ServiceLayer
        
        ConfigSystem[Configuration System] -.-> All
        ErrorHandling[Error Handling] -.-> All
        Logging[Logging System] -.-> All
        
        subgraph "Tools"
            Tool1[Tool 1]
            Tool2[Tool 2]
            ToolN[Tool N]
        end
        
        subgraph "Resources"
            Resource1[Resource 1]
            Resource2[Resource 2]
            ResourceN[Resource N]
        end
        
        subgraph "Prompts"
            Prompt1[Prompt 1]
            Prompt2[Prompt 2]
            PromptN[Prompt N]
        end
        
        Tools <--> ServiceLayer
        Resources <--> ServiceLayer
        Prompts <--> ServiceLayer
        
        Utilities[Utility Layer] <-.-> ServiceLayer
        Utilities <-.-> DataLayer
        Utilities <-.-> MCPLayer
        Utilities <-.-> WebAPILayer
        Utilities <-.-> WebSocketServer
    end
    
    DataLayer <--> DB[(Persistence)]
```

## 2. Project Structure

A well-organized MCP server with Prisma integration follows this directory structure:

```
src/
├── index.ts                  # Entry point
├── initialize.ts             # Initialization logic
├── config.ts                 # Configuration management
├── types.ts                  # Type definitions
├── schema.ts                 # Validation schemas
├── utils/                    # Utility modules
│   ├── index.ts              # Utility exports
│   ├── logging.ts            # Logging utilities
│   ├── validation.ts         # Validation utilities
│   └── ...                   # Additional utilities
│
├── tools/                    # Individual tool implementations
│   ├── index.ts              # Tool registration
│   ├── toolOne.ts            # Individual tool file
│   ├── toolTwo.ts            # Individual tool file
│   └── ...                   # Additional tools
│
├── resources/                # Resource implementations
│   ├── index.ts              # Resource registration  
│   ├── resourceOne.ts        # Individual resource file
│   ├── resourceTwo.ts        # Individual resource file
│   └── ...                   # Additional resources
│
├── prompts/                  # Prompt implementations
│   ├── index.ts              # Prompt registration
│   ├── promptOne.ts          # Individual prompt file
│   ├── promptTwo.ts          # Individual prompt file
│   └── ...                   # Additional prompts
│
├── services/                 # Service layer
│   ├── index.ts              # Service exports
│   ├── someService.ts        # Individual service file
│   └── ...                   # Additional services
│
├── data/                     # Data access layer
│   ├── index.ts              # Data layer exports
│   ├── client.ts             # Prisma client initialization
│   ├── database.ts           # Database management (migrations)
│   ├── repositories/         # Repository implementations
│   │   ├── index.ts          # Repository exports
│   │   ├── baseRepository.ts # Base repository pattern
│   │   └── ...               # Additional repositories
│   └── ...                   # Additional data components
│
├── web/                      # Web API components
│   ├── index.ts              # Web server setup
│   ├── middleware/           # Express middleware
│   │   ├── index.ts          # Middleware exports
│   │   ├── errorHandler.ts   # Error handling middleware
│   │   └── ...               # Additional middleware
│   ├── routes/               # API routes
│   │   ├── index.ts          # Route registration
│   │   ├── someRoutes.ts     # Route definitions
│   │   └── ...               # Additional routes
│   └── controllers/          # API controllers
│       ├── index.ts          # Controller exports
│       ├── someController.ts # Controller logic
│       └── ...               # Additional controllers
│
├── websocket/                # WebSocket components
│   ├── index.ts              # WebSocket server setup
│   ├── events/               # Event definitions
│   │   ├── index.ts          # Event exports
│   │   ├── someEvents.ts     # Event handlers
│   │   └── ...               # Additional events
│   └── ...                   # Additional WebSocket components
│
└── prisma/                   # Prisma configuration
    ├── schema.prisma         # Database schema definition
    └── migrations/           # Database migrations
```

## 3. Architectural Layers

### 3.1 Entry Point Layer

The entry point is the main file that bootstraps the server, typically `index.ts`. It handles:

- Server initialization
- Configuration loading
- Tool/resource/prompt registration
- Connection to MCP transports
- Web server initialization (if enabled)
- WebSocket server initialization (if enabled)
- Error handling for the application lifecycle

```typescript
// index.ts example
import { createServer, initializeDatabase } from './initialize.js';
import { registerAllTools } from './tools/index.js';
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { config, configPromise } from './config.js';
import { startWebServer } from './web/index.js';
import { startWebSocketServer } from './websocket/index.js';

const main = async () => {
    try {
        console.error("Initializing MCP server...");

        // Wait for configuration to load completely
        await configPromise;

        // Initialize database
        await initializeDatabase();

        // Create and configure the MCP server
        const server = createServer();

        // Register all tools/resources/prompts
        registerAllTools(server);

        // Connect MCP transport
        const transport = new StdioServerTransport();
        await server.connect(transport);
        
        // Start web server if enabled in config
        if (config.web.enabled) {
            await startWebServer();
        }
        
        // Start WebSocket server if enabled in config
        if (config.websocket.enabled) {
            await startWebSocketServer();
        }

        console.error("MCP server is running!");
    } catch (error) {
        console.error("Error starting server:", error);
        process.exit(1);
    }
};

// Run the main function
main();
```

### 3.2 MCP Protocol Layer

This layer handles the MCP protocol communication:

- Message handling and routing
- Request/response lifecycle
- Protocol validation
- Session management
- Transport management

```typescript
// initialize.ts example
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { config } from './config.js';

export const createServer = (): McpServer => {
    // Create a new MCP server
    const server = new McpServer({
        name: config.server.name,
        version: config.server.version,
        description: config.server.description
    });

    // Add global error handlers
    process.on('exit', async () => {
        // Cleanup logic
    });

    return server;
};
```

### 3.3 Service Layer

The service layer implements the core business logic:

- Common functionality used across multiple tools
- Implementation of complex operations
- Orchestration of data access
- Integration with external systems

```typescript
// services/dataService.ts example
import { itemRepository } from '../data/repositories/itemRepository.js';
import { logger } from '../utils/logging.js';
import { EntityNotFoundError } from '../utils/errors.js';
import { Prisma } from '@prisma/client';

export class DataService {
    /**
     * Get an item by ID
     */
    public async getItem(id: string): Promise<any> {
        try {
            const item = await itemRepository.findById(id);
            
            if (!item) {
                throw new EntityNotFoundError(`Item with ID ${id} not found`);
            }
            
            return item;
        } catch (error) {
            logger.error(`Error getting item ${id}:`, error);
            throw error;
        }
    }
    
    /**
     * Create a new item
     */
    public async createItem(data: Prisma.ItemCreateInput): Promise<string> {
        try {
            // Validation could happen here
            const item = await itemRepository.create(data);
            
            // Publish event for WebSocket notifications
            this.publishEvent('item_created', { id: item.id, item });
            
            return item.id;
        } catch (error) {
            logger.error(`Error creating item:`, error);
            throw error;
        }
    }
    
    /**
     * Publish an event for WebSocket notifications
     */
    private publishEvent(eventType: string, payload: any): void {
        // EventEmitter implementation or similar
        // This allows WebSocket to subscribe to these events
    }
}

export const dataService = new DataService();
```

### 3.4 Data Access Layer

The data access layer leverages Prisma, a modern ORM that provides type-safe database access, automatic migrations, and efficient query building. Prisma abstracts away the complexity of database operations while maintaining performance and type safety.

#### Prisma Schema

The core of Prisma configuration is the schema file (prisma/schema.prisma) which defines the data models, relationships, and database connection:

```typescript
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite" // or "postgresql", "mysql", etc.
  url      = env("DATABASE_URL")
}

model Item {
  id          String   @id @default(uuid())
  name        String
  description String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String?
  role      String   @default("user")
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

#### Prisma Client

The Prisma Client is initialized and exported from a central location:

```typescript
// data/client.ts
import { PrismaClient } from '@prisma/client';
import { logger } from '../utils/logging.js';

// Create a global singleton Prisma client
const prismaClientSingleton = () => {
  return new PrismaClient({
    log: [
      { level: 'query', emit: 'event' },
      { level: 'error', emit: 'event' },
      { level: 'info', emit: 'event' },
      { level: 'warn', emit: 'event' },
    ],
  });
};

// Use globalThis to ensure a single instance across the application
const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };
export const prisma = globalForPrisma.prisma ?? prismaClientSingleton();

// Set up logging for Prisma client events
prisma.$on('query', (e) => {
  logger.debug('Prisma Query:', e);
});

prisma.$on('error', (e) => {
  logger.error('Prisma Error:', e);
});

// Only do this in development to avoid memory leaks in production
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

#### Repository Pattern with Prisma

The repository pattern can still be implemented with Prisma to maintain a clean architectural boundary:

```typescript
// data/repositories/baseRepository.ts
import { prisma } from '../client.js';
import { logger } from '../../utils/logging.js';

export abstract class BaseRepository<T, CreateInput, UpdateInput> {
  protected abstract model: any;
  
  async findById(id: string): Promise<T | null> {
    try {
      return await this.model.findUnique({
        where: { id },
      });
    } catch (error) {
      logger.error(`Error in findById:`, error);
      throw error;
    }
  }
  
  async findAll(): Promise<T[]> {
    try {
      return await this.model.findMany();
    } catch (error) {
      logger.error(`Error in findAll:`, error);
      throw error;
    }
  }
  
  async create(data: CreateInput): Promise<T> {
    try {
      return await this.model.create({
        data,
      });
    } catch (error) {
      logger.error(`Error in create:`, error);
      throw error;
    }
  }
  
  async update(id: string, data: UpdateInput): Promise<T> {
    try {
      return await this.model.update({
        where: { id },
        data,
      });
    } catch (error) {
      logger.error(`Error in update:`, error);
      throw error;
    }
  }
  
  async delete(id: string): Promise<T> {
    try {
      return await this.model.delete({
        where: { id },
      });
    } catch (error) {
      logger.error(`Error in delete:`, error);
      throw error;
    }
  }
}
```

A concrete repository implementation leverages the typings from Prisma:

```typescript
// data/repositories/itemRepository.ts
import { BaseRepository } from './baseRepository.js';
import { Prisma } from '@prisma/client';
import { prisma } from '../client.js';
import { logger } from '../../utils/logging.js';

type Item = Prisma.ItemGetPayload<{}>;
type ItemCreateInput = Prisma.ItemCreateInput;
type ItemUpdateInput = Prisma.ItemUpdateInput;

export class ItemRepository extends BaseRepository<Item, ItemCreateInput, ItemUpdateInput> {
  protected model = prisma.item;
  
  // Add item-specific query methods
  async findByName(name: string): Promise<Item | null> {
    try {
      return await this.model.findFirst({
        where: { name },
      });
    } catch (error) {
      logger.error(`Error in findByName:`, error);
      throw error;
    }
  }
  
  async findWithPagination(page: number = 1, pageSize: number = 20): Promise<{ items: Item[], total: number }> {
    try {
      const skip = (page - 1) * pageSize;
      
      const [items, total] = await Promise.all([
        this.model.findMany({
          skip,
          take: pageSize,
          orderBy: { createdAt: 'desc' },
        }),
        this.model.count(),
      ]);
      
      return { items, total };
    } catch (error) {
      logger.error(`Error in findWithPagination:`, error);
      throw error;
    }
  }
}

export const itemRepository = new ItemRepository();
```

#### Database Initialization

Prisma provides built-in support for migrations, which are run during application startup:

```typescript
// data/database.ts
import { prisma } from './client.js';
import { logger } from '../utils/logging.js';
import { execSync } from 'child_process';
import { config } from '../config.js';

export const initializeDatabase = async (): Promise<void> => {
  try {
    logger.info('Connecting to database...');
    
    // Test the database connection
    await prisma.$connect();
    
    // In development, optionally run migrations
    if (process.env.NODE_ENV !== 'production' && config.database.runMigrations) {
      logger.info('Running database migrations...');
      execSync('npx prisma migrate deploy', { stdio: 'inherit' });
    }
    
    logger.info('Database initialization completed successfully.');
  } catch (error) {
    logger.error('Failed to initialize database:', error);
    throw error;
  }
};

// Ensure proper cleanup on application shutdown
export const closeDatabaseConnection = async (): Promise<void> => {
  try {
    await prisma.$disconnect();
    logger.info('Database connection closed.');
  } catch (error) {
    logger.error('Error closing database connection:', error);
  }
};
```

The combination of Prisma's type-safe client, schema-based modeling, and automated migrations significantly simplifies database operations while maintaining architectural best practices like the repository pattern.

### 3.5 Web API Layer

Provides RESTful endpoints for web clients:

- Express server setup
- API routes and controllers
- Middleware for authentication, logging, etc.
- Request validation
- Response formatting

```typescript
// web/index.ts example
import express from 'express';
import { config } from '../config.js';
import { logger } from '../utils/logging.js';
import { registerRoutes } from './routes/index.js';
import { errorHandler } from './middleware/errorHandler.js';

const app = express();

export const startWebServer = async (): Promise<void> => {
    // Configure middleware
    app.use(express.json());
    app.use(express.urlencoded({ extended: true }));
    
    // Serve static files if configured
    if (config.web.staticPath) {
        app.use(express.static(config.web.staticPath));
    }
    
    // Register all routes
    registerRoutes(app);
    
    // Add error handling middleware
    app.use(errorHandler);
    
    // Start the server
    return new Promise((resolve) => {
        const server = app.listen(config.web.port, () => {
            logger.info(`Web server running on port ${config.web.port}`);
            resolve();
        });
        
        server.on('error', (error) => {
            logger.error('Web server error:', error);
        });
    });
};
```

Route implementation:

```typescript
// web/routes/itemRoutes.ts example
import { Router } from 'express';
import { itemController } from '../controllers/itemController.js';

export const itemRoutes = Router();

itemRoutes.get('/:id', itemController.getItem);
itemRoutes.post('/', itemController.createItem);
itemRoutes.put('/:id', itemController.updateItem);
itemRoutes.delete('/:id', itemController.deleteItem);
```

Controller implementation:

```typescript
// web/controllers/itemController.ts example
import { Request, Response, NextFunction } from 'express';
import { dataService } from '../../services/dataService.js';
import { ValidationError } from '../../utils/errors.js';

export const itemController = {
    async getItem(req: Request, res: Response, next: NextFunction): Promise<void> {
        try {
            const item = await dataService.getItem(req.params.id);
            res.json(item);
        } catch (error) {
            next(error);
        }
    },
    
    async createItem(req: Request, res: Response, next: NextFunction): Promise<void> {
        try {
            // Validate request body
            if (!req.body.name) {
                throw new ValidationError('Name is required');
            }
            
            const id = await dataService.createItem(req.body);
            res.status(201).json({ id });
        } catch (error) {
            next(error);
        }
    },
    
    // Other controller methods
};
```

### 3.6 WebSocket Layer

Provides real-time updates to web clients:

- WebSocket server initialization
- Connection management
- Event handling and broadcasting
- Authentication and authorization
- Subscription management

```typescript
// websocket/index.ts example
import { WebSocketServer, WebSocket } from 'ws';
import { config } from '../config.js';
import { logger } from '../utils/logging.js';
import { registerEventHandlers } from './events/index.js';
import { EventEmitter } from 'events';

// Create a global event bus for pub-sub pattern
export const eventBus = new EventEmitter();

export class WebSocketManager {
    private wss: WebSocketServer;
    private connections: Set<WebSocket>;
    
    constructor() {
        this.connections = new Set();
    }
    
    async initialize(): Promise<void> {
        this.wss = new WebSocketServer({ port: config.websocket.port });
        
        this.wss.on('connection', (ws) => {
            this.connections.add(ws);
            
            ws.on('message', (message) => {
                this.handleMessage(ws, message);
            });
            
            ws.on('close', () => {
                this.connections.delete(ws);
            });
        });
        
        // Register event handlers
        registerEventHandlers(eventBus, this);
        
        logger.info(`WebSocket server running on port ${config.websocket.port}`);
    }
    
    private handleMessage(ws: WebSocket, message: WebSocket.Data): void {
        try {
            const parsed = JSON.parse(message.toString());
            // Handle different message types
        } catch (error) {
            logger.error('Error handling WebSocket message:', error);
        }
    }
    
    broadcast(eventType: string, payload: any): void {
        const message = JSON.stringify({ type: eventType, payload });
        
        this.connections.forEach(ws => {
            if (ws.readyState === WebSocket.OPEN) {
                ws.send(message);
            }
        });
    }
}

const webSocketManager = new WebSocketManager();

export const startWebSocketServer = async (): Promise<void> => {
    await webSocketManager.initialize();
};
```

Event handler implementation:

```typescript
// websocket/events/itemEvents.ts example
import { EventEmitter } from 'events';
import { WebSocketManager } from '../index.js';

export const registerItemEvents = (eventBus: EventEmitter, wsManager: WebSocketManager): void => {
    eventBus.on('item_created', (data) => {
        wsManager.broadcast('item_created', data);
    });
    
    eventBus.on('item_updated', (data) => {
        wsManager.broadcast('item_updated', data);
    });
    
    eventBus.on('item_deleted', (data) => {
        wsManager.broadcast('item_deleted', data);
    });
};
```

### 3.7 Utility Layer

Provides supporting functionality to all other layers:

- Logging utilities
- Validation helpers
- Error handling classes
- Date/time manipulation
- String processing
- Network utilities

```typescript
// utils/errors.ts example
export class BaseError extends Error {
    public code: string;
    public status: number;
    public details?: any;
    
    constructor(message: string, code: string, status: number, details?: any) {
        super(message);
        this.name = this.constructor.name;
        this.code = code;
        this.status = status;
        this.details = details;
    }
}

export class ValidationError extends BaseError {
    constructor(message: string, details?: any) {
        super(message, 'VALIDATION_ERROR', 400, details);
    }
}

export class EntityNotFoundError extends BaseError {
    constructor(message: string) {
        super(message, 'NOT_FOUND', 404);
    }
}

export class DatabaseError extends BaseError {
    constructor(message: string, details?: any) {
        super(message, 'DATABASE_ERROR', 500, details);
    }
}
```

### 3.8 Configuration System

Manages server configuration with appropriate defaults and overrides:

```typescript
// config.ts example
export interface Config {
    server: {
        name: string;
        version: string;
        description?: string;
    };
    database: {
        provider: 'sqlite' | 'postgresql' | 'mysql';
        connectionString: string;
        runMigrations?: boolean;
        logQueries?: boolean;
        poolSize?: number;
        shadowDatabaseUrl?: string; // For Prisma migrations
    };
    web: {
        enabled: boolean;
        port: number;
        staticPath?: string;
    };
    websocket: {
        enabled: boolean;
        port: number;
    };
    logging: {
        level: 'debug' | 'info' | 'warn' | 'error';
        format?: 'json' | 'text';
    };
}

const defaultConfig: Config = {
    server: {
        name: 'mcp-server',
        version: '1.0.0',
        description: 'MCP Server'
    },
    database: {
        provider: 'sqlite',
        connectionString: 'file:./dev.db',
        runMigrations: false,
        logQueries: false,
        poolSize: 10
    },
    web: {
        enabled: false,
        port: 3000
    },
    websocket: {
        enabled: false,
        port: 3001
    },
    logging: {
        level: 'info',
        format: 'text'
    }
};

// Load configuration from environment
function loadEnvConfig(): Partial<Config> {
    return {
        server: {
            name: process.env.SERVER_NAME || defaultConfig.server.name,
            version: process.env.SERVER_VERSION || defaultConfig.server.version,
            description: process.env.SERVER_DESCRIPTION || defaultConfig.server.description
        },
        database: {
            provider: (process.env.DB_PROVIDER as any) || defaultConfig.database.provider,
            connectionString: process.env.DATABASE_URL || defaultConfig.database.connectionString,
            runMigrations: process.env.DB_RUN_MIGRATIONS === 'true' || defaultConfig.database.runMigrations,
            logQueries: process.env.DB_LOG_QUERIES === 'true' || defaultConfig.database.logQueries,
            poolSize: process.env.DB_POOL_SIZE ? parseInt(process.env.DB_POOL_SIZE) : defaultConfig.database.poolSize,
            shadowDatabaseUrl: process.env.DB_SHADOW_URL
        },
        web: {
            enabled: process.env.WEB_ENABLED === 'true' || defaultConfig.web.enabled,
            port: process.env.WEB_PORT ? parseInt(process.env.WEB_PORT) : defaultConfig.web.port,
            staticPath: process.env.WEB_STATIC_PATH || defaultConfig.web.staticPath
        },
        websocket: {
            enabled: process.env.WS_ENABLED === 'true' || defaultConfig.websocket.enabled,
            port: process.env.WS_PORT ? parseInt(process.env.WS_PORT) : defaultConfig.websocket.port
        },
        logging: {
            level: (process.env.LOG_LEVEL as any) || defaultConfig.logging.level,
            format: (process.env.LOG_FORMAT as any) || defaultConfig.logging.format
        }
    };
}

// Deep merge objects
function deepMerge<T>(target: T, source: Partial<T>): T {
    // Implementation
    return mergedObject;
}

// Initialize configuration
console.error("Loading configuration...");
let config: Config = { ...defaultConfig };

// Load configuration asynchronously
const configPromise = Promise.resolve().then(() => {
    const envConfig = loadEnvConfig();
    config = deepMerge(config, envConfig);
    return config;
});

export { config, configPromise };
```

## 4. Modular Components

### 4.1 Tools

Tools are implemented as separate modules for better maintainability:

```typescript
// tools/exampleTool.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";
import { dataService } from "../services/index.js";
import { logger } from "../utils/logging.js";

/**
 * Tool that processes data with customizable parameters
 */
export const exampleTool = (server: McpServer): void => {
    server.tool(
        "example-tool",
        "This is an example tool that processes data with customizable parameters",
        {
            inputData: z.string(),
            options: z.object({
                optionA: z.boolean().optional().default(true),
                optionB: z.number().optional().default(10)
            }).optional()
        },
        async (params) => {
            try {
                logger.info(`Processing data with example tool: ${params.inputData.substring(0, 50)}...`);
                
                // Process the data
                const result = await dataService.processData(params.inputData, params.options);
                
                // Return the result
                return {
                    content: [{
                        type: "text",
                        text: result
                    }]
                };
            } catch (error) {
                logger.error(`Error in example tool:`, error);
                return {
                    content: [{
                        type: "text",
                        text: `Error processing data: ${error instanceof Error ? error.message : String(error)}`
                    }]
                };
            }
        }
    );
};
```

All tools are registered in a central location:

```typescript
// tools/index.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { exampleTool } from "./exampleTool.js";
import { anotherTool } from "./anotherTool.js";
// Import other tools

/**
 * Register all tools with the server
 */
export const registerAllTools = (server: McpServer): void => {
    exampleTool(server);
    anotherTool(server);
    // Register other tools
};
```

### 4.2 Resources

Resources are implemented in a similar modular fashion:

```typescript
// resources/exampleResource.ts
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";
import { dataService } from "../services/index.js";
import { logger } from "../utils/logging.js";

/**
 * Register an example resource
 */
export const registerExampleResource = (server: McpServer): void => {
    server.resource(
        "example-resource",
        new ResourceTemplate("example://{id}", { list: () => listExampleResources() }),
        async (uri, { id }) => {
            try {
                logger.info(`Fetching resource: ${id}`);
                
                // Get the resource data
                const data = await dataService.getResourceData(id);
                
                // Return the resource
                return {
                    contents: [{
                        uri: uri.href,
                        text: data,
                        mimeType: "text/plain"
                    }]
                };
            } catch (error) {
                logger.error(`Error fetching resource:`, error);
                throw error;
            }
        }
    );
};

/**
 * List available example resources
 */
async function listExampleResources() {
    const resources = await dataService.listResources();
    return resources.map(resource => ({
        uri: `example://${resource.id}`,
        name: resource.name,
        description: resource.description
    }));
}
```

### 4.3 Prompts

Prompts follow the same modular pattern:

```typescript
// prompts/examplePrompt.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";
import { logger } from "../utils/logging.js";

/**
 * Register an example prompt
 */
export const registerExamplePrompt = (server: McpServer): void => {
    server.prompt(
        "example-prompt",
        "An example prompt for demonstrating the architecture",
        {
            parameter: z.string()
        },
        async ({ parameter }) => {
            logger.info(`Generating prompt with parameter: ${parameter}`);
            
            return {
                messages: [{
                    role: "user",
                    content: {
                        type: "text",
                        text: `This is an example prompt with parameter: ${parameter}`
                    }
                }]
            };
        }
    );
};
```

## 5. Implementation Patterns

### 5.1 Request Handler Pattern

This pattern is used for handling API requests and MCP protocol requests:

```typescript
// Example in MCP tool handler
server.tool(
    "tool-name",
    "Tool description",
    { /* schema */ },
    async (params) => {
        try {
            // 1. Validate params
            // 2. Process the request
            // 3. Return the result
            return { /* result */ };
        } catch (error) {
            // Handle error
            return { /* error result */ };
        }
    }
);

// Example in Express controller
async function handleRequest(req: Request, res: Response, next: NextFunction) {
    try {
        // 1. Validate request
        // 2. Process the request
        // 3. Send the response
        res.json({ /* result */ });
    } catch (error) {
        // Pass to error handler middleware
        next(error);
    }
}
```

### 5.2 Repository Pattern

The repository pattern provides a clean interface to data storage. With Prisma, this pattern is enhanced with type safety while maintaining the separation of concerns:

```typescript
// data/repositories/itemRepository.ts
import { BaseRepository } from './baseRepository.js';
import { prisma } from '../client.js';
import { Prisma, Item } from '@prisma/client';
import { logger } from '../../utils/logging.js';

export class ItemRepository extends BaseRepository<
  Item,                        // Entity type
  Prisma.ItemCreateInput,      // Create input type
  Prisma.ItemUpdateInput       // Update input type
> {
  // Reference to the Prisma model
  protected model = prisma.item;
  
  // Add entity-specific query methods beyond the base ones
  async findByCategory(category: string): Promise<Item[]> {
    try {
      return await this.model.findMany({
        where: {
          category: category
        },
        orderBy: {
          createdAt: 'desc'
        }
      });
    } catch (error) {
      logger.error(`Error finding items by category ${category}:`, error);
      throw error;
    }
  }
  
  async searchByName(term: string): Promise<Item[]> {
    try {
      return await this.model.findMany({
        where: {
          name: {
            contains: term
          }
        },
        take: 20
      });
    } catch (error) {
      logger.error(`Error searching items by name ${term}:`, error);
      throw error;
    }
  }
}

// Create a singleton instance
export const itemRepository = new ItemRepository();
```

The Prisma implementation of the repository pattern offers several advantages:

1. **Type Safety**: Leverages Prisma's generated types for complete type safety
2. **Query Building**: Uses Prisma's fluent API for building complex queries
3. **Performance**: Benefits from Prisma's optimized query generation
4. **Maintainability**: Keeps business logic separate from data access
5. **Testability**: Allows easy mocking of the repository for unit tests

This approach maintains the architectural boundary between services and database while taking advantage of Prisma's powerful features.

### 5.3 Publisher-Subscriber Pattern

This pattern is used for real-time updates and event-driven architecture:

```typescript
// Publisher: Service publishing an event
private publishEvent(eventType: string, payload: any): void {
    eventBus.emit(eventType, payload);
}

// Subscriber: WebSocket listening for events
eventBus.on('item_created', (data) => {
    wsManager.broadcast('item_created', data);
});
```

### 5.4 Singleton Pattern

This pattern is used for services that should have only one instance:

```typescript
export class Logger {
    private static instance: Logger | null = null;
    
    private constructor() {
        // Initialize
    }
    
    public static getInstance(): Logger {
        if (!Logger.instance) {
            Logger.instance = new Logger();
        }
        return Logger.instance;
    }
    
    // Logger methods
}

export const logger = Logger.getInstance();
```

### 5.5 Dependency Injection

This pattern is used to provide dependencies to components:

```typescript
// Simple dependency injection
export const createService = (repository, logger) => {
    return {
        async getItem(id) {
            logger.info(`Getting item ${id}`);
            return repository.findById(id);
        }
    };
};

// Usage
const itemService = createService(itemRepository, logger);
```

## 6. Error Handling

### 6.1 Error Classes

Define custom error classes for different error types:

```typescript
export class BaseError extends Error {
    public code: string;
    public status: number;
    
    constructor(message: string, code: string, status: number) {
        super(message);
        this.name = this.constructor.name;
        this.code = code;
        this.status = status;
        Error.captureStackTrace(this, this.constructor);
    }
}

export class ValidationError extends BaseError {
    constructor(message: string) {
        super(message, 'VALIDATION_ERROR', 400);
    }
}

// Other error classes
```

### 6.2 Error Handling in MCP Tools

Handle errors in MCP tools consistently:

```typescript
server.tool(
    "example-tool",
    "Tool description",
    { /* schema */ },
    async (params) => {
        try {
            // Tool implementation
        } catch (error) {
            logger.error(`Error in example tool:`, error);
            
            // Return a formatted error response
            return {
                content: [{
                    type: "text",
                    text: formatErrorMessage(error)
                }],
                isError: true
            };
        }
    }
);

function formatErrorMessage(error: unknown): string {
    if (error instanceof ValidationError) {
        return `Validation error: ${error.message}`;
    } else if (error instanceof EntityNotFoundError) {
        return `Not found: ${error.message}`;
    } else {
        return `An unexpected error occurred: ${error instanceof Error ? error.message : String(error)}`;
    }
}
```

### 6.3 Error Handling in Web API

Handle errors in web API using middleware:

```typescript
// web/middleware/errorHandler.ts
import { Request, Response, NextFunction } from 'express';
import { BaseError } from '../../utils/errors.js';
import { logger } from '../../utils/logging.js';

export const errorHandler = (
    error: Error,
    req: Request,
    res: Response,
    next: NextFunction
): void => {
    logger.error(`API error:`, error);
    
    if (error instanceof BaseError) {
        res.status(error.status).json({
            error: error.message,
            code: error.code,
            details: error.details
        });
    } else {
        // For unexpected errors, return a generic error
        res.status(500).json({
            error: 'Internal Server Error',
            code: 'INTERNAL_ERROR'
        });
    }
};
```

## 7. Security Considerations

### 7.1 Input Validation

Always validate inputs using schemas:

```typescript
import { z } from 'zod';

const UserSchema = z.object({
    name: z.string().min(1).max(100),
    email: z.string().email(),
    role: z.enum(['admin', 'user'])
});

// In API controller
const validateUser = (req: Request): void => {
    try {
        UserSchema.parse(req.body);
    } catch (error) {
        if (error instanceof z.ZodError) {
            throw new ValidationError('Invalid user data', error.errors);
        }
        throw error;
    }
};
```

### 7.2 Authentication and Authorization

Implement authentication middleware for web API:

```typescript
// web/middleware/auth.ts
import { Request, Response, NextFunction } from 'express';
import { UnauthorizedError, ForbiddenError } from '../../utils/errors.js';

export const authenticate = (req: Request, res: Response, next: NextFunction): void => {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
        throw new UnauthorizedError('Authentication required');
    }
    
    try {
        // Verify token and set user on request
        req.user = verifyToken(token);
        next();
    } catch (error) {
        next(error);
    }
};

export const authorize = (roles: string[]) => {
    return (req: Request, res: Response, next: NextFunction): void => {
        if (!req.user) {
            throw new UnauthorizedError('Authentication required');
        }
        
        if (!roles.includes(req.user.role)) {
            throw new ForbiddenError('Insufficient permissions');
        }
        
        next();
    };
};
```

### 7.3 Data Sanitization

Sanitize data before using it in SQL queries or other sensitive contexts:

```typescript
// With Prisma, SQL injection is automatically prevented when using parameterized queries
// For example, this Prisma query is safe from SQL injection:
const users = await prisma.user.findMany({
  where: {
    name: userInputName  // Prisma safely parameterizes this
  }
});

// For other contexts, still sanitize inputs:
import { escape } from 'sqlstring';

// For rare cases where raw SQL is needed:
const result = await prisma.$queryRaw`SELECT * FROM users WHERE name = ${name}`;
// Prisma's $queryRaw uses tagged templates which safely parameterize inputs
```

### 7.4 Rate Limiting

Implement rate limiting for web API:

```typescript
// web/middleware/rateLimit.ts
import rateLimit from 'express-rate-limit';
import { config } from '../../config.js';

export const apiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: config.web.rateLimit.maxRequests || 100,
    standardHeaders: true,
    legacyHeaders: false,
    message: {
        error: 'Too many requests, please try again later',
        code: 'RATE_LIMIT_EXCEEDED'
    }
});
```

## 8. Performance Considerations

### 8.1 Connection Pooling

Prisma automatically handles connection pooling, eliminating the need for manual connection management:

```typescript
// Prisma manages the connection pool internally
// No manual pool configuration is needed

// The Prisma client is configured once and reused
import { PrismaClient } from '@prisma/client';
import { config } from '../config.js';

// Connection pooling settings come from the configuration
const prisma = new PrismaClient({
  datasources: {
    db: {
      url: config.database.connectionString,
    },
  },
  // Configure connection pool if needed
  log: config.database.logQueries ? ['query', 'error', 'warn'] : ['error'],
});

// Prisma automatically handles:
// - Connection acquisition
// - Connection pooling
// - Connection release
// - Pool sizing
// - Connection timeouts
// - Connection recycling
```

To tune connection pool settings, you can modify Prisma's configuration in your environment variables:

```
# .env
# Default connection limit for PostgreSQL
DATABASE_CONNECTION_LIMIT=10 

# Add query logging
DATABASE_LOG_QUERIES=true
```

Or programmatically in your `PrismaClient` configuration:

```typescript
const prisma = new PrismaClient({
  datasourceUrl: config.database.connectionString,
  // PostgreSQL specific connection options
  // The format depends on the database provider being used
  connectionLimit: config.database.poolSize || 10,
});
```

Prisma's connection pooling is automatically optimized for your database type and handles important considerations like:

- Connection limits
- Idle timeouts
- Connection validation
- Connection distribution
- Resilience and retry logic

### 8.2 Caching

Implement caching for frequently accessed data:

```typescript
import NodeCache from 'node-cache';
import { config } from '../config.js';

export class CacheManager {
    private static instance: CacheManager | null = null;
    private cache: NodeCache;
    
    private constructor() {
        this.cache = new NodeCache({
            stdTTL: config.cache.ttl || 60, // Default TTL in seconds
            checkperiod: 120
        });
    }
    
    public static getInstance(): CacheManager {
        if (!CacheManager.instance) {
            CacheManager.instance = new CacheManager();
        }
        return CacheManager.instance;
    }
    
    public get<T>(key: string): T | undefined {
        return this.cache.get<T>(key);
    }
    
    public set<T>(key: string, value: T, ttl?: number): boolean {
        return this.cache.set<T>(key, value, ttl);
    }
    
    public del(key: string): number {
        return this.cache.del(key);
    }
    
    public flush(): void {
        this.cache.flushAll();
    }
}

export const cacheManager = CacheManager.getInstance();
```

### 8.3 Pagination

Implement pagination for large data sets:

```typescript
// In repository with Prisma
async findAll(page: number = 1, pageSize: number = 20): Promise<{ items: T[], total: number }> {
    const skip = (page - 1) * pageSize;
    
    // Prisma makes pagination extremely simple
    const [items, total] = await Promise.all([
        this.model.findMany({
            skip,
            take: pageSize,
            orderBy: {
                createdAt: 'desc'
            }
        }),
        this.model.count()
    ]);
    
    return { items, total };
}

// In API controller
async getAllItems(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
        const page = parseInt(req.query.page as string) || 1;
        const pageSize = parseInt(req.query.pageSize as string) || 20;
        
        const { items, total } = await itemRepository.findAll(page, pageSize);
        
        res.json({
            items,
            pagination: {
                page,
                pageSize,
                total,
                totalPages: Math.ceil(total / pageSize)
            }
        });
    } catch (error) {
        next(error);
    }
}
```

## 9. Testing Strategy

### 9.1 Unit Testing

Test individual components in isolation:

```typescript
// services/dataService.test.ts
import { dataService } from './dataService.js';
import { prisma } from '../data/client.js';
import { EventEmitter } from 'events';

// Mock dependencies
jest.mock('../data/client.js', () => ({
    prisma: {
        item: {
            findUnique: jest.fn(),
            create: jest.fn()
        }
    }
}));

// Create a mock event bus
const mockEventBus = new EventEmitter();

describe('DataService', () => {
    beforeEach(() => {
        jest.clearAllMocks();
    });
    
    describe('getItem', () => {
        it('should return an item when found', async () => {
            // Arrange
            const mockItem = { id: '123', name: 'Test Item' };
            (prisma.item.findUnique as jest.Mock).mockResolvedValue(mockItem);
            
            // Act
            const result = await dataService.getItem('123');
            
            // Assert
            expect(result).toEqual(mockItem);
            expect(prisma.item.findUnique).toHaveBeenCalledWith({
                where: { id: '123' }
            });
        });
        
        it('should throw EntityNotFoundError when item not found', async () => {
            // Arrange
            (prisma.item.findUnique as jest.Mock).mockResolvedValue(null);
            
            // Act & Assert
            await expect(dataService.getItem('123')).rejects.toThrow('Item with ID 123 not found');
        });
    });
});
```

### 9.2 Integration Testing

Test multiple components working together:

```typescript
// integration/dataFlow.test.ts
import { createServer } from '../initialize.js';
import { initializeDatabase } from '../data/database.js';
import { config } from '../config.js';
import { prisma } from '../data/client.js';

// Mock Prisma client
jest.mock('../data/client.js', () => {
    const { PrismaClient } = require('@prisma/client');
    const mockPrismaClient = new PrismaClient();
    
    // Mock specific Prisma methods as needed
    mockPrismaClient.item.findMany = jest.fn();
    
    return {
        prisma: mockPrismaClient
    };
});

describe('Data Flow Integration Tests', () => {
    let server;
    
    beforeAll(async () => {
        // Configure test database
        config.database.connectionString = 'file::memory:';
        
        // Initialize database with test data
        await initializeDatabase();
        
        // Create server instance
        server = createServer();
    });
    
    it('should process data through multiple layers', async () => {
        // Arrange
        const toolHandler = server.findToolHandler('test-tool');
        const mockData = { name: 'Test Item' };
        (prisma.item.findMany as jest.Mock).mockResolvedValue([mockData]);
        
        // Act
        const result = await toolHandler({ param: 'test' });
        
        // Assert
        expect(result.content[0].text).toContain('Processed: test');
        expect(prisma.item.findMany).toHaveBeenCalled();
    });
});
```

### 9.3 End-to-End Testing

Test the complete system including web API:

```typescript
// e2e/api.test.ts
import request from 'supertest';
import { app } from '../web/index.js';
import { initializeDatabase } from '../data/database.js';
import { prisma } from '../data/client.js';

// Prepare test database
beforeAll(async () => {
    // Use an in-memory database for tests
    process.env.DATABASE_URL = 'file::memory:';
    
    // Initialize test database
    await initializeDatabase();
    
    // Seed with test data
    await prisma.item.create({
        data: {
            id: '123',
            name: 'Test Item',
            description: 'A test item'
        }
    });
});

afterAll(async () => {
    // Clean up
    await prisma.$disconnect();
});

describe('API End-to-End Tests', () => {
    describe('GET /api/items/:id', () => {
        it('should return an item when it exists', async () => {
            // Arrange
            const id = '123';
            
            // Act
            const response = await request(app)
                .get(`/api/items/${id}`)
                .expect(200);
            
            // Assert
            expect(response.body).toHaveProperty('id', id);
            expect(response.body).toHaveProperty('name', 'Test Item');
        });
        
        it('should return 404 when item not found', async () => {
            // Act
            const response = await request(app)
                .get('/api/items/nonexistent')
                .expect(404);
            
            // Assert
            expect(response.body).toHaveProperty('error');
            expect(response.body.code).toBe('NOT_FOUND');
        });
    });
});
```

## 10. Deployment Considerations

### 10.1 Environment Configuration

Use environment variables for configuration:

```bash
# Example .env file
SERVER_NAME=mcp-server
SERVER_VERSION=1.0.0
DATABASE_URL=postgresql://username:password@localhost:5432/mydatabase
DB_PROVIDER=postgresql
DB_RUN_MIGRATIONS=true
WEB_ENABLED=true
WEB_PORT=3000
WS_ENABLED=true
WS_PORT=3001
LOG_LEVEL=info
```

### 10.2 Docker Support

Create a Dockerfile for containerization:

```dockerfile
FROM node:16-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY prisma ./prisma/

# Install dependencies
RUN npm ci --production
# Generate Prisma client
RUN npx prisma generate

# Copy application code
COPY dist/ ./dist/

# Set environment variables
ENV NODE_ENV=production
ENV SERVER_NAME=mcp-server
ENV WEB_ENABLED=true
ENV WEB_PORT=3000
ENV WS_ENABLED=true
ENV WS_PORT=3001

# Expose ports
EXPOSE 3000 3001

# Run the application
CMD ["node", "dist/index.js"]
```

### 10.3 Health Checks

Implement health check endpoints:

```typescript
// web/routes/healthRoutes.ts
import { Router } from 'express';
import { prisma } from '../../data/client.js';

export const healthRoutes = Router();

healthRoutes.get('/health', async (req, res) => {
    try {
        // Check database connection
        await prisma.$queryRaw`SELECT 1`;
        
        res.json({
            status: 'ok',
            timestamp: new Date().toISOString(),
            services: {
                database: 'up'
            }
        });
    } catch (error) {
        res.status(500).json({
            status: 'error',
            timestamp: new Date().toISOString(),
            services: {
                database: 'down'
            },
            error: error instanceof Error ? error.message : String(error)
        });
    }
});
```

## Conclusion

This architecture provides a comprehensive framework for building MCP servers with integrated web capabilities. By leveraging Prisma, the data access layer becomes more type-safe, maintainable, and efficient. Following this approach, you can create servers that are:

- **Modular**: Clear separation of concerns with well-defined interfaces
- **Maintainable**: Organized code with consistent patterns
- **Extensible**: Easy to add new features and capabilities
- **Robust**: Comprehensive error handling and validation
- **Performant**: Optimized for different usage scenarios
- **Secure**: Built-in security best practices
- **Testable**: Designed for effective testing at all levels

The architecture is flexible enough to support various implementations while providing a solid foundation for building complex MCP servers with web and real-time capabilities.