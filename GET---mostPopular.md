## GET /mostPopular
Use to get most popular games.  
Limit number of games returned with parameter limit, optional, default 30.  
Body optional

GET /mostPopular  
{  
count: {count} (optional)  
}  

Response Body:  
{  
games: [ { name: someName, id: someId, description: someDes }, ...]  
}  
