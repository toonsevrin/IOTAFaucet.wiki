# Private Keys and Addresses

Private keys are derived from a seed and a key index. From that private key you then generate an address. The key index starting at 0, can be incremented to get a new private key, and thus a new address.

## Key Index

The key index starts at 0, when you need a new address you generate a new private key with the seed and the next index (in this case 1). To make sure it's a new address you can check if it has any transactions.

## Inputs
**RULE #1: DO NOT REUSE INPUTS!**

An input is an address you deduct funds from in a transfer.

To deduct funds from an address, the [transaction](#) has to be signed. Because IOTA uses [winternitz one-time signatures](https://en.wikipedia.org/wiki/Lamport_signature), **every time you sign a transaction of an address, the security of the address halves**. After a couple of signatures it's very easy for someone to steal your private key. This is why it's important to send the remaining funds of a transfer to a new address (this is automatically done by the library).

## Examples
### Getting seed balance

To get a seeds balance the libraries will go over your key indices until one has an address without any transactions. All the previous address balances will be added up and this is the _seed balance_ you see in the wallet. As you can see this doesn't scale very well if you make a lot of addresses.

[Click here for more information on generating addresses](https://learn.iota.org/tutorial/generating-addresses-learn-the-basics)