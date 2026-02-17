# sqlmesh-test

```sh
git clone https://github.com/p-j-smith/sqlmesh-test.git
cd sqlmesh-test
cp .env.sample .env
docker compose up --build -d
uv venv ----python=3.13
source .venv/bin/activate
uv sync
sqlmesh plan
```
