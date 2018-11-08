```js
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "My day at the park",
        url: "www.googledocslink.com/channel/3/video/0",
        description: "The day I spent at the park. I saw a tiger",
        channel_id: 3
      },
      2: {
        id: 2,
        title: "VlogMyJog (Day 1)",
        url: "www.googledocslink.com/channel/3/video/1",
        description: "Hey guys, today I have a real treat for you. I'm going to show you how to find a good place to run. Like and subscribe for more content!",
        channel_id: 3
      },
      3: {
        id: 3,
        title: "1337 4@X 4 L!F3",
        url: "www.googledocslink.com/channel/2/video/0",
        description: "We got some 1337 4@X for your everyday life. Like and subscribe",
        channel_id: 2
      },
      4: {
        id: 4,
        title: "XBox Controller ASMR",
        url: "www.googledocslink.com/channel/1/video/0",
        description: "Hey there beautiful boys and girls. I'm back again with another ASMR video. Listen with earphones for best quality",
        channel_id: 1,
      },
      5: {
        id: 5,
        title: "Potato Chip ASMR",
        url: "www.googledocslink.com/channel/1/video/1",
        description: "Hey there beautiful boys and girls. I'm back again with another ASMR video. Listen with earphones for best quality",
        channel_id: 1
      }
    },

    channels: {
      1: {
        id: 1,
        name: "Good Morning ASMR",
        youtuber_id: 1
      },
      2: {
        id: 2,
        name: "4ackR3fac+0r",
        youtuber_id: 2
      },
      3: {
        id: 3,
        name: "Vloggy McVloggerson",
        youtuber_id: 1
      }
    },

    users: {
      1: {
        id: 1,
        email: "vloggy@vlogger.com",
        username: "Vloggy G"
        channelIds: [1, 3]
      },
      2: {
        id: 2,
        email: "4ax@fiveminuteemail.com",
        username: "Craig Maegers"
        channelIds: [2]
      },
      3: {
        id: 3,
        email: "ExampLee@something.com",
        username: "Examp Lee"
        channelIds: [4]
      },
      4: {
        id: 4,
        email: "someone@somesite.com",
        username: "Onesum Anyone"
        channelIds: [5, 6]
      },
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
