# hardhat-test

This is a version of the `Hardhat Quick Guide: Modifying State Variables` exercise from Alchemy University Ethereum Bootcamp.
This was the second example with Hardhat from the series, and it also looks like it had gotten a bit stale. Instead of trying
to use the old versions I updated it a bit to work with the current releases. These are the versions I ended up using:

```
$ npm list
hardhat-test@1.0.0 /home/miker/repos/hardhat-test
├── @nomicfoundation/hardhat-ethers@4.0.2
├── @nomicfoundation/hardhat-ignition@3.0.3
├── @nomicfoundation/hardhat-toolbox-mocha-ethers@3.0.0
├── @types/chai-as-promised@8.0.2
├── @types/chai@4.3.20
├── @types/mocha@10.0.10
├── @types/node@22.18.10
├── chai@5.3.3
├── ethers@6.15.0
├── forge-std@1.9.4 (git+ssh://git@github.com/foundry-rs/forge-std.git#1eea5bae12ae557d589f9f0f0edae2faa47cb262)
├── hardhat@3.0.7
├── mocha@11.7.4
└── typescript@5.8.3
```

I tried to stick as close as I could to the original version. Here's a rundown of how I made this, which you should be able
to put side by side with the exercise to see where things are different.

* mkdir hardhat-test
* cd hardhat-test
* npm init -y
* npm install --save-dev hardhat # I didn't install any of the other modules manually
* npx hardhat --init # Need the --init arg, created a Hardhat V3 project, typescript, mocha/ethers
* I didn't reset the hardhat.config.js, just left it as it was
* remove the existing contents of the contracts directory and put in the ModifyVariable.sol with no changes
* remove the existing contents of the test directory and put in the sample-test.ts, comments are inline regarding changes
* npx hardhat test

There are a few changes to the test file itself in addition to just changing the exports. This time we do get the ethers
object out of the Hardhat runtime instead of just setting up an ethers provider of our own, so we can use the in memory 
development runtime instead of connecting to a real chain.
