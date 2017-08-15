# The Faucet: Introduction

In cryptocurrencies, faucet websites are extremely common. In this tutorial I will teach you how to develop a fully working IOTA faucet! This faucet is relatively advanced but the concepts you will learn can (and should) be reapplied in your future projects.

## Disclaimers

* This tutorial **won't be easy**, but I'll be there every step of the way to help you!!
* You will write the backend in **java** and use [mongodb](https://www.mongodb.com/) as the datastore
* If you're only interested in the IOTA related parts, you can skip the database and frontend parts of this tutorial
* You do not need any IOTA experience/knowledge, though it will definitely help

## What will you learn
* Writing a failure-proof payout system
* How [PoW](https://github.com/toonsevrin/IOTAFaucet/wiki/Proof-Of-Work) works and how to do it browser side 
* What a bundle is and how to make sure it always confirms
* How tip selection works
* How addresses work and how to implement more efficient address/input management

## Introduction

You will be writing a functional website that gives small IOTA donations to it's visitors. These transactions will be made through the IOTA [tangle](#). As you may know creating a transaction on the tangle requires some [PoW](https://github.com/toonsevrin/IOTAFaucet/wiki/Proof-Of-Work), this work will be done by the clients that request the donations. We will start with implementing this client-side PoW.

After the client-side PoW is implemented we will consider different ways of creating a [transaction](https://github.com/toonsevrin/IOTAFaucet/wiki/Transactions)'s [bundle](#).

Now that we have a general idea of how to approach the tangle sides of things, it's time to decide how to implement the actual faucet mechanics. We decide to collect transactions in a buffer which will be processed as a bundle as soon as the previous bundle [confirms](#).

And finally we link everything with our webserver [sparkjava](http://sparkjava.com/), and we're finished!