# Installation

## Server

### Quick Install (Linux)

```bash
# Download latest release
curl -Lo ostp.tar.gz https://github.com/ospab/ostp/releases/latest/download/ostp-linux-amd64.tar.gz
tar xzf ostp.tar.gz
chmod +x ostp
```

### Configuration

Create `config.json` in the same directory:

```json
{
  "mode": "server",
  "listen": "0.0.0.0:50000",
  "access_keys": ["your-secret-key-here"],
  "log_level": "info"
}
```

### Run

```bash
./ostp
```

### Systemd Service

```bash
sudo tee /etc/systemd/system/ostp.service << 'EOF'
[Unit]
Description=OSTP Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/ostp
ExecStart=/opt/ostp/ostp
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable --now ostp
```

## Client

### Windows (GUI)

1. Download `ostp-windows-gui-x64.zip` from [Releases](https://github.com/ospab/ostp/releases)
2. Extract all files to a folder
3. Run `ostp-gui.exe` **as Administrator** (required for TUN mode)
4. Enter server address and access key in Settings
5. Press the power button to connect

### Windows (CLI)

1. Download `ostp-windows-amd64.zip` from Releases
2. Create `config.json`:

```json
{
  "mode": "client",
  "server": "your-server:50000",
  "access_key": "your-secret-key"
}
```

3. Run: `ostp.exe`

### Linux (CLI)

```bash
# Download and configure
curl -Lo ostp.tar.gz https://github.com/ospab/ostp/releases/latest/download/ostp-linux-amd64.tar.gz
tar xzf ostp.tar.gz
chmod +x ostp

# Create client config
cat > config.json << 'EOF'
{
  "mode": "client",
  "server": "your-server:50000",
  "access_key": "your-secret-key"
}
EOF

./ostp
```

### macOS

```bash
curl -Lo ostp.tar.gz https://github.com/ospab/ostp/releases/latest/download/ostp-darwin-arm64.tar.gz
tar xzf ostp.tar.gz
chmod +x ostp
# Same config.json as Linux
./ostp
```

### Android

Use the OSTP JNI library with your Android VPN application. See [Building from Source](Building-from-Source) for JNI compilation.

---

[← Home](Home) | [Configuration →](Configuration)
