## Hashing and Encrypting User Passwords
**Installation:** `yarn add bcrypt && yarn add @types/bcrypt --dev`

Use `typeorm` decorator, encrypt password before inserting or updating the database 
```
  @BeforeInsert()
  @BeforeUpdate()
  async savePassword() : Promise<void> {
    if (this.password) {
      const hashedPassword = await this.hashPassword(this.password);
      this.password = hashedPassword;
    }
  }
  
  private hashPassword(password: string) : Promise<string> {
    return bcrypt.hash(password, BCRYPT_ROUNDS);   // encryption!
  }
```

## Verify Password
```
public comparePassword(password: string) : Promise<boolean> {
  return bcrypt.compare(password, this.password);
}
```