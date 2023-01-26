## To Get An Image By Id

**Endpoint** : _/api/v1/images/{id}_

**Method** : GET

**Body** : -

**Success Status Code** : 200 OK

**Sample Request URL** : _`https://anuva-image-uploader.onrender.com/api/v1/images/634a619563a8da53ec55f07f`_

**Response** :

```
{
    "status": "Success",
    "data": {
        "image": {
            "_id": "634a619563a8da53ec55f07f",
            "image": "1665819028843-life's-a-climb-but-the-view-is-great.jpg",
            "originalName": "life's a climb but the view is great.jpg",
            "path": "/images/1665819028843-life's-a-climb-but-the-view-is-great.jpg",
            "createdTime": "2022-10-15T07:30:29.564Z",
            "lastUpdatedTime": "2022-10-15T07:30:29.564Z",
            "__v": 0
        }
    }
}
```
