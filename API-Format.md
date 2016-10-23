FORMAT: 1A

# NullHypothesis API Format

## User System [/users]

### Email Registraion [POST]

+ Request

        {
            "email": "chairman@example.com",
            "password": "hahaha",
            "passwordConfirmation": "hahaha",
            "name": "Haha",
            "description": "chairman"
        }

+ Response 200 (application/json)

        {
            "id": 830138775,
            "email": "chairman@example.com",
            "name": "Haha",
            "description": "chairman"
        }

### Sign-in [POST /users/token]

+ Request

        {
            "email": "john@example.com",
            "password": "hahaha"
        }

+ Response 200 (application/json)

        {
            "id": 830138774,
            "email": "john@example.com",
            "name": "John",
            "description": null,
            "token": "4ffa44b1-cd47-416c-b6f4-43f1c89df950"
        }

### Sign-out [DELETE /users/token]

+ Request
  + Header

        Authorization: Token token="7409b75d-12ec-4bc0-9a2a-4d85d55a8ebe", email="john@example.com"

+ Response 200

## Course Collection [/courses]

### List/Search All Courses [GET]

+ Parameters
    + query: (string, optional) - Search query for course name

+ Request without query

+ Response 200 (application/json)

        [
            {
                "id": 322908186,
                "name": "Software Engineering",
                "courseId": "COMP130112.01",
                "description": "Some texts",
                "createdAt": "2016-10-23T08:54:21.882Z",
                "updatedAt": "2016-10-23T08:54:21.882Z",
                "teacherId": 552552408,
                "courseTagIds": []
            },
            {
                "id": 711114059,
                "name": "Compiler",
                "courseId": "COMP130114.01",
                "description": "Some texts",
                "createdAt": "2016-10-23T08:54:21.882Z",
                "updatedAt": "2016-10-23T08:54:21.882Z",
                "teacherId": 972387844,
                "courseTagIds": []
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
                    "id": 322908186,
                    "name": "Software Engineering",
                    "courseId": "COMP130112.01",
                    "description": "Some texts",
                    "createdAt": "2016-10-23T08:56:23.359Z",
                    "updatedAt": "2016-10-23T08:56:23.359Z",
                    "teacherId": 552552408,
                    "courseTagIds": []
                }
            ]

### Create a New Course [POST]

+ Request (application/json)

        {
            "name": "Yan",
            "courseId": "COMP136666.01",
            "description": "New descriptions",
            "teacherId": 972387844,
            "courseTagIds": [
                100993568
            ]
        }

+ Response 200 (application/json)

        {
            "id": 711114060,
            "name": "Yan",
            "courseId": "COMP136666.01",
            "description": "New descriptions",
            "createdAt": "2016-10-23T09:00:21.681Z",
            "updatedAt": "2016-10-23T09:00:21.681Z",
            "teacherId": 972387844,
            "courseTagIds": [
                100993568
            ]
        }

## Course Member [/courses/{id}]

+ Parameters
    + id: (number) - ID of the Course in the form of Integer

### Show a Course [GET]

+ Request (application/json)

+ Response (application/json)

        {
            "id": 711114059,
            "name": "Compiler",
            "courseId": "COMP130114.01",
            "description": "Some texts",
            "createdAt": "2016-10-23T09:02:06.311Z",
            "updatedAt": "2016-10-23T09:02:06.311Z",
            "teacherId": 972387844,
            "courseTagIds": []
        }

### Update a Course [PUT]

+ Request (application/json)

        {
            "name": "Yan",
            "courseId": "COMP136666.01",
            "description": "New descriptions",
            "teacherId": 972387844,
            "courseTagIds": [
                100993568
            ]
        }

