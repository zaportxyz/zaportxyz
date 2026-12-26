<a href="https://zaport.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-night.gif"><img src="assets/hero-day.gif" width="100%" alt="A cargo ship at the Zaport harbour. Its coloured containers turn black and sealed."></picture></a>

<p align="center">
<a href="https://zaport.xyz"><b>Website</b></a> &nbsp;&nbsp; <a href="https://zaport.xyz/app"><b>Open the app</b></a> &nbsp;&nbsp; <a href="https://x.com/zaportxyz"><b>X</b></a> &nbsp;&nbsp; <a href="https://t.me/zaport_news"><b>News</b></a> &nbsp;&nbsp; <a href="https://t.me/zaport_chat"><b>Chat</b></a>
</p>

### Your portfolio is nobody else's business

Put stocks onchain and anyone can read what you own, how much, and when you sell. Zaport seals it. You pick a mix of tokenized stocks once. The vault invests and rebalances for the whole group on encrypted numbers, on BNB Chain with the [Zama Protocol](https://docs.zama.org).

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/seal-dark.png"><img src="assets/seal-light.png" width="100%" alt="You see your mix of Nvidia, Tesla, Nasdaq 100 and Circle. The chain sees sealed boxes and a group total of 2,235 dollars."></picture>

<sub>The mix is an example. The group total is from run 2 on BNB Chain testnet, with sample stocks and test dollars.</sub>

### What you can load on board

<table>
<tr>
<td width="33%"><img src="assets/f-mix.gif" width="100%" alt=""><br><b>One mix</b><br>Choose your shares once. Every run brings you back to them.</td>
<td width="33%"><img src="assets/f-dca.gif" width="100%" alt=""><br><b>Steady investing</b><br>The same sealed amount goes in at every run.</td>
<td width="33%"><img src="assets/f-floor.gif" width="100%" alt=""><br><b>A sealed floor</b><br>Fall to your floor and you move to dollars. Nobody sees where.</td>
</tr>
<tr>
<td><img src="assets/f-trade.gif" width="100%" alt=""><br><b>One trade for everyone</b><br>Buyers and sellers in the group cancel out. Only the difference is traded.</td>
<td><img src="assets/f-proof.gif" width="100%" alt=""><br><b>Yes or no</b><br>Prove you hold enough. The other side learns the answer and nothing more.</td>
<td><img src="assets/f-heir.gif" width="100%" alt=""><br><b>An heir</b><br>After a long silence, the person you named can take over.</td>
</tr>
</table>

<br>

<img src="assets/ph.png" width="100%" alt="Four screens of the Zaport app: home, markets, plan, and prove and share.">

### How a run works

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/run-dark.png"><img src="assets/run-light.png" width="100%" alt="Start, count, open the totals, collect, trade."></picture>

Here is a real one. Open any step:

| Run 2 | What to look for |
| :-- | :-- |
| [Start](https://testnet.bscscan.com/tx/0x0064e5955618239b53527f050720a8da74ca17b88c39157bd46d2364ec99db28) | Prices are fixed and orders close |
| [Count](https://testnet.bscscan.com/tx/0xbf56559eaf2712a477ece9f1df4ae0ff45252fa8a387b100acfcc4f7b50685f3) | Every plan is worked out while still encrypted |
| [Open the totals](https://testnet.bscscan.com/tx/0xc1c44b8aeda2be66f0386c87c67ab795188f4c15b14bf95bc504db2451850f4d) | Four totals, with a proof that they are right |
| [Collect the dollars](https://testnet.bscscan.com/tx/0xe9a73475da72c767461d47d65b930f40c74cb54914bfa1eaff521c40d5418eb0) | One amount leaves the encrypted dollars |
| [Trade](https://testnet.bscscan.com/tx/0xeb802288296e7cb5369b6f7529c349726aa8710aa54f16a0e6aaaa913de25b42) | The vault trades and opens again |

### Who can see what

| | You | A viewer you choose | Everyone |
| :-- | :-: | :-: | :-: |
| Your mix, balance, floor and goal | Yes | Yes | Sealed |
| The answer to a proof of funds | Yes | Only the person you prove it to | Sealed |
| The total per stock, for the whole group | Yes | Yes | Yes |
| That you are a member, and when you act | Yes | Yes | Yes |

<details>
<summary><b>Reading a sealed number, in code</b></summary>
<br>

The vault adds up what everyone should hold without learning what anyone holds. Only the sum is opened.

```solidity
euint64 target = FHE.shr(FHE.mul(value, weight), 10);  // one member, still sealed
total = FHE.add(total, target);                       // the group, still sealed
FHE.makePubliclyDecryptable(total);                   // only this one is opened
```

This is a shortened sketch. The full contract also handles floors, goals, income and rounding.

</details>

<details>
<summary><b>Contracts on BNB Chain testnet</b></summary>
<br>

| Contract | Address |
| :-- | :-- |
| Vault | [`0xFa30F953D9Fb1f26CD353bA041DE8a5A5718f1D2`](https://testnet.bscscan.com/address/0xFa30F953D9Fb1f26CD353bA041DE8a5A5718f1D2) |
| Sample market | [`0xA6208AC5580d3e4bD38fA8CF2E61b5Aa8F6D63Ff`](https://testnet.bscscan.com/address/0xA6208AC5580d3e4bD38fA8CF2E61b5Aa8F6D63Ff) |
| Confidential test dollars | [`0xbD875FBC6048461f703691793049Da082CeF9e78`](https://testnet.bscscan.com/address/0xbD875FBC6048461f703691793049Da082CeF9e78) |

</details>

### What to know before you try it

- Zaport runs on a test network, with sample stocks and test dollars. Nothing here has real value.
- The contracts have not been audited.
- Privacy grows with the group. With only a few members, changes in the totals can give a lot away.
- Zaport has no token. We never message you first and never ask for your seed phrase.
