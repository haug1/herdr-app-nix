# Herdr desktop app for Nix

This flake packages the official Herdr desktop and Core releases for x86-64 Linux. The desktop package includes the launcher and icon and supplies Core on the app's `PATH`. Herdr needs a graphical session and a working Vulkan driver. [Herdr desktop](https://github.com/herdrdev/herdr-app) · [Herdr Core](https://github.com/herdrdev/herdr-core)

Run Herdr from this checkout.

```sh
nix run .
```

Use `nix profile add .` to install the desktop package. Use `nix run .#herdr-core -- --help` to run `hc` directly, or `nix profile add .#herdr-core` to add `hc` and `herdr-core` to your shell.

For NixOS or Home Manager, add this flake as an input named `herdr-app` and include `inputs.herdr-app.packages.${pkgs.stdenv.hostPlatform.system}.default` in `environment.systemPackages` or `home.packages`.

## Dependency updates

Renovate updates the Herdr releases with their matching x86-64 archive checksums and maintains the GitHub Actions pins. It merges its pull requests after CI passes. To update a release by hand, change its version and checksum in `herdr-app.nix` or `herdr-core.nix`, then run `nix build .#herdr-app .#herdr-core`. [Desktop release manifest](https://releases.herdr.dev/app/latest.json) · [Core release manifest](https://releases.herdr.dev/core/latest.json)

The flake tracks [FlakeHub’s latest stable Nixpkgs](https://docs.determinate.systems/flakehub/concepts/semver/) and pins the exact revision in `flake.lock`. Every Monday at 07:00 Norwegian time (`Europe/Oslo`), **Update Nixpkgs** opens or refreshes a pull request when the pin changes, including across stable releases. It builds and smoke-tests the update before merging and starting the cache build. If a check fails or `main` advances, review the open PR and rerun **Update Nixpkgs** from the Actions tab.

The workflow uses the built-in GitHub token and requires **Allow GitHub Actions to create and approve pull requests** in the repository’s Actions settings. To refresh the pin locally, run `nix flake update nixpkgs` followed by `nix flake check`.

## Binary cache

GitHub Actions builds the x86-64 Linux package when a Nix file, `flake.lock`, or the build workflow changes. Builds on `main` publish the app and its runtime dependencies to `haug1.cachix.org` when the repository has a `CACHIX_AUTH_TOKEN` secret with write access to that cache. Run **Build and cache Herdr** from the Actions tab to build or publish manually.

## License

The Nix packaging code is licensed under 0BSD. Herdr Desktop and Herdr Core are distributed under Apache-2.0, and the packages include their upstream license and third-party notices. [Packaging license](LICENSE)
