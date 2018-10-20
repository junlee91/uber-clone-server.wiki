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
#### `connectionOptions.json`
```
{
   "type": "mysql",             // postgres
   "host": "localhost",         // process.env.DB_ENDPOINT (server & localhost)
   "port": 5432,
   "username": "test",          // process.env.DB_USERNAME
   "password": "test",          // process.env.DB_PASSWORD
   "database": "test",          // database name
   "synchronize": true,
   "logging": true,
   "entities": [
      "src/entity/**/*.ts"      // folder where models are in
   ],
   "migrations": [              // not used in this project
      "src/migration/**/*.ts"
   ],
   "subscribers": [             // not used in this project
      "src/subscriber/**/*.ts"
   ]
}
```

#### Create connection with database then start the app
```
createConnection(connectionOptions).then(() => {
  app.start(appOptions, handleAppStart);
})
```

### Decorator
```
@Entity

@PrimaryGeneratedColumn

@Column({ type: "text/boolean/double precision", nullable: true/false , default: ""})

@ManyToOne

@OneToMany

@CreateDateColumn

@UpdateDateColumn

@BeforeInsert

@BeforeUpdate
```

### Model Relationship
**A `Chat` has many messages and many users**
```
@OneToMany(type => Message, message => message.chat)
messages: Message[];    // referenced by Message

@OneToMany(type => User, user => user.chat)
participants: User[];
```

**`Messages` have one chat and one user**
```
@ManyToOne(type => Chat, chat => chat.messages)  // referencing messages in Chat
chat: Chat;

@ManyToOne(type => User, user => user.messages)
user: User;
```