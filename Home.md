Welcome to the futbol wiki!



# Classes

## StatTracker

### Attributes

| Attribute    | Return Value | Example             |
|--------------|--------------|---------------------|
| @games       | Array of `Game` objects | [\<game1\>, \<game2\>, \<game3\>...] |
| @teams       | Array of `Team` objects | [\<team1\>, \<team2\>, \<team3\>...] |
| @game_teams       | Array of `GameTeam` objects | [\<game_team1\>, \<game_team2\>, \<game_team3\>...] |

### Methods

**Game Statistic Methods**

Method | Description | Return Value
-- | -- | --
`highest_total_score` | Highest sum of the winning and losing teams’ scores | Integer
`lowest_total_score` | Lowest sum of the winning and losing teams’ scores | Integer
`percentage_home_wins` | Percentage of games that a home team has won (rounded to the nearest 100th) | Float
`percentage_visitor_wins` | Percentage of games that a visitor has won (rounded to the nearest 100th) | Float
`percentage_ties` | Percentage of games that has resulted in a tie (rounded to the nearest 100th) | Float
`count_of_games_by_season` | A hash with season names (e.g. 20122013) as keys and counts of games as values | Hash
`average_goals_per_game` | Average number of goals scored in a game across all seasons including both home and away goals (rounded to the nearest 100th) | Float
`average_goals_by_season` | Average number of goals scored in a game organized in a hash with season names (e.g. 20122013) as keys and a float representing the average number of goals in a game for that season as values (rounded to the nearest 100th) | Hash

**League Statistics Methods**

Method | Description | Return Value
-- | -- | --
`count_of_teams` | Total number of teams in the data. | Integer
`best_offense` | Name of the team with the highest average number of goals scored per game across all seasons. | String
`worst_offense` | Name of the team with the lowest average number of goals scored per game across all seasons. | String
`highest_scoring_visitor` | Name of the team with the highest average score per game across all seasons when they are away. | String
`highest_scoring_home_team` | Name of the team with the highest average score per game across all seasons when they are home. | String
`lowest_scoring_visitor` | Name of the team with the lowest average score per game across all seasons when they are a visitor. | String
`lowest_scoring_home_team` | Name of the team with the lowest average score per game across all seasons when they are at home. | String

**Season Statistics Methods**

These methods each take a season id as an argument and return the values described below.

Method | Description | Return Value
-- | -- | --
`winningest_coach` | Name of the Coach with the best win percentage for the season | String
`worst_coach` | Name of the Coach with the worst win percentage for the season | String
`most_accurate_team` | Name of the Team with the best ratio of shots to goals for the season | String
`least_accurate_team` | Name of the Team with the worst ratio of shots to goals for the season | String
`most_tackles` | Name of the Team with the most tackles in the season | String
`fewest_tackles` | Name of the Team with the fewest tackles in the season | String

---

## Game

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

## GameTeam

### `GameTeam` Attributes

The table below contains all the attributes for the `GameTeam` class. Each attribute is available in the `attr_reader`.

| Attribute                 | Return Value | Example         |
|---------------------------|--------------|-----------------|
| @game_id                  | Integer      | 2012030221      |
| @team_id                  | Integer      | 3               |
| @HoA                      | String       | away            |
| @result                   | String       | LOSS            |
| @settled_in               | String       | OT              |
| @head_coach               | String       | John Tortorella |
| @goals                    | Integer      | 2               |
| @shots                    | Integer      | 8               |
| @tackles                  | Integer      | 44              |
| @pim                      | Integer      | 8               |
| @power_play_opportunities | Integer      | 3               |
| @power_play_goals         | Integer      | 0               |
| @face_off_win_percentage  | Float        | 44.8            |
| @giveaways                | Integer      | 17              |
| @takeaways                | Integer      | 7               |