# Code Samples: Node.js Backend

## 1. Directory Structure

This structure enforces separation of concerns.

```

/src
├── api
│   ├── routes
│   │   └── user.routes.ts
│   └── controllers
│       └── user.controller.ts
├── services
│   └── userService.ts
├── repositories
│   └── userRepository.ts
├── config
│   └── index.ts
├── middleware
│   └── errorHandler.ts
├── utils
│   └── customErrors.ts
└── app.ts      // Express app setup
└── server.ts   // Server entry point

```

## 2. Zod Validation Schema

Define schemas to validate incoming request bodies.

```typescript
// src/api/controllers/user.controller.ts (or a separate validation file)
import { z } from 'zod';

export const createUserSchema = z.object({
  body: z.object({
    email: z.string().email('A valid email is required'),
    name: z.string().min(2, 'Name must be at least 2 characters long'),
  }),
});
```

## 3. Express Controller with Validation

The controller validates input and calls the service. It handles HTTP concerns only.

```typescript
// src/api/controllers/user.controller.ts
import { Request, Response, NextFunction } from 'express';
import { UserService } from '../../services/userService';

// Assume userService is injected
const userService = new UserService();

export const createUserController = async (req: Request, res: Response, next: NextFunction) => {
  try {
    // Validation would be done in middleware before this point
    const user = await userService.createUser(req.body);
    return res.status(201).json(user);
  } catch (error) {
    return next(error); // Pass to centralized error handler
  }
};
```

## 4. Jest Unit Test for a Service

This test mocks the repository dependency to test the service logic in isolation.

```typescript
// src/services/userService.test.ts
import { UserService } from './userService';
import { UserRepository } from '../repositories/userRepository';

// Mock the repository
jest.mock('../repositories/userRepository');
const MockUserRepository = UserRepository as jest.MockedClass<typeof UserRepository>;

describe('UserService', () => {
  let userService: UserService;
  let userRepository: jest.Mocked<UserRepository>;

  beforeEach(() => {
    userRepository = new MockUserRepository() as jest.Mocked<UserRepository>;
    // Inject the mock repository
    userService = new UserService(userRepository);
  });

  it('should create a user successfully', async () => {
    const userData = { email: 'test@example.com', name: 'Test User' };
    const expectedUser = { id: '1', ...userData };
    
    // Setup mock implementation
    userRepository.findByEmail.mockResolvedValue(null);
    userRepository.create.mockResolvedValue(expectedUser);

    const result = await userService.createUser(userData);

    expect(result).toEqual(expectedUser);
    expect(userRepository.findByEmail).toHaveBeenCalledWith(userData.email);
    expect(userRepository.create).toHaveBeenCalledWith(userData);
  });
});
```
