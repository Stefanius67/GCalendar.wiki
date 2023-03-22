# Procedure: moveNewsItem

[Overview](./Home)

**move news item to top, up, down**
```SQL
CREATE DEFINER=`fg`@`%` PROCEDURE `moveNewsItem`(IN `lToMoveID` INT, IN `strDir` VARCHAR(10))
    COMMENT 'move news item to top, up, down'
BEGIN
      DECLARE iMax INT;
      DECLARE iToMove INT;
      SELECT MAX(iSuccession) INTO iMax FROM tNews;
      SELECT iSuccession INTO iToMove FROM tNews WHERE lID = lToMoveID;
      IF strDir = 'top' THEN
        IF iToMove < iMax THEN
          UPDATE tNews SET iSuccession = iSuccession - 1 WHERE iSuccession > iToMove;
          UPDATE tNews SET iSuccession = iMax WHERE lID = lToMoveID;
        END IF;
      END IF;
    END
```
