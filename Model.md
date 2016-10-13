# Design

## User

(For this table, we may use gem [devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth#usage-cont) or [devise](https://github.com/plataformatec/devise))

-   email
-   encrypted_password
-   name
-   description
-   roles (table)

## Roles

(For this table, we may use gem [rolify](https://github.com/RolifyCommunity/rolify))

-   name

## Course

-   name
-   teacher (references)
-   description
-   course_id

## CourseTag

-   name

## Teacher

-   name

## Post

-   user (references)
-   course (references)
-   stars
-   comment
-   tags (table)

## PostTag

-   name

# UML
![test](http://ww2.sinaimg.cn/large/006y8lVagw1f8qpb7rvv4j30dk0bbaay.jpg)