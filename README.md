# dotfiles

## Basic Usage: `chezmoi` 

There are five popular approaches:

1. Use [`chezmoi edit $FILE`][edit-command]. This will open the source file for
   `$FILE` in your editor, including opening the template if the file is
   templated and transparently decrypting and re-encrypting it if it is
   encrypted. For extra ease, use `chezmoi edit --apply $FILE` to apply the
   changes when you quit your editor, and `chezmoi edit --watch $FILE` to apply
   the changes whenever you save the file.

2. Use [`chezmoi cd`][cd-command] and edit the files in the source directory
   directly. Run [`chezmoi diff`][diff-command] to see what changes would be
   made, and [`chezmoi apply`][apply-command] to make the changes.

3. If your editor supports opening directories, run `chezmoi edit` with no
   arguments to open the source directory.

4. Edit the file in your home directory, and then either re-add it by running
   `chezmoi add $FILE` or `chezmoi re-add`.

5. Edit the file in your home directory, and then merge your changes with source
   state by running `chezmoi merge $FILE`.

## Manual installation

If zsh and gh are not installed:
```bash
sudo apt-get update && sudo apt-get install -y zsh gh
```
Change default shell (password-less sudo and exouser):
```bash
sudo chsh -s /bin/zsh exouser
```
In shell, 
```bash
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- -b ~/.local/bin init --apply syoh
```

### Run all commands

```bash
sudo apt-get update && sudo apt-get install -y zsh gh
sudo chsh -s /bin/zsh exouser
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- -b ~/.local/bin init --apply syoh
```

## Devcontainer

### With `settings` (Recommended)

```json
"customizations": {
    "vscode": {
        "settings": {
            "dotfiles.repository": "dddlab/dotfiles",
            "dotfiles.targetPath": "~/dotfiles",
            "dotfiles.installCommand": "install.sh"
        }
    }
}
```

### With `onCreateCommand`

In `devcontainer.json` (top level),
```json
"onCreateCommand": "sh -c \"$(curl -fsLS get.chezmoi.io/lb)\" -- -b ~/.local/bin init --apply syoh"
```
