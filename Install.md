## Npm

[Npm][npm] is the Node Package Manager, the standard way to install packages
for Node.js.  Lumo is packaged for NPM as [lumo-cljs][lumo-cljs].

```shell
  $ npm install -g lumo-cljs
```

If you get a [permission failure][perm-fail], try this:

```shell
  $ npm install -g lumo-cljs --unsafe-perm
```

_tip_

The installed binary will be named `lumo` rather than `lumo-cljs`.

## Homebrew (macOS)

[Homebrew][brew] is a widely used package manager for macOS.

```shell
  $ brew install lumo
```

The above installs the latest stable version of Lumo.  If you want to install a
binary built from master, try:

```shell
  $ brew install --HEAD lumo
```

Your own your own with a master install: there's no guarantee that master is
stable, or even working!

## Docker

Lumo can also be run inside a [Docker][docker] container, using the
[lumo image][docker-img]:

```shell
  $ docker pull anmonteiro/lumo:latest
  $ docker run -it anmonteiro/lumo
```

## Manual

1. Download the [latest release][github-latest].
2. Move it to somewhere in your `$PATH`.

## Development

See [CONTRIBUTING.md][contrib].

[npm]: https://www.npmjs.com
[lumo-cljs]: https://www.npmjs.com/package/lumo-cljs
[perm-fail]: https://github.com/anmonteiro/lumo/issues/206
[brew]: https://brew.sh
[docker]: https://www.docker.com
[docker-img]: https://store.docker.com/community/images/anmonteiro/lumo
[github-latest]: https://github.com/anmonteiro/lumo/releases/latest>
[contrib]: https://github.com/anmonteiro/lumo/blob/master/CONTRIBUTING.md
