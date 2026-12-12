# Chapter 054: Hash and Verify Passwords

## Never store a plain password

If a database is exposed, plain-text passwords immediately reveal what users typed. Store a password hash produced by a password-specific, deliberately slow hashing algorithm. A secure password hasher includes a random salt and is designed to make guessing expensive. Hashing is one-way: the application verifies a submitted password against the stored hash; it does not decrypt the hash to recover the original password.

Do not use a general fast digest such as plain SHA-256 for password storage. Do not invent your own salt or hashing loop. Use a maintained password-hashing library with a suitable modern algorithm such as Argon2id, and plan migrations for old hashes.

## Hash and verify using a password library

Install the package's Argon2 support, then define a helper:

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()

def hash_password(password: str) -> str:
    return password_hash.hash(password)

def verify_password(password: str, stored_hash: str) -> bool:
    return password_hash.verify(password, stored_hash)

stored = hash_password("correct horse battery staple")
print(verify_password("correct horse battery staple", stored))  # True
print(verify_password("wrong password", stored))                # False
```

The resulting hash includes the algorithm parameters and salt information required for verification. Store the encoded hash, never the original password. The same password can produce different hashes because the library uses a random salt; verify using the library rather than comparing hash strings.

## Handle login failures safely

Use the same general error response for an unknown username and a wrong password so the endpoint does not reveal which accounts exist. Apply rate limits and monitoring to repeated attempts. Password reset should use short-lived, single-use tokens; never email an existing password because the service should not know it.

Some password libraries support checking whether an old hash should be upgraded after a successful login. Use that capability to migrate settings gradually. Do not silently weaken hashing settings without a clear migration plan.

## Exercises with solutions

### Exercise 1: Hash or encrypt?

Should an application decrypt a stored password during login?

**Solution:** No. It verifies the submitted password against the one-way password hash.

### Exercise 2: Same input, different hash

Why can hashing the same password twice produce different encoded strings?

**Solution:** A secure password hasher uses a random salt, so each stored hash is unique while still verifying the same password.

### Exercise 3: Choose an algorithm

Is plain SHA-256 suitable for storing user passwords?

**Solution:** No. It is designed to be fast; use a maintained adaptive password-hashing algorithm such as Argon2id through a reputable library.

## Coding challenge: Register and verify a demo user

Use a hash-only in-memory record for a local demonstration:

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()
users = {}

def register(username: str, password: str):
    users[username] = {"password_hash": password_hash.hash(password)}

def authenticate(username: str, password: str) -> bool:
    user = users.get(username)
    if user is None:
        return False
    return password_hash.verify(password, user["password_hash"])

register("ira", "example-password-for-local-practice")
print(authenticate("ira", "example-password-for-local-practice"))  # True
print(authenticate("ira", "incorrect"))                            # False
```

**Expected result:** the first authentication returns `True`; the second returns `False`; the `users` dictionary contains only a hash, not the original password. This in-memory sample is not a complete user database or production login system.

## Recap

Store only password hashes created by a dedicated, maintained password-hashing library. Use a modern adaptive algorithm, verify through that library, avoid account enumeration, and plan rate limits and hash upgrades. Next, understand bearer tokens and protect routes with them.

## References

- [FastAPI OAuth2 password hashing](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)
