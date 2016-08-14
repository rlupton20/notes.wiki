A collection of things you can do with nix (and how to do them)
===============================================================

The nix documentation is painful. Let's document here some things you might want to do with nix.

### Get a build environment from a nix package/expression

* `nix-shell '<nixpkgs>' -A package` will get you a build environment for `package`, where `package` is from the normal nix package repository.
* It's possible to write a `default.nix` file so that when `nix-shell` is executed in it's folder, it creates a build environment, but when `nix-build` is run, it builds the package. Will provide an example soon.

### Specify unstable packages

If you want to get up more bleeding edge packages than are available in the stable repository, it's possible to specify multiple sources for nix derivations in a derivation file. The example below shows a possible `default.nix` which provides the unstable `docker-compose` package. It uses the builtins.fetchTarball function to grab a collection of nix derivations to use as the default value of `unstable`. One can think of this as a way to mix and match channels in a derivation.

```
{ pkgs ? import <nixpkgs> {}
, unstable ? import (builtins.fetchTarball https://github.com/NixOS/nixpkgs-channels/archive/nixos-unstable.tar.gz) {} }:
with pkgs;
stdenv.mkDerivation rec {
  name = "Example";
  env = buildEnv { name = name; paths = buildInputs; };
  buildInputs = [
    unstable.python27Packages.docker_compose
  ];
}
```