# 🌐 Eero Client Wiki

Welcome! Everything you need to master the Eero Client Python API.

## 📚 Guides

| Page | What you'll learn |
|------|-------------------|
| **[📖 Python API](Python-API)** | Full API reference & examples |
| **[⚙️ Configuration](Configuration)** | Auth storage & settings |
| **[🔧 Troubleshooting](Troubleshooting)** | Common issues & fixes |

***

## 🚀 Quick Start

### Install

```bash
pip install eero-client
# or
uv add eero-client
```

<details>
<summary>📦 Install from source</summary>

```bash
git clone https://github.com/fulviofreitas/eero-client.git
cd eero-client
pip install .

# For development (includes pytest, black, mypy, ruff)
pip install -e ".[dev]"
```

</details>

### Hello World

```python
import asyncio
from eero import EeroClient

async def main():
    async with EeroClient() as client:
        if not client.is_authenticated:
            await client.login("you@example.com")
            await client.verify(input("Code: "))
        
        for network in await client.get_networks():
            print(f"📶 {network.name}: {network.status}")

asyncio.run(main())
```

***

## 🔗 Links

| Resource | URL |
|----------|-----|
| 📦 GitHub | [fulviofreitas/eero-client](https://github.com/fulviofreitas/eero-client) |
| 📦 PyPI | [eero-client](https://pypi.org/project/eero-client/) |
| 🐛 Issues | [Report a bug](https://github.com/fulviofreitas/eero-client/issues) |
| 🖥️ CLI | [eero-cli](https://github.com/fulviofreitas/eero-cli) |

***

## 🙏 Acknowledgments

This project is a modern revamp of the original [eero-client](https://github.com/343max/eero-client) by [@343max](https://github.com/343max).

**What's new:**

*   Full async/await with `aiohttp`
*   Pydantic models for type safety
*   Secure keyring integration
*   Comprehensive Python API

***

## 💡 Tips

*   Use the sidebar to navigate between pages
*   Code blocks have a copy button
*   Each page has a table of contents
