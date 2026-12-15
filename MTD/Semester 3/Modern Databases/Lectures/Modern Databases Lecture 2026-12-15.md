#modern_databases 

```sql
ANALYZE items;
```

```sql
SHOW CONSTRAINTS FROM villagers;
```

```sql
SELECT
	(
		SELECT count(*) FROM items
	)
AS items,
	(
		SELECT count(*) FROM villagers
	)
AS villagers,
	(
		SELECT count(*) FROM villager_furniture
	)
AS villager_furniture;
```

```
 items | villagers | villager_furniture  
--------+-----------+---------------------  
  4456 |       391 |               4804  
(1 row)
```

```sql
SELECT i.name, COUNT(*)
AS owners
FROM villager_furniture vf
JOIN items i ON i.id = vf.item_id
GROUP BY i.id, i.name
ORDER BY owners DESC, i.id
LIMIT 10;
```

```
          name          | owners  
-------------------------+---------  
 cute music player      |     79  
 double sofa            |     48  
 cardboard box          |     47  
 portable record player |     45  
 phonograph             |     41  
 wooden chest           |     39  
 rattan end table       |     37  
 rattan low table       |     35  
 wooden low table       |     35  
 wooden simple bed      |     33  
(10 rows)
```

```SQL
SELECT type,
		COUNT(*) AS n,
		AVG(sell) AS avgSell
FROM items
GROUP BY type
ORDER BY n DESC
LIMIT 5;
```

```
   type    |  n  |        avgsell  
------------+-----+------------------------  
 houseware | 532 | 5274.5545112781954887  
 poster    | 452 | 250.00000000000000000  
 photo     | 391 | 10.000000000000000000  
 misc      | 383 | 5076.6396866840731070  
 other     | 349 | 287.25531914893617021  
(5 rows)
```

``` sql
SELECT type,
		COUNT(*) AS n,
		MIN(sell) AS minSell
FROM items
GROUP BY type
ORDER BY n DESC
LIMIT 5;
```

```
   type    |  n  | minsell  
------------+-----+----------  
 houseware | 532 |    20.0  
 poster    | 452 |   250.0  
 photo     | 391 |    10.0  
 misc      | 383 |    30.0  
 other     | 349 |     0.0  
(5 rows)
```

```sql
ALTER TABLE items
ADD CONSTRAINT
sell_not_negative
CHECK (sell >= 0);
```

```sql
UPDATE items 
SET sell = 100
WHERE id = 717;
```

```sql
UPDATE items 
SET sell = -1
WHERE id = 717;
```

```
ERROR: failed to satisfy CHECK constraint (sell >= 0:::DECIMAL)  
SQLSTATE: 23514  
CONSTRAINT: sell_not_negative
```

```sql
CREATE TABLE visits
(
	id SERIAL PRIMARY KEY,
	villager_id INT NOT NULL REFERENCES villagers(id),
	visitor STRING NOT NULL,
	at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

```sql
INSERT INTO visits(villager_id, visitor) VALUES
(1, 'Mina Gaia' ),
(1, 'Jade Arli'),
(1, 'Florence Meeankar')
RETURNING id;
```

```sql
SHOW RANGES FROM INDEX
villager_furniture@villager_furniture_pkey;
```

```sql
SELECT start_key, end_key, range_id FROM
[
	SHOW RANGES FROM INDEX
	villager_furniture@villager_furniture_pkey
];
```

```sql
ALTER TABLE villager_furniture
SPLIT AT VALUES 
(200);
ALTER TABLE villager_furniture
SPLIT AT VALUES 
(100);
ALTER TABLE villager_furniture
SPLIT AT VALUES 
(67);
```

```sql
SHOW RANGE FROM TABLE
villager_furniture
FOR ROW (1, 0);
```

```sql
SELECT i.name, i.sell
FROM villagers v
JOIN villager_furniture vf
ON vf.villager_id = v.id
JOIN items i 
ON i.id = vf.item_id
WHERE v.name = 'Admiral';
```

```
       name       |  sell  
