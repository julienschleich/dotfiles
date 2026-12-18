# dotfiles (chezmoi)

Config du terminal : zsh + Powerlevel10k + autosuggestions/syntax-highlighting + fzf + atuin + zoxide + eza/bat/fd/rg + direnv.
Fonctionne sur macOS et Linux (Raspberry Pi OS, Debian, Ubuntu).

## Mise en place (une fois, sur le Mac actuel)

```bash
brew install chezmoi
mkdir -p ~/.local/share && unzip dotfiles.zip -d ~/.local/share/ && mv ~/.local/share/dotfiles ~/.local/share/chezmoi
chezmoi diff            # vérifier ce qui changerait
chezmoi apply           # appliquer
cd ~/.local/share/chezmoi && git init && git add -A && git commit -m "dotfiles"
gh repo create dotfiles --private --source=. --push   # ou git remote add origin ... && git push
```

## Nouvelle machine (MacBook, serveur, Raspberry Pi)

```bash
# Linux : prérequis minimum
sudo apt install -y git curl
# Puis :
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply <ton-user-github>
```
Dépôt privé : utiliser `git@github.com:<user>/dotfiles.git` (clé SSH) à la place du nom d'utilisateur.
Sur un nouveau Mac, installer Homebrew d'abord (https://brew.sh).

## Au quotidien

- Modifier : `chezmoi edit ~/.zshrc` puis `chezmoi apply`
- Pousser : `chezmoi cd && git commit -am "..." && git push`
- Récupérer sur les autres machines : `chezmoi update`

## Réglages propres à une machine / secrets

Dans `~/.zshrc.local` (non versionné, chargé à la fin du .zshrc).
Ne jamais versionner : tokens, `.paperless_token`, `.webui_secret_key`, `.melctl-*`, `bash_private`.
