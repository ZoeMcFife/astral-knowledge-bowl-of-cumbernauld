#mongodb #modern_databases 

- ***Name:*** Zoe McFife
- ***Legal Name and Student NR:*** Bunea, S2510238021
- ***Time Spent***: 03:09:23

<hr>

# Three Reports
## Report 1 — Rich Species
### Pipeline

```php
echo "Report 1\n";  
echo "For every species: the total sell value of all furniture its villagers own, and how many ownerships that is. The five richest species, richest first. (Ownerships are the furniture arrays; prices are in items.)\n";  
echo "\n";  
  
$rep1 = $villagers->aggregate  
(  
  [  
      [  
        '$lookup' =>  
        [  
            'from' => 'items',  
            'localField' => 'furniture',  
            'foreignField' => '_id',  
            'as' => 'furnitureItems',  
        ]  
      ],  
      [  
          '$group' =>  
          [  
              '_id' => '$species',  
              'furniture_owned' => ['$sum' => ['$size' => '$furniture']],  
              'furniture_value' => ['$sum' => ['$sum' => '$furnitureItems.sell']],  
          ]  
      ],  
      [  
          '$sort' =>  
          [  
              'furniture_value' => -1  
          ]  
      ],  
      [  
          '$limit' => 5  
      ]  
  ]  
);  
  
foreach ($rep1 as $item)  
{  
    echo $item['_id'] . " ---- Furniture owned: " . $item['furniture_owned'] . " ---- Value: " . $item['furniture_value'] . " Bells" . "\n";  
}  
  
echo "\n";
```
### Output

```shell
Report 1
For every species: the total sell value of all furniture its villagers own, and how many ownerships that is. The five richest species, richest first. (Ownerships are the furniture arrays; prices are in items.)

Cat ---- Furniture owned: 258 ---- Value: 995712 Bells
Pig ---- Furniture owned: 207 ---- Value: 868087 Bells
Frog ---- Furniture owned: 223 ---- Value: 791324 Bells
Horse ---- Furniture owned: 200 ---- Value: 785031 Bells
Duck ---- Furniture owned: 201 ---- Value: 727564 Bells
```
### SQL

The SQL query for this would have needs to sum up the count of furniture ids and sum the sell values, join the `villager`, `villager_species`, `furniture_villager` , `item` tables together then group by `species_id`, order and limit as usual.
## Report 2 — Materials
### Pipeline

```php
echo "Report 2\n";  
echo "For every recipe material: how many recipes use it, and the name of one item that is crafted with it. The five most used materials. (Recipes are embedded in the items that have one, as recipe.materials.)\n";  
echo "\n";  
  
$rep2 = $items->aggregate  
([  
    [  
        '$match' =>  
        [  
            'recipe' =>  
            [  
                '$exists' => true  
            ]  
        ]  
    ],  
    [  
      '$unwind' => '$recipe.materials'  
    ],  
    [  
        '$group' =>  
        [  
            '_id' => '$recipe.materials.item',  
            'used_in_recipe' => ['$sum' => 1],  
            'used_to_make' => ['$addToSet' => '$name'],  
        ]  
    ],  
    [  
        '$sort' => ['used_in_recipe' => -1],  
    ],  
    [  
        '$limit' => 5  
    ]  
]);
  
foreach ($rep2 as $item)  
{  
    echo $item['_id'] . " ---- " . $item['used_in_recipe'] . " ---- Used for: " . implode(', ', (array) $item['used_to_make']) .  "\n";  
}  
  
echo "\n";
```
### Output

