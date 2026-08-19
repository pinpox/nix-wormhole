# nix-wormhole

`nix-copy-closure`, but over [croc](https://github.com/schollz/croc).
Send the full closure of a Nix store path to a friend with a short one-time
code: no SSH access, no binary cache to set up, works through NAT.

## Usage

Sender:

```console
$ nix build .#my-tool
$ nix run github:pinpox/nix-wormhole -- send ./result
Computing closure...
Exporting 3 store paths (39 substitutable from cache.nixos.org, skipped)...
Compressed closure: 2.1M

Code is: nix-0549-4229-6918
On the other computer run:

    nix run github:pinpox/nix-wormhole -- receive nix-0549-4229-6918
```

Receiver:

```console
$ nix run github:pinpox/nix-wormhole -- receive nix-0549-4229-6918
Substituting 39 store path(s) from the binary cache...
Importing into Nix store...
Imported 3 store path(s). Root:
/nix/store/...-my-tool-1.0
```

`send` accepts one or more store paths, or symlinks to them (like `./result`).
The runtime closure is exported with `nix-store --export`, compressed
with `zstd -T0 --long=27`, sent through croc (parallel streams, LAN
discovery, relay fallback through NAT, croc's own compression disabled),
and imported on the other side with `nix-store --import`.

Paths that the sender itself got from cache.nixos.org (they carry its
signature in the local Nix database) are not transferred: their list is sent
instead, and the receiver substitutes them from its own binary caches before
importing. Typically only your locally built paths go through the wormhole.

## Notes

- The receiver needs access to cache.nixos.org for the skipped paths. Paths
  you built locally are always sent, even if the cache happens to have them.
- The transferred closure is unsigned. The nix-daemon only accepts unsigned
  imports from root or a `trusted-user` (on standard NixOS, `@wheel` is
  already trusted, no sudo needed). If the import fails with a signature
  error, run `sudo nix-wormhole receive` instead. There is no
  `--no-check-sigs` escape hatch: the daemon enforces this per-user,
  not per-invocation.
- The closure is staged as a compressed temp file before sending, so you
  need enough space in `$TMPDIR` for the compressed closure.
