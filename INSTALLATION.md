# Full Installation Instructions

Install `rustup`. You can view the documentation on how to do so [here](https://rust-lang.org/tools/install/).
Use rustup to install cargo.

```shell
rustup toolchain install
```

Make sure to add web assembly as a compilation target.

```shell
rustup target add wasm32-unknown-unknown
```

Use cargo to install `trunk`. Run the following command or see additional ways to do so [on their website](https://trunkrs.dev/#install).

```
cargo install trunk
```

Clone the Repository.

```shell
git clone https://github.com/Altakie/BOTC-Fast-Grimoire.git
```

Install tailwindcss any way you wish and modify [Trunk.toml](./Trunk.toml) to point to your binary of tailwind. Don't change any of the arguments to the command. The project is currently set up to use bun.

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
