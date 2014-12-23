### System requirements

You can use chef-runner on the following operating systems:

* Mac OS X
* Linux
* Windows
* FreeBSD
* OpenBSD

There is some additional software you will need in order for chef-runner to do its thing:

* [ssh](http://www.openssh.com/) command-line tool
* [rsync](http://rsync.samba.org/) command-line tool
* [[Vagrant]] (optional)
* [[Test Kitchen]] (optional)

### Download

There are [pre-built binaries](https://github.com/mlafeldt/chef-runner/releases/latest) of chef-runner for Mac OS X, Linux, Windows, FreeBSD, and OpenBSD. Please download the proper package for your operating system and architecture, then unzip the `chef-runner` binary to a location included in `$PATH`.

### Mac OS X

If you're on Mac OS X, the easiest way to get chef-runner is via [Homebrew](http://brew.sh/):

```sh
$ brew tap mlafeldt/formulas
$ brew install chef-runner
```

### Ubuntu 14.04 LTS

On Ubuntu, you can install chef-runner from a [Debian package](https://packagecloud.io/mlafeldt/chef-runner?filter=debs).

All packages are hosted on PackageCloud, which supports [multiple installation methods](https://packagecloud.io/mlafeldt/chef-runner/install).

### Source build

First, make sure you have a recent [Go](http://golang.org/doc/install) version installed.

This single line will download, compile, and install the `chef-runner` command-line tool:

```sh
$ go get github.com/mlafeldt/chef-runner
```

For this command to work, `$GOPATH` must be set correctly. Also check that `$GOPATH` is part of `$PATH`, so that the `chef-runner` executable can be found. For example, here are the relevant lines from my `~/.bashrc` file:

```sh
export GOPATH="$HOME/devel/go"
export GOROOT="$(go env GOROOT)"
export PATH="$GOPATH/bin:$GOROOT/bin:$PATH"
```
