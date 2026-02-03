# Backend Implementation Guide - MongoDB Native Driver

## Key Implementation Details

### 1. Database Configuration (`src/config/database.config.ts`)

```typescript
import { MongoClient, Db } from 'mongodb';
import logger from '../utils/logger.util';

let client: MongoClient;
let db: Db;

export const connectDatabase = async (): Promise<void> => {
  try {
    const uri = process.env.MONGODB_URI || 'mongodb://localhost:27017';
    const dbName = process.env.MONGODB_DB || 'noteapp';

    client = new MongoClient(uri);
    await client.connect();
    
    db = client.db(dbName);
    
    logger.info(`Connected to MongoDB database: ${dbName}`);
  } catch (error) {
    logger.error('MongoDB connection error:', error);
    throw error;
  }
};

export const getDatabase = (): Db => {
  if (!db) {
    throw new Error('Database not initialized. Call connectDatabase first.');
  }
  return db;
};

export const closeDatabase = async (): Promise<void> => {
  if (client) {
    await client.close();
    logger.info('MongoDB connection closed');
  }
};
```

---

### 2. Model Examples with Native MongoDB

#### User Model (`src/models/user.model.ts`)

```typescript
import { ObjectId, Collection } from 'mongodb';
import { getDatabase } from '../config/database.config';

export interface IUser {
  _id?: ObjectId;
  uid: string; // Firebase UID
  email: string;
  displayName?: string;
  photoURL?: string;
  createdAt: Date;
  updatedAt: Date;
}

export class UserModel {
  private static collectionName = 'users';

  static getCollection(): Collection<IUser> {
    const db = getDatabase();
    return db.collection<IUser>(this.collectionName);
  }

  static async createIndexes(): Promise<void> {
    const collection = this.getCollection();
    await collection.createIndex({ uid: 1 }, { unique: true });
    await collection.createIndex({ email: 1 }, { unique: true });
  }
}
```

#### Note Model (`src/models/note.model.ts`)

```typescript
import { ObjectId, Collection } from 'mongodb';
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

  static getCollection(): Collection<INote> {
    const db = getDatabase();
    return db.collection<INote>(this.collectionName);
  }

  static async createIndexes(): Promise<void> {
    const collection = this.getCollection();
    await collection.createIndex({ ownerId: 1 });
    await collection.createIndex({ sharedWith: 1 });
    await collection.createIndex({ tags: 1 });
    await collection.createIndex({ createdAt: -1 });
    await collection.createIndex({ title: 'text', content: 'text' });
  }
}
```

#### Tag Model (`src/models/tag.model.ts`)

```typescript
import { ObjectId, Collection } from 'mongodb';
import { getDatabase } from '../config/database.config';

export interface ITag {
  _id?: ObjectId;
  name: string;
  color?: string;
  userId: ObjectId;
  createdAt: Date;
}

export class TagModel {
  private static collectionName = 'tags';

  static getCollection(): Collection<ITag> {
    const db = getDatabase();
    return db.collection<ITag>(this.collectionName);
  }

  static async createIndexes(): Promise<void> {
    const collection = this.getCollection();
    await collection.createIndex({ userId: 1 });
    await collection.createIndex({ name: 1, userId: 1 }, { unique: true });
  }
}
```

---

### 3. Service Layer Examples

#### User Service (`src/services/user.service.ts`)

