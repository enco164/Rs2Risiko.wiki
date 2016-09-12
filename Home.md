GameDataObject :
```
{
"territories": Territory[],
"users": User[],
"cards": Card[],
"currentUserId": string,
"gameStateId": GameState,
"gameStateParameters": primitive type[]
}
```

TerritoryObject:
```
{
"id": string,
"name": string,
"armies": number,
"userId": string
}
```

UserObject: 
```
{
"userId": string,
"color": string,
"goal": Goal,
"cards": Card[]
}
```

CardObject:
```
{
"territoryId": string,
"type": [ "infantry", "cavalry", "artillery" ],
"cardId": string
}
```

GoalObject:
```
{
"goalId": number
}
```

GameStateObject: 
```enum {FIRST_PLAYER, INIT_PLACING_ARMIES}```