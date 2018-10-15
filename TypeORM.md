### [`typeorm`](https://github.com/typeorm/typeorm)
ORM to write models to database.

**Example**
```
import {Entity, PrimaryGeneratedColumn, Column, BaseEntity} from "typeorm";

@Entity()
export class User extends BaseEntity {

    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    firstName: string;

    @Column()
    lastName: string;

    @Column()
    age: number;

}
```

### Connect app to database
```
{
   "type": "mysql",
   "host": "localhost",
   "port": 5432,
   "username": "test",
   "password": "test",
   "database": "test",          // database name
   "synchronize": true,
   "logging": false,
   "entities": [
      "src/entity/**/*.ts"      // folder where models are in
   ],
   "migrations": [
      "src/migration/**/*.ts"
   ],
   "subscribers": [
      "src/subscriber/**/*.ts"
   ]
}
```