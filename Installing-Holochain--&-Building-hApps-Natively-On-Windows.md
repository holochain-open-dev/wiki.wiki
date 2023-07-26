# Holochain Natively On Windows

## Installing Holochain Natively On Windows.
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


**NOTE:** If you have issues installing using path above then try installing directly from crates.io such as:

`cargo install --version 0.1.5 holochain` <BR>
`cargo install --version 0.1.5 holochain_cli`

If you get errors about OpenSSL being missing then you will need to install OpenSSL using the following:
https://thesecmaster.com/procedure-to-install-openssl-on-the-windows-platform/

You may need to install a different version of lair keystone: <BR>
`cargo install --version 0.2.3 --force lair_keystore`

-----------------------------------------------------

## Building Your hApp On Windows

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

**NOTE:** You may need to call hc sandbox clean first if you have a previous hApp you have run with hc sandbox before.

**NOTE:** You may get a message saying that lair_keystore is not found. In which case you need to install lair_keystore :

cargo install lair_keystore

While installing lair_keystore, you might get an error saying "This perl implementation doesn't produce Unix like paths (with forward slash directory separators). Please use an implementation that matches your building platform", in which case you have to install strawberry perl : https://strawberryperl.com/ , and make sure the strawberry perl path definition in the PATH are the first to appear, before any other perl path.

**NOTE:** Installing strawberryperl may also resolve other errors you get.

-----------------------------------------------------

## hApp BUILD Script

You can now run this handy BUILD batch/ script I created for my OASIS hApp here: \
https://github.com/NextGenSoftwareUK/OASIS-Holochain-hApp/blob/main/BUILD.bat

It can also be found here: \
https://github.com/holochain-open-dev/wiki/wiki/Windows-hApp-Build-Script

You will need to edit the top line to point to the location you wish your workdir to be (where your DNA and hApp will be compiled to).

You then simply call BUILD from your hApp root directory where it will automate the build process above. The first time you build your hApp you will need to manually edit the happ.yaml file found in the hApp folder in the workdir to point to the correct path for the DNA. Later versions of this script will automate this process also. But after the first initial build and this step has been done the process is fully automated from this point on... hAppy days! :)

## hApp RUN Script

There is also a RUN script, which can be found here: \
https://github.com/NextGenSoftwareUK/OASIS-Holochain-hApp/blob/main/RUN.bat

It can also be found here: \
https://github.com/holochain-open-dev/wiki/wiki/Windows-hApp-Run-Script

You simply run this to run your hApp.

-----------------------------------------------------

## Handy Commands

### Get List Of Active Cells

To get list of active cells (dna hash and agentHash):<br>
hc sandbox call --running [INSERT_YOUR_ADMIN_WS_PORT_HERE] list-cells<br>
hc sandbox call list-cells<br>

### To Run Your hApp

hc sandbox run<br>

To run the first cell:
hc sandbox run 0 

Then do hc sandbox call 0 list-cells in a separate terminal to check the cellids for the first sandbox (index 0).

### Logging/Tracing

To enable additional trace/debug info run this in command line:<br>
SET RUST_LOG=trace

To diable again run this:<br>
SET RUST_LOG=off

-----------------------------------------------------

## HoloNET

If you are looking for a .NET/Unity Holochain Client then check out HoloNET here: \
https://github.com/holochain-open-dev/holochain-client-csharp

## .NET HDK

We will soon also be releasing the Low Code Generator .NET HDK, you can track the progress here:
https://github.com/NextGenSoftwareUK/Holochain-.NET-HDK \
https://github.com/NextGenSoftwareUK/Our-World-OASIS-API-HoloNET-HoloUnity-And-.NET-HDK