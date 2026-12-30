# santa-bot

A fun interactive game bot for SSH chat rooms that lets users catch creatures, battle each other, and collect items. Think Pokémon meets SSHChat!

## Features

- 🎮 Catch wild creatures that appear randomly
- ⚔️ Battle other players with your creatures
- 📦 Collect items and coins
- 🔝 Use items to improve stats and evolve creatures
- 💼 Manage your inventory of items and creatures
- 🏆 Steal items or coins from defeated opponents

## Installation

1. Clone the repository:
```bash
git clone https://github.com/habrachat/santa-bot
cd santa-bot
```

2. Install dependencies:
```bash
npm install
```

3. Set the SSH host, port, username and private key path in the `ssh` section of `data/config.json`. Run from the repository root with OpenSSH installed. Verify the host key before starting the bot. Use a unique nickname. The bot uses ssh-chat's bot mode. It sends up to three lines per three seconds unless the server identifies it as an operator.

4. Run the bot:
```bash
npm start
```

## Commands

- `!catch` - Catch a wild creature when it appears
- `!collect` - Collect items or coins when they appear
- `!battle <opponent>` - Challenge a player by exact name, including any prefix (e.g. `!battle [T] Alice`)
- `!accept <opponent>` - Accept a challenge within one minute
- `!decline <opponent>` - Decline a battle challenge
- `!profile` - View your profile, creatures, and inventory
- `!choose <number>` - Choose the creature which will be active in combat
- `!use <item>` - Apply an item to the active creature, e.g. `!use Зелье эволюции`
- `!santa` - Show available commands

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
