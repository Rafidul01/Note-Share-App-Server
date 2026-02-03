# Note Taking Application - Backend Structure (TypeScript)

## Tech Stack
- **Runtime**: Node.js
- **Language**: TypeScript
- **Framework**: Express.js
- **Database**: MongoDB (Native Driver)
- **API**: GraphQL (Apollo Server)
- **Package Manager**: pnpm
- **Image Storage**: Firebase Storage (handled from frontend)
- **Authentication**: Firebase Auth (frontend only)

---

## Project Structure

```
backend/
├── src/
│   ├── config/
│   │   ├── database.config.ts
│   │   ├── apollo.config.ts
│   │   ├── env.config.ts
│   │   └── constants.ts
│   │
│   ├── controllers/
│   │   ├── note.controller.ts
│   │   ├── tag.controller.ts
│   │   ├── user.controller.ts
│   │   ├── share.controller.ts
│   │   └── image.controller.ts
│   │
│   ├── middlewares/
│   │   ├── error.middleware.ts
│   │   ├── rateLimit.middleware.ts
│   │   └── logger.middleware.ts
│   │
│   ├── models/
│   │   ├── note.model.ts
│   │   ├── tag.model.ts
│   │   ├── user.model.ts
│   │   └── share.model.ts
│   │
│   ├── routes/
│   │   ├── index.ts
│   │   ├── note.route.ts
│   │   ├── tag.route.ts
│   │   ├── user.route.ts
│   │   ├── share.route.ts
│   │   └── image.route.ts
│   │
│   ├── services/
│   │   ├── note.service.ts
│   │   ├── tag.service.ts
│   │   ├── user.service.ts
│   │   ├── share.service.ts
│   │   ├── image.service.ts
│   │   └── email.service.ts
│   │
│   ├── graphql/
│   │   ├── schema/
│   │   │   ├── index.ts
│   │   │   ├── note.schema.ts
│   │   │   ├── tag.schema.ts
│   │   │   ├── user.schema.ts
│   │   │   └── share.schema.ts
│   │   ├── resolvers/
│   │   │   ├── index.ts
│   │   │   ├── note.resolver.ts
│   │   │   ├── tag.resolver.ts
│   │   │   ├── user.resolver.ts
│   │   │   └── share.resolver.ts
│   │   └── context.ts
│   │
│   ├── types/
│   │   ├── express.d.ts
│   │   ├── note.types.ts
│   │   ├── tag.types.ts
│   │   ├── user.types.ts
│   │   ├── share.types.ts
│   │   └── common.types.ts
│   │
│   ├── utils/
│   │   ├── response.util.ts
│   │   ├── error.util.ts
│   │   ├── logger.util.ts
│   │   └── helpers.util.ts
│   │

│   │
│   ├── app.ts
│   └── server.ts
│
├── tests/
│   ├── unit/
│   │   ├── services/
│   │   └── utils/
│   ├── integration/
│   │   ├── controllers/
│   │   └── routes/
│   └── setup.ts
│
├── .env.example
├── .gitignore
├── .eslintrc.json
├── .prettierrc
├── tsconfig.json
├── package.json
├── pnpm-lock.yaml
└── README.md
```

---

## Detailed File Structure & Responsibilities

### 1. Config Layer (`src/config/`)
Configuration files for various services and environment setup.

**Files:**
- `database.config.ts` - MongoDB native driver connection setup
- `apollo.config.ts` - Apollo Server configuration
- `env.config.ts` - Environment variables validation and export
- `constants.ts` - Application constants

**Note:** No Firebase Admin SDK needed since auth is handled on frontend.

---

### 2. Models Layer (`src/models/`)
MongoDB collection interfaces and validation schemas.

**Files:**
- `note.model.ts` - Note interface and collection operations
- `tag.model.ts` - Tag interface and collection operations
- `user.model.ts` - User interface and collection operations
- `share.model.ts` - Share permissions interface

