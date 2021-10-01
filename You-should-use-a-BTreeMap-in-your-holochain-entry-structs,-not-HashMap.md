There is a certain class of bug that will be encountered by Holochain developers, that will come down to the fact that a regular JSON object may serialize or deserialize in inconsistent ordering into Rust, which creates inconsistencies in the hash of that entry (e.g. calling `hash_entry` or anything that calls that or the equivalent). 

The solution to this is to not use the `HashMap` type within Entries in Rust, but instead, use `BTreeMap` which will function the same way for you, however, it will behave deterministically (the same every time) and so you will have no issues with inconsistent hashing.

For an example of the change you should make to your code, look at this commit to the "where" code, that fixes this bug. 

https://github.com/lightningrodlabs/where/commit/a33a3945766605a243db3626eceed9f739dd1be6