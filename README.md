# kubectl install on macOS

This guide installs `kubectl` using the official Kubernetes release binaries and validates the download with SHA-256 checksums.

## Quick contract
- **Inputs:** Your macOS architecture (Apple Silicon = arm64, Intel = amd64).
- **Outputs:** `kubectl` binary installed in `/usr/local/bin` (or `~/bin`).
- **Success criteria:** `kubectl version --client --short` runs without errors.

## 1) Download the binary (choose your CPU)

### Apple Silicon (arm64)
```zsh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl"
```

### Intel (amd64)
```zsh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
```

## 2) Validate the binary (optional but recommended)

### Download the checksum

#### Apple Silicon (arm64)
```zsh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl.sha256"
```

#### Intel (amd64)
```zsh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl.sha256"
```

### Verify the checksum
```zsh
echo "$(cat kubectl.sha256)  kubectl" | shasum -a 256 --check
```

You should see output like:
```
kubectl: OK
```

## 3) Install the binary

```zsh
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
```

> If you don’t want to use `sudo`, you can move it into `~/bin` and ensure that directory is in your `PATH`.

## 4) Verify the install

```zsh
kubectl version --client --short
```

## Troubleshooting
- **“command not found”**: Ensure `/usr/local/bin` (or `~/bin`) is on your `PATH`.
- **Checksum mismatch**: Re-download both files and retry; make sure you picked the correct architecture.