**Example Structure:**
```typescript
// note.model.ts
import { ObjectId } from 'mongodb';
import { getDatabase } from '../config/database.config';

export interface INote {
  _id?: ObjectId;
  title: string;
  content: string;
  images: string[];
  tags: ObjectId[];
  ownerId: ObjectId;
  sharedWith: ObjectId[];
  createdAt: Date;
  updatedAt: Date;
}

export class NoteModel {
  private static collectionName = 'notes';

  static getCollection() {
    const db = getDatabase();
    return db.collection<INote>(this.collectionName);
  }

  static async createIndexes() {
    const collection = this.getCollection();
    await collection.createIndex({ ownerId: 1 });
    await collection.createIndex({ sharedWith: 1 });
    await collection.createIndex({ tags: 1 });
    await collection.createIndex({ createdAt: -1 });
  }
}
```

---

### 3. Services Layer (`src/services/`)
Business logic and data manipulation.

**Files:**
- `note.service.ts` - CRUD operations for notes
- `tag.service.ts` - Tag management logic
- `user.service.ts` - User operations
- `share.service.ts` - Note sharing logic
- `image.service.ts` - Image upload/delete with Firebase Storage
- `email.service.ts` - Email notifications (optional)

**Responsibilities:**
- Database queries
- Business logic
- Data transformation
- External API calls

---

### 4. Controllers Layer (`src/controllers/`)
Request handling and response formatting.

**Files:**
- `note.controller.ts` - Handle note-related requests
- `tag.controller.ts` - Handle tag operations
- `user.controller.ts` - Handle user operations
- `share.controller.ts` - Handle sharing operations
- `image.controller.ts` - Handle image uploads

**Example Structure:**
```typescript
// note.controller.ts
import { Request, Response, NextFunction } from 'express';
import NoteService from '../services/note.service';
import { successResponse, errorResponse } from '../utils/response.util';

export class NoteController {
  async createNote(req: Request, res: Response, next: NextFunction) {
    try {
      const { userId, ...noteData } = req.body;
      const note = await NoteService.createNote(userId, noteData);
      return successResponse(res, note, 'Note created successfully', 201);
    } catch (error) {
      next(error);
    }
  }

  async getNotes(req: Request, res: Response, next: NextFunction) {
    try {
      const { userId } = req.params;
      const notes = await NoteService.getUserNotes(userId);
      return successResponse(res, notes, 'Notes fetched successfully');
    } catch (error) {
      next(error);
    }
  }

  // ... other methods
}

export default new NoteController();
```

---

### 5. Routes Layer (`src/routes/`)
API endpoint definitions.

**Files:**
- `index.ts` - Main router aggregator
- `note.route.ts` - Note endpoints
- `tag.route.ts` - Tag endpoints
- `user.route.ts` - User endpoints
- `share.route.ts` - Share endpoints
- `image.route.ts` - Image upload endpoints

**Example Structure:**
```typescript
// note.route.ts
import { Router } from 'express';
import NoteController from '../controllers/note.controller';

const router = Router();

// All routes expect userId to be sent from frontend
router.post('/', NoteController.createNote);
router.get('/:userId', NoteController.getNotes);
router.get('/:userId/:id', NoteController.getNoteById);
router.put('/:id', NoteController.updateNote);
router.delete('/:id', NoteController.deleteNote);

export default router;
```

---

### 6. Middlewares Layer (`src/middlewares/`)
Request processing.

**Files:**
- `error.middleware.ts` - Global error handler
- `rateLimit.middleware.ts` - Rate limiting
- `logger.middleware.ts` - Request logging

---

### 7. GraphQL Layer (`src/graphql/`)
GraphQL schema and resolvers.

**Structure:**
- `schema/` - Type definitions
- `resolvers/` - Query and mutation resolvers
- `context.ts` - GraphQL context setup

