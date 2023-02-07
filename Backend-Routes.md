## HTML
```GET / - StaticPagesController#root```
## User

```GET /api/users``` - display user's profile page with their reviews

```POST /api/users```- sign up 

## Session 

```GET /api/session``` - restore session

```POST /api/session``` - log in

```DELETE /api/session``` - log out

## Business
 ```GET /api/business``` - get all Business by filter

```POST /api/business/:id``` - get specific Business by id


## Review

```GET /api/review/:bizId``` -show review

```PATCH /api/review/:bizId``` -edit review

```DELETE /api/review/:bizId``` -delete review

```POST /api/review/:bizId``` -post review


## Favorites

```POST /api/likes/:id``` - favorites a restaurant

```DELETE /api/likes/:id``` - unfavorites a restaurant






work in progress