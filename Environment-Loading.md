- What are the files used to load environment variables?
- When are they and their vars/values loaded?
- What's an interactive shell?
- What's a login shell?
- Are permutations of the above possible?
- How does `docker exec` work? `/bin/sh`?


### PAM
PAM authentication uses `pam_env.so` to load the environment each time a user logs in.

- `/etc/environment` - read during any login.
- `/etc/security/pam_env.conf` -  read during any login. can override `/etc/environment`.
- `~/.pam_environment` - read during a specific user's  login.

Refs

- [Setting PATH variable in /etc/environment vs .profile](https://askubuntu.com/a/866240)
- [Why doesn't /etc/environment work for systemd services](https://unix.stackexchange.com/a/584090)
- [How to reload /etc/environment without rebooting?](https://superuser.com/a/339652)
- [Environment variables - Arch wiki](https://wiki.archlinux.org/title/environment_variables)

### BASH and compatible shells

- `/etc/bash.bashrc`
- `/etc/profile`
- `/etc/profile.d/*.sh` - files with `.sh` extension in `/etc/profile.d` are executed:
  - when ever a bash login shell is entered
     - console
     - ssh
  - when a desktop session loads
- `$BASH_ENV`

Refs

- [Where is $BASH_ENV usually set?](https://serverfault.com/a/593487)