**Example Schema:**
```typescript
// schema/note.schema.ts
export const noteTypeDefs = `
  type Note {
    id: ID!
    title: String!
    content: String!
    images: [String!]!
    tags: [Tag!]!
    owner: User!
    sharedWith: [User!]!
    createdAt: String!
    updatedAt: String!
  }

  type Query {
    notes: [Note!]!
    note(id: ID!): Note
    sharedNotes: [Note!]!
  }

  type Mutation {
    createNote(title: String!, content: String!): Note!
    updateNote(id: ID!, title: String, content: String): Note!
    deleteNote(id: ID!): Boolean!
    addTagToNote(noteId: ID!, tagId: ID!): Note!
    removeTagFromNote(noteId: ID!, tagId: ID!): Note!
  }
`;
```

**Example Resolver:**
```typescript
// resolvers/note.resolver.ts
import NoteService from '../../services/note.service';

export const noteResolvers = {
  Query: {
    notes: async (_: any, __: any, context: any) => {
      return await NoteService.getUserNotes(context.user.id);
    },
    note: async (_: any, { id }: any, context: any) => {
      return await NoteService.getNoteById(id, context.user.id);
    },
    sharedNotes: async (_: any, __: any, context: any) => {
      return await NoteService.getSharedNotes(context.user.id);
    },
  },
  Mutation: {
    createNote: async (_: any, args: any, context: any) => {
      return await NoteService.createNote(context.user.id, args);
    },
    updateNote: async (_: any, { id, ...data }: any, context: any) => {
      return await NoteService.updateNote(id, context.user.id, data);
    },
    deleteNote: async (_: any, { id }: any, context: any) => {
      return await NoteService.deleteNote(id, context.user.id);
    },
  },
  Note: {
    owner: async (parent: any) => {
      return await UserService.findById(parent.ownerId);
    },
    tags: async (parent: any) => {
      return await TagService.findByIds(parent.tags);
    },
    sharedWith: async (parent: any) => {
      return await UserService.findByIds(parent.sharedWith);
    },
  },
};
```

---

### 8. Types Layer (`src/types/`)
TypeScript type definitions and interfaces.

**Files:**
- `express.d.ts` - Extend Express types
- `note.types.ts` - Note-related types
- `tag.types.ts` - Tag-related types
- `user.types.ts` - User-related types
- `share.types.ts` - Share-related types
- `common.types.ts` - Common types

**Example:**
```typescript
// express.d.ts
import { IUser } from '../models/user.model';

declare global {
  namespace Express {
    interface Request {
      user?: IUser;
    }
  }
}

// note.types.ts
export interface CreateNoteDTO {
  title: string;
  content: string;
  tags?: string[];
}

export interface UpdateNoteDTO {
  title?: string;
  content?: string;
  tags?: string[];
}

export interface NoteQueryParams {
  page?: number;
  limit?: number;
  tagId?: string;
  search?: string;
}
```

---

### 9. Utils Layer (`src/utils/`)
Helper functions and utilities.

**Files:**
- `response.util.ts` - Standardized API responses
- `error.util.ts` - Custom error classes
- `logger.util.ts` - Winston logger setup
- `helpers.util.ts` - General helper functions

**Example:**
```typescript
// response.util.ts
import { Response } from 'express';

export const successResponse = (
  res: Response,
  data: any,
  message: string = 'Success',
  statusCode: number = 200
) => {
  return res.status(statusCode).json({
    success: true,
    message,
    data,
  });
};

export const errorResponse = (
  res: Response,
  message: string,
  statusCode: number = 500,
  errors?: any
) => {
  return res.status(statusCode).json({
    success: false,
    message,
    errors,
  });
};

// error.util.ts
export class AppError extends Error {
  statusCode: number;
  isOperational: boolean;

  constructor(message: string, statusCode: number) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }
}

export class BadRequestError extends AppError {
  constructor(message: string = 'Bad Request') {
    super(message, 400);
  }
}

export class UnauthorizedError extends AppError {
  constructor(message: string = 'Unauthorized') {
    super(message, 401);
  }
}

export class NotFoundError extends AppError {
  constructor(message: string = 'Not Found') {
    super(message, 404);
  }
}
```

