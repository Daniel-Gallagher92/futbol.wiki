Welcome to the futbol wiki!



# Classes

## StatTracker Class

### `StatTracker` Attributes

| Attribute    | Return Value | Example             |
|--------------|--------------|---------------------|
| @games       | Array of `Game` objects | [\<game1\>, \<game2\>, \<game3\>...] |
| @teams       | Array of `Team` objects | [\<team1\>, \<team2\>, \<team3\>...] |
| @game_teams       | Array of `GameTeam` objects | [\<game_team1\>, \<game_team2\>, \<game_team3\>...] |

## Game Class

### `Game` Attributes

The table below contains all the attributes for the `Game` class. Each attribute is available in the `attr_reader`.

| Attribute    | Return Value | Example             |
|--------------|--------------|---------------------|
| @game_id      | string      | 2012030221          |
| @season       | string      | 20122013            |
| @type         | string       | Postseason          |
| @date_time    | string         | 5/16/13             |
| @away_team_id | integer      | 3                   |
| @home_team_id | integer      | 6                   |
| @away_goals   | integer      | 2                   |
| @home_goals   | integer      | 3                   |
| @venue        | string       | Toyota Stadium      |
| @venue_link   | string       | /api/v1/venues/null |