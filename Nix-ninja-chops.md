A collection of things you can do with nix (and how to do them)
===============================================================

The nix documentation is painful. Let's document here some things you might want to do with nix.

### Get a build environment from a nix package/expression

* `nix-shell '<nixpkgs>' -A package` will get you a build environment for `package`, where `package` is from the normal nix package repository.