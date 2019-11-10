## GET /search
Use to search game by name.  

GET /search  
{  
name: {name}  (required)  
}  

Response Body:  
{  
games: [ { name: someName, id: someId, description: someDes }, ...]  
}