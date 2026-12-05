# namecoin-register

FastAPI application that wraps the Namecoin command-line client. The HTTP layer exposes name registration and wallet queries, while separate prototype modules handle X.509 certificate generation with OpenSSL, IPFS pinning and a SQLite-backed Merkle tree.

## What it does

`main.py` defines a FastAPI app with four endpoints:

- `POST /name_new/` with a `name` query parameter - runs `namecoin.cli name_new <name>`.
- `POST /get_balance/` - runs `namecoin.cli getbalance`.
- `POST /generate_address/` - runs `namecoin.cli getnewaddress`.
- `POST /get_blockheight/` - runs `namecoin.cli getblockcount`.

All Namecoin calls go through `src/namecoin_command.py`, which invokes `namecoin.cli` with `subprocess.check_output` and raises an HTTP 400 error on failure. A comment in `main.py` notes that no endpoints for sending funds are exposed, only address generation for receiving.

Additional modules:

- `src/register/register.py` defines an OpenSSL command table for generating a CA key and certificate, generating and signing named certificates, and validating a certificate. It also contains `name_firstupdate` and `register_new_domain` helpers that wait for confirmations and submit a Namecoin update.
- `src/BlockTime/blockheight.py` reads the block count and provides `wait_for_blocks`, which polls every 60 seconds.
- `src/bulk_register/ipfs_pinner.py` posts files to a local IPFS API at `127.0.0.1:5001`, pins the returned hash, and counts peers for a hash.
- `src/bulk_register/sqlite_merkle_root.py` creates SQLite tables `addresses_keys` and `db_roots`, hashes addresses and keys with SHA-256, and builds Merkle roots using a `CustomMerkleTree` subclass of `pymerkle.BaseMerkleTree`.
- `src/lookup/lookup.py` is empty; `src/PostToChain/TuppleWrapper.py` contains one tuple-wrapping helper.

## Layout

- `main.py` - FastAPI application and endpoints.
- `src/namecoin_command.py` - subprocess wrapper around `namecoin.cli`.
- `src/register/`, `src/BlockTime/`, `src/bulk_register/`, `src/lookup/`, `src/PostToChain/` - supporting modules described above.
- `Dockerfile` - placeholder Ubuntu image whose entrypoint is `top -b`.
- `test_main.http` - JetBrains HTTP client requests.
- `.idea/` - JetBrains project metadata for Python 3.10.

## Requirements

- Python 3.10, based on the JetBrains module configuration.
- A Namecoin node with `namecoin.cli` available on `PATH`.
- A running IPFS daemon for the pinning module.
- Packages imported by the source: `fastapi`, `uvicorn`, `frozendict`, `pymerkle`, `aiosqlite` and `requests`. The repository has no `requirements.txt`, `Pipfile`, `pyproject.toml` or other dependency manifest, so versions are not pinned.

## Build / Run

No build or run procedure is documented, and the Dockerfile does not set up Python. The `__main__` block calls `uvicorn.run(app, host="0.0.0 0", port=8000)`; the host string is malformed, so running `python main.py` as committed will not bind to the intended address. The application would need to be started through Uvicorn directly after the dependencies are installed.

## Usage

The JSON response for each endpoint is a small object, for example `{"response": "..."}` for the Namecoin command output, `{"balance": "..."}`, `{"address": "..."}` or `{"blockheight": "..."}`. HTTP requests are made with POST, including the read-only queries.

## Tests

`test_main.http` contains two `GET` requests for `/` and `/hello/User`, neither of which is defined in `main.py`. There are no automated tests.

## Status / Notes

This is work in progress. The registration, IPFS and Merkle modules are not wired into the HTTP app. Some code paths contain errors, such as a set literal where a command tuple is expected in `register.py` and undefined names in `register_new_domain`. The last commit is 2023-09-07. No license file is present.
