### How passwords are encrypted
Passwords are hashed and encoded with a SHA256 base64 hash using  the [crypto](https://nodejs.org/en/knowledge/cryptography/how-to-use-crypto-module/) module provided by Node.js. 

### How to set a username and password
1. Choose a username and password
2. Hash and encode the password with a SHA256 base64 hash
3. Open the `settings` table in the database
4. Enter a new username in the `username` column
5. Enter the hashed and encoded password in the `password` column
6. Write the database changes
7. Deploy the database changes by restarting the server

### How to update a username
1. Choose a new username
2. Open the `settings` table in the database
3. Replace the old username with the new username in the `username` column
4. Complete steps 6 and 7 in [How to set a username and password](https://github.com/joleneborrelli-uofa/material-failures-database/wiki/Password-Encryption-and-Setting#how-to-set-a-username-and-password)

### How to update a password
1. Choose a new password
2. Hash and encode the password with a SHA256 base64 hash
3. Replace the old password with the new password in the `password` column
4. Complete steps 6 and 7 in [How to set a username and password](https://github.com/joleneborrelli-uofa/material-failures-database/wiki/Password-Encryption-and-Setting#how-to-set-a-username-and-password)