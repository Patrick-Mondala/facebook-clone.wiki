```js
{
    entities: {
        users: {
            1: {
                id: 1
            }
        }
        posts: {
        }
        comments: {
        }
    }
    ui: {
        loading: true/false
    }
    errors: {
        login: ["Incorrect username/password combination"],
        signupForm: ["Email already in use"/"Password too short"],
        postForm: ["Post body cannot be blank"],
        commentForm: ["Comment body cannot be blank"]
    },
    session: { currentUserId: 25 }
}
```