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
cd frontier/ts-tests
npm install
npm run build
npm run erc20
```