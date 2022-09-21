API Endpoints

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "user1@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```


----------------------------------------------------------------------------

### GET user detail by user id

* Require authorization: true

* Request
  * Method: GET
  * URL: /api/users/profile
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "User": {
            "id": 1,
            "Profile_pic_url": "picture_of_me.jpeg",
            "firstName": "John",
            "lastName": "Smith",
            "Username": "johnsmith01"
            "numPosts": 115,
            "numFollowers": 54,
            "numFollowing":   101,
            "Posts": [{
                  "id": 1,
                  "post_url": "picture1.jpeg",
                  "owner_Id": 1,
                  "caption": "I am near the ocean!",
                  "city": "LA",
                  "state": "CA",
                  "country": "US",
                  "createdAt": "2021-11-19 20:39:36",
                  "updatedAt": "2021-11-19 20:39:36",
                  "numLikes": 44,
                  "numComments": 12
            }],
      }
    }
    ```


### GET all Posts 

* Require authorization: true

* Request
  * Method: GET
  * URL: /api/posts
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
      posts": [{
            "id": 1,
            "post_url": "picture1.jpeg",
            "owner_Id": 1,
            "caption": "I am near the ocean!",
            "City": "LA",
            "State": "CA",
            "Country": "US",
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            "numLikes": 20,
            "User": {
                  "id": 1,
                  "firstName": "John",
                  "lastName": "Smith",
                  "Username": "johnsmith01"
            }, 
            "Comments": [{
                  "Id": 2,
                  "Content": "nice picture!",
                  "Created_at": "2021-11-19 20:39:36",
                  "User": {
                        "Id": 2,
                        "Username": "tyang2015",
                        "Profile_pic_url": "picture_of_me.jpeg"
                  }
            }]
      }]    
    }
    ```


### GET a post by a Post’s ID

* Require authorization: true
* Request
  * Method: get
  * URL: /api/posts/`<int:postsid>`
  * Headers: 
	 * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "Post": {
            "id": 1,
            "post _url": "picture1.jpeg",
            "owner_id": 1,
            "city": "LA",
            "state": "CA",
            "country": "US",
            "caption": "nice landscape!"
            "created_at": "2022-09-16 00:00:01"
            "num_likes": 20,
            "Comments": [{
                  "id": 1,
                  "content": "This is so pretty!",
                  "created_at": "2022-09-16 00:00:02"
                  "User": {
                        "id": 3
                        "username": "tyang2015",
                        "profile_pic_url": "picture_of_me.jpeg" 
                  },
            }]
      }
    }
    ```
* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
    }
    ```

* Error response: Can't view a post by someone you're not following
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You must follow them in order to view their post",
    }
    ```
### GET user posts for CURRENT USER (for your profile only)

* Require authentication: true
* Request
  * Method: get
  * URL: /api/users/posts
  * Headers: 
	 * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "posts": [{
            "id": 1,
            "post_url": "picture1.jpeg",
            "owner_Id": 1,
            "caption": "I am near the ocean!",
            "City": "LA",
            "State": "CA",
            "Country": "US",
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            "numLikes": 20,
            "User": {
                  "id": 1,
                  "firstName": "John",
                  "lastName": "Smith",
                  "Username": "johnsmith01"
            }, 
            "Comments": [{
                  "Id": 2,
                  "Content": "nice picture!",
                  "Created_at": "2021-11-19 20:39:36",
                  "User": {
                        "Id": 2,
                        "Username": "tyang2015",
                        "Profile_pic_url": "picture_of_me.jpeg"
                  }
            }]
      }]    
    }
    ```

### GET user posts by USER's id

* Require authentication: true
* Request
  * Method: get
  * URL: /api/users/<int:user_id>/posts
  * Headers: 
	 * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "posts": [{
            "id": 1,
            "post_url": "picture1.jpeg",
            "owner_Id": 1,
            "caption": "I am near the ocean!",
            "City": "LA",
            "State": "CA",
            "Country": "US",
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            "numLikes": 20,
            "User": {
                  "id": 1,
                  "firstName": "John",
                  "lastName": "Smith",
                  "Username": "johnsmith01"
            }, 
            "Comments": [{
                  "Id": 2,
                  "Content": "nice picture!",
                  "Created_at": "2021-11-19 20:39:36",
                  "User": {
                        "Id": 2,
                        "Username": "tyang2015",
                        "Profile_pic_url": "picture_of_me.jpeg"
                  }
            }]
      }]    
    }
    ```
* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",

    }
    ```
### CREATE a post (First Step - post url)

* Require authentication: true
* Require authorization: true

* Request
  * Method: POST
  * URL: /api/posts/first_step
  * Headers: 
    * Content-Type: application/json
  * Body:

    ```json
    {
      "post_url": "picture1.jpeg",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers: 
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "id": 1,
      "post_url": "picture1.jpeg",
      "owner_Id": 1,
      "caption": "I am near the ocean!",
      "city": "LA",
      "state": "CA",
      "country": "US",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" 
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
 
      "errors": {
            "post_url":['Please enter a valid url link ','Video url is invalid.', 'Image url format must be "bmp", "png", or "jpeg."' ],
      }
    }
    ```


