# API ROUTES

### Elastic Search 
| Method        | Endpoint           | Function  | Summary
| ------------- |:-------------:| -----:|-----:|
| `GET`| /suggest/:input | elastic.getSuggestions | Get request to the elastic server to get episodes from database |
| `POST` | /create |   elastic.addDocument  | |


## Resource(Shows) / Episodes / Tags

| Method        | Endpoint           | Function  | Summary
| ------------- |:-------------:| -----:|-----:|
| `POST` | /insert | resourceController.insertResource | Add Show to database|
| `POST` | /getResource |   resourceController.getResource  | Get an episode based on either tag or episode query|  
| `POST` | /likeResource |   userResourceController.likeResource  | Create a like relationship between the user and a episode |
| `POST` | /dislikeResource |   userResourceController.dislikeResource  | Create a dislike relationship between the user and a episode |
| `POST` | /resourceHistory |   userResourceController.markAsSeen  | Create a has seen relationship between user and episode|
| `POST` | /removeRelationship |   userResourceController.removeRelationship  | Delete all relatinships between a user and episode|
| `POST` | /insertEp |   resourceController.insertEpisode  | Add episode into database, tied to a show|
| `POST` | /editEp |   resourceController.editEpisode  | Edit properties of episode (deprecated)|
| `GET` | /tags |   resourceController.getTags  | Get tags for a show |


## User

| Method        | Endpoint           | Function  | Summary
| ------------- |:-------------:| -----:|-----:|
| `GET` | /tags | resourceController.getTags | Get all tags |
| `GET` | /user/:user |   userController.getUser  | Get a Users data |
| `GET` | /userlike/:user |   userController.getLikes  | Get Likes for a user|
| `GET` | /userDislike/:user |   userController.getDislikes  | Get dislikes for a user |
| `POST` | /getRec |   resourceController.getRec  | Get recommendations for a user|

## Sign In

| Method        | Endpoint           | Function  | Summary
| ------------- |:-------------:| -----:|-----:|
| `POST` | /signin | loginController.signin | Sign In Function|
| `POST` | /signup |   loginController.signup  | Sign Up Function|
| `POST` | /logout |   loginController.logout  | Log Out Function|