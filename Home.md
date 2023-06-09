Welcome to the futbol wiki!

I'm playing around with project documentation and want to document how each method works.


# Classes

## Game

### Attributes

The table below contains all the attributes for the `Game` class. Each attribute is available in the `attr_reader`.

| Attribute    | Return Value | Example             |
|--------------|--------------|---------------------|
| game_id      | integer      | 2012030221          |
| season       | integer      | 20122013            |
| type         | string       | Postseason          |
| date_time    | date         | 5/16/13             |
| away_team_id | integer      | 3                   |
| home_team_id | integer      | 6                   |
| away_goals   | integer      | 2                   |
| home_goals   | integer      | 3                   |
| venue        | string       | Toyota Stadium      |
| venue_link   | string       | /api/v1/venues/null |