<a href="https://zaport.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-night.gif"><img src="assets/hero-day.gif" width="100%" alt="A cargo ship at the Zaport harbour. Its coloured containers turn black and sealed."></picture></a>

<p align="center">
<a href="https://zaport.xyz"><b>Website</b></a> &nbsp;&nbsp; <a href="https://zaport.xyz/app"><b>Open the app</b></a> &nbsp;&nbsp; <a href="https://x.com/zaportxyz"><b>X</b></a> &nbsp;&nbsp; <a href="https://t.me/zaport_news"><b>News</b></a> &nbsp;&nbsp; <a href="https://t.me/zaport_chat"><b>Chat</b></a>
</p>

### Your portfolio is nobody else's business

Put stocks onchain and anyone can read what you own, how much, and when you sell. Zaport seals it. You pick a mix of tokenized stocks once. The vault invests and rebalances for the whole group on encrypted numbers, on BNB Chain with the [Zama Protocol](https://docs.zama.org).

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/seal-dark.png"><img src="assets/seal-light.png" width="100%" alt="You see your mix of Nvidia, Tesla, Nasdaq 100 and Circle. The chain sees sealed boxes and a group total of 2,235 dollars."></picture>

<sub>The mix is an example. The group total is from an earlier run on BNB Chain testnet, with sample stocks and test dollars.</sub>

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

| Run 5 | What to look for |
| :-- | :-- |
| [Start](https://testnet.bscscan.com/tx/0xc399e326d1448eacc77db21cccade4e7002cbd7e3634fbc4cdf773b6e6eaffad) | Prices are fixed and orders close |
| [Count](https://testnet.bscscan.com/tx/0x599949994331cd94afdc3dc81bf94d950686f0b6a81b4ec1b84d9dc4ff0d4037) | Every plan is worked out while still encrypted |
| [Open the totals](https://testnet.bscscan.com/tx/0xaed05bf5cc9786341ed9a240a6528defb2db7b14c9bb36b8144a25fdf6709a2f) | Four totals, with a proof that they are right |
| [Collect the dollars](https://testnet.bscscan.com/tx/0x12e3f108c886776fb4ae329f463131273b240fd07889428bff8d7de4644ba102) | One amount leaves the encrypted dollars |
| [Trade](https://testnet.bscscan.com/tx/0x630f3f0a0a24ac91ddea401298bacb75278584743bb3b8daa39446c6d4610053) | The vault trades and opens again |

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
| Vault | [`0x673b168f2fAb907De277dbB4B29a5D7d45fEa4C2`](https://testnet.bscscan.com/address/0x673b168f2fAb907De277dbB4B29a5D7d45fEa4C2) |
| Gift box | [`0x8c5d8D909332E01894Aa52613813C70470E3Ef30`](https://testnet.bscscan.com/address/0x8c5d8D909332E01894Aa52613813C70470E3Ef30) |
| Group jar | [`0xce720aaa2747F667084632eB5C394132E0496F64`](https://testnet.bscscan.com/address/0xce720aaa2747F667084632eB5C394132E0496F64) |
| Shared accounts | [`0x856877b1f37D4Be7c48188e9418D7A026CA51692`](https://testnet.bscscan.com/address/0x856877b1f37D4Be7c48188e9418D7A026CA51692) |
| Leaders | [`0x9B96fE819ed78652cbF94947C947F410E800EC47`](https://testnet.bscscan.com/address/0x9B96fE819ed78652cbF94947C947F410E800EC47) |
| Sample market | [`0xA6208AC5580d3e4bD38fA8CF2E61b5Aa8F6D63Ff`](https://testnet.bscscan.com/address/0xA6208AC5580d3e4bD38fA8CF2E61b5Aa8F6D63Ff) |
| Confidential test dollars | [`0xbD875FBC6048461f703691793049Da082CeF9e78`](https://testnet.bscscan.com/address/0xbD875FBC6048461f703691793049Da082CeF9e78) |

</details>

### What to know before you try it

- Zaport runs on a test network, with sample stocks and test dollars. Nothing here has real value.
- The contracts have not been audited.
- Privacy grows with the group. With only a few members, changes in the totals can give a lot away.
- Zaport has no token. We never message you first and never ask for your seed phrase.
