# Sample State
```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "My day at the park",
        url: "www.googledocslink.com/channel/3/video/0",
        description: "The day I spent at the park. I saw a tiger",
        uploaderId: 1,
        likes: 2,
        dislikes: 0
      },
      2: {
        id: 2,
        title: "VlogMyJog (Day 1)",
        url: "www.googledocslink.com/channel/3/video/1",
        description: "Hey guys, today I have a real treat for you. I'm going to show you how to find a good place to run. Like and subscribe for more content!",
        uploaderId: 1,
        likes: 1,
        dislikes: 1
      },
      3: {
        id: 3,
        title: "1337 4@X 4 L!F3",
        url: "www.googledocslink.com/channel/2/video/0",
        description: "We got some 1337 4@X for your everyday life. Like and subscribe",
        uploaderId: 2,
        likes: 3,
        dislikes: 1
      },
      4: {
        id: 4,
        title: "XBox Controller ASMR",
        url: "www.googledocslink.com/channel/1/video/0",
        description: "Hey there beautiful boys and girls. I'm back again with another ASMR video. Listen with earphones for best quality",
        uploaderId: 1,
        likes: 1,
        dislikes: 2
      },
      5: {
        id: 5,
        title: "Potato Chip ASMR",
        url: "www.googledocslink.com/channel/1/video/1",
        description: "Hey there beautiful boys and girls. I'm back again with another ASMR video. Listen with earphones for best quality",
        uploaderId: 1,
        likes: 1,
        dislikes: 1
      }
    },

    users: {
      1: {
        id: 1,
        email: "vloggy@vlogger.com",
        username: "Vloggy G",
        uploadIds: [1, 2, 4, 5],
        commentIds: [3, 4],
        likedVideoIds: [3],
        dislikedVideoIds: []
      },
      2: {
        id: 2,
        email: "4ax@fiveminuteemail.com",
        username: "Craig Maegers",
        uploadIds: [3],
        commentIds: [8],
        likedVideoIds: [3, 5],
        dislikedVideoIds: [4]
      },
      3: {
        id: 3,
        email: "ExampLee@something.com",
        username: "Examp Lee",
        uploadIds: [],
        commentIds: [1, 7],
        likedVideoIds: [1, 2, 4, 5],
        dislikedVideoIds: [3]
      },
      4: {
        id: 4,
        email: "someone@somesite.com",
        username: "Onesum Anyone",
        uploadIds: [],
        commentIds: [2, 5, 6],
        likedVideoIds: [1, 3],
        dislikedVideoIds: [2, 4, 5]
      },
    }

    comments: {
      1: {
        id: 1,
        body: "Nice bro.",
        parentCommentId: null,
        authorId: 3,
        videoId: 1  
      }
      2: {
        id: 2,
        body: "BOOOOO!!!",
        parentCommentId: null,
        authorId: 4,
        videoId: 1  
      }
      3: {
        id: 3,
        body: "Thanks, man.",
        parentCommentId: 1,
        authorId: 1,
        videoId: 1  
      }
      4: {
        id: 4,
        body: "No one cares. Don't like? Don't watch.",
        parentCommentId: 2,
        authorId: 1,
        videoId: 1  
      }
      5: {
        id: 5,
        body: "lolololololololol",
        parentCommentId: 2,
        authorId: 4,
        videoId: 1  
      }
      6: {
        id: 6,
        body: "13333377",
        parentCommentId: null,
        authorId: 4,
        videoId: 3  
      }
      7: {
        id: 7,
        body: "fake",
        parentCommentId: null,
        authorId: 3,
        videoId: 3  
      }
      8: {
        id: 8,
        body: "r!6h+?",
        parentCommentId: 6,
        authorId: 2,
        videoId: 3  
      }
    }

    ui: {
      uploading: true/false,
      uploader: true/false
    },

    errors: {
      notCommentor: ["You must be the commentor to edit/delete comments"],
      noComment: ["Comment must not be blank"],
      login: ["Invalid username/password"]
    }

    session: {
      currentUserId: 2
    }
  },
}

```
