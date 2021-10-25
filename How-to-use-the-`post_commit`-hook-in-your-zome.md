Within a zome function call, all source chain writes either succeed or fail at once. Validation or database errors on one element can cause the entire batch of elements to be rolled back. Sometimes you want to perform a follow-up action after committing data -- but only if you are sure it's been committed.

The `post_commit` hook calls a `post_commit` callback in your zome after any of its functions have _successfully_ committed their data to the agent's source chain. This lets you perform those follow-up actions, knowing that the data truly does exist. This is useful for things like:

* Sending a signal to channel participants once you've posted a message to a channel.
* Continuing some agent-to-agent interaction via `call_remote` that can only complete after a confirmed source chain write.
* [Scheduling](https://github.com/holochain-open-dev/wiki/wiki/How-to-use-the-scheduler-in-your-zome) or dispatching a follow-up task that commits new data once a prior task has finished.

Your `post_commit` callback receives a `Vec<SignedHeaderHashed>`, containing the batch of headers that were committed together as a result of a single zome function call. There might be all sorts of app entries, links, and system elements being committed to an agent's source chain from different functions within one zome. So your `post_commit` callback will probably be written as a 'dispatcher' function that knows how to interpret the batch of headers it receives and do the right thing, either within its own structure or by passing work off to another function.

## What can I do in a `post_commit` callback?

Everything you can normally do in a zome function, except:

* You can't return an error. It's an 'infallible' function, which means that instead of returning a `Result::Error` when something goes wrong, it must find some way of handling the error silently. That's because there's nothing listening to your callback's return value --- the zome function's caller has already received its return value and the conductor is now running your callback non-interactively. In fact, your callback returns nothing at all --- or rather, Rust's [`()` or 'unit' type](https://doc.rust-lang.org/std/primitive.unit.html).
* You can't write any new data to the source chain. If you were able to, the callback would be called again immediately after it finished, creating the danger of infinite loops. You could theoretically spawn a new zome function call or [schedule an ephemerally scheduled function](https://github.com/holochain-open-dev/wiki/wiki/How-to-use-the-scheduler-in-your-zome#ephemeral-scheduling), although that poses the same risks. This is intentionally made a read-only function to remind you to exercise caution.
* You can't send a local signal to listening clients. (This isn't set in stone and is likely to change in the future.)