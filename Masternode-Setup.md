## Step 1: Install CTSC Wallet
You can get the latest version here: [https://github.com/ctscoin/ctsc-core/releases](https://github.com/ctscoin/ctsc-core/releases)

## Step 2: Send 25k Collateral
Create a new address for your MN (i.e. mn1) and send the required collateral of 25,000 CTSC.

## Step 3: Install MN to VPS
Log in to your VPS, using either PuTTY for Windows or SSH for Mac/Linux.

Once logged in, run the following commands:

`wget https://raw.githubusercontent.com/ctscoin/ctsc-core/master/contrib/masternodes/installer.sh -O ctsc-installer.sh`

`chmod +x ctsc-installer.sh`

`./ctsc-installer.sh`

The installer will prompt you for your privkey. It's easiest to just hit Enter and let the installer generate the privkey for you. Once the install is finished you will see your MN information that can be copied to your masternode.conf. You will need the IP, Port, and the generated PrivKey.

## Step 4: Setup masternode.conf
In your local wallet, select Tools > Open Masternode Configuration File.

Copy and paste the example line without the "#" and then paste in the information provided by the installer.

Open the Tools > Debug console and run: `getmasternodeoutputs`

Now replace the `collateral_output_txid` and `collateral_output_index` with the values from the console.

Your final info should look like this, just in a single line:

> mn1 64.87.122.41:51527 93HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg 2bcd3c84c84f87eaa86e4e56834c92927a07f9e18718810b92e0d0324456a67c 0
