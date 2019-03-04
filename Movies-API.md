# Movies API

Until now this API just has the following endpoints.

## Postman Collection

```
https://www.getpostman.com/collections/559bd30385823fedb0b3
```

## GET calls

### Get Hello world

GET `api/v1`

```
{
    "status": "success",
    "message": "hello, world!"
}
```

### Get all movies

GET `api/v1/movies`

```
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "The Land Before Time",
            "genre": "Fantasy",
            "rating": 7,
            "explicit": false,
            "cover_image": "https://images-na.ssl-images-amazon.com/images/I/51DRW0NT8ML._SY445_.jpg"
        },
        {
            "id": 2,
            "name": "Jurassic Park",
            "genre": "Science Fiction",
            "rating": 9,
            "explicit": true,
            "cover_image": "https://d32qys9a6wm9no.cloudfront.net/images/movies/poster/b1/b151ce4935a3c2807e1dd9963eda16d8_500x735.jpg"
        },
        {
            "id": 3,
            "name": "Ice Age: Dawn of the Dinosaurs",
            "genre": "Action/Romance",
            "rating": 5,
            "explicit": false,
            "cover_image": "https://images-na.ssl-images-amazon.com/images/I/61oSEbYf%2BTL.jpg"
        }
    ]
}
```

### Get a movie through id

GET `api/v1/movies/1`

```
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "The Land Before Time",
            "genre": "Fantasy",
            "rating": 7,
            "explicit": false,
            "cover_image": "https://images-na.ssl-images-amazon.com/images/I/51DRW0NT8ML._SY445_.jpg"
        }
    ]
}
```

## POST calls

```
Content-Type: application/json
```

### Add a movie

POST `api/v1/movies`

```
{
    "name": "Movie name",
    "genre": "Movie genre",
    "rating": 6,
    "explicit": false,
    "cover_image": "https://i.pinimg.com/originals/28/08/f8/2808f829f7e106d45c5a8f6e0706e313.jpg"
}
```