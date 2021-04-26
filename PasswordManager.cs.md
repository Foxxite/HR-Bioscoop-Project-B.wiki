Class PasswordManager: Handles the creation and verification of passwords using the Argon2id-algorithm

CreateSalt(): Creates a salt based on the inputted string

```C#

PasswordManager.CreateSalt();
```

HashPassword(): Created a password hash based on the inputted string and salt

```C#
PasswordManager.HashPassword();
```

VerifyPassword(): Verifies password against a Base64 encoded Argon2 hash

```C#
PasswordManager.VerifyPassword();
```
