```
{
  entities: {
    users: {
      1: {
          id: 1,
          username: "basicUser",
          email: 'basicUser@gmail.com',
          created_at: 08/11/2020,
          updated_at: 08/11/2020
        },
      2: {
          id: 2,
          username: "crazySuTuber",
          email: 'crazySuTuber@gmail.com',
          created_at: 08/11/2020,
          updated_at: 08/11/2020
      },
      3: {
          id: 3,
          username: "amIeven",
          email: 'amIeven@gmail.com',
          created_at: 08/11/2020,
          updated_at: 08/11/2020
      }
    },
    videos: {
        1: {
            id: 1,
            title: "The Champions: Season 3 in Full",
            description: "Another series of The Champions in the books—to celebrate, here's the season in full.",
            url: "notanyurl.com",
            uploader_id: 1,
            created_at: 08/11/2020
        },
        2: {
            id: 2,
            title: "Rare Goals in Football",
            description: "Watch some of the most creative & unusual goals we see in football.",
            url: "iamnotreal.com",
            uploader_id: 2,
            created_at: 08/11/2020
        },
        3: {
            id: 3,
            title: "The BIGGEST Upsets in World Cup History",
            description: "Those are some of the most entertaining World Cup matches.",
            url: "justtesting.com",
            uploader_id: 1,
            created_at: 08/11/2020
        }

    },
    comments: {
        1: {
            id: 1,
            body: "sick video bro",
            author_id: 1,
            video_id: 2,
            created_at: 08/11/2020,
            created_at: 08/11/2020,
        },
        2: {
            id: 2,
            body: "flashback for dayzz",
            author_id: 3,
            video_id: 3,
            created_at: 08/11/2020,
            created_at: 08/11/2020,
        }
    },
    likes: {
        1: {
            id: 1,
            liker_id: 1,
            video_id: 2
        }
        2: {
            id: 2,
            liker_id: 1,
            video_id: 3
        }
    }
  },
  ui: {
    
  },

  errors: {
    login: ["Incorrect username/password combination"],
    
  },
  session: {
       currentUserId: 1
    }
}
```