+ Response 200 (application/json)

        {
            "id": 711114059,
            "name": "Yan",
            "courseId": "COMP136666.01",
            "description": "New descriptions",
            "createdAt": "2016-10-23T09:03:07.675Z",
            "updatedAt": "2016-10-23T09:03:08.102Z",
            "teacherId": 972387844,
            "courseTagIds": [
                100993568
            ]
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
                "id": 100993568,
                "createdAt": "2016-10-23T09:04:28.344Z",
                "updatedAt": "2016-10-23T09:04:28.344Z",
                "name": "CS"
            },
            {
                "id": 940813598,
                "createdAt": "2016-10-23T09:04:28.344Z",
                "updatedAt": "2016-10-23T09:04:28.344Z",
                "name": "SE"
            }
        ]


### Create a New CourseTag [POST]

+ Request (application/json)

        {
            "name": "EE"
        }

+ Response 200 (application/json)

        {
            "id": 940813599,
            "createdAt": "2016-10-23T09:06:28.361Z",
            "updatedAt": "2016-10-23T09:06:28.361Z",
            "name": "ME"
        }

## Post Collection [/posts]

### List/Search All Posts [GET]

+ Parameters
    + userId: (number, optional) - Search posts posted by this user
    + courseId: (number, optional) - Search posts belongs to this course

+ Request for all posts (application/json)

+ Response 200 (application/json)

        [
            {
                "id": 511711953,
                "stars": 3,
                "title": "Middle",
                "comment": "This is a normal course",
                "createdAt": "2016-10-23T09:32:51.329Z",
                "updatedAt": "2016-10-23T09:32:51.329Z",
                "courseId": 711114059,
                "postTagIds": [],
                "user": {
                    "id": 425211171,
                    "email": "somebody@example.com",
                    "name": "Somebody",
                    "description": null
                }
            },
            {
                "id": 714739644,
                "stars": 1,
                "title": "Worst",
                "comment": "This is the worst course ever",
                "createdAt": "2016-10-23T09:32:51.329Z",
                "updatedAt": "2016-10-23T09:32:51.329Z",
                "courseId": 711114059,
                "postTagIds": [],
                "user": {
                    "id": 830138774,
                    "email": "john@example.com",
                    "name": "John",
                    "description": null
                }
            },
            {
                "id": 755856977,
                "stars": 5,
                "title": "Best",
                "comment": "This is the best course ever",
                "createdAt": "2016-10-23T09:32:51.329Z",
                "updatedAt": "2016-10-23T09:32:51.329Z",
                "courseId": 322908186,
                "postTagIds": [],
                "user": {
                    "id": 830138774,
                    "email": "john@example.com",
                    "name": "John",
                    "description": null
                }
            }
        ]


+ Request for query by user (application/json)

+ Response 200 (application/json)

        [
            {
                "id": 714739644,
                "stars": 1,
                "title": "Worst",
                "comment": "This is the worst course ever",
                "createdAt": "2016-10-23T09:33:20.680Z",
                "updatedAt": "2016-10-23T09:33:20.680Z",
                "courseId": 711114059,
                "postTagIds": [],
                "user": {
                    "id": 830138774,
                    "email": "john@example.com",
                    "name": "John",
                    "description": null
                }
            },
            {
                "id": 755856977,
                "stars": 5,
                "title": "Best",
                "comment": "This is the best course ever",
                "createdAt": "2016-10-23T09:33:20.680Z",
                "updatedAt": "2016-10-23T09:33:20.680Z",
                "courseId": 322908186,
                "postTagIds": [],
                "user": {
                    "id": 830138774,
                    "email": "john@example.com",
                    "name": "John",
                    "description": null
                }
            }
        ]


+ Request for query by course (application/json)

+ Response 200 (application/json)

        [
            {
                "id": 511711953,
                "stars": 3,
                "title": "Middle",
                "comment": "This is a normal course",
                "createdAt": "2016-10-23T09:33:42.625Z",
                "updatedAt": "2016-10-23T09:33:42.625Z",
                "courseId": 711114059,
                "postTagIds": [],
                "user": {
                    "id": 425211171,
                    "email": "somebody@example.com",
                    "name": "Somebody",
                    "description": null
                }
            },
            {
                "id": 714739644,
                "stars": 1,
                "title": "Worst",
                "comment": "This is the worst course ever",
                "createdAt": "2016-10-23T09:33:42.625Z",
                "updatedAt": "2016-10-23T09:33:42.625Z",
                "courseId": 711114059,
                "postTagIds": [],
                "user": {
                    "id": 830138774,
                    "email": "john@example.com",
                    "name": "John",
                    "description": null
                }
            }
        ]