```shell
Report 2
For every recipe material: how many recipes use it, and the name of one item that is crafted with it. The five most used materials. (Recipes are embedded in the items that have one, as recipe.materials.)

Report 2
For every recipe material: how many recipes use it, and the name of one item that is crafted with it. The five most used materials. (Recipes are embedded in the items that have one, as recipe.materials.)

iron nugget ---- 101 ---- Used for: iron garden chair, ironwood chair, iron armor, barbed-wire fence, wedding fence, axe, crest doorplate, ironwood clock, astronaut suit, barbell, mini DIY workbench, space shuttle, frying pan, shell speaker, iron fence, iron closet, jail bars, standard umbrella stand, iron-and-stone fence, shovel, iron hanger stand, ironwood cart, ironwood low table, windflower fan, ironwood DIY workbench, ironwood table, wooden table mirror, rope fence, DIY workbench, natural square table, lily record player, net, lunar rover, wooden bucket, ironwood dresser, iron shelf, sauna heater, wooden toolbox, kettlebell, iron wand, cosmos shower, watering can, armor shoes, hanging terrarium, iron garden bench, iron frame, iron doorplate, iron wall lamp, zen fence, illuminated tree, kettle bathtub, natural garden chair, recycled-can thumb piano, garden bench, fishing rod, golden gears, iron wall rack, steel flooring, key holder, plain sink, cherry speakers, garden wagon, ironwood bed, gong, acoustic guitar, log wall-mounted clock, manhole cover, natural garden table, ironwood cupboard, satellite, crewed spaceship, trophy case, robot hero, wooden full-length mirror, knight's helmet, brick oven, rocket, campsite construction kit, illuminated reindeer, illuminated present, ironwood kitchenette, lunar lander, flying saucer, terrarium, wooden-block stereo, iron worktable, bamboo speaker, wooden-block wall clock, barrel, fountain, hearth, butter churn, silo, iron garden table, juicy-apple TV, water pump, star clock, drinking fountain, simple DIY workbench, cutting board, steel-frame wall
wood ---- 95 ---- Used for: wooden chest, ironwood dresser, brick oven, palm-tree lamp, pear wardrobe, sauna heater, ironwood cupboard, swinging bench, tiny library, big festive tree, wooden full-length mirror, log stool, doghouse, wooden stool, campsite construction kit, timber doorplate, wild-wood wall, gong, modern wood wall, ringtoss, sakura-wood flooring, garden wagon, ironwood bed, mountain standee, orange end table, plain sink, key holder, plain wooden shop sign, rose bed, sleigh, apple chair, stall, butter churn, beekeeper's hive, ironwood chair, mush table, wooden wardrobe, tree standee, magazine rack, ladder, jungle wall, bamboo noodle slide, firewood, rocking chair, stone axe, wooden mini table, ironwood kitchenette, wooden fish, wooden-mosaic wall, brick well, barrel, festive tree, wooden chair, bonfire, hedge standee, paw-print doorplate, bonsai shelf, sakura-wood wall, wooden low table, wooden simple bed, ironwood DIY workbench, wooden bookshelf, wooden table mirror, ironwood low table, ironwood table, ironwood cart, leaf stool, wooden table, imperial fence, grass standee, corral fence, axe, ironwood clock, autumn wall, forest wall, mini DIY workbench, birdhouse, peach chair, wooden end table, dark wooden-mosaic wall, log pack, kettle bathtub, log stakes, vertical-board fence, orange wall-mounted clock, birdcage, garden bench, wooden double bed, recycled-can thumb piano, wooden bucket, wooden waste bin, lily record player, straw fence, DIY workbench, tiki torch
star fragment ---- 53 ---- Used for: hyacinth wand, sci-fi wall, rocket, lunar lander, rose wand, Libra scale, starry wall, Aries rocking chair, flying saucer, crewed spaceship, satellite, shell wand, Cancer table, tulip wand, starry-sky wall, lunar surface, star pochette, galaxy flooring, star head, Gemini closet, ice wand, space shuttle, bamboo wand, cherry-blossom wand, Pisces lamp, golden wand, wand, asteroid, sci-fi flooring, wedding wand, Sagittarius arrow, starry garland, tree-branch wand, windflower wand, astronaut suit, Scorpio lamp, Capricorn ornament, star clock, nova light, star wand, iron wand, pansy wand, cosmos wand, lily wand, Aquarius urn, mushroom wand, lunar rover, moon, Bunny Day wand, crescent-moon chair, Taurus bathtub, Leo sculpture, Virgo harp
hardwood ---- 49 ---- Used for: log round table, cherry-blossom bonsai, country fence, ukulele, cherry-blossom-trees wall, clackercart, angled signpost, silo, hearth, tree's bounty little tree, log decorative shelves, DIY workbench, log dining table, natural square table, traditional balancing toy, slingshot, boomerang, wooden-plank sign, pansy table, blossom-viewing lantern, ladder, log garden lounge, cutting board, cabin wall, signpost, simple DIY workbench, wild log bench, jungle wall, destinations signpost, stacked-wood wall, festive top set, spiky fence, flimsy shovel, mini DIY workbench, barbed-wire fence, natural garden chair, log bed, log chair, modern wood wall, log wall-mounted clock, tea table, log pack, campsite construction kit, doghouse, music stand, trophy case, wooden-knot wall, log bench, natural garden table
softwood ---- 49 ---- Used for: ladder, birdhouse, tree standee, peach surprise box, simple wooden fence, jungle wall, old-fashioned washtub, wedding fence, destinations signpost, decoy duck, flimsy watering can, modern wood wall, vaulting pole, signpost, woodland wall, wooden-block stereo, tulip surprise box, lattice fence, wooden-block chest, bamboo drum, wooden-block toy, wooden-block wall clock, rocking horse, DIY workbench, hedge standee, rocking chair, wooden-block table, wooden toolbox, wooden-block bookshelf, campsite construction kit, bone doorplate, mountain standee, swinging bench, pear bed, clackercart, wooden-block stool, brown herringbone wall, imperial fence, wooden-block bed, acoustic guitar, angled signpost, matryoshka, wooden-block bench, deer decoration, ringtoss, mini DIY workbench, chocolate herringbone wall, grass standee, wooden-block chair
```
### SQL

