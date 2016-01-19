### golang installation on centos

> you need to be root or do this with sudo

```
yum update
yum makecache fast  # update cache
yum install golang  # install go
yum install git mercurial  # these are two most common sources for the go get
```

Open ~/.bashrc and add:
```
export GOPATH=~/gospace
export PATH=$PATH:~/gospace/bin
```

Create the gospace
```
mkdir ~/gospace
```