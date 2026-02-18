Plans for the project's future. The following topics should be researched and if there is potential, implemented.

# Order volume
[#122](https://github.com/bretten/mlb-the-show-forecaster/issues/122)

A player's performance affects their card's ability which affects the card's price. But what about order volume? How much does the frequency of buying/selling a player card affect its price?

_Example_: If there is a significant change in price due to sudden bursts of sales, this should be reflected in a `Forecast`'s `demand`

Tasks:
* ~~Implement order volume tracking~~ :heavy_check_mark:
* Add a module that calculates correlation between pricing and order volume

# Supercharged players
[#507](https://github.com/bretten/mlb-the-show-forecaster/issues/507)

Last year, MLB The Show introduced supercharged players, where player cards are given an `OVR` of 99 when they exceptionally performant in a single game. Some of the following examples:

- Hit a walk off
- Hit multiple home runs
- Pitched a perfect game or a no-hitter

Every night after all MLB games have finished for the day, player stats can be checked to see if any match a checklist of "supercharge" events. MLB The Show can take upwards of a couple of days to apply a supercharge, so a prediction can be made before.

Tasks:
* Inning-by-inning recap of what happened
  * Send domain events on special occurrences
* Consume special occurrence domain events and create a pool of predicted players to become supercharged

# Custom report generation
Right now, performance scores are based on a pre-determined set of weights in the app's configuration. But in order to **quickly iterate** on different player performance to card price correlations, it would be better if these reports parameters could be quickly adjusted outside of the app configuration.

Additionally, what would be the best way to visually represent these correlations?

# Inside Edge
[#250](https://github.com/bretten/mlb-the-show-forecaster/issues/250)

Inside Edge is a service for MLB that looks at matchups between batters and pitchers in the upcoming games, and gives an assessment on performance based on historical performance. MLB The Show takes this inside edge data and applies a small, temporary change to the player card's attributes for the day.

These are often very small, negligible changes and often don't seem to have an effect on price. But is there a certain threshold of change where it is has value?

* ~~Research the existence of a threshold~~
* If a card's inside edge passes a certain threshold, their `demand` factor should be updated

# Event eligible cards
[#251](https://github.com/bretten/mlb-the-show-forecaster/issues/251)

MLB The Show often has special events, where you can only play cards that meet certain criteria like:
* Creating a team of only right-handed batters
* Creating a team of players with an `OVR` rating of less than `70`

Normally, many of these cards have little value, but when they become eligible for the event, their value will increase.

* ~~Determine how much their value changes~~
* Is there a way to predict which events may happen? **Examine historical events and current events** (as some events may be themed to something happening in the MLB)

# Player status (a deeper dive)
Currently the Player domain only examines official, administrative events:
* A player entering free agency
* A player becoming inactive due to injury
* A free agent signing with a team

These are known to affect a card's price? If disciplinary action is taken against players for off-field behavior, this may slightly affect value. Especially in the case if a player is banned from playing for a certain period of time. No playtime means no stats and a stagnant player card.

# Popularity factor
Does a player being on a winning/popular team that has a lot of optics affect their value? Every time a roster update is rolled out, its not uncommon to see users of the game complaining that a player they thought should have been given a better rating is not included in the update. Based on articles, while there is some algorithm they run each player's stats through, it does seem like there is a [singular force](https://www.mlb.com/news/how-mlb-the-show-rates-players) that may also be giving ratings.

* Research possible trends in this area

# Integrating MLB Statcast
[MLB Statcast](https://baseballsavant.mlb.com/) is a relatively new form of player ability measurement. Rather than measuring outcome stats (what happens in a game), this has a stronger correlation to a player's physical ability by measuring actual speeds such as hit velocity and sprint speed using MLB cameras.

MLB The Show doesn't directly expose their algorithm to compute player attributes in-game but I would expect they use it in some form...

* Research any possible use of MLB Statcast