-------------------+---------  
 clay furnace     |  100.0  
 tape deck        |  725.0  
 kotatsu          |  925.0  
 retro fan        |  525.0  
 wooden end table |  960.0  
 wooden stool     |  480.0  
 floor seat       |  182.0  
 pine bonsai tree | 4200.0  
 rotary phone     |  160.0  
 pendulum clock   |  475.0  
 firewood         |  960.0  
 zen cushion      |  125.0  
(12 rows)
```

```sql
EXPLAIN
SELECT i.name, i.sell
FROM villagers v
JOIN villager_furniture vf
ON vf.villager_id = v.id
JOIN items i 
ON i.id = vf.item_id
WHERE v.name = 'Admiral';
```

```
 distribution: local  
  
 • lookup join  
 │ estimated row count: 12  
 │ table: items@items_pkey  
 │ equality: (item_id) = (id)  
 │ equality cols are key  
 │  
 └── • lookup join  
     │ estimated row count: 12  
     │ table: villager_furniture@villager_furniture_pkey  
     │ equality: (id) = (villager_id)  
     │  
     └── • scan  
           estimated row count: 1 (0.26% of the table; stats collected 6 days ago)  
           table: villagers@villagers_name_key  
           spans: [/'Admiral' - /'Admiral']  
(17 rows)
```

```sql
EXPLAIN SELECT i.name, COUNT(*) AS owners FROM villager_furniture vf 
JOIN items i ON i.id = vf.item_id 
GROUP BY i.id, i.name 
ORDER BY owners DESC, i.id LIMIT 5 ;
```

```
 distribution: local  
  
 • top-k  
 │ estimated row count: 5  
 │ order: -count_rows,+id  
 │ k: 5  
 │  
 └── • group (hash)  
     │ estimated row count: 755  
     │ group by: id  
     │  
     └── • hash join  
         │ estimated row count: 4,805  
         │ equality: (item_id) = (id)  
         │ right cols are key  
         │  
         ├── • scan  
         │     estimated row count: 4,804 (100% of the table; stats collected 6 days ago)  
         │     table: villager_furniture@villager_furniture_pkey  
         │     spans: FULL SCAN  
         │  
         └── • scan  
               estimated row count: 4,456 (100% of the table; stats collected 1 hour ago)  
               table: items@items_pkey  
               spans: FULL SCAN  
  
 index recommendations: 1  
 1. type: index creation  
    SQL command: CREATE INDEX ON catalogue.public.villager_furniture (item_id);  
(29 rows)  
  
Time: 10ms total (execution 9ms / network 0ms)
```

```sql
SELECT name, sell
FROM items
WHERE type = 'houseware'
AND sell > 10000;
```

```
            name            |   sell  
-----------------------------+-----------  
 treadmill                  |  16000.0  
 screen                     |  35000.0  
 hi-fi stereo               |  20500.0  
 billiard table             |  19250.0  
 harp                       |  32500.0  
 kitchen island             |  42500.0  
 moon                       |  12500.0  
 upright piano              |  13250.0  
 sandbox                    |  12000.0  
 server                     |  25000.0  
 soccer goal                |  20000.0  
 synthesizer                |  16500.0  
 tennis table               |  11000.0  
 phone box                  |  12000.0  
 deluxe washer              |  19000.0  
 lunar lander               |  16250.0  
 rocket                     |  20000.0  
 lunar rover                |  12580.0  
 satellite                  |  16250.0  
 flying saucer              |  15000.0  
 cello                      |  32500.0  
 teacup ride                |  25000.0  
 robot hero                 | 250000.0  
 golf bag                   |  13500.0  
 electric guitar            |  17750.0  
 claw-foot tub              |  15750.0  
 electric bass              |  20500.0  
 whirlpool bath             |  32500.0  
 grand piano                |  65000.0  
 solar panel                |  20000.0  
 lighthouse                 |  25000.0  
 parabolic antenna          |  20000.0  
 iron frame                 |  15000.0  
 playground gym             |  15000.0  
 golden toilet              |  60000.0  
 golden seat                |  50000.0  
 iron shelf                 |  10500.0  
 park clock                 |  12000.0  
 pool                       |  25000.0  
 open-frame kitchen         |  35000.0  
 system kitchen             |  32500.0  
 antique clock              |  11000.0  
 shell arch                 |  12360.0  
 shell bed                  |  10200.0  
 shower booth               |  27500.0  
 fire pit                   |  24000.0  
 double-door refrigerator   |  15000.0  
 cotton-candy stall         |  15000.0  
 monster statue             |  25000.0  
 crewed spaceship           |  20000.0  
 Aries rocking chair        |  12125.0  
 Virgo harp                 |  22050.0  
 Aquarius urn               |  22125.0  
 Capricorn ornament         |  22650.0  
 Cancer table               |  21975.0  
 Gemini closet              |  22200.0  
 Taurus bathtub             |  12350.0  
 Pisces lamp                |  22050.0  
 ocean sunfish model        |  12000.0  
 grand Q. A. birdwing model |  12000.0  
 grand b. dragonfly model   |  13500.0  
 silo                       |  13920.0  
 trophy case                |  33690.0  
 wind turbine               |  20000.0  
 imperial dining table      |  18250.0  
 elaborate kimono stand     |  55000.0  
 fountain                   |  11700.0  
 arcade fighting game       |  16000.0  
 arcade combat game         |  16000.0  
 arcade mahjong game        |  16000.0  
 golden casket              |  80000.0  
 stone arch                 |  13500.0  
 street piano               |  26755.0  
 wedding pipe organ         |  25000.0  
