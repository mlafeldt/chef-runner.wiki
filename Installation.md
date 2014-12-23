### System requirements

You can use chef-runner on the following operating systems:

* Mac OS X
* Linux
* Windows
* FreeBSD
* OpenBSD

There is some additional software you will need in order for chef-runner to do its thing:

* [ssh] command-line tool
* [rsync] command-line tool
* [[Vagrant]] (optional)
* [[Test Kitchen]] (optional)

### Download

There are [pre-built binaries] of chef-runner for Mac OS X, Linux, Windows,
FreeBSD, and OpenBSD. Please download the proper package for your operating
system and architecture, then unzip the `chef-runner` binary to a location
included in `$PATH`.

### Homebrew

If you're on Mac OS X, the easiest way to get chef-runner is via [Homebrew]:

    $ brew tap mlafeldt/formulas
    $ brew install chef-runner

### Source build

First, make sure you have a recent [Go] version installed.

This single line will download, compile, and install the `chef-runner`
command-line tool:

    $ go get github.com/mlafeldt/chef-runner

For this command to work, `$GOPATH` must be set correctly. Also check that
`$GOPATH` is part of `$PATH`, so that the `chef-runner` executable can be found.
For example, here are the relevant lines from my `~/.bashrc` file:

    export GOPATH="$HOME/devel/go"
    export GOROOT="$(go env GOROOT)"
    export PATH="$GOPATH/bin:$GOROOT/bin:$PATH"

[ssh]: http://www.openssh.com/
[rsync]: http://rsync.samba.org/
[pre-built binaries]: https://github.com/mlafeldt/chef-runner/releases/latest
[Go]: http://golang.org/doc/install
[Homebrew]: http://brew.sh/
