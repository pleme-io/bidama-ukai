# bidama-ukai

ukai (迂回): detour — keep an overlay VPN's control plane and DERP relays reachable around a full-tunnel corporate VPN: observe routes and tailscale, decide over a total typed state (Noop / Bypass / Refused / Blind), act by host routes (darwin) or policy routing (nixos)

ukai (迂回): a blue bidama: detour — keep an overlay VPN's control plane and DERP relays reachable around a full-tunnel corporate VPN

## Use

In a project's Bluefile:

```
source("bidama-ukai", "github:pleme-io/bidama-ukai", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("ukai", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/ukai/ukai.b
```

`nix flake update blue` takes a new blue.

## Regenerate

The locks and the catalogue are generated, never edited:

```
blue lock . bidamas/*/
nix flake lock
nix run .#regen
```

Every other file but `bidamas/` and `heni/` is rendered by repo-forge from this repository's `(defrepo bidama-ukai ...)` row in pleme-io/repo-forge `repos.lisp`; `repo-forge check --catalog repos.lisp --only bidama-ukai` says where it drifted.

## History

Split from pleme-io/blue's `bidamas/ukai` with its history.
