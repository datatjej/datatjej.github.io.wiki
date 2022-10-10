## Strukturer
- `MultiMap` (Google Guava Library): mappar nycklar till värden, på samma sätt som java.util.Map, men tillåter nycklarna att vara associerade med flera värden, t.ex. {nyckel:[värde, värde]} (även om mappen initialiseras med `MultiMap<String, String> map = ArrayListMultimap.create()`).

## Interfaces
En _interface_ är en helt abstrakt klass som används för att gruppera relaterade metoder med tomma kroppar. För att använda metoder i ett interface måste interface:t implementeras av en annan klass via `implements`-nyckelordet. 
    
## Operationer
- `?` (ternary conditional operator): `boolean statement ? true result : false result;`