### Create a New Post [POST]

+ Request (application/json)

        {
            "stars": 3,
            "title": "Normal",
            "comment": "This is a normal course",
            "courseId": 711114059,
            "userId": 830138774,
            "postTagIds": [
                246612531
            ]
        }

+ Response 200 (application/json)

        {
            "id": 755856978,
            "stars": 3,
            "title": "Normal",
            "comment": "This is a normal course",
            "createdAt": "2016-10-23T09:34:05.207Z",
            "updatedAt": "2016-10-23T09:34:05.207Z",
            "courseId": 711114059,
            "postTagIds": [
                246612531
            ],
            "user": {
                "id": 830138774,
                "email": "john@example.com",
                "name": "John",
                "description": null
            }
        }

## Post Member [/posts/{id}]

+ Parameters
    + id: (number) - ID of the Post in the form of Integer

### Show a Post [GET]

+ Response (application/json)

        {
            "id": 755856977,
            "stars": 5,
            "title": "Best",
            "comment": "This is the best course ever",
            "createdAt": "2016-10-23T09:34:33.247Z",
            "updatedAt": "2016-10-23T09:34:33.247Z",
            "courseId": 322908186,
            "postTagIds": [],
            "user": {
                "id": 830138774,
                "email": "john@example.com",
                "name": "John",
                "description": null
            }
        }

### Update a Post [PUT]

+ Request (application/json)

        {
            "stars": 3
        }

+ Response 200 (application/json)

        {
            "id": 755856977,
            "stars": 3,
            "title": "Best",
            "comment": "This is the best course ever",
            "createdAt": "2016-10-23T09:34:54.237Z",
            "updatedAt": "2016-10-23T09:34:54.651Z",
            "courseId": 322908186,
            "postTagIds": [],
            "user": {
                "id": 830138774,
                "email": "john@example.com",
                "name": "John",
                "description": null
            }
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
                "id": 36387325,
                "name": "Bad",
                "createdAt": "2016-10-23T09:17:53.669Z",
                "updatedAt": "2016-10-23T09:17:53.669Z"
            },
            {
                "id": 246612531,
                "name": "Nice",
                "createdAt": "2016-10-23T09:17:53.669Z",
                "updatedAt": "2016-10-23T09:17:53.669Z"
            }
        ]

### Create a New PostTag [POST]

+ Request (application/json)

        {
            "name": "OK"
        }

+ Response (application/json)

        {
            "id": 246612532,
            "name": "OK",
            "createdAt": "2016-10-23T09:18:56.480Z",
            "updatedAt": "2016-10-23T09:18:56.480Z"
        }

## Teacher Collection [/courses/teachers]

### List/Search All Teacher [GET]

+ Parameters
    + query: (string, optional) - Search query for teacher name

+ Response 200 (application/json)

        [
            {
                "id": 552552408,
                "name": "Shen Liwei",
                "createdAt": "2016-10-23T09:19:34.461Z",
                "updatedAt": "2016-10-23T09:19:34.461Z"
            },
            {
                "id": 972387844,
                "name": "Yan Bo",
                "createdAt": "2016-10-23T09:19:34.461Z",
                "updatedAt": "2016-10-23T09:19:34.461Z"
            }
        ]

### Create a New Teacher [POST]

+ Request (application/json)

        {
            "name": "Zhang Wei"
        }

+ Response (application/json)

        {
            "id": 972387845,
            "name": "Zhang Wei",
            "createdAt": "2016-10-23T09:20:41.880Z",
            "updatedAt": "2016-10-23T09:20:41.880Z"
        }
