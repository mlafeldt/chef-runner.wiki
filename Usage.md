### Command Line Reference

chef-runner is a simple command-line tool that has a couple of options:

```
Usage: chef-runner [options] [--] [<recipe>...]

  -H, --host <name>            Name of host reachable over SSH
  -M, --machine <name>         Name or UUID of Vagrant virtual machine
  -K, --kitchen <name>         Name of Test Kitchen instance

  --ssh <option>               Add OpenSSH option as specified in ssh_config(5)
  --rsync <option>             Add Rsync option as listed in rsync(1)

  -i, --install-chef <version> Install Chef (x.y.z, latest, true, false)
                               default: false

  -F, --format <format>        Chef output format (null, doc, minimal, min)
                               default: doc
  -l, --log_level <level>      Chef log level (debug, info, warn, error, fatal)
                               default: info
  -j, --json-attributes <file> Load attributes from a JSON file

  --color=false                Disable colorized output (enabled by default)
  -h, --help                   Show help text
  --version                    Show program version
```

### Running Chef Recipes

chef-runner executes one or more recipes you pass on the command line, in the
exact order given. The tool has a flexible recipe syntax allowing you to compose
your run list in multiple ways.

1) Run local default recipe when passing no arguments:

    $ chef-runner

2) Run local recipe when passing filename:

    $ chef-runner recipes/foo.rb

3) Run local recipe when passing recipe name:

    $ chef-runner ::foo

4) Run any recipe when passing cookbook name plus recipe name:

    $ chef-runner dogs::bar
    $ chef-runner dogs # same as dogs::default

5) Run multiple recipes (of mixed type) in order given:

    $ chef-runner recipes/foo.rb bar dogs::baz

6) Of course, standard Chef syntax is supported as well:

    $ chef-runner recipe[cats],dogs::bar

**Note: When defining recipes in a format other than 4), you must be inside a
cookbook directory with a `metadata.rb` file for chef-runner to know the
cookbook's name.**

Moreover, chef-runner allows you to load node attributes from a local JSON file:

    $ chef-runner -j chef.json

You can also configure both output format and log level of Chef:

    $ chef-runner -F doc -l warn

Last but not least, here is how to enable debug messages:

    $ CHEF_RUNNER_LOG=debug chef-runner ...
