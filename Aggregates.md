[Aggregate Functions](https://sqlzoo.net/wiki/SUM_and_COUNT)

# Question
```{sql}
SELECT SUM(population)
FROM world
```

# Question
```{sql}
SELECT UNIQUE(continent) FROM world
```

# Question
```{sql}
SELECT SUM(gdp) FROM world WHERE continent="Africa"
```

# Question
```{sql}
SELECT COUNT(name) FROM world WHERE area>=1000000 
```

# Question
```{sql}
SELECT SUM(population) as "Baltic Population" FROM world WHERE name IN ('Estonia', 'Latvia', 'Lithuania')
```

# Question
```{sql}

```

# Question
```{sql}

```

# Question
```{sql}
SELECT UNIQUE(continent) FROM world y WHERE (SELECT SUM(population) FROM world x WHERE x.continent=y.continent)>100000000 ORDER by continent
```

For this question, it asks to select a list of all continents where they have a total population greater than 100 Million. In this case I achieved this result through the use of a Sub-query.
In this case I first select each continent only once with the Unique function. Then with the sub-query I calculated the sum of population for each continent, checking that sub-query and main query shared the same continent, the last part checks that the total population is greater than 100 Million and I then list of continents alphabetically.

In this case 6 of the 8 continents from the database had a total population greater than 100 million.
