Installing Holochain Natively On Windows.
-------------------------------------------

1. https://rustup.rs/# (or if already installed run "rustup update" to update to latest version.)

2. git clone https://github.com/holochain/holochain

3. cd holochain

4. setx FIX_SQL_FMT 1

5. rustup toolchain install 1.54

6. cargo install --path crates/holochain

7. cargo install --path crates/hc

8. set CARGO_TARGET_DIR=target

9. rustup target install wasm32-unknown-unknown

-----------------------------------------------------

Then follow this to create your hAPP:
https://github.com/holochain/happ-build-tutorial

*Step 10 below is different for Windows than in the guide above. Steps 11 onwards are the same...

10 .Then to compile your Zomes into WASM run this from the root of your project dir (containing your zomes in a sub-folder called zomes).

cargo build --release --target wasm32-unknown-unknown

11. hc dna init workdir/dna   - Where workdir/dna is the path to the folder you wish to store your dna in. ONLY NEED TO RUN ONCE.
12. hc dna pack workdir/dna   - Pack your WASM into (a) new dna file(s).
13. hc app init workdir/happ  - Where workdir/happ is the path to the folder you wish to store your app in. ONLY NEED TO RUN ONCE.
14. hc app pack workdir/happ  - Pack your dna(s) into a new hApp file.
15. hc sandbox generate workdir/happ --run=8888  - Run your hApp! :) (But subsequent calls you can instead use hc sandbox run 0)

NOTE: You may need to call hc sandbox clean first if you have a previous hApp you have run with hc sandbox before.

-----------------------------------------------------

To get list of active cells (dna hash and agentHash):<br>
hc sandbox call --running [INSERT_YOUR_ADMIN_WS_PORT_HERE] list-cells<br>
hc sandbox call list-cells<br>
hc sandbox run<br>
hc sandbox run 0 - to run the first cell and then do hc sandbox call 0 list-cells in a seperate terminal to check the cellids for the first sandbox (index 0) specifically

-----------------------------------------------------

To enable additional trace/debug info run this in command line:<br>
SET RUST_LOG=trace

To diable again run this:<br>
SET RUST_LOG=off