### CREATE a post (2nd step - caption, city, state, country)

* Require authentication: true
* Require authorization: true

* Request
  * Method: POST
  * URL: /api/posts/second_step
  * Headers: 
    * Content-Type: application/json
  * Body:

    ```json
    {
      "city": "LA",
      "state": "CA",
      "country": "US",
      "caption": "nice landscape!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers: 
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "id": 1,
      "post_url": "picture1.jpeg",
      "owner_Id": 1,
      "caption": "I am near the ocean!",
      "city": "LA",
      "state": "CA",
      "country": "US",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" 
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
 
      "errors": {
            "caption":['caption must be no more than 500 characters'],
      }
    }
    ```

### UPDATE a post

* Require authentication: true
* Require authorization: true

* Request
  * Method: PATCH
  * URL: /api/posts/`<int:postsId>`
  * Headers: 
    * Content-Type: application/json
  * Body:

    ```json
    {
      "post_url": "newpic.jpeg",
      "city": "LA",
      "state": "CA",
      "country": "US",
      "caption": "nice landscape! EDITED"
    }
    ```
* Response
  * Status Code: 200
  * Headers: 
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "post_url": "newpic.jpeg",
      "owner_Id": 1,
      "caption": "nice landscape! EDITED",
      "city": "LA",
      "state": "CA",
      "country": "US",
      "comments": ["awesome view!"],
      "numLikes": 4,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
      "user": {
        "firstName": "Pikachu",
        "id": 3,
        "lastName": "de los Rios",
        "username": "detective_pikachu"
      }
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
            "post_url":['Please enter a valid url link ','Video url is invalid.', 'Image url format must be "bmp", "png", or "jpeg."' ],
      }
    }
    ```
* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",

    }
    ```

### DELETE a post

* Require authentication: true
* Require authorization: true

* Request
  * Method: DELETE
  * URL: /api/posts/`<int:postsid>`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
    }
    ```

## Likes

### GET all Likes per post

* Require auth: true
* Require authorization: true

* Request
  * Method: GET
  * URL: /api/posts/`<int:postsid>`/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "num_likes": 20
    }
    ```

### CREATE a Like per post

* Require auth: true

* Request
  * Method: POST
  * URL: /api/posts/`<int:post_id>`/likes
  * Body:

    ```json
    {
      "Id": 1,
      "post_id": 1,
      "user_id": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully liked",
      "statusCode": 200 
    }
    ```
* Error response: Already liked post
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already liked post",
    }
    ```


### DELETE a Like per post

* Require auth: true
* Require authorization: true

* Request
  * Method: DELETE
  * URL: /api/posts/`<int:postsid>`/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200 
    }
    ```

## Comments

### Get all Comments by a Post’s ID

Returns all the comments that belong to a post specified by id.
Note* - User is the owner of the comment

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/posts/`<int:postsid>`/comments
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Comments": [{
            "id": 1,
            "postId": 1,
            "userId": 1,
            "content": "The actual review",
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36" ,
            "User": {
                  "id": 1,
                  "firstName": "John",
                  "lastName": "Smith",
                  "username": "johnsmith"
            }
      }]
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
    }
    ```


### Create a Comment for a Post based on the Post's id

Create and return a new comment for a post specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/posts/`<int:postsid>`/comments
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "content": "Nice pic!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "postId": 1,
      "userId": 1,
      "content": "Nice pic!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
      "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith",
            "username": "johnsmith"
      },
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "contents": "Contents text is required"
      }
    }
    ```


* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

### Update a Comment

Update an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user

* Request
  * Method: PUT
  * URL: /api/posts/`<int:postsid>`/comments
  * Body:

    ```json
    {
      "content": "Ugly pic!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "postId": 1,
      "userId": 1,
      "content": "Ugly Pic",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
      "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
	    "username": "johnsmith"
      },
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```



### Delete a Comment

Delete an existing Comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user

* Request
  * Method: DELETE
  * URL: /api/posts/`<int:postsid>`/comments/`<int:commentsid>`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```




## Following

### Get users that current user is following

Returns a dictionary of the people you are following.
Note* - the first ‘id’ is referring to the logged in User’s id

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/user/<int:id>/following
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "following_users": [{
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
	    "username": "johnsmith"
          }],
      "count": 55
    }
    ```

* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```


### Add Following

Users can follow other users
Note* User followers is the logged in User. User Following is the person I want to follow

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/user/`<int:userId>`/following
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user_followers": 1,
      "user_following": 2
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "following_users": [{
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
            "username": "johnsmith"
      }],
      "count": 55
    }
    ```

* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found"
    }
    ```



### Delete a following

Remove / Unfollow a user

* Require Authentication: true
* Require proper authorization: User must belong to the current user

* Request
  * Method: DELETE
  * URL: /api/user/`<int:userid>`/following
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```










