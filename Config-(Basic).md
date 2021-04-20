If you once open the default config file from Install page, you might noticed theres lot of things you can change. Let's start with just editing the file, not creating new one.   
   
# Enabling / Disabling each Customization
Most of Section you see, you might can find this json property.
> "Enabled": true
> Possible Value: true / false
This will controls that customization to be used or not, true to enable and false to disable.

# Targeting Enemies you want
>"Target": {   
>	"Mode": "PersistentID", //PersistentID, NameEquals, NameContains, Everything   
>	"persistentIDs": [   
>		29,   
>		30   
>	], //PersistentIDs for PersistentID Mode   
>	"nameParam": "" //NameParameter for NameEquals and NameContains Mode   
>}   

> "Mode": "PersistentID"   
> Possible Value:   
> PersistentID - Use persistentIDs values to specify the enemy that want to apply this effect   
> NameEquals - Use 'nameParam' value, when 'name' value in EnemyDataBlock Equals to 'nameParam', It will be targeted   
> NameContains - Use 'nameParam' value, when 'name' value in EnemyDataBlock Contains (substring of) 'nameParam', It will be targeted   
   
> "persistentIDs": []   
> Possible Value: array of persistentIds that want to target in 'PersistentID' Mode   
   
> "nameParam": ""   
> Possible Value: Any string to compare with Enemies 'name' in 'NameEquals' and 'NameContains' Mode   