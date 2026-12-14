[Joins](https://sqlzoo.net/wiki/The_JOIN_WC2026)

# Question 1
```{sql}
SELECT game,team,player,gtime
  FROM goal 
 WHERE player LIKE 'Leandro%'
```


# Question 2
```{sql}

SELECT id, teamname, coach
  FROM team
 WHERE id LIKE 'BEL%'
```

# Question 3
```{sql}
SELECT player,gtime, teamname
  FROM goal JOIN team ON goal.team=team.id
 WHERE gtime < 8
```

# Question 4
```{sql}
SELECT player, teamname,coach
  FROM goal JOIN team ON goal.team=team.id
 WHERE coach LIKE 'Sébastien%'
```

# Question 5
```{sql}
SELECT player,game.id,city
  FROM goal JOIN game ON goal.game=game.id
 WHERE player = 'Harry Edward Kane'
```

# Question 6
```{sql}
SELECT player, team FROM game JOIN goal on goal.game=game.id WHERE city='Vancouver'
```

# Question 7
```{sql}
SELECT player, teamname FROM game JOIN goal on goal.game=game.id JOIN team ON team.id=goal.team 
WHERE city='Vancouver'
ORDER BY teamname
```

# Question 8

```{sql}
SELECT city,teamname
  FROM game
  JOIN team ON team.id = game.team1 OR team.id = game.team2
 WHERE played='2026-07-01'
```

