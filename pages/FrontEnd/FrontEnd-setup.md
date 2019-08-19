Repositories to install latest nodejs and npm, solving node issues with not existing or old repos and versions

https://github.com/nodesource/distributions

https://github.com/nodesource/distributions#rpm

#### Fedora/CentOS/RHEL/...

```bash
curl -sL https://rpm.nodesource.com/setup_5.x | bash -
sudo dnf install -y nodejs
```

if this doesn't work, try this one:

```bash
wget -qO- https://gist.githubusercontent.com/trajakovic/ad9f91776dea3b495db0/raw/fedora-install-nodejs.sh | sudo bash
```