This SQL query would involve joining `item`, `recipe_material`, `recipe`, `recipe_item`, grouping by material_id and doing some counts for the recipe ids, and a group_concat to get a list of the items used, (at least, if you want a output similiar to the top, wouldnt do it like this if i needed the individual items, etc etc, it all depends) and an order and limit at the end.
## Report 3 — Collectors
### Pipeline#

```php
echo "Report 3\n";  
echo "Villagers grouped by how many items they own: 0 to 9, 10 to 14, 15 to 19, 20 and more. Per group the count and three example names. One stage does the grouping.\n";  
echo "\n";  
  
$rep3 = $villagers->aggregate  
([  
    [  
        '$match' =>  
        [  
            'furniture' =>  
            [  
                '$exists' => true  
            ]  
        ]  
    ],  
    [  
        '$bucket' =>  
        [  
            'groupBy' => ['$sum' => ['$size' => '$furniture']],  
            'boundaries' => [0, 10, 15, 20],  
            'default' => 'More than 20',  
            'output' =>  
            [  
                'n' => [ '$sum' => 1 ],  
                'examples' =>  
                [  
                    '$firstN' =>  
                    [  
                        'n' => 3,  
                        'input' => '$name'  
                    ]  
                ]  
            ]  
        ]  
    ]  
]);  
  
  
foreach ($rep3 as $row)  
{  
    if ($row['_id'] === 'More than 20')  
    {  
        $range = "20 or more";  
    }  
    else  
    {  
        $range = $row['_id'] . "+";  
    }  
  
    echo $range . " furniture ---- Villagers: " . $row['n']  
        . " ---- Examples: " . implode(", ", $row['examples']->getArrayCopy())  
        . "\n";  
}  
  
echo "\n";
```
### Output

```shell
Report 3
Villagers grouped by how many items they own: 0 to 9, 10 to 14, 15 to 19, 20 and more. Per group the count and three example names. One stage does the grouping.

0+ furniture ---- Villagers: 66 ---- Examples: Ankha, Becky, Biff
10+ furniture ---- Villagers: 244 ---- Examples: Admiral, Agent S, Agnes
15+ furniture ---- Villagers: 70 ---- Examples: Anicotti, Apple, Barold
20 or more furniture ---- Villagers: 12 ---- Examples: Bea, Carrie, Cesar
```
### SQL

Not sure how i would do it with just one SQL query atm, but I would do a query per bucket where i select the ranges with a having clause after joining the required tables. 
# Explain – Before & After

```js
db.villagers.find({ "birthday.month": 10 }).sort({ name: 1 })
```
## explain

```js
db.villagers.find({ "birthday.month": 10 }).sort({ name: 1 }).explain("executionStats")
```

```js
rs0 [direct: primary] catalogue> db.villagers.find({ "birthday.month": 10 }).sort({ name: 1 }).explain("executionStats")
{
  explainVersion: '1',
  queryPlanner: {
    namespace: 'catalogue.villagers',
    parsedQuery: { 'birthday.month': { '$eq': 10 } },
    indexFilterSet: false,
    queryHash: '71AE9E14',
    planCacheShapeHash: '71AE9E14',
    planCacheKey: '093AEADA',
    optimizationTimeMillis: 0,
    maxIndexedOrSolutionsReached: false,
    maxIndexedAndSolutionsReached: false,
    maxScansToExplodeReached: false,
    prunedSimilarIndexes: false,
    winningPlan: {
      isCached: false,
      stage: 'SORT',
      sortPattern: { name: 1 },
      memLimit: 104857600,
      type: 'simple',
      inputStage: {
        stage: 'COLLSCAN',
        filter: { 'birthday.month': { '$eq': 10 } },
        direction: 'forward'
      }
    },
    rejectedPlans: []
  },
  executionStats: {
    executionSuccess: true,
    nReturned: 37,
    executionTimeMillis: 1,
    totalKeysExamined: 0,
    totalDocsExamined: 392,
    executionStages: {
      isCached: false,
      stage: 'SORT',
      nReturned: 37,
      executionTimeMillisEstimate: 0,
      works: 431,
      advanced: 37,
      needTime: 393,
      needYield: 0,
      saveState: 0,
      restoreState: 0,
      isEOF: 1,
      sortPattern: { name: 1 },
      memLimit: 104857600,
      type: 'simple',
      totalDataSizeSorted: 18134,
      usedDisk: false,
      spills: 0,
      spilledRecords: 0,
      spilledBytes: 0,
      spilledDataStorageSize: 0,
      inputStage: {
        stage: 'COLLSCAN',
        filter: { 'birthday.month': { '$eq': 10 } },
        nReturned: 37,
        executionTimeMillisEstimate: 0,
        works: 393,
        advanced: 37,
        needTime: 355,
        needYield: 0,
        saveState: 0,
        restoreState: 0,
        isEOF: 1,
        direction: 'forward',
        docsExamined: 392
      }
    }
  },
  queryShapeHash: '4A6B6F53B60A1629F24D2159B740CD4DB4FA278EB187F722CE3EC9662CBA3DDC',
  command: {
    find: 'villagers',
    filter: { 'birthday.month': 10 },
    sort: { name: 1 },
    '$db': 'catalogue'
  },
  serverInfo: {
    host: 'faaa219c3f92',
    port: 27017,
    version: '8.2.12',
    gitVersion: '0f912e80210b8fdfdcec618b14b6c0fced055cb8'
  },
  serverParameters: {
    internalQueryFacetBufferSizeBytes: 104857600,
    internalQueryFacetMaxOutputDocSizeBytes: 104857600,
    internalLookupStageIntermediateDocumentMaxSizeBytes: 104857600,
    internalDocumentSourceGroupMaxMemoryBytes: 104857600,
    internalQueryMaxBlockingSortMemoryUsageBytes: 104857600,
    internalQueryProhibitBlockingMergeOnMongoS: 0,
    internalQueryMaxAddToSetBytes: 104857600,
    internalDocumentSourceSetWindowFieldsMaxMemoryBytes: 104857600,
    internalQueryFrameworkControl: 'trySbeRestricted',
    internalQueryPlannerIgnoreIndexWithCollationForRegex: 1
  },
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1797003752, i: 1 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1797003752, i: 1 })
}
```
## Index

