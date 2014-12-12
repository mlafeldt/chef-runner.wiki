## Building chef-runner

[[Follow these instructions|Installation#source-build]] to compile chef-runner from source.

## Testing

chef-runner comes with lots of unit tests that help to ensure the tool works as expected. You can run all tests this way:

    $ ./script/test

## How to contribute

We welcome contributed improvements and bug fixes via the usual workflow:

1. Fork this repository
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create a new pull request

When changing Go code, make sure to [follow these guidelines][guidelines].

[guidelines]: https://github.com/golang/go/wiki/CodeReviewComments
