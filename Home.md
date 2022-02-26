# Instergram
## Introduction
This application is inspires by the article : Scaling Instagram Infra (https://www.infoq.com/presentations/instagram-scale-infrastructure). Since, I'm a regular user of instagram app, and interesting on how an instagram able to support more than 600M users a day. With the objective of learning how to use Cassandra database with Astra Datastax, I have created a mini-version of instagram microservice named "Instergram".

## Scope of work
The release divides into each difference MVP as below :

### MVP1
* User can create a photo feed and view the feed(s) they have uploaded. ๊๊- User can delete their own post.
* User can update the caption.
* User can view feeds containing posts from the users they follow. ๊
### MVP2
* User can register a new account.
* User can login to his account.
* User should be able to follow other users.
* User should be able to like a photo of user they are following.
### MVP3
* User can view suggested post based on a post that they liked.
## High-Level Design Architecture
![](https://github.com/mlp-kanitta/instergram-postservice/blob/main/.design/instergram-architect.jpg)

## API Design
The endpoint of Post Service should be exposed as below :

* POST /posts - Create new post
* GET /posts - List user posts
* DELETE /posts/{id} - Delete post by ID
* PATCH /posts/{id} - Update post by ID

## Prerequisite
* JAVA SDK 11
* Internet connection should be available to Cassandra database by Astra Datastax

### How to run a project
1. To check readiness for the first time execute : `mvn clean package`
2. To run the application : `mvn spring-boot:run`

## Swagger
After start application success fully, an api should be ready to test at `http://localhost:8081/swagger-ui/#/post-controller/`


## Sample Request and Resposne 

### - POST   /posts      - Create new post

**Request : **
`curl -X POST "http://localhost:8081/v1/posts" -H "accept: */*" -H "userid: userTest2" -H "Content-Type: multipart/form-data" -F "imageFile=@202669273_803576023695762_2976382372375228775_n (1).jpg;type=image/jpeg" -F "caption=test"`

**Reponse Success : **
`{`
  `"code": "1000",`
  `"message": "Post created successfully",`
  `"data": null`
`}`

**Response Fail (File size exeeded) :**
`{`
  `"code": "9003",`
  `"message": "File Size Exceeded",`
  `"data": {`
    `"timestamp": "2022-02-26 08:56:02",`
    `"message": "File Size Exceeded",`
    `"errors": [`
      `"Maximum upload size exceeded; nested exception is java.lang.IllegalStateException: org.apache.tomcat.util.http.fileupload.impl.FileSizeLimitExceededException: The field imageFile exceeds its maximum permitted size of 1048576 bytes."`
    `]`
  `}`
`}`

### - GET    /posts      - List user posts
**Request:**
`curl -X GET "http://localhost:8081/v1/posts" -H "accept: */*" -H "userid: userTest2"`

**Response Success:**
`{`
  `"code": "1000",`
  `"message": "Post listed",`
  `"data": {`
    `"posts": [`
      `{`
        `"uid": "6dfaeb19-c860-4740-999c-6f9330de50f6",`
        `"userId": "userTest2",`
        `"caption": "test",`
        `"image": "{BASE_64}",`
        `"contentType": "image/jpeg",`
        `"width": 0,`
        `"height": 0,`
        `"createdDate": "2022-02-26T13:55:48.933Z",`
        `"updatedDate": null`
      `},`
      `{`
        `"uid": "0a6ab0e9-9652-429f-b995-48aa96604551",`
        `"userId": "userTest2",`
        `"caption": "test",`
        `"image": "{BASE_64}",`
        `"contentType": "image/jpeg",`
        `"width": 0,`
        `"height": 0,`
        `"createdDate": "2022-02-26T13:53:54.551Z",`
        `"updatedDate": null`
      `}`
    `]`
  `}`
`}`

- DELETE /posts/{id} - Delete post by ID
**Request:**
`curl -X DELETE "http://localhost:8081/v1/posts/6dfaeb19-c860-4740-999c-6f9330de50f6" -H "accept: */*" -H "userid: userTest2"`

**Response Success:**
`{`
  `"code": "1000",`
  `"message": "Deleted post successfully",`
  `"data": null`
`}`

- PATCH  /posts/{id} - Update post by ID
**Request:**
`curl -X PATCH "http://localhost:8081/v1/posts/b0c983e1-c940-44df-8aa2-048ae8562d47?caption=updated%20new%20caption" -H "accept: */*" -H "userid: userTest2"`

**Response Success:**
`{`
  `"code": "1000",`
  `"message": "Post updated successfully",`
  `"data": null`
`}`
