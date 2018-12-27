
hank: user object session 會幫你包在 `request.user`

***

## 看得到的頁面

### 首頁

所有看板

### 看版文章列表

> /board/{board name}

顯示看板的文章列表

### 文章

> /post/{post id}

### 個人頁面（profile）

> /profile

裡面放設定之類的

### 使用者頁面(user)

> /user/{user id}

### 廣告頁面

## API

### 羈絆系統

> /api/follow/{user id}

> /api/unfollow/{user id}

### 文章、留言按讚

`POST`

> /api/like/comment/{id}

> /api/unlike/comment/{id}

> /api/like/post/{id}

> /api/unlike/post/{id}

### 發表文章、留言

`POST` `PUT` `DELETE`

> /api/post/{id}

> /api/comment/{id}

> /api/post/{id}

```
{
"board": string
"content": string
}
```

### 買廣告

> /api/ad/

