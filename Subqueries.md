[Subqueries](https://sqlzoo.net/wiki/SELECT_within_SELECT_Tutorial)

# Question
```{sql}
SELECT name FROM world
  WHERE population >
     (SELECT population FROM world
      WHERE name='Russia')

```


# Question

```{sql}
SELECT name FROM world WHERE continent="Europe" AND gdp/population > (SELECT gdp/population FROM world WHERE name="United Kingdom")
```

# Question

```{sql}
SELECT name,continent FROM world WHERE continent IN (SELECT continent FROM world WHERE name="Argentina") OR continent IN (SELECT continent FROM world WHERE name="Australia") ORDER BY name
```

# Question

```{sql}
SELECT name,population FROM world WHERE population BETWEEN (SELECT population FROM world WHERE name="United Kingdom") AND (SELECT population FROM world WHERE name='Germany') AND name NOT IN ('Germany','United Kingdom')
```

# Question

```{sql}
SELECT name, CONCAT(ROUND(100*(population/(SELECT population FROM world WHERE name="Germany"))),"%") as percentage FROM world WHERE continent="Europe" ORDER by name
```

# Question

```{sql}
SELECT name FROM world WHERE gdp > (SELECT MAX(gdp) FROM world WHERE continent="Europe")
```

# Question

```{sql}

SELECT continent, name, area FROM world x
  WHERE area = (SELECT MAX(area) FROM world y
        WHERE y.continent=x.continent)
```

# Question

```{sql}
SELECT continent, name FROM world x
  WHERE name = (SELECT name FROM world y WHERE y.continent=x.continent
       ORDER BY name LIMIT 1)
```

# Question

```{sql}

```


# Question

```{sql}
```

