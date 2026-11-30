# uv Installation Methods

## macOS and Linux

- Use `curl` to download the script and execute it with `sh` :

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

- If your system doesn't have `curl`, you can use `wget`:

```bash
wget -qO- https://astral.sh/uv/install.sh | sh
```

- Request a specific version by including it in the URL:

```bash
curl -LsSf https://astral.sh/uv/0.13.10/install.sh | sh
```

## Windows

- Use `irm` to download the script and execute it with `iex` :

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

- Request a specific version by including it in the URL:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/0.13.10/install.ps1 | iex"
```

## PyPI

- If installing from PyPI, we recommend installing uv into an isolated environment, e.g., with `pipx` :

```bash
pipx install uv
```

- However, pip can also be used:

```bash
pip install uv
```

## Homebrew

uv is available in the core Homebrew packages.

```bash
sudo port install uv
```
