# NestJS Mini Stock API

Training project to learn NestJS with:

- CRUD
- SQLite
- Prisma
- JWT authentication
- Guards
- Roles
- Postman

## Stack

- NestJS
- Prisma
- SQLite
- JWT
- bcrypt
- Postman

## Planned structure

```text
src/
├── auth/
├── users/
├── products/
├── prisma/
└── main.ts
```

## Current phase

- [x] Create NestJS project
- [x] Install Prisma
- [x] Configure SQLite
- [x] Create Prisma service
- [x] Create Product model
- [ ] Create Product CRUD with database
- [ ] Create User model
- [ ] Create Auth
- [ ] Protect routes

## Setup Prisma

```bash
npm install prisma --save-dev
npm install @prisma/client
npx prisma init
```

Files created:

- prisma/schema.prisma
- prisma.config.ts
- .env

## Prisma SQLite setup

The project uses SQLite for the initial learning phase.

### Database URL

```env
DATABASE_URL="file:./dev.db"
```

### First migration

```bash
npx prisma migrate dev --name init
```

### Generate Prisma Client

```bash
npx prisma generate
```

Current models:

- Product

## PrismaModule

The PrismaModule provides PrismaService to the rest of the application.

### PrismaService

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await (this as any).$connect();
  }
}
```

### PrismaModule

```ts
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

The `exports` array allows other modules, such as `ProductModule`, to inject and use `PrismaService`.

## Prisma Studio

Prisma Studio can be used to inspect and edit the SQLite database visually.

```bash
npx prisma studio
```

Current status:

- [x] Prisma migration applied
- [x] SQLite database created
- [x] Prisma Studio tested successfully
- [x] PrismaModule configured