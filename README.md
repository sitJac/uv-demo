# uv-demo

This is a tutorial project for using the UV tool with Python projects.

## Install
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh 
wget -qO- https://astral.sh/uv/install.sh | sh 
```

## Initialize
```bash
uv init -p 3.14
```

## Virtual environment
```bash
uv venv --python 3.14 .venv
source .venv/bin/activate
deactivate
rm -rf .venv
```

## Packages
```bash
uv add /path/to/local_wheel.whl
uv add flask
uv remove flask
```

