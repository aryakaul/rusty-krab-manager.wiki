The `rusty-krab-manager` is uploaded on crates.io (find it [here](https://crates.io/crates/rusty-krab-manager/)). To install, just run

```
cargo install rusty-krab-manager
```

You can now run the executable `rusty-krab-manager` at the terminal to launch. Alternatively, you can use the git version. In this case, run

```
git clone https://github.com/aryakaul/rusty-krab-manager
cd rusty-krab-manager
cargo run
```

**NOTE**: the `rodio` crate requires ALSA, if you encounter `failed to run custom build command for 'alsa-sys v0.1.2'` try installing `libasound2-dev` 