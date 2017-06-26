# Dependencies

 - [PyGithub](https://github.com/PyGithub/PyGithub)
 - [pygit2](http://www.pygit2.org/)

# Filesystem structure

The data files are either directly below the home or in `.safehub` if run as user. To check if it is run as a system user or not `/etc/login.defs` is used.

```
~/<gh-user>/<gh-repo>/[code.git|wiki.git|meta.git]
```

# Configuration

The configuration file is located either in `/etc/safehub/safehub.json`, in `~/.safehub.json` or in the local directory of the executable. The search path is:

1. local
2. `~/.safehub.json`
3. `/etc/safehub/safehub.json`

The current structure of the configuration file currently consists only of the repositories and their according OAuth tokens. The repositories are represented as GitHub repository URLs.

```
{
    "repositories": [
        {
            "url":"https://github.com/jklmnn/safehub",
            "token":"0123456789ABCDEF"
        }
    ]
}
```

# Data

## Code repository

The code repository is just cloned from GitHub via HTTPS and updated via Fetch since we use a bare repository.

## Wiki

The wiki is cloned as a git repository from GitHub via HTTPS and updated via Fetch since we use a bare repository.

## Meta

The meta data (such as issues and comments) is fetched from the GitHub API. It is stored as files in a git repository and updated via commits. These updates are made by cloning it locally and pushing back. We only want to store a bare repository on disk.