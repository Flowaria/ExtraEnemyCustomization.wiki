If you once open the default config file from Install page, you might noticed theres lot of things you can change.   
Let's start with just editing the file, not creating new one.   

`Reference Json Code:`
```
{
	"Enabled": true, //Enable/Disable this Customization Setting
	"Target": {
		"Mode": "PersistentID", //PersistentID, NameEquals, NameContains, Everything
		"persistentIDs": [
			29,
			30
		], //PersistentIDs for PersistentID Mode
		"nameParam": "" //NameParameter for NameEquals and NameContains Mode
	}
}
```

# Enabling / Disabling each Customization
Most of Section you see, you might can find this json property.   
| "Enabled": true |
| ---------------------------- |
| Possible Value: true / false |

This will controls that customization to be used or not, true to enable and false to disable.

# Targeting Enemies you want
```
"Target": {   
	"Mode": "PersistentID", //PersistentID, NameEquals, NameContains, Everything   
	"persistentIDs": [   
		29,   
		30   
	], //PersistentIDs for PersistentID Mode   
	"nameParam": "" //NameParameter for NameEquals and NameContains Mode   
}
``` 
   
### `"Mode": "PersistentID"`   
   
| Possible Value: |
| --------------- |
| PersistentID - Use persistentIDs values to specify the enemy that want to apply this effect |
| NameEquals - Use `nameParam` value, when `name` value in EnemyDataBlock Equals to `nameParam`, It will be targeted |
| NameContains - Use `nameParam` value, when `name` value in EnemyDataBlock Contains (substring of) `nameParam`, It will be selected |
| Everything - Literally every single enemy existing in game will be selected. |
   
   
### `"persistentIDs": []`   
   
| Possible Value: array of persistentIds that want to target in 'PersistentID' Mode |
| --------------------- |
| Example: `"persistentIDs": [30, 39]` will choose Charger and Big Charger |
   
   
### `"nameParam": "string to use"`   
   
| Possible Value: Any string to compare with Enemies 'name' in `NameEquals` and `NameContains` Mode |
| ------------------------------ |
| Example1: `"nameParam": "Shooter_Big"` with `NameEquals` only Select Big Shooter (`Shooter_Big`) |
| Example2: `"nameParam": "Shooter_Big"` with `NameContains` will select Big Shooter (`Shooter_Big`), Hybrid (`Shooter_Big_RapidFire`) and also Infection Big Shooter (`Shooter_Big_Infection`) |