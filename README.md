# snx-rs-bin (AUR)

Pacote AUR pré-compilado (`snx-rs-headless-bin` e `snx-rs-bin`) a partir das releases oficiais de [ancwrd1/snx-rs](https://github.com/ancwrd1/snx-rs), com atualização automática via GitHub Actions.

## Setup inicial (só tens de fazer uma vez)

### 1. Atualizar o Maintainer no `PKGBUILD`
Edita a primeira linha do `PKGBUILD` com o teu nome e email:
```bash
# Maintainer: O Teu Nome <o.teu.email@exemplo.com>
```
E regenera o `.SRCINFO`:
```bash
makepkg --printsrcinfo > .SRCINFO
```

### 2. Criar uma chave SSH dedicada para o AUR
```bash
ssh-keygen -t ed25519 -f ~/.ssh/aur_snx_rs_bin -C "aur-snx-rs-bin" -N ""
```
1. Copia a chave **pública** (`cat ~/.ssh/aur_snx_rs_bin.pub`) e adiciona-a na tua conta em [aur.archlinux.org](https://aur.archlinux.org/) → **My Account** → **SSH Public Key**.
2. Faz o primeiro push manual (ou usa a GitHub Action com `force_push_aur: true` depois de configurar os secrets):
   ```bash
   git clone ssh://aur@aur.archlinux.org/snx-rs-bin.git /tmp/aur-init
   cp PKGBUILD .SRCINFO /tmp/aur-init/
   cd /tmp/aur-init
   git add PKGBUILD .SRCINFO
   git commit -m "Initial commit: snx-rs-bin 6.9.1"
   git push -u origin master
   ```

### 3. Configurar o repositório no GitHub para auto-updates
1. Cria um repositório no GitHub (ex.: `snx-rs-bin-aur`) e faz push desta pasta.
2. No GitHub, vai a **Settings → Secrets and variables → Actions → New repository secret** e adiciona:
   - `AUR_SSH_PRIVATE_KEY`: conteúdo da chave **privada** (`cat ~/.ssh/aur_snx_rs_bin`)
   - `AUR_USERNAME`: o teu username do AUR
   - `AUR_EMAIL`: o teu email do AUR

A partir daí, a GitHub Action verifica de 30 em 30 minutos se saiu uma nova release de `ancwrd1/snx-rs`. Quando sair, atualiza automaticamente o `PKGBUILD`, regenera o `.SRCINFO`, faz commit no GitHub e faz push para o AUR!

## Instalação no teu Arch
Depois de publicado (ou localmente com `makepkg -si`):
```bash
# Só CLI + serviço systemd (sem GUI):
yay -S snx-rs-headless-bin

# Ou completo (CLI + GUI):
yay -S snx-rs-bin
```
