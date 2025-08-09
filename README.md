# 🚀 MINT-BOT

Bot untuk melakukan mint NFT di jaringan EVM dengan berbagai mode (single wallet, multi wallet, multi-chain).

---

## 📱 Setup di Termux (Android)

### 1️⃣ Update & Install Package
```bash
pkg update && pkg upgrade
pkg install nodejs-lts git unzip nano
```

### 2️⃣ Kirim File & Ekstrak
Kirim `mint-bot.zip` ke HP, lalu:
```bash
cd ~/storage/downloads   # atau folder tempat file zip
unzip mint-bot.zip
cd mint-bot
```

### 3️⃣ Instal Dependency
```bash
npm install
```

### 4️⃣ Konfigurasi `.env`
```bash
cp .env.example .env
nano .env
```
Isi sesuai kebutuhan:

```env
# === RPC & Kontrak ===
RPC_URL=...                # RPC chain yang kamu mau (EVM)
CONTRACT_ADDRESS=0x...     # alamat kontrak NFT
MINT_FUNC=mint             # nama fungsi mint (default "mint")
ABI_OVERRIDE=              # opsional: isi JSON ABI jika fungsi berbeda

# === Parameter Mint ===
MINT_PRICE=0
MINT_AMOUNT=1
GAS_LIMIT=300000
GAS_PRICE_GWEI=

# === Mode ===
MODE=single

# === Wallet ===
PRIVATE_KEY=0x....         # untuk MODE simple/single
PRIVATE_KEYS=0xK1,0xK2     # untuk MODE=multi
TX_DELAY_MS=2500

# === Retry / Gas bump ===
RETRY_ATTEMPTS=5
RETRY_BACKOFF_MS=2000
RETRY_BACKOFF_MULTIPLIER=1.6
GAS_BUMP_PERCENT=15
```

### 5️⃣ Jalankan Bot
```bash
npm start
```

### 6️⃣ Mode Multi Wallet
```env
MODE=multi
PRIVATE_KEYS=0xkeyA,0xkeyB,0xkeyC
TX_DELAY_MS=2500
```

### 7️⃣ Multi-chain Script (Termux)
```bash
cat > run-multi-chain.sh << 'SH'
#!/data/data/com.termux/files/usr/bin/bash
set -e

declare -A RPCS
RPCS[ethereum]="https://rpc.ankr.com/eth"
RPCS[base]="https://mainnet.base.org"
RPCS[arbitrum]="https://arb1.arbitrum.io/rpc"
RPCS[optimism]="https://mainnet.optimism.io"

CONTRACT="0xYourNFT"
MINTFUNC="mint"
PRICE="0"
AMOUNT="1"
MODE="single"
PK="0xYOUR_PRIVATE_KEY"

for chain in "${!RPCS[@]}"; do
  echo "=== Mint di $chain ==="
  sed -i     -e "s|^RPC_URL=.*|RPC_URL=${RPCS[$chain]}|"     -e "s|^CONTRACT_ADDRESS=.*|CONTRACT_ADDRESS=$CONTRACT|"     -e "s|^MINT_FUNC=.*|MINT_FUNC=$MINTFUNC|"     -e "s|^MINT_PRICE=.*|MINT_PRICE=$PRICE|"     -e "s|^MINT_AMOUNT=.*|MINT_AMOUNT=$AMOUNT|"     -e "s|^MODE=.*|MODE=$MODE|"     -e "s|^PRIVATE_KEY=.*|PRIVATE_KEY=$PK|"     .env

  npm start || echo "Mint di $chain gagal, lanjut chain berikutnya..."
  sleep 2
done
SH
chmod +x run-multi-chain.sh
./run-multi-chain.sh
```

---

## 💻 Setup di Laptop (Windows / Linux / macOS)

### 1️⃣ Instal Node.js & Git
- **Windows**: Unduh & install [Node.js LTS](https://nodejs.org/en/) dan [Git](https://git-scm.com/)
- **Linux / macOS**:
```bash
sudo apt update && sudo apt install nodejs npm git -y
# macOS via Homebrew
brew install node git
```

### 2️⃣ Clone Repository
```bash
git clone https://github.com/IdhamIKN/mint0xIKN.git
cd mint0xIKN
```

### 3️⃣ Instal Dependency
```bash
npm install
```

### 4️⃣ Konfigurasi `.env`
```bash
cp .env.example .env
nano .env   # atau pakai text editor favorit
```
Isi sama seperti panduan Termux di atas.

### 5️⃣ Jalankan Bot
```bash
npm start
```

### 6️⃣ Mode Multi Wallet
```env
MODE=multi
PRIVATE_KEYS=0xkeyA,0xkeyB,0xkeyC
TX_DELAY_MS=2500
```

### 7️⃣ Multi-chain Script (Laptop)
```bash
#!/bin/bash
set -e

declare -A RPCS
RPCS[ethereum]="https://rpc.ankr.com/eth"
RPCS[base]="https://mainnet.base.org"
RPCS[arbitrum]="https://arb1.arbitrum.io/rpc"
RPCS[optimism]="https://mainnet.optimism.io"

CONTRACT="0xYourNFT"
MINTFUNC="mint"
PRICE="0"
AMOUNT="1"
MODE="single"
PK="0xYOUR_PRIVATE_KEY"

for chain in "${!RPCS[@]}"; do
  echo "=== Mint di $chain ==="
  sed -i     -e "s|^RPC_URL=.*|RPC_URL=${RPCS[$chain]}|"     -e "s|^CONTRACT_ADDRESS=.*|CONTRACT_ADDRESS=$CONTRACT|"     -e "s|^MINT_FUNC=.*|MINT_FUNC=$MINTFUNC|"     -e "s|^MINT_PRICE=.*|MINT_PRICE=$PRICE|"     -e "s|^MINT_AMOUNT=.*|MINT_AMOUNT=$AMOUNT|"     -e "s|^MODE=.*|MODE=$MODE|"     -e "s|^PRIVATE_KEY=.*|PRIVATE_KEY=$PK|"     .env

  npm start || echo "Mint di $chain gagal, lanjut chain berikutnya..."
  sleep 2
done
```

Simpan sebagai `run-multi-chain.sh`, lalu:
```bash
chmod +x run-multi-chain.sh
./run-multi-chain.sh
```

---

## ⚠️ Tips Keamanan
- Jangan taruh private key di tempat publik
- Simpan `.env` lokal (jangan commit ke GitHub)
- Gunakan RPC tepercaya (Infura, Alchemy, Ankr, QuickNode, dll)
