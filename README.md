# Stable Protocol API

## DEPRECATED

use stable protocol api v3 instead of this

API list operations of the users dapp. This is a requirement for [stable-protocol-interface](https://github.com/money-on-chain/stable-protocol-interface), this service list operations of the users.

### Usage

Requirements:

* Python 3.11+ (the Docker image uses 3.12)
* Mongo DB installed also DB, User & pass created
* [Stable-protocol-indexer](https://github.com/money-on-chain/stable-protocol-indexer)Protocol Indexer installed & Running in the same Mongo DB

```
# Install the requirements:
pip install -r requirements.txt

# Configure the location of your MongoDB database:
cp .example.env .env

# Edit .env file and change settings point Mongo DB uris 

# Start the service
uvicorn api.app:app --reload
```

### Interactive API docs

Go to http://localhost:8000/


### Deployed environments


| Environment   | Project | URL                                                    | 
|---------------|---------|--------------------------------------------------------|
| Testnet       | MOC     | https://api-operations-testnet.moneyonchain.com/       |
| Mainnet       | MOC     | https://api-operations.moneyonchain.com/               |

### Docker (Recommended)

Build, change path to correct environment

```
docker build -t stable_protocol_api -f Dockerfile.api .
```

Run

```
docker run -d \
--name stable_protocol_api_roc_mainnet \
--env APP_MONGO_URI=mongodb://localhost:27017 \
--env APP_MONGO_DB=roc_mainnet \
--env BACKEND_CORS_ORIGINS='["*"]' \
--env ALLOWED_HOSTS='["api-operations.moneyonchain.com"]' \
--env VENDOR_ADDRESS=0xC61820bFB8F87391d62Cd3976dDc1d35e0cf7128 \
--env COMMISSION_SPLITTER_V2=0xce4548BC0b865197D94E15a5440299398aB9d32E
stable_protocol_api
```

`APP_MONGO_TIMEOUT_MS` (default `20000`) caps every database operation; a query that runs longer returns 503. Keep it below nginx's `proxy_read_timeout` (60s).

`BACKEND_CORS_ORIGINS` and `ALLOWED_HOSTS` must be JSON arrays of strings, and they protect two different things:

- `BACKEND_CORS_ORIGINS` controls which browser origins may read this API's responses. This API is public, read-only, and never sets cookies or reads `Authorization` headers (CORS credentials are always disabled), so `["*"]` is an acceptable value — needed because the dapp frontend is deployed to IPFS and can be viewed through any gateway (`ipfs.io`, `dweb.link`, a self-hosted gateway, etc.), so its origin can't be pinned to a fixed list.
- `ALLOWED_HOSTS` is unrelated to the frontend's origin — it's the `Host` header this backend itself will accept. It must always be the API's own real hostname(s) for that environment (e.g. `api-operations.moneyonchain.com`), **never `["*"]`**, regardless of how open `BACKEND_CORS_ORIGINS` is.

The `/api/v1/omoc/voting/` endpoints serve the OMoC proposal history from the indexed VotingMachine events, matched by changer address to the MIP documents of the proposal registry ([money-on-chain/proposals-changers](https://github.com/money-on-chain/proposals-changers), `docs/proposals/proposals.json`). The registry and its documents are cached in memory for 5 minutes, and the last good copy is kept if a refresh fails.

- `GOVERNANCE_REGISTRY_URL` — url of `proposals.json`; documents and images are resolved relative to it. Defaults to the `main` branch on raw.githubusercontent.com. Set it empty to disable the registry (proposals are then served with `listed: null`).
- `GOVERNANCE_NETWORK` — network the API serves, as named in the registry: `rskMainnet` or `rskTestnet`. The `mips` endpoints only return MIPs with a changer on that network (and only that network's changers); empty returns every MIP. Set in `environments/`. Draft MIPs are never listed.


