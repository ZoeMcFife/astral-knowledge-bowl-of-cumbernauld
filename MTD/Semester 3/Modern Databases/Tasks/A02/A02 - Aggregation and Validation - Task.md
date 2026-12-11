#modern_databases #mongodb 

![[A02_MongoDB_AggregationValidation.pdf]]

```js
db.villagers.insertOne
({
	name: 'Mina',
	species: 'Laik\'rari',
	gender: 'Female',
	personality: 'silly',
	hobby: 'art',
	birthday: { month: 7, day: 20 },
	catchphrase: 'Uhhh do i have a catchphrase?',
	favoriteSong: 'The Celestial Warhost of the Dundonian Empire Marches to Space Against the Dark Sorcerer: Final Assuault on Battlemoon X-22',
	styles: ['cute', 'evil'],
	colors: ['Red', 'Black'],
	home: { wallpaper: 'tropical vista', flooring: 'green floral flooring' },
	furniture: [787, 4046]
});

```

sum should be 1075 + 725 = 1800