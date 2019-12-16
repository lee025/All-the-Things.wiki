```ruby
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'ironman',
        email: 'tstark@starkindustries.com',
        authoredListIds: [1],
        authoredTagIds: []
      },
      2: {
        id: 2,
        username: 'fury',
        email: 'fury@starkindustries.com',
        authoredListIds: [2],
        authoredTagIds: []
      },
      3: {
        id: 3,
        username: 'hulk',
        email: 'hulk@starkindustries.com',
        authoredListIds: [3],
        authoredTagIds: []
      }
      4: {
        id: 4;
        username: 'spiderman',
        email: 'spider@starkindustries.com',
        authoredListIds: [4],
        authoredTagIds: [1]
      }
    },
    lists: {
      1: {
        id: 1,
        userId: 1,
        title: 'Bad Guys',
        listTaskIds: [1,2,3]
      },
      2: {
        id: 2,
        userId: 2,
        title: 'keep an eye on...',
        listTaskIds: [4,5,6]
      },
      3: {
        id: 3,
        userId: 3,
        title: 'SMASH',
        listTaskIds: [7,8]
      },
      4: {
        id: 4,
        userId: 4,
        title: 'ToDo list',
        listTaskIds: [9,10,11]
      }
    },
    tasks: {
      1: {
        id: 1,
        listId: 1,
        taskName: 'The Madarin'
        start: '',
        due: '',
        notes: 'find Aldrich Killian',
        completed: false
      },
      2: {
        id: 2,
        listId: 1,
        taskName: 'Utron'
        start: '',
        due: '',
        notes: 'revenge for Jarvis',
        completed: false
      },
      3: {
        id: 3,
        listId: 1,
        taskName: 'Thanos'
        start: '',
        due: '',
        notes: 'absolutely no finger snapping',
        completed: false
      },
      4: {
        id: 4,
        listId: 2,
        taskName: 'Tony Stark'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      5: {
        id: 5,
        listId: 2,
        taskName: 'Captain Marvel'
        start: '',
        due: '',
        notes: "don't lost the beeper...",
        completed: false
      },
      6: {
        id: 6,
        listId: 2,
        taskName: 'Goose'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      7: {
        id: 7,
        listId: 3,
        taskName: 'really big bad guys'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      8: {
        id: 8,
        listId: 3,
        taskName: '...bad guys'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      9: {
        id: 9,
        listId: 4,
        taskName: 'milk'
        start: '',
        due: '',
        notes: 'for Aunt May',
        completed: false
      },
      10: {
        id: 10,
        listId: 4,
        taskName: 'eggs'
        start: '',
        due: '',
        notes: 'for Aunt May',
        completed: false
      },
      11: {
        id: 11,
        listId: 4,
        taskName: 'suit'
        start: '',
        due: '',
        notes: 'learn how to use the new suit... instant kill mode is bad',
        completed: false
      }
    }
    tags: {
      1: {
        id: 1,
        tagId: 1,
        listId: 4,
        userId: 4,
        tagName: groceries,
        taskId: [9, 10]
      }
    }
  },
  ui: {
    completed: false
  },
  errors: {
    login: ["Invalid Username/Password"],
    list: ["Title cannot be blank"],
    Task: ["Task Name cannot be blank"]
  },
  session: { currentUserId: 1 }
}