---

### 10. GraphQL Layer (`src/graphql/`)
Main Express application setup.

```typescript
import express, { Application } from 'express';
import cors from 'cors';
import helmet from 'helmet';
import morgan from 'morgan';
import routes from './routes';
import { errorMiddleware } from './middlewares/error.middleware';

const app: Application = express();

// Middlewares
app.use(helmet());
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(morgan('dev'));

// REST API Routes
app.use('/api', routes);

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'OK', timestamp: new Date().toISOString() });
});

// Error handling
app.use(errorMiddleware);

export default app;
```

### server.ts
Server initialization and database connection.

```typescript
import app from './app';
import { connectDatabase } from './config/database.config';
import { ApolloServer } from '@apollo/server';
import { expressMiddleware } from '@apollo/server/express4';
import { typeDefs, resolvers } from './graphql/schema';
import { createContext } from './graphql/context';
import logger from './utils/logger.util';
import { NoteModel } from './models/note.model';
import { TagModel } from './models/tag.model';
import { UserModel } from './models/user.model';

const PORT = process.env.PORT || 5000;

async function startServer() {
  try {
    // Connect to MongoDB
    await connectDatabase();
    logger.info('MongoDB connected successfully');

    // Create indexes
    await NoteModel.createIndexes();
    await TagModel.createIndexes();
    await UserModel.createIndexes();
    logger.info('Database indexes created');

    // Setup Apollo Server
    const apolloServer = new ApolloServer({
      typeDefs,
      resolvers,
    });

    await apolloServer.start();
    
    app.use(
      '/graphql',
      expressMiddleware(apolloServer, {
        context: createContext,
      })
    );

    logger.info('GraphQL server initialized');

    // Start Express server
    app.listen(PORT, () => {
      logger.info(`Server running on port ${PORT}`);
      logger.info(`GraphQL endpoint: http://localhost:${PORT}/graphql`);
      logger.info(`REST API endpoint: http://localhost:${PORT}/api`);
    });
  } catch (error) {
    logger.error('Failed to start server:', error);
    process.exit(1);
  }
}

startServer();
```

---

## Package.json

```json
{
  "name": "note-app-backend",
  "version": "1.0.0",
  "description": "Backend for Note Taking Application",
  "main": "dist/server.js",
  "scripts": {
    "dev": "nodemon --exec ts-node src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "lint": "eslint . --ext .ts",
    "lint:fix": "eslint . --ext .ts --fix",
    "format": "prettier --write \"src/**/*.ts\""
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongodb": "^6.3.0",
    "@apollo/server": "^4.9.0",
    "graphql": "^16.8.0",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "morgan": "^1.10.0",
    "dotenv": "^16.3.1",
    "winston": "^3.11.0",
    "express-rate-limit": "^7.1.0",
    "multer": "^1.4.5-lts.1"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/node": "^20.10.0",
    "@types/cors": "^2.8.17",
    "@types/morgan": "^1.9.9",
    "@types/multer": "^1.4.11",
    "typescript": "^5.3.0",
    "ts-node": "^10.9.1",
    "nodemon": "^3.0.2",
    "eslint": "^8.55.0",
    "@typescript-eslint/eslint-plugin": "^6.14.0",
    "@typescript-eslint/parser": "^6.14.0",
    "prettier": "^3.1.0",
    "jest": "^29.7.0",
    "@types/jest": "^29.5.11",
    "ts-jest": "^29.1.1",
    "supertest": "^6.3.3",
    "@types/supertest": "^6.0.2"
  }
}
```

---

## TypeScript Configuration (tsconfig.json)

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "types": ["node", "jest"]
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

---

## Environment Variables (.env.example)

```env
# Server
NODE_ENV=development
PORT=5000

