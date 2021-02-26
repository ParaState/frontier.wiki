## Run ts-tests

```
git clone git@github.com:ParaState/frontier.git -b erc20-test
cd frontier
cargo build
cd ts-tests
npm install
npm run test
```

## Run web3 tests

```
git clone git@github.com:ParaState/frontier.git -b erc20-test
cd frontier
cargo build --release
./target/release/frontier-template-node \
  --dev \
  --validator \
  --execution=Native \
  --tmp
```

```
cd frontier/web3
./run.sh
```
