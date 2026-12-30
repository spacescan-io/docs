---
slug: pro-monthly-chia-streams
title: "Pay for SpaceScan Pro with a Chia stream"
description: SpaceScan Pro monthly can now be paid from your Chia wallet in XCH, SBX, DBX or wUSDC.b, using the streaming puzzle from CHIP-0041. How it works, why we chose it, and thank you to the people who built it.
tags: [Chia, spacescan, xch, cat, pro, streaming]
authors: [natsabari]
---

You can now pay for SpaceScan Pro monthly straight from your Chia wallet, in XCH, SBX, DBX or wUSDC.b.

You lock three months in a Chia stream. Stop any time, and the unused part goes back to your wallet.

<!-- truncate -->

## The problem with subscriptions on a blockchain

A card subscription works because you let a company take money from your card every month. A blockchain has nothing like that, and that is a good thing. Nobody can reach into your Chia wallet and take a payment.

It does make a monthly plan hard to offer. Until now, Pro monthly was card only. If you wanted to pay in XCH, you had to buy a full year.

We could have asked you to send a payment by hand every month, and remind you when you forget. We did not want to build that, and you would not have enjoyed using it.

Then we looked at streams.

## What a Chia stream is

A stream is a coin that pays out over time. You put an amount in, with a start date and an end date. As time passes, more of it becomes available to the receiver. The rest stays locked in the coin.

Two rules make it a good fit for a subscription:

- **The receiver can only collect the time that has passed.** We cannot take month three in month one.
- **The sender can stop it.** When you stop, the coin pays us for the time used and returns the rest to you, in one transaction.

Those rules are not our policy. They are in the puzzle that locks the coin, and the blockchain enforces them. The design is an open standard, [CHIP-0041](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0041.md).

## How it works on SpaceScan

![The SpaceScan payment window for Pro monthly, with XCH, SBX, DBX and wUSDC.b to choose from](./pay-with-chia-stream.png)

*Example amounts. The real ones follow the current price of each token.*

1. Sign in and open [spacescan.io/pro](https://spacescan.io/pro).
2. Under Pro monthly, choose **Pay with XCH or tokens** and pick your token.
3. Connect the [Sage](https://sagewallet.net) wallet and approve the payment.
4. Pro turns on when the payment confirms, usually within a few minutes.

The price is the same as by card: $4.99 a month, so $14.97 for three months. The amount in your token is set when you start, and it does not change after that.

You can see how much of your stream is used on [your plans page](https://spacescan.io/plans), and stop it there.

## What happens in the background

When you start, our server prepares a stream address from four things: where we get paid, where your refund goes, the start time and the end time. Your browser then works out the same address by itself and checks that the refund goes to your own wallet. If anything does not match, nothing is sent.

From there we follow your stream coin on the blockchain. Each time we collect, the old coin is spent and a new, smaller one takes its place, with the same rules and the same end date.

Your keys never leave your wallet. Sage signs the payment, and Sage signs the stop.

## Good to know before you start

- **Pro ends when you stop.** You get the unused part back, so access ends at the same time.
- **It does not renew by itself.** A stream ends after three months (90 days). You can add the next three months in the last 14 days.
- **You need Sage for now**, and one free coin of at least 0.001 XCH for network fees, even when you pay with a token.
- **Pro monthly does not include tax reports.** Those come with Pro annual, or as a one-time purchase.

Paying by card still works as before, and Pro annual can still be paid in XCH.

## Thank you

We did not invent any of this. We built on work that other people designed, wrote down and gave away.

Thank you to [yakuhito](https://x.com/yakuhito) and [Michael Taylor](https://github.com/MichaelTaylor3D), the authors of CHIP-0041, for the streaming puzzle, and for publishing it with working code and tests that anyone can use. Thank you to [Dan Perry](https://github.com/danieljperry), who edited the CHIP.

Thank you also to [Rigidity](https://x.com/Rigidity16) for Sage and the Chia wallet SDK. The SDK already supports streams, which saved us a lot of work.

This is what open standards are for. Someone solves a hard problem once, and a small team like ours can offer something that would have been out of reach.

## Try it

Open [spacescan.io/pro](https://spacescan.io/pro) and choose **Pay with XCH or tokens**.

Is there a token you would like to pay with? Tell us on [Discord](https://discord.com/invite/Bb4sj3Bg9P) or write to [hello@spacescan.io](mailto:hello@spacescan.io). And if you are building on Chia and want to charge by the month, take a look at CHIP-0041. We are happy to share what we learned.
