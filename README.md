# SeedFinder

A planned Minecraft Java 26.3 seed finder for buried treasure near world spawn and a nearby Nether bastion and fortress.

## Search goals

- Start with a 32-block horizontal radius around estimated world spawn.
- Look for a bastion within 150 blocks and a fortress within 200 blocks of the projected Nether entry at spawn divided by eight.
- Check shortlisted seeds in vanilla before treating spawn and treasure positions as exact.

## Development

The search implementation is pending. Start with a multithreaded CPU search and measure throughput before adding CUDA.

The intended dependency is [xpple/cubiomes](https://github.com/xpple/cubiomes). To register it once from the repository root, run the following commands.

```powershell
git submodule add https://github.com/xpple/cubiomes.git cubiomes
git commit -m "Add Cubiomes as a submodule"
```

After the submodule has been registered, use `git clone --recurse-submodules` when cloning the project.