```typescript
import { ObjectId } from 'mongodb';
import { UserModel, IUser } from '../models/user.model';
import { NotFoundError } from '../utils/error.util';

export class UserService {
  async createUser(userData: Partial<IUser>): Promise<IUser> {
    const collection = UserModel.getCollection();
    
    const newUser: IUser = {
      ...userData,
      createdAt: new Date(),
      updatedAt: new Date(),
    } as IUser;

    const result = await collection.insertOne(newUser);
    return { ...newUser, _id: result.insertedId };
  }

  async findByFirebaseUid(uid: string): Promise<IUser> {
    const collection = UserModel.getCollection();
    const user = await collection.findOne({ uid });
    
    if (!user) {
      throw new NotFoundError('User not found');
    }
    
    return user;
  }

  async findById(id: string | ObjectId): Promise<IUser> {
    const collection = UserModel.getCollection();
    const objectId = typeof id === 'string' ? new ObjectId(id) : id;
    const user = await collection.findOne({ _id: objectId });
    
    if (!user) {
      throw new NotFoundError('User not found');
    }
    
    return user;
  }

  async findByIds(ids: (string | ObjectId)[]): Promise<IUser[]> {
    const collection = UserModel.getCollection();
    const objectIds = ids.map(id => 
      typeof id === 'string' ? new ObjectId(id) : id
    );
    
    return await collection.find({ _id: { $in: objectIds } }).toArray();
  }

  async findByEmail(email: string): Promise<IUser | null> {
    const collection = UserModel.getCollection();
    return await collection.findOne({ email });
  }

  async updateUser(id: string | ObjectId, updates: Partial<IUser>): Promise<IUser> {
    const collection = UserModel.getCollection();
    const objectId = typeof id === 'string' ? new ObjectId(id) : id;
    
    const result = await collection.findOneAndUpdate(
      { _id: objectId },
      { 
        $set: { 
          ...updates, 
          updatedAt: new Date() 
        } 
      },
      { returnDocument: 'after' }
    );

    if (!result) {
      throw new NotFoundError('User not found');
    }

    return result;
  }

  async deleteUser(id: string | ObjectId): Promise<boolean> {
    const collection = UserModel.getCollection();
    const objectId = typeof id === 'string' ? new ObjectId(id) : id;
    
    const result = await collection.deleteOne({ _id: objectId });
    return result.deletedCount > 0;
  }
}

export default new UserService();
```

#### Note Service (`src/services/note.service.ts`)

