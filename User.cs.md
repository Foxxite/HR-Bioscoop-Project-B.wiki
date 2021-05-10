Class User: This class lets people make an account, change account information and let people login and logout

Username(): This lets the user input an username chosen by them

```C#
User.Username();
```

Password(): This lets the user chose a password they want

```C#
User.Password();
```

PermLevel(): 

```C# 
User.PermLevel();
```

Name(): This lets the user input their name

```C#
User.Name();
```

EmailAdress(): This lets the user input their email-adress

```C#
User.EmailAdress();
```

Age(): This lets the user input their current age

```C#
User.Age();
```

CreateSalt(): Creates salt based on user info

```C#
User.CreateSalt();
```

HashPassword(): Creates Argon2-hash of password

```C#
User.HashPassword
```

ConvertPasswordToHash(): Converts the stored password to a Argon2 hash

```C#
User.ConvertsPasswordTohHash();
```

VerifyPassword(): Verifies given password compared to users password

```C#
User.VerifyPassword();
```

ChangeUsername(): Changes the users' username

```C#
User.ChangeUsername();
```

ChangePassword() Changes the users' password

```C#
User.ChangePassword();
```

ChangeName(): Changes the users' name

```C# 
User.ChangeName();
```

ChangeAge(): Changes the users' age

```C#
User.ChangeAge();
```

ChangeEmailAddress(): Changes the users' email-adress

```C#
User.ChangeEmailAddress();
```

