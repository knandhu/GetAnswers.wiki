```javascript
{ 
  entities: {
    questions: {
      1: {
        id: 1,
        title: "React-Redux cycle",
        body: "how to initialise new array",
        ownerId: 11
      },
      2: {
        id: 2,
        title: "Global state react",
        body: "how to do graph traversal",
        ownerId: 11
      },
      3: {
        id: 3,
        title: "Graphs and trees",
        body: "how to get array elements unique",
        ownerId: 12
      }
    },
    users: {
      11: {
        id: 11,
        username: "tobby"
      },
      25: {
        id: 25,
        username: "sam"
      }
    },
    answers: {
      10: {
        id: 10,
        response: "this is the answer for q1",
        questionId:1,
        ownerId:11
      },
      11: {
        id: 11,
        response: "this is the answer for q2",
        questionId:2,
        ownerId:25
      },
      12: {
        id: 12,
        response: "this is the answer for q1",
        questionId:3,
        ownerId:25
      },
    }
    votes: {
        1: {
         id:1,
         voteType:"question",
         vote:1,
         questionId:1,
         answerId: nil,
         ownerId: 11       
        },
        2: {
          id:2,
          voteType:"answer"
          vote: 0
          questionId:2
          answerId:nil
          ownerId: 25 
        },
        3: {
         id:3,
         voteType:"question",
         vote:-1
         questionId:nil
         answerId:12
         ownerId:11
        },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```