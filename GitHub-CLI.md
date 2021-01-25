GitHub CLI integrates seamlessly with git for all you command-line purists.

## Installation Instructions ##
### Debian, Ubuntu Linux (apt)

Install:

```bash
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key C99B11DEB97541F0
sudo apt-add-repository https://cli.github.com/packages
sudo apt update
sudo apt install gh
```

**Note**: If you are behind a firewall, the connection to `keyserver.ubuntu.com` might fail. In that case, try running `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-key C99B11DEB97541F0`.

**Note**: If you get _"gpg: failed to start the dirmngr '/usr/bin/dirmngr': No such file or directory"_ error, try installing the `dirmngr` package. Run `sudo apt-get install dirmngr` and repeat the steps above.  

**Note**: most systems will have `apt-add-repository` already. If you get a _command not found_
error, try running `sudo apt install software-properties-common` and trying these steps again.


Upgrade:

```bash
sudo apt update
sudo apt install gh
```

### Fedora, CentOS, Red Hat Enterprise Linux (dnf)

Install:

```bash
sudo dnf config-manager --add-repo https://cli.github.com/packages/rpm/gh-cli.repo
sudo dnf install gh
```

Upgrade:

```bash
sudo dnf update gh
```

## Settting up ##
Set up credentials
```bash
gh auth login
```
Refresh credentials
```bash
gh auth refresh
```
Check credentials
```bash
gh auth status
```
Set up editor
```
gh config set editor <editor-name>
```
for auto-completion add the following line to your ~/.bashrc and ~/.bash_profile
```bash
eval "$(gh completion -s bash)"
```

## Repositories ##

Creating, forking, cloning, and viewing repositories

### Creating a repository
```bash
gh repo create
```

## Acknowledgements ##
Hacker Noon & @rushankhan 