# What is it?
MLB The Show Marketplace Forecaster is an application that uses an MLB Player's real-world performance to predict the price of their card in MLB The Show.

## What is MLB The Show?
[MLB The Show](https://en.wikipedia.org/wiki/MLB:_The_Show) is a baseball video game that allows users to create custom teams with real-life players to play against other teams. Think along the lines of fantasy leagues, but you actually control your players.

In order to form your team, you need to collect in-game baseball cards that represent real-life players. To earn cards, you play baseball games to earn an in-game currency called "stubs". You then use stubs to either purchase a pack of randomized cards or use the in-game marketplace to buy cards from other users or sell your own. Of course, you can also use real money to purchase stubs (it's the [business model](https://store.playstation.com/en-us/product/UP9000-PPSA17085_00-STB0050000000000) after all).

A card's performance in-game is based on the actual player's real-life performance in the MLB. So a more performant player will likely get better "stats" and draw a [higher price](https://mlb24.theshow.com/items/7d6c7d95a1e5e861c54d20002585a809) in the market. The purpose of this forecaster is to then look for these trends and display them to the user.

---

# Terms to understand (the ubiquitous language)
It's important to create a vocabulary of words that carry immediate meaning and concepts to concisely describe the project.

## General terms
Any term that is often used but does not relate to the domains directly.
- `in-game` - In the MLB The Show
- `stubs` - The [in-game currency](https://store.playstation.com/en-us/product/UP9000-PPSA17085_00-STB0050000000000)

## Domain terms
- `Player` - A player in the MLB. *Not users of the video game itself*
- `Card/PlayerCard` - A player in MLB The Show is represented by a card that you can collect. You can have more than one and sell them.
- `Performance` - A player's stats in batting, pitching and fielding
- `Marketplace` - The marketplace where you can buy/sell your cards using stubs
- `Forecast` - Forecasts the demand of a `PlayerCard`

## Application terms
Relating to the orchestration of the program itself and not domain/business logic
- `Trend report` - A set of data that compares a player's stats and noteworthy events to their `card`'s price
- `Gateway/gateway app` - ASP.NET Core app that handles public requests to the internal microservices (deployed in a private network)
- `Domain app/microservice` - The internal microservice that is run in each domain
- `MLB API` - The undocumented [MLB Stats API](https://statsapi.mlb.com/)
- `MLB The Show API` - The game's [API](https://mlb24.theshow.com/apis/docs/)
