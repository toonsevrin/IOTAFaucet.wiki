# Seeds

To create an account with private keys and addresses you need a seed. A seed consists of 81-[trytes](https://github.com/toonsevrin/IOTAFaucet/wiki/Trinary) _(243 trits)_ and is your unique access key to your account and thus your funds. As the seed is like a password, it should be stored securely.

_Your seed should be randomly generated to protect against a [brute-force attack](https://en.wikipedia.org/wiki/Brute-force_attack)._


## Security level
In IOTA, we provide you with 3 security levels to choose from. A security level determines the number of rounds for hashing of the seed, which means that a single seed can have 3 different 'accounts'. The higher your security level, the more difficult it is to brute force the seed (more time has to be spent to check addresses)

|Security Level |	Security|
|---------------|---------------|
| 1	|    81-trits (low)     |
| 2	|    162-trits (medium) |
| 3	|    243-trits (high)   |

243-trits security is advised. The client libraries make it possible to easily switch and choose from a security level.


[Click here for more information on generating addresses](https://learn.iota.org/tutorial/generating-addresses-learn-the-basics)