```typescript
import { ObjectId } from 'mongodb';
import { NoteModel, INote } from '../models/note.model';
import { NotFoundError, ForbiddenError } from '../utils/error.util';

export class NoteService {
  async createNote(userId: string | ObjectId, noteData: Partial<INote>): Promise<INote> {
    const collection = NoteModel.getCollection();
    const ownerObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    const newNote: INote = {
      title: noteData.title || '',
      content: noteData.content || '',
      images: noteData.images || [],
      tags: noteData.tags || [],
      ownerId: ownerObjectId,
      sharedWith: [],
      createdAt: new Date(),
      updatedAt: new Date(),
    };

    const result = await collection.insertOne(newNote);
    return { ...newNote, _id: result.insertedId };
  }

  async getUserNotes(userId: string | ObjectId): Promise<INote[]> {
    const collection = NoteModel.getCollection();
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    return await collection
      .find({ ownerId: userObjectId })
      .sort({ createdAt: -1 })
      .toArray();
  }

  async getNoteById(noteId: string | ObjectId, userId: string | ObjectId): Promise<INote> {
    const collection = NoteModel.getCollection();
    const noteObjectId = typeof noteId === 'string' ? new ObjectId(noteId) : noteId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    const note = await collection.findOne({ _id: noteObjectId });
    
    if (!note) {
      throw new NotFoundError('Note not found');
    }

    // Check if user has access (owner or shared with)
    const hasAccess = 
      note.ownerId.equals(userObjectId) ||
      note.sharedWith.some(id => id.equals(userObjectId));

    if (!hasAccess) {
      throw new ForbiddenError('Access denied');
    }

    return note;
  }

  async updateNote(
    noteId: string | ObjectId, 
    userId: string | ObjectId, 
    updates: Partial<INote>
  ): Promise<INote> {
    const collection = NoteModel.getCollection();
    const noteObjectId = typeof noteId === 'string' ? new ObjectId(noteId) : noteId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;

    // First check if note exists and user is owner
    const note = await collection.findOne({ _id: noteObjectId, ownerId: userObjectId });
    
    if (!note) {
      throw new NotFoundError('Note not found or access denied');
    }

    const result = await collection.findOneAndUpdate(
      { _id: noteObjectId },
      { 
        $set: { 
          ...updates, 
          updatedAt: new Date() 
        } 
      },
      { returnDocument: 'after' }
    );

    if (!result) {
      throw new NotFoundError('Note not found');
    }

    return result;
  }

  async deleteNote(noteId: string | ObjectId, userId: string | ObjectId): Promise<boolean> {
    const collection = NoteModel.getCollection();
    const noteObjectId = typeof noteId === 'string' ? new ObjectId(noteId) : noteId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;

    const result = await collection.deleteOne({ 
      _id: noteObjectId, 
      ownerId: userObjectId 
    });

    if (result.deletedCount === 0) {
      throw new NotFoundError('Note not found or access denied');
    }

    return true;
  }

  async getSharedNotes(userId: string | ObjectId): Promise<INote[]> {
    const collection = NoteModel.getCollection();
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    return await collection
      .find({ sharedWith: userObjectId })
      .sort({ createdAt: -1 })
      .toArray();
  }

  async shareNote(
    noteId: string | ObjectId, 
    ownerId: string | ObjectId, 
    shareWithUserId: string | ObjectId
  ): Promise<INote> {
    const collection = NoteModel.getCollection();
    const noteObjectId = typeof noteId === 'string' ? new ObjectId(noteId) : noteId;
    const ownerObjectId = typeof ownerId === 'string' ? new ObjectId(ownerId) : ownerId;
    const shareWithObjectId = typeof shareWithUserId === 'string' 
      ? new ObjectId(shareWithUserId) 
      : shareWithUserId;

    const result = await collection.findOneAndUpdate(
      { _id: noteObjectId, ownerId: ownerObjectId },
      { 
        $addToSet: { sharedWith: shareWithObjectId },
        $set: { updatedAt: new Date() }
      },
      { returnDocument: 'after' }
    );

    if (!result) {
      throw new NotFoundError('Note not found or access denied');
    }

    return result;
  }

  async revokeAccess(
    noteId: string | ObjectId, 
    ownerId: string | ObjectId, 
    userId: string | ObjectId
  ): Promise<INote> {
    const collection = NoteModel.getCollection();
    const noteObjectId = typeof noteId === 'string' ? new ObjectId(noteId) : noteId;
    const ownerObjectId = typeof ownerId === 'string' ? new ObjectId(ownerId) : ownerId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;

    const result = await collection.findOneAndUpdate(
      { _id: noteObjectId, ownerId: ownerObjectId },
      { 
        $pull: { sharedWith: userObjectId },
        $set: { updatedAt: new Date() }
      },
      { returnDocument: 'after' }
    );

    if (!result) {
      throw new NotFoundError('Note not found or access denied');
    }

    return result;
  }

  async addTagToNote(
    noteId: string | ObjectId, 
    userId: string | ObjectId, 
    tagId: string | ObjectId
  ): Promise<INote> {
    const collection = NoteModel.getCollection();
    const noteObjectId = typeof noteId === 'string' ? new ObjectId(noteId) : noteId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    const tagObjectId = typeof tagId === 'string' ? new ObjectId(tagId) : tagId;

    const result = await collection.findOneAndUpdate(
      { _id: noteObjectId, ownerId: userObjectId },
      { 
        $addToSet: { tags: tagObjectId },
        $set: { updatedAt: new Date() }
      },
      { returnDocument: 'after' }
    );

    if (!result) {
      throw new NotFoundError('Note not found or access denied');
    }

    return result;
  }

  async removeTagFromNote(
    noteId: string | ObjectId, 
    userId: string | ObjectId, 
    tagId: string | ObjectId
  ): Promise<INote> {
    const collection = NoteModel.getCollection();
    const noteObjectId = typeof noteId === 'string' ? new ObjectId(noteId) : noteId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    const tagObjectId = typeof tagId === 'string' ? new ObjectId(tagId) : tagId;

    const result = await collection.findOneAndUpdate(
      { _id: noteObjectId, ownerId: userObjectId },
      { 
        $pull: { tags: tagObjectId },
        $set: { updatedAt: new Date() }
      },
      { returnDocument: 'after' }
    );

    if (!result) {
      throw new NotFoundError('Note not found or access denied');
    }

    return result;
  }

  async searchNotes(userId: string | ObjectId, searchTerm: string): Promise<INote[]> {
    const collection = NoteModel.getCollection();
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    return await collection
      .find({
        ownerId: userObjectId,
        $text: { $search: searchTerm }
      })
      .sort({ score: { $meta: 'textScore' } })
      .toArray();
  }
}

export default new NoteService();
```

