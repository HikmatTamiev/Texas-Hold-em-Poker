# Texas Hold'em Poker

A heads-up Texas Hold'em game built with **C# / WPF**. Play against a single AI opponent with blinds, betting, raises, all-ins, and showdowns.

## Requirements

- Windows
- [.NET 11 SDK](https://dotnet.microsoft.com/download) (or a compatible SDK that can build `net11.0-windows`)

## Run

```powershell
git clone https://github.com/HikmatTamiev/Texas-Hold-em-Poker.git
cd Texas-Hold-em-Poker
dotnet run
```

Or open `TexasHoldem.sln` in Visual Studio / Cursor and start the project.

## How to play

1. Blinds are posted automatically (small blind **10**, big blind **20**).
2. You and the opponent take turns: **check**, **bet**, **call**, **raise**, **fold**, or **all in**.
3. Use **Deal** to bring out the flop, turn, and river when the betting street is done.
4. At showdown, hole cards are revealed and the pot goes to the best hand (or is split).
5. **New Hand** starts the next deal. **Reset** restores both stacks to **1,000**.

## Features

- Real preflop / postflop acting order (SB acts first)
- Custom bet and raise amounts with sliders
- All-in runouts
- AI with tight / normal / aggressive styles, bluffs, and occasional shoves
- Card deal and flip animations
- Table background, chip pile visuals, and sound (ambiance + SFX)
- **Sound On / Off** mute button

## Project layout

| File / folder | Role |
|---|---|
| `MainWindow.xaml` / `.cs` | UI and game flow |
| `HandEvaluator.cs` | Hand ranking |
| `Deck.cs` / `Card.cs` / `Player.cs` | Cards, deck, chip stacks |
| `GameSounds.cs` | Audio |
| `Images/` | Cards, card back, table background |
| `Sounds/` | Effect and ambiance audio |
| `Fonts/` | Cinzel display font |

## Notes

- This is a learning / casual project, not a full multi-player casino client.
- Sound credits are listed in `Sounds/CREDITS.txt`.
