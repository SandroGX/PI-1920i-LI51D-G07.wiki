## POST /game_groups
Use to create a group of games.  

POST /game_groups  
{  
name: someName, (required)  
description: someDescription,  
games: [id0, id1, ...]  
}  

Response Body:  
{  
droup_Id: newGroupId    
}