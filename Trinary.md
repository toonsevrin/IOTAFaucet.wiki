# Trinary

IOTA is not [Binary](https://en.wikipedia.org/wiki/Binary_number), but [trinary](https://en.wikipedia.org/wiki/Ternary_numeral_system)-based. This means it does not use bits, but instead it uses trits.

## Trits
A trit is like a bit. But instead of being either _0_ or _1_, a trit is either _-1_, _0_ and _1_.

## Trytes
In IOTA a tryte is defined as three trits, this means there are 27 possibilities. Thus in IOTA a tryte is represented by the latin alphabet and 9. The addresses, seeds, hashes... are usually represented as trytes, this means that a 81 tryte seed actually consists of 243 trits.

**Here are some examples:**
* Valid Trytes: `VBVEUQYE99LFWHDZRFKTGFHYGDFEAMAEBGUBTTJRFKHCFBRTXFAJQ9XIUEZQCJOQTZNOOHKUQIKOY9999`
* Invalid Trytes: `Vaafd8432EUQYE99LFWHDZRFKTGFHYGDFEAMAEBGUBTTJRFKHCFBRTXFAJQ9XIUEZQCJOQTZNOOHKUQIKOY9999`