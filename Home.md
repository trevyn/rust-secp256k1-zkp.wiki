Branch point is [rust-bitcoin/rust-secp256k1 @ `d0dc0f8`](https://github.com/rust-bitcoin/rust-secp256k1/tree/d0dc0f8)

Merging changes from [rust-bitcoin/rust-secp256k1 `d0dc0f8...4ae0e7e`](https://github.com/rust-bitcoin/rust-secp256k1/compare/d0dc0f8...4ae0e7e#files_bucket)

while referring to diff [mimblewimble/rust-secp256k1-zkp `d0dc0f8...7083355`](https://github.com/mimblewimble/rust-secp256k1-zkp/compare/d0dc0f8...7083355#files_bucket)

Key:

`+` Upstream added file

`m` Modifications exist

`-` Upstream removed file

---

- [ ] `+` `.github/workflows/rust.yml` Some CI tests — do we want to pull these in?
- [ ] `m` `Cargo.toml` looks straightforward enough
- [ ] `+` `contrib/test.sh`
- [ ] `depend/secp256k1/` branched into `secp256k1-sys/depend/secp256k1/` and `secp256k1-zkp` submodule, will address separately
- [ ] `+` `examples/` added; do we care about these?
- [ ] `+` `no_std_test/` added; do we care about this?
- [ ] `m` `src/constants.rs` easy
- [ ] `+` `src/context.rs`
- [ ] `m` `src/ecdh.rs` trivial `zkp` changes
- [ ] `-` `src/ffi.rs` not sure where this moved to, significant `zkp` changes
- [ ] `m` `src/key.rs` many `zkp` changes, but looks straightforward enough
- [ ] `m` `src/lib.rs` big, but possibly not too bad
- [ ] `m` `src/macros.rs` looks straightforward
- [ ] `+` `src/recovery.rs`
- [ ] `m` `src/schnorr.rs → src/schnorrsig.rs` deleted in `zkp`, did it move anywhere?