```js
db.villagers.createIndex
(
	{
		"birthday.month": 1,
		name: 1
	}
)
```

```js
rs0 [direct: primary] catalogue> db.villagers.find({ "birthday.month": 10 }).sort({ name: 1 }).explain("executionStats")
{
  explainVersion: '1',
  queryPlanner: {
    namespace: 'catalogue.villagers',
    parsedQuery: { 'birthday.month': { '$eq': 10 } },
    indexFilterSet: false,
    queryHash: '71AE9E14',
    planCacheShapeHash: '71AE9E14',
    planCacheKey: 'C7F0162E',
    optimizationTimeMillis: 0,
    maxIndexedOrSolutionsReached: false,
    maxIndexedAndSolutionsReached: false,
    maxScansToExplodeReached: false,
    prunedSimilarIndexes: false,
    winningPlan: {
      isCached: false,
      stage: 'FETCH',
      inputStage: {
        stage: 'IXSCAN',
        keyPattern: { 'birthday.month': 1, name: 1 },
        indexName: 'birthday.month_1_name_1',
        isMultiKey: false,
        multiKeyPaths: { 'birthday.month': [], name: [] },
        isUnique: false,
        isSparse: false,
        isPartial: false,
        indexVersion: 2,
        direction: 'forward',
        indexBounds: {
          'birthday.month': [ '[10, 10]' ],
          name: [ '[MinKey, MaxKey]' ]
        }
      }
    },
    rejectedPlans: []
  },
  executionStats: {
    executionSuccess: true,
    nReturned: 37,
    executionTimeMillis: 0,
    totalKeysExamined: 37,
    totalDocsExamined: 37,
    executionStages: {
      isCached: false,
      stage: 'FETCH',
      nReturned: 37,
      executionTimeMillisEstimate: 0,
      works: 38,
      advanced: 37,
      needTime: 0,
      needYield: 0,
      saveState: 0,
      restoreState: 0,
      isEOF: 1,
      docsExamined: 37,
      alreadyHasObj: 0,
      inputStage: {
        stage: 'IXSCAN',
        nReturned: 37,
        executionTimeMillisEstimate: 0,
        works: 38,
        advanced: 37,
        needTime: 0,
        needYield: 0,
        saveState: 0,
        restoreState: 0,
        isEOF: 1,
        keyPattern: { 'birthday.month': 1, name: 1 },
        indexName: 'birthday.month_1_name_1',
        isMultiKey: false,
        multiKeyPaths: { 'birthday.month': [], name: [] },
        isUnique: false,
        isSparse: false,
        isPartial: false,
        indexVersion: 2,
        direction: 'forward',
        indexBounds: {
          'birthday.month': [ '[10, 10]' ],
          name: [ '[MinKey, MaxKey]' ]
        },
        keysExamined: 37,
        seeks: 1,
        dupsTested: 0,
        dupsDropped: 0
      }
    }
  },
  queryShapeHash: '4A6B6F53B60A1629F24D2159B740CD4DB4FA278EB187F722CE3EC9662CBA3DDC',
  command: {
    find: 'villagers',
    filter: { 'birthday.month': 10 },
    sort: { name: 1 },
    '$db': 'catalogue'
  },
  serverInfo: {
    host: 'faaa219c3f92',
    port: 27017,
    version: '8.2.12',
    gitVersion: '0f912e80210b8fdfdcec618b14b6c0fced055cb8'
  },
  serverParameters: {
    internalQueryFacetBufferSizeBytes: 104857600,
    internalQueryFacetMaxOutputDocSizeBytes: 104857600,
    internalLookupStageIntermediateDocumentMaxSizeBytes: 104857600,
    internalDocumentSourceGroupMaxMemoryBytes: 104857600,
    internalQueryMaxBlockingSortMemoryUsageBytes: 104857600,
    internalQueryProhibitBlockingMergeOnMongoS: 0,
    internalQueryMaxAddToSetBytes: 104857600,
    internalDocumentSourceSetWindowFieldsMaxMemoryBytes: 104857600,
    internalQueryFrameworkControl: 'trySbeRestricted',
    internalQueryPlannerIgnoreIndexWithCollationForRegex: 1
  },
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1797004016, i: 5 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1797004016, i: 5 })
}
```
## Two sentences

