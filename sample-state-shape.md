```javascript
{ 
  entities: {
    questions: {
      1: {
        id: 1,
        title: "React-Redux cycle",
        body: "how to initialise new array",
        owner_id: 11
      },
      2: {
        id: 2,
        title: "Global state react",
        body: "how to do graph traversal",
        owner_id: 11
      },
      3: {
        id: 3,
        title: "Graphs and trees",
        body: "how to get array elements unique",
        owner_id: 12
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
        question_id:1,
        owner_id:11
      },
      11: {
        id: 11,
        response: "this is the answer for q2",
        question_id:2,
        owner_id:25
      },
      12: {
        id: 12,
        response: "this is the answer for q1",
        question_id:3,
        owner_id:25
      },
    }
    votes: {
        1: {
         id:1,
         vote_type:"question",
         vote:1,
         question_id:1,
         answer_id: nil,
         owner_id: 11       
        },
        2: {
          id:2,
          vote_type:"answer"
          vote: 0
          question_id:2
          answer_id:nil
          owner_id: 25 
        },
        3: {
         id:3,
         vote_type:"question",
         vote:-1
         question_id:nil
         answer_id:12
         owner_id:11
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