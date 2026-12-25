---
sidebar_position: 5
title: Why are some of my coins missing from SpaceScan Wallets?
sidebar_label: Missing coins in Wallets
description: A master public key finds most of your Chia addresses, but not all of them. Here is why some coins can be missing from SpaceScan Wallets and your tax report, and how to add them in two minutes.
keywords: [chia wallet missing transactions, chia master public key, hardened address, chia farming rewards address, plot nft payout address, spacescan wallets]
---

# Why are some of my coins missing?

You added your wallet to [SpaceScan Wallets](https://wallets.spacescan.io) with your master public key, the sync finished, and the balance or history looks too small. Your coins are not lost. They sit in addresses a public key cannot find, and you can add those addresses yourself in a couple of minutes.

:::tip Short version
A public key finds the addresses your Chia wallet creates for receiving. It cannot find **hardened** addresses, or the address your **farming rewards** are paid to when that address lives in another wallet. Paste those addresses into SpaceScan Wallets and they sync like everything else.
:::

## How SpaceScan Wallets finds your addresses

Your master public key is view-only. We use it to work out your wallet's receiving addresses one by one, check each of them on the Chia blockchain, and keep going until we find a long run of unused ones. Everything we find is synced and kept up to date.

This only works for addresses that can be calculated from the public key. Chia wallets can create two kinds:

| Kind | Can a public key find it? |
|---|---|
| **Unhardened** addresses, the ones most wallets give you when you click "Receive" | Yes, we find these automatically |
| **Hardened** addresses, used by some older wallets and setups | No. They need the private key, which we never ask for |

## What a public key cannot find

1. **Hardened addresses.** If your wallet ever handed out hardened addresses, coins sent to them are invisible to the public key.
2. **Farming rewards paid to another wallet.** Your farmer reward address, or your pool's payout address, can point to any wallet: an older wallet, a different key, or an exchange. If it is not one of the addresses this key creates, we cannot find it.
3. **Unclaimed plot NFT rewards.** When you farm with a plot NFT, rewards collect at the plot NFT's pool contract address until they are claimed or paid out. That address belongs to the plot NFT, not to your wallet key.

## How to tell if you are affected

SpaceScan Wallets tells you. When a key wallet finishes syncing but finds little or no activity, its wallet card shows a notice: **"We scanned the addresses from this key and found no activity"** (or "found activity in only 2 addresses"). The same warning appears on the Reports page before you generate or pay for a tax report.

You can also compare: if your Chia app shows a balance that SpaceScan Wallets does not, some of your coins are in addresses we have not been given.

## How to add the missing addresses

### Step 1: find the addresses

**Your farming reward addresses**

- In the Chia app, open **Farm** and choose **Manage Farming Rewards**. Note the farmer reward address (and the pool reward address if you farm older plots).
- If you farm in a pool with a plot NFT, run this in a terminal and copy the address next to **Payout instructions**:

  ```bash
  chia plotnft show
  ```

**Any other address that holds coins**

- Look up an address on [spacescan.io](https://www.spacescan.io) to confirm it has the coins you expect.
- Advanced: on the machine that holds your keys, the Chia command line can list hardened addresses with `chia keys derive wallet-address --non-observer-derivation`.

### Step 2: add them to SpaceScan Wallets

1. Open [wallets.spacescan.io](https://wallets.spacescan.io/wallets).
2. On the wallet that shows the notice, click **Add missing addresses**. Or click **Add wallet** and choose **Address list**.
3. Paste the addresses, one per line, and click **Add & sync**.

They show up as a second wallet next to your key wallet, and the history usually appears within a few minutes. Your portfolio totals and tax reports include every wallet by default.

### Step 3 (optional): label your farming income

If you farm with a plot NFT, open your key wallet's **Settings & rules** and paste the **Pool contract address** from `chia plotnft show`. Payments from your plot NFT are then labelled as farming income automatically. This field only labels income; it does not add the address to your wallet.

## Does this affect my tax report?

Yes. A tax report can only include the coins we can see. Before you generate a report, make sure every wallet that received farming rewards or held coins during the tax year has been added. The Reports page warns you if one of your key wallets found little or no activity.

## Stay safe

SpaceScan Wallets only ever needs a **public key** or **addresses**. Never paste your 24-word seed phrase or a private key into any website, including ours.

Still stuck? Ask in our [Discord](https://discord.com/invite/Bb4sj3Bg9P) and include one address that should have activity, never your keys.
