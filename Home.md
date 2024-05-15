## Authentication methods.

The Settings screen provides individual switches to enable/disable all 3 methods.

### Public key authentication

This is the preferred (at least it is mine) method for giving access. Use the option menu to import a prepared "authorized_keys" file.

### Single-use password

An alternative authentication method will will print a single-user 8 character password in the log on screen. The user name is irrelevant. You will obviously need access to the device screen to see the required password.

### Master user and password

The password is stored as an SHA-512 (and base64) hash only. There is no "reverse-engineering" possible to retrieve the password you set.
On the other hand, anyone who can login to the SSH shell, can simply remove the password so it should **NOT** be seen as super-secure. The main/only reason for it's existence is for users who don't want to set-up public key access ("authorized_keys")



