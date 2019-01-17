```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        body: "If you were an animal, which one would you be?",
        authorId: 11
      },
      2: {
        id: 2,
        body: "Which flavor of ice cream best represents you?",
        authorId: 25
      },
      3: {
        id: 3,
        body: "Do you think there are ghosts?",
        authorId: 11
      }
    },
    possibleResponses: {
      1: {
        id: 1,
        body: "bear",
        questionId: 1
      },
      2: {
        id: 2,
        body: "cat",
        questionId: 1
      },
      3: {
        id: 3,
        body: "dog",
        questionId: 1
      }
      4: {
        id: 1,
        body: "matcha",
        questionId: 2
      },
      5: {
        id: 2,
        body: "chocolate",
        questionId: 2
      },
      6: {
        id: 3,
        body: "vanilla",
        questionId: 2
      }
      7: {
        id: 1,
        body: "yes",
        questionId: 3
      },
      8: {
        id: 2,
        body: "no",
        questionId: 3
      }
    },
    responses: {
      1: {
        id: 1,
        body: "bear",
        possibleResponseId: 1
      },
      2: {
        id: 2,
        body: "matcha",
        possibleResponseId: 4
      },
      3: {
        id: 3,
        body: "no",
        possibleResponseId: 8
      }
    users: {
      11: {
        id: 11,
        username: "polarbear",
        firstName: "Polar",
        lastName: "Bear",
        groupIds: [1, 3]
      },
      25: {
        id: 25,
        username: "yilinwang",
        firstName: "Yilin",
        lastName: "Wang",
        groupIds: [2]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Please enter a question."],
    possibleResponseForm: ["Question must have 1 response option"]
  },
  session: { currentUserId: 25 }
}
```