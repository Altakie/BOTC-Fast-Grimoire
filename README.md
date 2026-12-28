# BOTC Fast Grimoire

Storyteller Assistance Tool to help you focus on making the fun decisions.  
**_Currently Still In Progress: Can only run trouble brewing_**

## Building From Source

First install the needed dependencies: `rustup` ,`cargo`, `trunk`, and `bun`.
For a more detailed setup guide including dependencies see [INSTALLATION.md](./INSTALLATION.md).

Make sure to add web assembly as a compilation target.

```shell
rustup target add wasm32-unknown-unknown
```

Install tailwind as a dependency using bun.

```shell
bun i
```

To build a wasm executable from source, run:

```shell
trunk build --release
```

The final files should be in the `dist/` directory. To use them simply run an http server from the directory.
For example `python -m http.server`.

Alternatively, you can just run:

```
trunk serve
```

and you should be able to access the Storyteller Assistant at [localhost:8080](http://localhost:8080/)

## Currently Implemented Roles

### Townsfolk

- Washerwoman
- Librarian
- Investigator
- Chef
- Empath
- Fortune Teller
- Undertaker
- Monk
- Ravenkeeper
- Virgin
- Slayer
- Soldier
- Mayor

### Outsiders

- Butler
- Drunk
- Recluse
- Saint

### Minions

- Poisoner
- Spy
- Baron
- Scarlet Woman

### Demons

- Imp

## Future Features

- See [REQUIREMENTS.md](./REQUIREMENTS.md) for planned features

## Known Bugs

For known bugs see [BUGS.md](./BUGS.md)
