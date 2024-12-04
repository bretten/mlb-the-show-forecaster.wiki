# What design patterns are used?

- `Domain driven design` - A logical boundary was set up around any area that would be expanded on
- `Event message broker` - Notifies subscribing domains when something important happens
- `CQRS Mediator` - Enforces a strict set of rules on the logic of the write and read process, but loose coupling between the (command) sender and (query) receiver
- `Job system` - Work only needs to be done on a schedule

## What are the domains?

 - `PlayerStatus` - The value of a player is determined by whether a player is active or not. This track's a player's status and will notify the system upon any changes.
 - `Performance` - A player must not only play, but their value also scales with their performance. This track's a player's stats and notifies the system when there are improvements or declines.
 - `GameCards` - The player's in-game card representation has both attributes that influence its ability and a price that is directly tied to its demand. This tracks a player's card's value and notifies the system on any changes to ability or cost.

## What does each layer in a domain do?
- `Domain` - Defines domain/business logic, events, and objects -- the core of the domain and is always **dependency-agnostic**
- `Application` - Services and contracts that define how each component of the program interact with each other
- `Infrastructure` - Implementations of any contracts that rely on external dependencies

## Let's see some of the domain objects

### Entities
Domain objects that are uniquely identifiable and are mutable -- like an MLB player.
 - [Player](../blob/main/src/PlayerStatus/MlbTheShowForecaster.PlayerStatus.Domain/Players/Entities/Player.cs) - An MLB player
 - [PlayerSeason](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/Entities/PlayerStatsBySeason.cs) - A player's performance for a season that changes as the season progresses
 - [PlayerCard](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards/Entities/PlayerCard.cs) - Represents a player with attributes that affects their in-game ability

### Value objects
Immutable domain objects that represent an unchanging value. Some examples from the project are:
- [CalculatedStat](../blob/main/src/Common/MlbTheShowForecaster.Common.Domain/ValueObjects/CalculatedStat.cs) - An MLB stat whose underlying value is determined by a **calculation**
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
