API Design
==========

User system
-----------

Since we use [devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth) for our user system. You can check the API end points [here](https://github.com/lynndylanhurley/devise_token_auth#usage-tldr).

| path                       | method   |
|----------------------------|----------|
| `/auth/`                   | POST     |
| `/auth/`                   | DELETE   |
| `/auth/`                   | PUT      |
| `/auth/sign_in`            | POST     |
| `/auth/sign_out`           | DELETE   |
| `/auth/:provider`          | GET      |
| `/auth/:provider/callback` | GET/POST |
| `/auth/validate_token`     | GET      |
| `/auth/password`           | POST     |
| `/auth/password`           | PUT      |
| `/auth/password/edit`      | GET      |

Course
------

| path           | method | purpose                                               |
|----------------|--------|-------------------------------------------------------|
| `/courses`     | GET    | index of courses (can also be used to search courses) |
| `/courses`     | POST   | create a new course                                   |
| `/courses/:id` | PUT    | update a course                                       |
| `/courses/:id` | DELETE | remove a course                                       |

CourseTag
---------

| path            | method | purpose                                                                           |
|-----------------|--------|-----------------------------------------------------------------------------------|
| `/courses/tags` | GET    | index of course<sub>tags</sub> (can also be used to search course<sub>tags</sub>) |
| `/courses/tags` | COURSE | create a course tag                                                               |

Post
----

| path         | method | purpose                                           |
|--------------|--------|---------------------------------------------------|
| `/posts`     | GET    | index of posts (can also be used to search posts) |
| `/posts`     | POST   | create a new post                                 |
| `/posts/:id` | PUT    | update a post                                     |
| `/posts/:id` | DELETE | remove a post                                     |

PostTag
-------

| path          | method | purpose                                         |
|---------------|--------|-------------------------------------------------|
| `/posts/tags` | GET    | index of tags (can also be used to search tags) |
| `/posts/tags` | POST   | create a post tag                               |

Teacher
-------

| path                | method | purpose                                                 |
|---------------------|--------|---------------------------------------------------------|
| `/courses/teachers` | GET    | index of teachers (can also be used to search teachers) |
| `/courses/teachers` | POST   | remove a teacher                                        |