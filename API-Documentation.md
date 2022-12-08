User Endpoints:

GET /api/user/home
POST /api/user/register
POST /api/user/login
POST /api/user/logout
POST /api/user/forget_password
POST /api/user/reset_password
GET /api/user/profilepage/{username}
PUT /api/user/profilepage/{username}
POST /api/user/search/{keyword}

Chat Endpoints: 

POST /api/chat/send/message
POST /api/chat/fetch/message
GET /api/chat/fetch/users

Post Endpoints:

POST /api/post/create-comment/{slug}
POST /api/post/delete-comment/{slug}/{id}
POST /api/post/upvote-comment/{slug}/{id}
POST /api/post/downvote-comment/{slug}/{id}
POST /api/post/update-comment/{slug}/{id}
GET /api/post/fetch-comment/{slug}/{id}
GET /api/post/fetch-comments/{slug}

POST /api/post/create-post
POST /api/post/delete/{slug}
POST /api/post/update/{slug}
POST /api/post/upvote-post/{slug}
POST /api/post/downvote-post/{slug}
GET /api/post/fetch/{slug}
GET /api/post/list-posts
POST /api/post/search/{keyword}










