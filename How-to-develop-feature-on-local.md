# Directory structure
Make symlink to `src/`, and replace `ghcr.io/hayas1/devcontainer-features/` with `./src/` in `devcontainer.json`.
Optional, add `"overrideFeatureInstallOrder"` section in `devcontainer.json`.
```
.
├── .devcontainer
│   ├── src -> ../src
│   └── devcontainer.json
└── src
    └── feature
        ├── README.md
        ├── devcontainer-feature.json
        └── install.sh 
```

# Detail
## Symbolic link to `./src`
Local feature's resolved path must be a child of the `.devcontainer/` folder.
- [ ] `cd .devcontainer && ln -s ../src`

## Rewrite features in `devcontainer.json`
features can be referred relative path that contain `devcontainer-feature.json` (see [document](https://containers.dev/implementors/features/#referencing-a-feature)).
- [ ] select feature and write `./src/` instead of `ghcr.io/hayas1/devcontainer-features/`.
  - such as `"ghcr.io/hayas1/devcontainer-features/feature": {}` to`"./src/feature": {}`

if all feature, use `sed 's,ghcr.io/hayas1/devcontainer-features/,./src/,g' -i ./devcontainer.json`.

## Override feature install order in `devcontainer.json`
`zsh-dotfiles` feature will overwrite `.zshrc`.
- [ ] add below to `devcontainer.json`
```json
"overrideFeatureInstallOrder": [
    "./src/zsh-dotfiles"
]
```