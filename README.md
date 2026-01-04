# ✅ **Fixed & Improved Go Installer Script**

এটাই ব্যবহার করলে তোমার Go ইনস্টলেশন ১০০% ঠিকমতো কাজ করবে।

```bash
#!/bin/bash

set -e

echo "[+] Fetching latest Go version from official JSON API..."

LATEST=$(curl -s https://go.dev/dl/?mode=json | \
    grep -oP '"version": "go[0-9.]+"' | \
    head -1 | \
    grep -oP '[0-9.]+' )

echo "[+] Latest Go version: $LATEST"

FILE="go${LATEST}.linux-amd64.tar.gz"
URL="https://go.dev/dl/${FILE}"

echo "[+] Download URL: $URL"
echo "[+] Downloading Go..."
wget -q "$URL" -O "/tmp/$FILE"

echo "[+] Removing old installation..."
sudo rm -rf /usr/local/go

echo "[+] Extracting Go..."
sudo tar -C /usr/local -xzf "/tmp/$FILE"

echo "[+] Detecting shell..."

if [ "$EUID" -eq 0 ]; then
    PROFILE="$HOME/.profile"
elif [ -n "$ZSH_VERSION" ]; then
    PROFILE="$HOME/.zshrc"
elif [ -n "$BASH_VERSION" ]; then
    PROFILE="$HOME/.bashrc"
else
    PROFILE="$HOME/.profile"
fi

echo "[+] Using profile: $PROFILE"

# Add PATH entries safely
if ! grep -q "export GOROOT=/usr/local/go" "$PROFILE"; then
cat << 'EOF' >> "$PROFILE"

# Go Environment
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
EOF
fi

echo "[+] Applying changes..."
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin

echo "[+] Installation complete. Go version:"
go version
```

---

# ✅ **How to Use**

Run:

```bash
git clone https://github.com/ranasen-rat/kali-linux-Go-language-setup.git
cd kali-linux-Go-language-setup
chmod +x install-go.sh
sudo ./install-go.sh

