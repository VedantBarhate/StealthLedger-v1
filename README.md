# 🕵️ StealthLedger-v1

**StealthLedger** is a Python proof-of-concept that combines **image steganography** with a **hash-chained ledger** to store sensitive data in a hidden, tamper-evident way.

Secret data (e.g., credentials) is embedded inside an ordinary-looking image using [`steghide`](http://steghide.sourceforge.net/). The resulting image is then stored as a block in a local blockchain backed by SQLite, and access is protected by a bcrypt-hashed passcode.

> ⚠️ **Status:** Experimental / educational prototype (v1). Not intended for production or for protecting real credentials. See [Limitations](#-limitations--security-notes).

---

## ✨ Features

- **Steganographic storage** – hide arbitrary Python objects inside JPG/JPEG/BMP images, protected by a passphrase.
- **Blockchain ledger** – every stego-image is stored as a block linked by SHA-256 hashes (index, data, previous hash, timestamp).
- **Chain validation** – detect tampering by re-computing and comparing block hashes.
- **Persistent storage** – blocks are serialized and stored in a local SQLite database (`database.db`), one table per ledger.
- **Passcode protection** – passcodes are hashed with `bcrypt` before being stored; retrieval requires the matching identifier and passcode.

---

## 🏗️ Architecture

```
            ┌─────────────────────────────────────────────┐
            │               StealthLedger                  │
            │            (stealthledger.py)                │
            └───────────────┬─────────────────┬───────────┘
                            │                 │
            ┌───────────────▼───────┐  ┌──────▼────────────────┐
            │   SteganographyTool    │  │      Blockchain        │
            │  (steganography.py)    │  │   (blockchain.py)      │
            │  steghide embed/extract│  │  SHA-256 chain + SQLite│
            └────────────────────────┘  └────────────────────────┘
```

### Workflow

**Storing data (`add_node`)**
1. Read the cover image from disk.
2. Embed the secret data into the image with `steghide`, using the passcode.
3. Hash the passcode with `bcrypt`.
4. Append the stego-image as a new block (with identifier + hashed passcode) to the chain and database.

**Retrieving data (`retrive_from_node`)**
1. Look up the block by its identifier.
2. Verify the passcode against the stored bcrypt hash.
3. Extract the hidden data from the block's image with `steghide`.

---

## 📁 Project Structure

| File / Folder | Description |
|---|---|
| `stealthledger.py` | Main `StealthLedger` class that ties steganography and the blockchain together (`add_node`, `retrive_from_node`). |
| `blockchain.py` | `Block` and `Blockchain` classes: SHA-256 hashing, SQLite persistence, chain validation. |
| `steganography.py` | `SteganographyTool` wrapper around the `steghide` CLI for hiding/extracting data. |
| `test2.py` | Additional test script. |
| `test_dataset_3/` | Sample dataset used for testing. |

---

## 🔧 Requirements

- **Python** 3.8+
- **steghide** (system-level CLI tool)
- Python packages:
  - `Pillow`
  - `bcrypt`
  - `ujson`

`sqlite3`, `hashlib`, `pickle`, and `tempfile` are part of the Python standard library.

---

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/VedantBarhate/StealthLedger-v1.git
   cd StealthLedger-v1
   ```

2. **Install steghide**
   ```bash
   # Debian / Ubuntu
   sudo apt-get install steghide

   # macOS (Homebrew)
   brew install steghide
   ```
   > On Windows, use [WSL](https://learn.microsoft.com/windows/wsl/) or a steghide Windows build and make sure it is on your `PATH`.

3. **Install Python dependencies**
   ```bash
   pip install pillow bcrypt ujson
   ```

---

## 💡 Usage

```python
from stealthledger import StealthLedger

# Create (or load) a ledger. Supported image formats: jpg, jpeg, bmp
ledger = StealthLedger("my_ledger", "jpg")

# Hide data inside an image and store it on the chain
secret = {"name": "alice", "password": "s3cret"}
ledger.add_node(
    data=secret,
    image="user_1.jpg",       # cover image
    identifier="id@123",      # unique ID for this node
    passcode="passcode@1",    # used for steghide + bcrypt check
)

# Retrieve the hidden data later
result = ledger.retrive_from_node("id@123", "passcode@1")
print(result)   # {'name': 'alice', 'password': 's3cret'}
```

You can also run the bundled demo (requires `user_1.jpg` and `user_2.jpg` in the project root):

```bash
python stealthledger.py
```

### Working with the blockchain directly

```python
from blockchain import create_blockchain

chain = create_blockchain("MySecureBlockchain")
chain.display_chain()

if chain.is_chain_valid():
    print("Blockchain is valid!")
```

---

## 🧱 Block Structure

| Field | Description |
|---|---|
| `index` | Position of the block in the chain |
| `data` | The stego-image bytes (genesis block holds `Genesis_Block`) |
| `previous_hash` | Hash of the previous block (`"0"` for genesis) |
| `timestamp` | Creation time |
| `hash` | SHA-256 of the block's contents |

Database table (one per ledger name): `block_id`, `block` (pickled), `identifier` (unique), `passcode` (bcrypt hash).

---

## ⚠️ Limitations & Security Notes

This is a learning prototype. Known limitations to be aware of:

- **Pickle** is used to serialize blocks and hidden data. Never load a database or image from an untrusted source, as unpickling can execute arbitrary code.
- **Local, single-node chain** – there is no network, consensus, or distribution; "blockchain" here means a hash-linked, tamper-evident log.
- **SQL table names** are built from the ledger name via string formatting; use only trusted ledger names.
- **steghide** supports only JPG/JPEG/BMP (and WAV/AU) carriers; PNG is not supported.
- Steganography provides obscurity plus passphrase-based encryption through steghide, but has **not been security audited**.
- Secrets passed on the `steghide` command line (`-p`) may be visible to other local processes.

---

## 🛣️ Roadmap Ideas

- Replace `pickle` with a safe serialization format (JSON / msgpack)
- Parameterize/sanitize table names
- Add a CLI and/or web interface
- Support more image formats via a different stego algorithm (e.g., LSB for PNG)
- Add unit tests and CI
- Multi-node / networked ledger

---

## 🤝 Contributing

Issues and pull requests are welcome. Fork the repo, create a feature branch, and open a PR.

---

## 📄 License

No license has been specified yet. Consider adding one (e.g., MIT) to clarify how others may use this project.

---

## 👤 Author

**Vedant Barhate** – [@VedantBarhate](https://github.com/VedantBarhate)
