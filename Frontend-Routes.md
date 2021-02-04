## Frontend Routes
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `PostIndex`
    + `PostIndexItem`
      + `CommentIndex`???
        + `CommentIndexItem`???
+ `/users/:userId`
  + `ProfileComponent`
  + `PostIndex`
    + `PostIndexItem`
      + `CommentIndex`???
        + `CommentIndexItem`???
+ `/friends/new` ??? Where should friending happen ???
  
+ `/posts/new`
  + `PostForm`
+ `/posts/:postId`??? Do I need a show ???
  + `PostShow`
+ `/posts/:postId/edit`
  + `PostForm`
+ `/comments/new`
  + `CommentForm`
+ `/comments/:commentId`??? Do I need a show ???
  + `CommentShow`
+ `/comments/:commentId/edit`
  + `CommentForm`