#### Tag Service (`src/services/tag.service.ts`)

```typescript
import { ObjectId } from 'mongodb';
import { TagModel, ITag } from '../models/tag.model';
import { NotFoundError } from '../utils/error.util';

export class TagService {
  async createTag(userId: string | ObjectId, tagData: Partial<ITag>): Promise<ITag> {
    const collection = TagModel.getCollection();
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    const newTag: ITag = {
      name: tagData.name || '',
      color: tagData.color || '#3B82F6',
      userId: userObjectId,
      createdAt: new Date(),
    };

    const result = await collection.insertOne(newTag);
    return { ...newTag, _id: result.insertedId };
  }

  async getUserTags(userId: string | ObjectId): Promise<ITag[]> {
    const collection = TagModel.getCollection();
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    return await collection
      .find({ userId: userObjectId })
      .sort({ name: 1 })
      .toArray();
  }

  async getTagById(tagId: string | ObjectId, userId: string | ObjectId): Promise<ITag> {
    const collection = TagModel.getCollection();
    const tagObjectId = typeof tagId === 'string' ? new ObjectId(tagId) : tagId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
    
    const tag = await collection.findOne({ _id: tagObjectId, userId: userObjectId });
    
    if (!tag) {
      throw new NotFoundError('Tag not found');
    }
    
    return tag;
  }

  async findByIds(ids: (string | ObjectId)[]): Promise<ITag[]> {
    const collection = TagModel.getCollection();
    const objectIds = ids.map(id => 
      typeof id === 'string' ? new ObjectId(id) : id
    );
    
    return await collection.find({ _id: { $in: objectIds } }).toArray();
  }

  async deleteTag(tagId: string | ObjectId, userId: string | ObjectId): Promise<boolean> {
    const collection = TagModel.getCollection();
    const tagObjectId = typeof tagId === 'string' ? new ObjectId(tagId) : tagId;
    const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;

    const result = await collection.deleteOne({ 
      _id: tagObjectId, 
      userId: userObjectId 
    });

    if (result.deletedCount === 0) {
      throw new NotFoundError('Tag not found or access denied');
    }

    return true;
  }
}

export default new TagService();
```

---

### 4. Key Differences from Mongoose

1. **No Schema Validation**: You need to handle validation manually or use libraries like Zod
2. **Manual Index Creation**: Create indexes explicitly in model classes
3. **ObjectId Handling**: Convert strings to ObjectId manually
4. **No Middleware**: Implement hooks manually if needed
5. **No Population**: Use aggregation pipeline or manual joins
6. **Type Safety**: Use TypeScript interfaces for type checking

---

### 5. Aggregation Example (for complex queries)

```typescript
// Get notes with populated tags and owner
async getNotesWithDetails(userId: string | ObjectId): Promise<any[]> {
  const collection = NoteModel.getCollection();
  const userObjectId = typeof userId === 'string' ? new ObjectId(userId) : userId;
  
  return await collection.aggregate([
    { $match: { ownerId: userObjectId } },
    {
      $lookup: {
        from: 'tags',
        localField: 'tags',
        foreignField: '_id',
        as: 'tagDetails'
      }
    },
    {
      $lookup: {
        from: 'users',
        localField: 'ownerId',
        foreignField: '_id',
        as: 'ownerDetails'
      }
    },
    { $unwind: { path: '$ownerDetails', preserveNullAndEmptyArrays: true } },
    { $sort: { createdAt: -1 } }
  ]).toArray();
}
```

---

## Summary

The main changes from Mongoose to native MongoDB driver:
- Use `Collection<T>` instead of Mongoose models
- Manual ObjectId conversion
- Direct MongoDB query methods
- No built-in validation (use Zod in validators)
- Manual index creation
- Use aggregation for complex joins
- More control but more boilerplate

All service methods handle ObjectId conversion and provide type-safe operations.
