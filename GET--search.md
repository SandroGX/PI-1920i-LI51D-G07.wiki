## GET /search
Use to search game by name. Limit results with limit.  

GET /search  
{  
name: {name}  (required)  
limit: someLimit (optional)  
}  

Response Body:  
{  
games: [ { name: someName, id: someId, description: someDes }, ...]  
}