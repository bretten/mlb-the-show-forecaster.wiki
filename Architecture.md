# What design patterns are used?

- `Domain driven design` - Breaks the libraries up into logical domains and layers
- `Event message broker` - Allows the domains to notify each other of events they act on
- `CQRS Mediator` - Separation of DB write logic and DB read logic
- `Job system` - Simple job system for scheduling and preventing duplicate jobs (and prevents adding dependencies on something like Hangfire or Quartz)
- `Microserices` - Allows apps to run separately and scale resources accordingly. For example, `Performance` domain requires more memory than the `PlayerStatus` domain due to the volume of stats per player per day

## What are the domains?

- `PlayerStatus` - The value of a player is determined by whether a player is active or not. This track's a player's status and will notify the system upon any changes. For example, if a player is inactivated for some reason, they may not play anymore and their stats will no longer build up over time. The result is a stagnant player card
- `Performance` - A player's card value scales with their performance. This track's a player's stats and notifies the system when there are improvements or declines.
- `GameCards` - The player's in-game card representation has both attributes that influence its ability and a price that is directly tied to its demand. This tracks a player's card's value and notifies the system on any changes to ability or cost.

## Ok, so why microservices?
Conceptually, each domain is independent of each other. They will **grow in their own ways** _at different scales_. In the future, I envision:

 - `PlayerStatus` - Tracking not only player status, but all off-field events. Imagine the case where a player is injured or suspended. You could sell all your cards at a profit of this player before this happens.
 - `Performance` - Integrating with [MLB Statcast](https://baseballsavant.mlb.com/) which would more than double the amount of stats to track.
 - `GameCards` - Tracking not only the pricing, but the volume of card sales. This domain will get huge fast.

`PlayerStatus` will likely remain very small since there are ~2000 players yearly. But `Performance` and `GameCards` will always be large. Tracking multiple stats for 162 games for all players is a lot. And tracking card sales by the minute for 1440 minutes per day across the whole season is even more.

Additionally, each domain has their own dependencies: `PlayerStatus` uses the MLB API, `Performance` would use Statcast, and GameCards uses the MLB The Show API. No need to add Statcast to `PlayerStatus` if it is not used.

### The case for the monolith
I think as developers we have a desire to make things that are modular. And building off of that, we will try to anticipate what the project may become. So we will always "plan for future changes". But sometimes the project scope changes so much, it negates all previous work, especially in a rapidly changing business environment.

So why go through the trouble of creating domain boundaries and separating everything, just to go through the extra step of adding abstraction between them so they can communicate? Complexity could be reduced if you build everything within the same "logical bounds". I see nothing wrong with this approach either.

### So which is it?
I will always answer this as: "it depends". I would not dedicate myself to either pattern and use only that forever. I would think about the lifespan of the project and any future roadblocks. Will the business want to keep adding features and possibly removing them as plans change?

The good thing about my repo is I could easily switch this to a monolith. Each one of my microservice domains has a dependency class that can easily be moved to a single entrypoint.

## What does each layer in a domain do?
- `Domain` - Where the business/domain logic, events and entities lives. I try to make this as **dependency-agnostic** as possible. The fewer nuget packages, the better
- `Application` - It orchestrates the main parts of the domain layer into services that can be executed during runtime
- `Infrastructure` - Implementations of contracts in the Domain/Application layer that rely on external dependencies

## Let's see some of the domain objects

### Entities
 - [Player](../blob/main/src/PlayerStatus/MlbTheShowForecaster.PlayerStatus.Domain/Players/Entities/Player.cs) - An MLB player
 - [PlayerSeason](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/Entities/PlayerStatsBySeason.cs) - A player's performance for a season that changes as the season progresses
 - [PlayerCard](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards/Entities/PlayerCard.cs) - Represents a player within MLB The Show with attributes that affects their in-game ability

### Value objects (a small selection)
- [CalculatedStat](../blob/main/src/Common/MlbTheShowForecaster.Common.Domain/ValueObjects/CalculatedStat.cs) - An MLB stat whose value is determined by a **calculation**
- [OnBasePercentage](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/Statistics/ValueObjects/Batting/OnBasePercentage.cs) - Derived from `CalculatedStat`. Equal to `(Hits + Walks + HitByPitches) / (AtBats + Walks + HitByPitches + SacrificeFlies)`
- [BattingStats](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/Statistics/ValueObjects/Batting/BattingStats.cs) - All batting stats

---
# End-to-end example of a domain's microservice
In the `Performance.Domain` layer, we define [PlayerSeason](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/Entities/PlayerStatsBySeason.cs) that represents a player's stats throughout a given season. We allow this entity to be mutable by [appending](https://github.com/bretten/mlb-the-show-forecaster/blob/a744315a539015f22d81a6d3b7ced6700f70b1c7/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/Entities/PlayerStatsBySeason.cs#L193) individual game stats as the year progresses, and then allowing it to [assess](https://github.com/bretten/mlb-the-show-forecaster/blob/a744315a539015f22d81a6d3b7ced6700f70b1c7/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/Entities/PlayerStatsBySeason.cs#L223) the performance against the business rules. Any significant change will publish a domain event.

The `Performance.Application` layer orchestrates how those `PlayerSeasons` get into the system using a service called [IPerformanceTracker](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Application/Services/IPerformanceTracker.cs). Its [implementation](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Application/Services/PerformanceTracker.cs) is defined directly in the application layer because its only dependencies are other contracts like itself. The basic logic of the service is to:
1. Get stats for all active players in the season
2. `PlayerSeason` entity is created or its stats are updated and a persist command is sent to a `mediator`
3. Persist changes
4. Assess the stats
5. Publish a domain event if there is an [improvement](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PerformanceAssessment/Events/Batting/BattingImprovementEvent.cs) or [decline](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PerformanceAssessment/Events/Batting/BattingDeclineEvent.cs)
6. The published event is [consumed](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Application/Events/BattingStatsChange/BattingStatsImprovementEventConsumer.cs) by the `GameCards` domain and updates the price forecast of the corresponding player card

To get all stats for players, it relies on the contract [IPlayerStats](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Application/Services/IPlayerStats.cs). Unlike the `IPerformanceTracker`, the implementation does not reside in the `Application` layer since it relies on external data. 

In comes the `Performance.Infrastructure` layer to define the [implementation](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Infrastructure/Services/MlbApiPlayerStats.cs). This data needs to come from the MLB API and the `Infrastructure` layer is where we add those external dependencies.

![Performance drawio](https://github.com/user-attachments/assets/95d9f4b1-ecdc-4973-b64a-7f1b6f26c86a)
