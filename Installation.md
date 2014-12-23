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

### Mac OS X

If you're on Mac OS X, the easiest way to get chef-runner is via [Homebrew](http://brew.sh/):

```sh
$ brew tap mlafeldt/formulas
$ brew install chef-runner
```

### Ubuntu 14.04 LTS

On Ubuntu, you can install chef-runner from a [Debian package](https://packagecloud.io/mlafeldt/chef-runner?filter=debs).

All packages are hosted on PackageCloud, which supports [multiple installation methods](https://packagecloud.io/mlafeldt/chef-runner/install).

### Download binaries

There are [pre-built binaries](https://github.com/mlafeldt/chef-runner/releases/latest) of chef-runner for Mac OS X, Linux, Windows, FreeBSD, and OpenBSD. Please download the proper package for your operating system and architecture, then unzip the `chef-runner` binary to a location included in `$PATH`.

### Source build

[[Follow these instructions|Development#build-chef-runner-from-source]] if you want to compile chef-runner from source.
