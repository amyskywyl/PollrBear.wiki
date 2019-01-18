```js
{
  entities: {
    groups: {
      1: {
        id: 1,
        title: "presentation",
        userId: 11
      },
      2: {
        id: 2,
        title: "ungrouped",
        userId: 25
      }
    questions: {
      1: {
        id: 1,
        questionBody: "If you were an animal, which one would you be?",
        nextId: 3,
        previousId: null,
        groupId: 1,
        userId: 11
      },
      2: {
        id: 2,
        questionBody: "Which flavor of ice cream best represents you?",
        nextId: null,
        previousId: null,
        groupId: 2
        userId: 25
      },
      3: {
        id: 3,
        questionBody: "Do you think there are ghosts?",
        nextId: null,
        previousId: 1,
        groupId: 1,
        userId: 11
      }
    },
    choices: {
      1: {
        id: 1,
        choiceBody: "bear",
        nextId: 2,
        previousId: null,
        questionId: 1
      },
      2: {
        id: 2,
        choiceBody: "cat",
        nextId: 3,
        previousId: 1,
        questionId: 1
      },
      3: {
        id: 3,
        choiceBody: "dog",
        nextId: null,
        previousId: 2,
        questionId: 1
      }
      4: {
        id: 1,
        choiceBody: "matcha",
        nextId: 2,
        previousId: null,
        questionId: 2
      },
      5: {
        id: 2,
        choiceBody: "chocolate",
        nextId: 3,
        previousId: 2,
        questionId: 2
      },
      6: {
        id: 3,
        choiceBody: "vanilla",
        nextId: null,
        previousId: 2,
        questionId: 2
      }
      7: {
        id: 1,
        choiceBody: "yes",
        nextId: 2,
        previousId: null,
        questionId: 3
      },
      8: {
        id: 2,
        choiceBody: "no",
        nextId: null,
        previousId: 1,
        questionId: 3
      }
    },
    answers: {
      1: {
        id: 1,
        answerBody: "bear",
        choiceId: 1
      },
      2: {
        id: 2,
        answerBody: "matcha",
        choiceId: 4
      },
      3: {
        id: 3,
        answerBody: "no",
        choiceId: 8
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