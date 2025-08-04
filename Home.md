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

---

# How do I use it?

## Docker compose
To start it, from the root dir:
```shell
docker compose -f .\docker-compose.yml -f .\docker-compose.demo.yml build --no-cache
docker compose -f .\docker-compose.yml -f .\docker-compose.demo.yml up -d
```

To stop it:
```shell
docker compose -f .\docker-compose.yml -f .\docker-compose.demo.yml down
```

### Required ports
The docker compose files expect the following ports to be available:
 - 54320 (PostgreSQL)
 - 5672, 15672 (RabbitMQ)
 - 27017 (MongoDB)
 - 6379, 8001 (Redis)
 - 5000 (MLB The Show Forecaster UI)

If needed, you can change them [here](../blob/main/docker-compose.demo.yml). For the `mlb-the-show-forecaster-gateway` service, you need to update **two** places:
 - `ports` section of the docker compose file
 - `Urls` environment variable

### Local docker compose demo
The default URL is http://localhost:5000/ unless you changed the `mlb-the-show-forecaster-gateway` service in the [demo docker compose](../blob/main/docker-compose.demo.yml#L2) file.


## Online demo
Alternatively, there is an [online demo](https://mlb-the-show-forecaster.brettnamba.com/).\
_From March 2025 (Opening Day) to June 2025, there was over a **quarter of a billion listing order rows** in the DB._
_To reduce the costs of order ingestion, the demo was turned into a static site with data up until **2025-06-06**._

## Populating data
Initially, there is no data. Start by clicking **Login** in the bottom right corner:
 - `user1` / `User1user1!` (`Admin` user group - **_can start jobs_**)

<img width="137" height="67" alt="image" src="https://github.com/user-attachments/assets/cd35860e-3c8b-491d-b4b8-8a2a1fcb8fe9" />

### Jobs
Go to the **Jobs** section:

<img width="234" height="173" alt="image" src="https://github.com/user-attachments/assets/5dac4381-63a9-4d23-9d8a-295d73c368b0" />

Click **Run all jobs**:

<img width="582" height="467" alt="image" src="https://github.com/user-attachments/assets/beca1482-76d2-411a-b8e7-ccc9f2cd1fd3" />

## Player Trends
The jobs will pull player stats from MLB and card pricing from MLB The Show into the PostgreSQL database. The **Trend Reporter** job takes all that data and generates a report in a MongoDB collection, which is for user-facing data.

<img width="842" height="407" alt="image" src="https://github.com/user-attachments/assets/3452f5a8-493b-48b4-a76a-f03f8a93826f" />

## Actual deployment
When the application is [deployed](https://github.com/bretten/mlb-the-show-forecaster/wiki/Infrastructure#aws), it will run all of the jobs regularly.