> In two sentences: why does {name: 1, "birthday.month": 1} not do the same job? (Try it if you like.)

The first index makes it easy for MongoDB to immediately access all the names where birthday month is 10. The second one one sort by names first, so MongoDB would have to search through all the names first instead of just jumping to the correct birthday month.
## Drop

```js
db.villagers.dropIndexes()
```
# Validation

I will be using my islands from A01. 

Here’s an example island:

```js
  {
    _id: ObjectId('6ad49071cf1e88512b0e50c7'),
    islandName: 'Tiny Island',
    owner: 'Priya Pancake',
    hemisphere: 'north',
    creationDate: ISODate('2026-10-18T09:25:05.981Z'),
    residents: [
      { villagerName: 'Buzz', villagerId: 65 },
      { villagerName: 'Lolly', villagerId: 212 },
      { villagerName: 'Julian', villagerId: 189 },
      { villagerName: 'Chrissy', villagerId: 85 },
      { villagerName: 'Dom', villagerId: 117 },
      { villagerName: 'Iggly', villagerId: 178 },
      { villagerName: 'Tammi', villagerId: 354 },
      { villagerName: 'Queenie', villagerId: 295 },
      { villagerName: 'Genji', villagerId: 153 }
    ],
    inventory: [
      { itemId: 5336, itemName: "wizard's cap", count: 23 },
      { itemId: 920, itemName: 'coffee grinder', count: 21 },
      { itemId: 5059, itemName: 'pink-paint flooring', count: 19 },
      { itemId: 6691, itemName: "Baabara's photo", count: 30 },
      { itemId: 4470, itemName: 'baby romper', count: 14 },
      { itemId: 10537, itemName: "Pashmina's poster", count: 15 },
      { itemId: 4099, itemName: 'formal paper', count: 26 },
      { itemId: 4912, itemName: 'blue honeycomb-tile wall', count: 25 },
      { itemId: 4729, itemName: 'striped maxi dress', count: 17 },
      { itemId: 4932, itemName: 'dark-chocolate wall', count: 10 },
      { itemId: 3577, itemName: "pharaoh's outfit", count: 20 },
      { itemId: 5008, itemName: 'sidewalk flooring', count: 20 },
      { itemId: 20, itemName: 'perfect painting', count: 15 }
    ]
  }
```

My Database is filled with a lot of randomly generated islands already, so I won’t create any more unless needed for testing.
## JSON Schema
*These are soooo fun to write…*

```json
db.runCommand
({
	collMod: 'islands',
	validator: 
	{
		$jsonSchema:
		{
			bsonType: 'object',
			required: ['islandName', 'owner', 'hemisphere', 'creationDate'],
			properties:
			{
				_id:
				{
					bsonType: 'objectId'
				},
				islandName:
				{
					bsonType: 'string',
					minLength: 1,
				},
				owner:
				{
					bsonType: 'string',
					minLength: 1,
				},
				nativeFruit:
				{
					bsonType: 'string',
					minLength: 1,
				},
				hemisphere:
				{
					enum: ['north', 'south'],
				},
				creationDate:
				{
					bsonType: 'date',
				},
				residents:
				{
					bsonType: 'array',
					minItems: 1,
					maxItems: 10,
					items:
					{
						bsonType: 'object',
						required: ['villagerName', 'villagerId'],
						properties:
						{
							villagerName:
							{
								bsonType: 'string',
								minLength: 1
							},
							villagerId:
							{
								bsonType: 'int',
								minimum: 0
							}
						}
					}
				},
				inventory:
				{
					bsonType: 'array',
					minItems: 1,
					items:
					{
						bsonType: 'object',
						required: ['itemId', 'itemName', 'count'],
						properties:
						{
							itemId:
							{
								bsonType: 'int',
								minimum: 0
							},
							itemName:
							{
								bsonType: 'string',
								minLength: 1
							},
							count:
							{
								bsonType: 'int',
								minimum: 1
							}
						}
					}
				}
			}
		}
	}
})
```

