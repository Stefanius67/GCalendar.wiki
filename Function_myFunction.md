# Function: myFunction

[Overview](./Home)

**this is just a test of MD doc creator**
```SQL
CREATE DEFINER=`stefanius`@`localhost` FUNCTION `myFunction`(`lIn1` INT, `lInt2` INT) RETURNS int
    READS SQL DATA
    SQL SECURITY INVOKER
    COMMENT 'this is just a test of MD doc creator'
BEGIN
  RETURN(lIn1 * lIn2);
END
```
