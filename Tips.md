You can further speed up working with chef-runner by doing the following:

* Split up Chef recipes into smaller logical chunks and include those chunks
  using the `include_recipe` method ([good example][1]).
* Enable [SSH connection sharing and persistence][2] to speed up repeated SSH
  connections.

[1]: https://github.com/elm-city-craftworks/practicing-ruby-cookbook/tree/master/recipes
[2]: http://interrobeng.com/2013/08/25/speed-up-git-5x-to-50x/
