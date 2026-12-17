# Blackjack

Play blackjack against the dealer in a Minecraft inventory menu. Players can wager server currency or XP levels, play several hands in a row, and track their net winnings for the session.

**[Download Blackjack on SpigotMC](https://www.spigotmc.org/resources/blackjack-1-8-26-3-xp-support-added.63913/)** · [Default configuration](src/main/resources/config.yml) · [Report an issue](https://github.com/maximus-f/Blackjack/issues)

## Play a hand

Run `/bj 10` to bet 10 and open the table. You see both of your cards and one dealer card. Try to beat the dealer without going over 21.

- **Hit** draws another card. Going over 21 ends the hand immediately.
- **Stand** lets the dealer draw until they reach at least 17. A tie returns your bet.
- **Double down** doubles your opening bet and gives you exactly one more card.
- **Surrender** ends the hand early and returns half your bet by default.

After each hand, the results menu shows your earnings for that hand and the session. Choose **Keep playing** to deal again. If you close the menu, run `/bj` to reopen it. Disconnecting during an active hand forfeits the bet.

## Install on Spigot or Paper

1. Download the plugin from SpigotMC and place the JAR in your server’s `plugins/` folder.
2. Choose how players will bet before starting the server.
   - **Server currency** is the default. Install Vault and a compatible economy provider such as EssentialsX.
   - **XP levels** work without Vault. Copy the [default configuration](src/main/resources/config.yml) to `plugins/Blackjack/config.yml` and set `cash-or-xp: false`. Players bet whole levels.
3. Start the server and grant players `blackjack.play`. Run `/bj 10` in game to try a hand.

## Commands and permissions

| Command | Purpose | Permission |
| --- | --- | --- |
| `/bj <amount>` | Start a hand with the specified wager | `blackjack.play` |
| `/bj` | Reopen the current hand or results menu | `blackjack.play` |
| `/bj <player>` | Show an online player’s wins, losses, and win/loss ratio | `blackjack.play` |
| `/bja` | Show server earnings and statistics since restart and all time | `blackjack.admin` |

The full command names are `/blackjack` and `/blackjackadmin`.

## Configure your table

Edit `plugins/Blackjack/config.yml` and restart the server to apply changes. For example, these settings allow bets from 10 to 500 and keep results private.

```yaml
bet-min: 10
bet-max: 500
broadcast-announcements: false
```

By default, the server announces wins and losses when a hand ends. Ties stay private. Customize the messages under `broadcast-messages` using `$player$` and `$amount$` for the player’s name and net gain or loss.

The [full configuration](src/main/resources/config.yml) also covers blackjack payouts, taxes, surrender, doubling down, and menu text. Set `currency-symbol` to change the prefix on both bet amount labels in the results menu, or use `""` to hide it.

## Build from source

With JDK 17 and Maven installed, run `mvn clean verify` from the project root. Maven runs the tests and writes the plugin JAR to `target/`.
