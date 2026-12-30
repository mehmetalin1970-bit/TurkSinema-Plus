# TurkSinema-Plus dependency audit

## Distribution independence

- CloudStream repository manifest: hosted in this repository.
- Plugin manifest: hosted in this repository.
- Plugin packages: all 118 `.cs3` files are hosted in `packages/` in this repository.
- Plugin icon URLs: all 112 declared icon URLs now point to this repository.
- Icon files: 108 unique PNG files are stored in `assets/icons/`.
- 10 icon sources could not be downloaded or decoded; local placeholder PNGs were generated so the manifest does not depend on those remote icon hosts.
- No `iconUrl`, package download URL, or repository URL in `plugins.json` points to the original GitHub repositories.

## Remaining embedded references

A readable-string scan of compiled packages found the domain `wiojelt.github.io` in these four packages:

- `GreatDrama.cs3`
- `HiDrama.cs3`
- `OiDrama.cs3`
- `WioShort.cs3`

This is a website-domain string embedded in compiled package contents, not a package download URL or a raw GitHub repository URL. Its exact in-plugin purpose cannot be confirmed from the string scan alone. The compiled packages were not modified because changing binary contents without their source code and rebuilding could break the plugins.

Provider website URLs used by plugins are intentionally retained. They are the actual content sources, not dependencies on the original plugin repository.

## Validation

- 118 plugins in the manifest.
- 118 unique internal names.
- 118 package URLs point to this repository.
- 118 repository URLs point to this repository.
- All declared icon URLs point to this repository.
- All 108 referenced icon files exist in the repository.

## Follow-up: four embedded website references

The four affected packages were investigated further:

- `GreatDrama.cs3`
- `HiDrama.cs3`
- `OiDrama.cs3`
- `WioShort.cs3`

The public upstream locations checked contain compiled `.cs3` packages, manifests, assets, and documentation, but no corresponding Kotlin/Java source files or build project for these four plugins. The related `WioDrama` repository also contains compiled packages rather than source code.

Because the purpose of the embedded `wiojelt.github.io` reference cannot be established from the available source material, no binary patch was applied. Blindly replacing a URL inside a compiled archive could corrupt the plugin or change runtime behavior.

**Safe next step:** obtain the original source/build project from its author, or reverse-engineer each package in a controlled environment and verify its behavior before rebuilding. Until then, the existing working package files remain unchanged.