## Example Inserts

### Invalid

```js
db.islands.insertOne
({
	islandName: '',
	hemisphere: 'east',
	creationDate: '2026-10-18',
	residents: [],
	inventory:
	[
		{
			itemId: 717,
			itemName: 'clay furnace',
			count: 0
		}
	]
});
```

```js
MongoServerError: Document failed validation
Additional information: {
  failingDocumentId: ObjectId('6b1c20dc7188fa2501c41e16'),
  details: {
    operatorName: '$jsonSchema',
    schemaRulesNotSatisfied: [
      {
        operatorName: 'properties',
        propertiesNotSatisfied: [
          {
            propertyName: 'islandName',
            details: [
              {
                operatorName: 'minLength',
                specifiedAs: { minLength: 1 },
                reason: 'specified string length was not satisfied',
                consideredValue: ''
              }
            ]
          },
          {
            propertyName: 'hemisphere',
            details: [
              {
                operatorName: 'enum',
                specifiedAs: { enum: [ 'north', 'south' ] },
                reason: 'value was not found in enum',
                consideredValue: 'east'
              }
            ]
          },
          {
            propertyName: 'creationDate',
            details: [
              {
                operatorName: 'bsonType',
                specifiedAs: { bsonType: 'date' },
                reason: 'type did not match',
                consideredValue: '2026-10-18',
                consideredType: 'string'
              }
            ]
          },
          {
            propertyName: 'residents',
            details: [
              {
                operatorName: 'minItems',
                specifiedAs: { minItems: 1 },
                reason: 'array did not match specified length',
                consideredValue: [],
                numberOfItems: 0
              }
            ]
          },
          {
            propertyName: 'inventory',
            details: [
              {
                operatorName: 'items',
                reason: 'At least one item did not match the sub-schema',
                itemIndex: 0,
                details: [
                  {
                    operatorName: 'properties',
                    propertiesNotSatisfied: [
                      {
                        propertyName: 'count',
                        details: [
                          {
                            operatorName: 'minimum',
                            specifiedAs: { minimum: 1 },
                            reason: 'comparison failed',
                            consideredValue: 0
                          }
                        ]
                      }
                    ]
                  }
                ]
              }
            ]
          }
        ]
      },
      {
        operatorName: 'required',
        specifiedAs: {
          required: [ 'islandName', 'owner', 'hemisphere', 'creationDate' ]
        },
        missingProperties: [ 'owner' ]
      }
    ]
  }
}
```
### Valid

```js
db.islands.insertOne
({
	islandName: 'Soggy Waffle Atoll',
	owner: 'Sir Reginald Splashington III',
	hemisphere: 'south',
	creationDate: new Date(),
	residents:
	[
		{
			villagerName: 'Ankha',
			villagerId: 13
		},
		{
			villagerName: 'Apollo',
			villagerId: 17
		},
		{
			villagerName: 'Audie',
			villagerId: 20
		}
	],
	inventory:
	[
		{
			itemId: 717,
			itemName: 'clay furnace',
			count: 99
		},
		{
			itemId: 4046,
			itemName: 'rattan end table',
			count: 12
		},
		{
			itemId: 5773,
			itemName: 'drinking-straw glasses',
			count: 1
		}
	]
});
```

```js
rs0 [direct: primary] catalogue> db.islands.insertOne
| ({
|       islandName: 'Soggy Waffle Atoll',
|       owner: 'Sir Reginald Splashington III',
|       hemisphere: 'south',
|       creationDate: new Date(),
|       residents:
|       [
|               {
|                       villagerName: 'Ankha',
|                       villagerId: 13
|               },
|               {
|                       villagerName: 'Apollo',
|                       villagerId: 17
|               },
|               {
|                       villagerName: 'Audie',
|                       villagerId: 20
|               }
|       ],
|       inventory:
|       [
|               {
|                       itemId: 717,
|                       itemName: 'clay furnace',
|                       count: 99
|               },
|               {
|                       itemId: 4046,
|                       itemName: 'rattan end table',
|                       count: 12
|               },
|               {
|                       itemId: 5773,
|                       itemName: 'drinking-straw glasses',
|                       count: 1
|               }
|       ]
| });
{
  acknowledged: true,
  insertedId: ObjectId('6b1c225a7188fa2501c41e17')
}
```

## Version 2

Version that accepts schema version 1 and version 2 documents-

