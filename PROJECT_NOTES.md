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
- [x] Create Product CRUD with database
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

## Product module with Prisma

The ProductService is now connected to the database using Prisma.

### Prisma Client generation

After updating the Prisma schema, the client must be regenerated:

```bash
npx prisma generate
```

### ProductService with Prisma

```ts
@Injectable()
export class ProductService {
  constructor(private readonly prisma: PrismaService) {}

  create(createProductDto: CreateProductDto) {
    return this.prisma.product.create({
      data: createProductDto,
    });
  }

  findAll() {
    return this.prisma.product.findMany();
  }

  findOne(id: number) {
    return this.prisma.product.findUnique({
      where: { id },
    });
  }

  update(id: number, updateProductDto: UpdateProductDto) {
    return this.prisma.product.update({
      where: { id },
      data: updateProductDto,
    });
  }

  remove(id: number) {
    return this.prisma.product.delete({
      where: { id },
    });
  }
}
```

Current status:

- [x] Product module created
- [x] ProductService connected to Prisma

## Prisma 7 SQLite Adapter

Prisma 7 requires a driver adapter for SQLite.

### Install adapter

```bash
npm install @prisma/adapter-better-sqlite3
```

### PrismaService with SQLite adapter

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';
import { PrismaBetterSqlite3 } from '@prisma/adapter-better-sqlite3';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  constructor() {
    const adapter = new PrismaBetterSqlite3({
      url: process.env.DATABASE_URL ?? 'file:./dev.db',
    });

    super({ adapter });
  }

  async onModuleInit() {
    await this.$connect();
  }
}
```

Notes:

- Prisma 7 no longer reads `url` from `schema.prisma`
- The database connection is configured via `prisma.config.ts` and the adapter

## API Endpoints

The Product API was tested using Postman.

### Create Product

```http
POST /product
```

Body:

```json
{
  "name": "ESP32",
  "price": 10,
  "quantity": 5
}
```

Saved in Postman as:

```
Product - Create
```

---

### Get All Products

```http
GET /product
```

Saved in Postman as:

```
Product - Get All
```

---

### Get Product by ID

```http
GET /product/:id
```

Example:

```http
GET /product/1
```

Saved in Postman as:

```
Product - Get One
```

---

### Update Product

```http
PATCH /product/:id
```

Example:

```json
{
  "name": "ESP32 Updated",
  "price": 15,
  "quantity": 10
}
```

Saved in Postman as:

```
Product - Update
```

---

### Delete Product

```http
DELETE /product/:id
```

Example:

```http
DELETE /product/1
```

Saved in Postman as:

```
Product - Delete
```

---

### Status

- [x] All Product endpoints tested successfully