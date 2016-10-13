# NullHypothesis API Format

Try our API on a mock server at http://docs.nullhypothesis.apiary.io/#

## User System [/auth]

### Email Registraion [POST]

+ Request

        {
            "email": "chairman@example.com",
            "password": "hahaha",
            "password_confirmation": "hahaha"
        }
        
+ Response 200 (application/json)

        {
            "id": 1,
            "email": "chairman@example.com"
        }
        
### Sign-in [POST /auth/sign_in]

+ Request

        {
            "email": "chairman@example.com",
            "password": "hahaha"
        }
        
+ Response 200 (application/json)

    + Headers

          Content-Type: application/json

          access-token: XXXX

          client: YYYYYYY

    + Body

            {
                "id": 1,
                "email": "chairman@example.com",
            }

## Course Collection [/courses]

### List/Search All Courses [GET]

+ Parameters
    + query: (string, optional) - Search query for course name

+ Request without query

+ Response 200 (application/json)

        [
            {
                "id": 1,
                "name": "Software Engineering",
                "courseId": "COMP130112.01"
                "description": "Some texts",
                "createdAt": "2016-08-05T08:40:51.620Z",
                "updatedAt": "2016-08-05T08:40:51.620Z",
                "teacherId": 1,
                "courseTagIds": [1, 2]
            }
        ]

+ Request with query
    + Body

            {
                "query": "engineer"
            }

+ Response 200 (application/json)

        [
            {
                "id": 1,
                "name": "Software Engineering",
                "courseId": "COMP130112.01"
                "description": "Some texts",
                "createdAt": "2016-08-05T08:40:51.620Z",
                "updatedAt": "2016-08-05T08:40:51.620Z",
                "teacherId": 1,
                "courseTagIds": [1, 2]
            }
        ]

### Create a New Course [POST]

+ Request (application/json)

        {
            "name": "Compiler",
            "courseId": "COMP130014.01"
            "description": "Some texts",
            "teacherId": 2,
            "courseTagIds": [1]
        }

+ Response 200 (application/json)

        {
            "id": 2,
            "name": "Compiler",
            "courseId": "COMP130114.01"
            "description": "Some texts",
            "createdAt": "2016-08-06T08:40:51.620Z",
            "updatedAt": "2016-08-06T08:40:51.620Z",
            "teacherId": 2,
            "courseTagIds": [1]
        }

## Course Member [/courses/{id}]

+ Parameters
    + id: (number) - ID of the Course in the form of Integer

### Update a Course [PUT]

+ Request (application/json)

        {
            "name": "Compiler",
            "courseTagIds": [1, 2]
        }

+ Response 200 (application/json)

        {
            "id": 2,
            "name": "Compiler",
            "courseId": "COMP130114.01"
            "description": "Some texts",
            "createdAt": "2016-08-06T08:40:51.620Z",
            "updatedAt": "2016-08-06T08:40:51.620Z",
            "teacherId": 2,
            "courseTagIds": [1, 2]
        }

### Delete a Course [DELETE]

+ Response 200

## CourseTag Collection [/courses/tags]

### List/Search All CourseTags [GET]

+ Parameters
    + query: (string, optional) - Search query for tag name

+ Response 200 (application/json)

        [
            {
                "id": 1,
                "name": "CS"
            }
        ]

### Create a New CourseTag [POST]

+ Request (application/json)

        {
            "name": "EE"
        }

+ Response (application/json)

        {
            "id": 2,
            "name": "EE"
        }

## Post Collection [/posts]

### List/Search All Posts [GET]

+ Parameters
    + userId: (number, optional) - Search posts posted by this user
    + courseId: (number, optional) - Search posts belongs to this course

+ Response 200 (application/json)

        [
            {
                "id": 1,
                "stars": 5,
                "comment": "Some texts",
                "createdAt": "2016-08-05T08:40:51.620Z",
                "updatedAt": "2016-08-05T08:40:51.620Z",
                "courseId": 1,
                "userId": 1,
                "postTagIds": [1, 2]
            }
        ]

### Create a New Post [POST]

+ Request (application/json)

        {
            "stars": 1,
            "comment": "Some other texts",
            "courseId": 2,
            "userId": 2,
            "postTagIds": [1]
        }

+ Response 200 (application/json)

        {
            "id": 2,
            "stars": 1,
            "comment": "Some other texts",
            "createdAt": "2016-08-05T08:40:51.620Z",
            "updatedAt": "2016-08-05T08:40:51.620Z",
            "courseId": 2,
            "userId": 2,
            "postTagIds": [1]
        }

## Post Member [/posts/{id}]

+ Parameters
    + id: (number) - ID of the Post in the form of Integer

### Update a Post [PUT]

+ Request (application/json)

        {
            "stars": 3,
            "comment": "New comment"
        }

+ Response 200 (application/json)

        {
            "id": 2,
            "stars": 3,
            "comment": "New comment",
            "createdAt": "2016-08-05T08:40:51.620Z",
            "updatedAt": "2016-08-05T08:40:51.620Z",
            "courseId": 2,
            "userId": 2,
            "postTagIds": [1]
        }

### Delete a Post [DELETE]

+ Response 200

## PostTag Collection [/posts/tags]

### List/Search All PostTags [GET]

+ Parameters
    + query: (string, optional) - Search query for tag name

+ Response 200 (application/json)

        [
            {
                "id": 1,
                "name": "test"
            }
        ]

### Create a New PostTag [POST]

+ Request (application/json)

        {
            "name": "new"
        }

+ Response (application/json)

        {
            "id": 2,
            "name": "new"
        }

## Teacher Collection [/courses/teachers]

### List/Search All Teacher [GET]

+ Parameters
    + query: (string, optional) - Search query for teacher name

+ Response 200 (application/json)

        [
            {
                "id": 1,
                "name": "Liwei Sheng"
            }
        ]

### Create a New Teacher [POST]

+ Request (application/json)

        {
            "name": "Wei Zhang"
        }

+ Response (application/json)

        {
            "id": 2,
            "name": "Wei Zhang"
        }