# MongoDB
MONGODB_URI=mongodb://localhost:27017/noteapp
MONGODB_DB=noteapp

# CORS
CORS_ORIGIN=http://localhost:3000

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
```

---

## API Endpoints Structure

### REST API Endpoints

```
POST   /api/users
GET    /api/users/:id
PUT    /api/users/:id

GET    /api/notes/:userId
POST   /api/notes
GET    /api/notes/:userId/:id
PUT    /api/notes/:id
DELETE /api/notes/:id

GET    /api/notes/shared/:userId
POST   /api/notes/:id/share
DELETE /api/notes/:id/share/:userId

GET    /api/tags/:userId
POST   /api/tags
DELETE /api/tags/:id
POST   /api/notes/:id/tags/:tagId
DELETE /api/notes/:id/tags/:tagId

POST   /api/images/upload
DELETE /api/images/:filename
```

### GraphQL Endpoint

```
POST /graphql
```

---

## Implementation Phases

### Phase 1: Project Setup (Day 1-2)
- Initialize TypeScript project
- Setup folder structure
- Configure MongoDB connection
- Setup Firebase Admin SDK
- Configure environment variables
- Setup ESLint, Prettier

### Phase 2: Core Models & Database (Day 3-4)
- Create User model
- Create Note model
- Create Tag model
- Setup database indexes
- Create seed data scripts

### Phase 3: User Management (Day 5-6)
- Setup user service
- Create user controller
- User CRUD endpoints
- Test user operations

### Phase 4: Note CRUD (Day 7-10)
- Implement note service
- Create note controller
- Setup note routes
- Test CRUD operations

### Phase 5: Tags System (Day 11-12)
- Implement tag service
- Create tag controller
- Setup tag routes
- Integrate with notes

### Phase 6: Sharing Feature (Day 13-15)
- Implement share service
- Create share controller
- Setup share routes
- Add access control logic

### Phase 7: Image Upload (Day 16-17)
- Setup Firebase Storage
- Implement image service
- Create upload endpoint
- Add image deletion

### Phase 8: GraphQL Integration (Day 18-20)
- Setup Apollo Server
- Create GraphQL schemas
- Implement resolvers
- Test GraphQL queries/mutations

### Phase 9: Testing & Documentation (Day 21-23)
- Write unit tests
- Write integration tests
- Create API documentation
- Add code comments

### Phase 10: Deployment Prep (Day 24-25)
- Setup production configs
- Add logging
- Optimize performance
- Security audit

---

## Best Practices

1. **Error Handling**: Use custom error classes and global error middleware
2. **Security**: Implement rate limiting, helmet, CORS
3. **Logging**: Use Winston for structured logging
4. **Testing**: Write tests for services and controllers
5. **Documentation**: Document all APIs with comments
6. **Type Safety**: Use TypeScript strictly, avoid `any`
7. **Code Quality**: Use ESLint and Prettier
8. **Git**: Use conventional commits
9. **Environment**: Never commit .env files
10. **Frontend Auth**: Trust userId from frontend (Firebase handles auth)

---

## Next Steps

1. Review and approve this structure
2. Initialize the project with pnpm
3. Create the folder structure
4. Setup MongoDB Atlas cluster (or local MongoDB)
5. Begin Phase 1 implementation

**Note:** Since Firebase authentication is handled on the frontend, the backend will be simpler with no token verification. The frontend should send the userId with each request.

---

## Additional Features (Future)

- WebSocket support for real-time collaboration
- Redis caching layer
- Elasticsearch for full-text search
- Email notifications with SendGrid
- File export (PDF, Markdown)
- API versioning
- Swagger/OpenAPI documentation
- Docker containerization
- CI/CD pipeline
- Monitoring with Prometheus/Grafana