```js
db.runCommand
({
	collMod: 'islands',
	validator: 
	{
		$jsonSchema:
		{
			bsonType: 'object',
			required: ['islandName', 'owner', 'hemisphere', 'creationDate'],
			properties:
			{
				_id:
				{
					bsonType: 'objectId'
				},
				islandName:
				{
					bsonType: 'string',
					minLength: 1,
				},
				owner:
				{
					bsonType: 'string',
					minLength: 1,
				},
				hemisphere:
				{
					enum: ['north', 'south'],
				},
				creationDate:
				{
					bsonType: 'date',
				},
				residents:
				{
					bsonType: 'array',
					minItems: 1,
					maxItems: 10,
					items:
					{
						bsonType: 'object',
						required: ['villagerName', 'villagerId'],
						properties:
						{
							villagerName:
							{
								bsonType: 'string',
								minLength: 1
							},
							villagerId:
							{
								bsonType: 'int',
								minimum: 0
							}
						}
					}
				},
				inventory:
				{
					bsonType: 'array',
					minItems: 1,
					items:
					{
						bsonType: 'object',
						required: ['itemId', 'itemName', 'count'],
						properties:
						{
							itemId:
							{
								bsonType: 'int',
								minimum: 0
							},
							itemName:
							{
								bsonType: 'string',
								minLength: 1
							},
							count:
							{
								bsonType: 'int',
								minimum: 1
							}
						}
					}
				}
			},
			oneOf:
			[
				{
					not: { required: ['schemaVersion'] },
					properties:
					{
						nativeFruit:
						{
							bsonType: 'string',
							minLength: 1,
						}
					}
				},
				{
					required: ['schemaVersion', 'status'],
					properties:
					{
						schemaVersion: 
						{
							enum: [2]
						},
						fruits:
						{
							bsonType: 'array',
							items:
							{
								bsonType: 'string'
							}						
						},
						status:
						{
							enum: ['active', 'archived']
						}
					}
				}
			]
		}
	}
})
```

### Migration

```js
db.islands.updateMany
(
	{
		schemaVersion: { $exists: false },
	},
	[
		{
			$set:
			{
				schemaVersion: 2,
				status:
				{
					$cond:
					[
						{
							$and:
							[
								{ $eq: [{ $size: { $ifNull: ['$residents', []] } }, 0] },
								{ $eq: [{ $size: { $ifNull: ['$inventory', []] } }, 0] }
							]
						},
					'archived',
					'active'
					]
				},
				fruits:
				{
					$cond:
					[
						{ $eq: [{ $type: '$nativeFruit' }, 'string'] },
						['$nativeFruit'],
						[]
					]
				}
			}
		},
		{
			$unset: 'nativeFruit'
		}
	]
)
```

```js
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 31,
  modifiedCount: 31,
  upsertedCount: 0
}
```

## Narrow Validator

```js
db.runCommand
({
	collMod: 'islands',
	validator: 
	{
		$jsonSchema:
		{
			bsonType: 'object',
			required: ['schemaVersion', 'status', 'islandName', 'owner', 'hemisphere', 'creationDate'],
			properties:
			{
				_id:
				{
					bsonType: 'objectId'
				},
				schemaVersion: 
				{
					enum: [2]
				},
				fruits:
				{
					bsonType: 'array',
					items:
					{
						bsonType: 'string'
					}						
				},
				status:
				{
					enum: ['active', 'archived']
				},
				islandName:
				{
					bsonType: 'string',
					minLength: 1,
				},
				owner:
				{
					bsonType: 'string',
					minLength: 1,
				},
				hemisphere:
				{
					enum: ['north', 'south'],
				},
				creationDate:
				{
					bsonType: 'date',
				},
				residents:
				{
					bsonType: 'array',
					minItems: 1,
					maxItems: 10,
					items:
					{
						bsonType: 'object',
						required: ['villagerName', 'villagerId'],
						properties:
						{
							villagerName:
							{
								bsonType: 'string',
								minLength: 1
							},
							villagerId:
							{
								bsonType: 'int',
								minimum: 0
							}
						}
					}
				},
				inventory:
				{
					bsonType: 'array',
					minItems: 1,
					items:
					{
						bsonType: 'object',
						required: ['itemId', 'itemName', 'count'],
						properties:
						{
							itemId:
							{
								bsonType: 'int',
								minimum: 0
							},
							itemName:
							{
								bsonType: 'string',
								minLength: 1
							},
							count:
							{
								bsonType: 'int',
								minimum: 1
							}
						}
					}
				}
			}
		}
	}
})
```

## Experiments

Inserting V1 document:

