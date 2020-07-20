Our tools `foundry account` and `foundry-keystore-cli` do not expose public key and private key. There are two reasons. A normal user does not need a public key and a private key. (We assumed that a developer can write a script easily that prints private key and public key). Printing private key has a security problem. A suer must keep their private key as an encrypted form.

Since we are developers, we need a script that prints private key and public key.

## Generating private key

```rust
const { generatePrivateKey } = require("foundry-primitives");
console.log(generatePrivateKey());
```

## Print public key from private key

```rust
const { getPublicFromPrivate } = require("foundry-primitives");
console.log(
  getPublicFromPrivate(
    "PRIVATE_KEY"
  )
);
```

## You can run the code above in the [repl.it](http://repl.it) service

[https://repl.it/@majecty/privatepublicaccountfoundry](https://repl.it/@majecty/privatepublicaccountfoundry)