(74 rows)  
  
Time: 13ms total (execution 13ms / network 0ms)
```

```sql
EXPLAIN
SELECT name, sell
FROM items
WHERE type = 'houseware'
AND sell > 10000;
```

```
---------------------------------------------------------------------------------------  
 distribution: local  
  
 • filter  
 │ estimated row count: 171  
 │ filter: (type = 'houseware') AND (sell > 10000)  
 │  
 └── • scan  
       estimated row count: 4,456 (100% of the table; stats collected 1 hour ago)  
       table: items@items_pkey  
       spans: FULL SCAN  
  
 index recommendations: 1  
 1. type: index creation  
    SQL command: CREATE INDEX ON catalogue.public.items (type, sell) STORING (name);  
(14 rows)  
  
Time: 2ms total (execution 2ms / network 0ms)
```

```sql
SELECT * FROM VILLAGERS
WHERE species = 'Bird'
AND birthday_month > 2;
```

```
 id  |  name   | species | personality | birthday_month | birthday_day  
------+---------+---------+-------------+----------------+---------------  
  10 | Anchovy | Bird    | Lazy        |              3 |            4  
 180 | Jacob   | Bird    | Lazy        |              8 |           24  
 181 | Jacques | Bird    | Smug        |              6 |           22  
 183 | Jay     | Bird    | Jock        |              7 |           17  
 215 | Lucha   | Bird    | Smug        |             12 |           12  
 235 | Midge   | Bird    | Normal      |              3 |           12  
 272 | Peck    | Bird    | Jock        |              7 |           25  
 282 | Piper   | Bird    | Peppy       |              4 |           18  
 308 | Robin   | Bird    | Snooty      |             12 |            4  
 337 | Sparro  | Bird    | Jock        |             11 |           20  
 369 | Twiggy  | Bird    | Peppy       |              7 |           13  
(11 rows)  
  
Time: 1ms total (execution 1ms / network 0ms)
```

```sql
EXPLAIN
SELECT * FROM VILLAGERS
WHERE species = 'Bird'
AND birthday_month > 2;
```

```
                                                              info  
-----------------------------------------------------------------------------------------------------------------------------------  
 distribution: local  
  
 • filter  
 │ estimated row count: 9  
 │ filter: (species = 'Bird') AND (birthday_month > 2)  
 │  
 └── • scan  
       estimated row count: 391 (100% of the table; stats collected 6 days ago)  
       table: villagers@villagers_pkey  
       spans: FULL SCAN  
  
 index recommendations: 1  
 1. type: index creation  
    SQL command: CREATE INDEX ON catalogue.public.villagers (species, birthday_month) STORING (name, personality, birthday_day);  
(14 rows)  
  
Time: 2ms total (execution 1ms / network 0ms)
```