```js
db.islands.insertOne
({
	islandName: 'I am so tired',
	owner: 'Faegept!',
	hemisphere: 'south',
	creationDate: new Date(),
	nativeFruit: 'Onion',
	residents:
	[
		{
			villagerName: 'Ankha',
			villagerId: 13
		},
		{
			villagerName: 'Apollo',
			villagerId: 17
		},
		{
			villagerName: 'Audie',
			villagerId: 20
		}
	],
	inventory:
	[
		{
			itemId: 717,
			itemName: 'clay furnace',
			count: 99
		},
		{
			itemId: 4046,
			itemName: 'rattan end table',
			count: 12
		},
		{
			itemId: 5773,
			itemName: 'drinking-straw glasses',
			count: 1
		}
	]
});
```

```js
MongoServerError: Document failed validation
Additional information: {
  failingDocumentId: ObjectId('6b1c2aa39fe8f2926f82534b'),
  details: {
    operatorName: '$jsonSchema',
    schemaRulesNotSatisfied: [
      {
        operatorName: 'required',
        specifiedAs: {
          required: [
            'schemaVersion',
            'status',
            'islandName',
            'owner',
            'hemisphere',
            'creationDate'
          ]
        },
        missingProperties: [ 'schemaVersion', 'status' ]
      }
    ]
  }
}
```

V2 without status

```js
db.islands.insertOne
({
    islandName: 'Sunny Cay 2',
    owner: 'Jade Roberts',
    hemisphere: 'north',
    creationDate: ISODate('2026-10-18T09:25:06.004Z'),
    residents: [
      { villagerName: 'Croque', villagerId: 99 },
      { villagerName: 'Marina', villagerId: 228 },
      { villagerName: 'Goldie', villagerId: 157 },
      { villagerName: 'Melba', villagerId: 232 },
      { villagerName: 'Aurora', villagerId: 21 },
      { villagerName: 'Monique', villagerId: 242 }
    ],
    inventory: [
      { itemId: 4318, itemName: 'Welcome Horizons', count: 4 },
      { itemId: 2432, itemName: "Rockin' K.K.", count: 35 },
      { itemId: 6464, itemName: "Drake's photo", count: 30 },
      { itemId: 4336, itemName: 'office uniform', count: 29 },
      { itemId: 4327, itemName: 'gold-print tee', count: 12 },
      { itemId: 6509, itemName: "Kidd's photo", count: 15 },
      { itemId: 4856, itemName: 'dirt-clod wall', count: 6 },
      { itemId: 10909, itemName: 'plushie-muffler coat', count: 24 },
      { itemId: 4488, itemName: 'groovy tunic', count: 2 },
      { itemId: 4393, itemName: 'old-fashioned washtub', count: 25 },
      { itemId: 2263, itemName: 'puffer fish', count: 10 }
    ],
    schemaVersion: 2,
    fruits: [ 'Peach' ]
  
});
```

```js
Uncaught:
MongoServerError: Document failed validation
Additional information: {
  failingDocumentId: ObjectId('6b1c2b529fe8f2926f82534c'),
  details: {
    operatorName: '$jsonSchema',
    schemaRulesNotSatisfied: [
      {
        operatorName: 'required',
        specifiedAs: {
          required: [
            'schemaVersion',
            'status',
            'islandName',
            'owner',
            'hemisphere',
            'creationDate'
          ]
        },
        missingProperties: [ 'status' ]
      }
    ]
  }
}
```

V2 

```js

db.islands.insertOne
({
    islandName: 'Sunny Cay 3',
    owner: 'Jade Roberts',
    hemisphere: 'north',
    creationDate: ISODate('2026-10-18T09:25:06.004Z'),
    status: 'active',
    residents: [
      { villagerName: 'Croque', villagerId: 99 },
      { villagerName: 'Marina', villagerId: 228 },
      { villagerName: 'Goldie', villagerId: 157 },
      { villagerName: 'Melba', villagerId: 232 },
      { villagerName: 'Aurora', villagerId: 21 },
      { villagerName: 'Monique', villagerId: 242 }
    ],
    inventory: [
      { itemId: 4318, itemName: 'Welcome Horizons', count: 4 },
      { itemId: 2432, itemName: "Rockin' K.K.", count: 35 },
      { itemId: 6464, itemName: "Drake's photo", count: 30 },
      { itemId: 4336, itemName: 'office uniform', count: 29 },
      { itemId: 4327, itemName: 'gold-print tee', count: 12 },
      { itemId: 6509, itemName: "Kidd's photo", count: 15 },
      { itemId: 4856, itemName: 'dirt-clod wall', count: 6 },
      { itemId: 10909, itemName: 'plushie-muffler coat', count: 24 },
      { itemId: 4488, itemName: 'groovy tunic', count: 2 },
      { itemId: 4393, itemName: 'old-fashioned washtub', count: 25 },
      { itemId: 2263, itemName: 'puffer fish', count: 10 }
    ],
    schemaVersion: 2,
    fruits: [ 'Peach' ]
  
});
```

```js
{
  acknowledged: true,
  insertedId: ObjectId('6b1c2b789fe8f2926f82534d')
}
```