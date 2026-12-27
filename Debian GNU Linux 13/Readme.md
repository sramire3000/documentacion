# Debian

### Add usr group root
```
/usr/sbin/usermod -aG sudo hector
```

## Respaldo
```
sudo mkdir -p /root/apt-backup
sudo mv /etc/apt/sources.list /root/apt-backup/ 2>/dev/null || true
sudo mv /etc/apt/sources.list.d/*.list /root/apt-backup/ 2>/dev/null || true
sudo mv /etc/apt/sources.list.d/*.sources /root/apt-backup/ 2>/dev/null || true
```



## Habilitar Repositorios
```
cat <<'EOF' > /etc/apt/sources.list.d/debian.sources
Types: deb deb-src
URIs: http://deb.debian.org/debian
Suites: trixie trixie-updates trixie-backports
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb deb-src
URIs: http://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF
```

## Install Curl y Zip
```
apt update
apt full-upgrade -y
apt install -y flatpak gnome-software-plugin-flatpak curl git unzip zip build-essential
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```



# Install Sdkman
```
sudo apt update && sudo apt install -y curl zip unzip ca-certificates
curl --version
unzip -v
curl -s https://get.sdkman.io | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk version
sdk list java
sdk install java 21.0.13.1+2-tem
sdk install java 17.0.21.1+2-tem
sdk install java 25.0.5.1+2-tem
sdk install java 26.0.2.1+1-tem
sdk install java 27.0.1.1+4-tem
```

# Install Git
```
sudo apt update && sudo apt install -y git

git config --global user.name "Hector Ramirez"
git config --global user.email "sramire3000@gmail.com"
git config --global init.defaultBranch main
git config --global credential.helper store
flatpak install -y flathub io.github.shiftey.Desktop
```


## Install Btop
sudo apt update && sudo apt install -y btop

## Install GO
```
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.27.5.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> ~/.bashrc && source ~/.bashrc
go version
```

## Install RUST
```
sudo apt update && sudo apt install -y curl build-essential ca-certificates
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
rustup update
rustc --version
cargo --version
```

## Install NVM (Node Version Manager)
- [NVM](https://github.com/nvm-sh/nvm#installing-and-updating)
```
sudo apt update && sudo apt install -y curl ca-certificates
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash

# Ver versiones disponibles LTS
nvm ls-remote --lts

# Install ultima version lts
nvm install --lts

# Install version especifica
nvm install v18.10.0

```

## Install Postman
```
flatpak install -y flathub com.getpostman.Postman
```

## Install TailScale
```
curl -fsSL https://tailscale.com/install.sh | sh
# Iniciar
sudo tailscale up

# Cromecast
sudo tailscale up --exit-node=100.77.101.26

# Red Local
sudo tailscale up --exit-node=
tailscale status

# Apagar
sudo tailscale down

```
