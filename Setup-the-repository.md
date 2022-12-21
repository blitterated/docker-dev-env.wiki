### Initialize the repo

```sh
git init
```

### Setup the git user and email

__NOTE:__ This only makes the changes to the current active repository's config. Use `--global` to change it for all repositories on your machine.

```sh
git config user.name "blitterated"
git config user.email "blitterated@protonmail.com"
```

#### double check the settings

```sh
git config -l
git config --local -l
git config user.name
git config user.email
```
