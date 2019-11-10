## POST /groups
Use to create a group of games.  

POST /groups  
{  
name: someName  (required)  
description: someDescription  
games: [id0, id1, ...]  
}  

Response Body:  
{  
id: newGroupId    
}