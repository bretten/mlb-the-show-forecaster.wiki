# PlayerStatus
[PlayerStatus](../blob/main/src/PlayerStatus) is in charge of tracking a player during a season. If a player becomes inactive, it means their stats will not change. This could either stagnate their card's price or lower it. Conversely, if a free agent gets signed, suddenly a stagnant card may have more value. The domain will trigger these events when it detects any status changes.

## Entities
- [Player](../blob/main/src/PlayerStatus/MlbTheShowForecaster.PlayerStatus.Domain/Players/Entities/Player.cs) - An MLB player

## Events
[link](../blob/main/src/PlayerStatus/MlbTheShowForecaster.PlayerStatus.Domain/Players/Events)
 - `PlayerActivated` - When an inactive player is activated
 - `PlayerEnteredFreeAgency` - When a player enters free agency (leaves a team)
 - `PlayerInactivated` - When an active player becomes inactive
 - `PlayerSignedContractWithTeam` - When a free agent signs a contract with a team or when a player changes teams

## Services
 - [PlayerStatusTracker](../blob/main/src/PlayerStatus/MlbTheShowForecaster.PlayerStatus.Application/Services/PlayerStatusTracker.cs) - Updates the system with all player statuses for the specified season

# Performance
[Performance](../blob/main/src/Performance) monitors the stats of all players during a season. A player's performance affects the attributes on their player card, so this domain will notify listeners if a player's stats improves or declines.

## Entities
- [PlayerStatsBySeason](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/Entities/PlayerStatsBySeason.cs) - The player's stats for a season

## ValueObjects
- [PlayerBattingStatsByGame](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/ValueObjects/PlayerBattingStatsByGame.cs) - Batting stats for a game
- [PlayerPitchingStatsByGame](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/ValueObjects/PlayerPitchingStatsByGame.cs) - Pitching stats for a game
- [PlayerFieldingStatsByGame](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PlayerSeasons/ValueObjects/PlayerFieldingStatsByGame.cs) - Fielding stats for a game
- [Stats](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/Statistics/ValueObjects) - There is a value object for all major baseball stat metrics

## Events
- [Performance improvement or decline events](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PerformanceAssessment/Events) - Raised if a player's batting/pitching/fielding stats improve or decline
- [Participation events](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/Events/Participation) - Raised if a player plays in a game. Used to track how often a player plays -- differentiates starters from utility players

## Services
- [PerformanceTracker](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Application/Services/PerformanceTracker.cs) - Keeps all player seasons up-to-date with the most recent stats
- [MinMaxNormalizationPerformanceAssessor](../blob/main/src/Performance/MlbTheShowForecaster.Performance.Domain/PerformanceAssessment/Services/MinMaxNormalization/MinMaxNormalizationPerformanceAssessor.cs) - Assesses individual stats of a player using min-max normalization

# GameCards
[GameCards](../blob/main/src/GameCards) monitors MLB The Show's player cards.  It is divided into:
 - [Cards](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards) - Player cards and their attributes
 - [Marketplace](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Marketplace) - Card pricing

## Entities
- [PlayerCard](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards/Entities/PlayerCard.cs) - Represents a player with attributes that affects their in-game ability
- [Listing](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Marketplace/Entities/Listing.cs) - The price listing for a player card, including its historical prices

## Events
- [PlayerCardBoosted](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards/Events/PlayerCardBoostedEvent.cs) - Raised if a player card receives a large, temporary boost
- [PlayerCardOverallRatingDeclined](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards/Events/PlayerCardOverallRatingDeclinedEvent.cs) - Raised if a player card's rating declines
- [PlayerCardOverallRatingImproved](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards/Events/PlayerCardOverallRatingImprovedEvent.cs) - Raised if a player card's rating improves
- [PlayerCardPositionChanged](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Domain/Cards/Events/PlayerCardPositionChangedEvent.cs) - Raised if a player card's primary position changes -- a more desirable position could yield a higher price

## Services
- [PlayerCardTracker](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Application/Services/PlayerCardTracker.cs) - Keeps the system up-to-date with all the current player cards
- [CardPriceTracker](../blob/main/src/GameCards/MlbTheShowForecaster.GameCards.Application/Services/CardPriceTracker.cs) - Tracks current and historical card prices