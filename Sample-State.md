```ruby
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'ironman',
        email: 'tstark@starkindustries.com',
        authoredListIds: [1]
      },
      2: {
        id: 2,
        username: 'fury',
        email: 'fury@starkindustries.com',
        authoredListIds: [2]
      },
      3: {
        id: 3,
        username: 'hulk',
        email: 'hulk@starkindustries.com',
        authoredListIds: [3]
      }
      4: {
        id: 4;
        username: 'spiderman',
        email: 'spider@starkindustries.com',
        authoredListIds: [4]
      }
    },
    lists: {
      1: {
        id: 1,
        user_id: 1,
        title: 'Bad Guys',
        listTaskIds: [1,2,3]
      },
      2: {
        id: 2,
        user_id: 2,
        title: 'keep an eye on...',
        listTaskIds: [4,5,6]
      },
      3: {
        id: 3,
        user_id: 3,
        title: 'SMASH',
        listTaskIds: [7,8]
      },
      4: {
        id: 4,
        user_id: 4,
        title: 'ToDo list',
        listTaskIds: [9,10,11]
      }
    },
    tasks: {
      1: {
        id: 1,
        list_id: 1,
        user_id: 1,
        task_name: 'The Madarin'
        start: '',
        due: '',
        notes: 'find Aldrich Killian',
        completed: false
      },
      2: {
        id: 2,
        list_id: 1,
        user_id: 1,
        task_name: 'Utron'
        start: '',
        due: '',
        notes: 'revenge for Jarvis',
        completed: false
      },
      3: {
        id: 3,
        list_id: 1,
        user_id: 1,
        task_name: 'Thanos'
        start: '',
        due: '',
        notes: 'absolutely no finger snapping',
        completed: false
      },
      4: {
        id: 4,
        list_id: 2,
        user_id: 2,
        task_name: 'Tony Stark'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      5: {
        id: 5,
        list_id: 2,
        user_id: 2,
        task_name: 'Captain Marvel'
        start: '',
        due: '',
        notes: "don't lost the beeper...",
        completed: false
      },
      6: {
        id: 6,
        list_id: 2,
        user_id: 2,
        task_name: 'Goose'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      7: {
        id: 7,
        list_id: 3,
        user_id: 3,
        task_name: 'really big bad guys'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      8: {
        id: 8,
        list_id: 3,
        user_id: 3,
        task_name: '...bad guys'
        start: '',
        due: '',
        notes: '',
        completed: false
      },
      9: {
        id: 9,
        list_id: 4,
        user_id: 4,
        task_name: 'milk'
        start: '',
        due: '',
        notes: 'for Aunt May',
        completed: false
      },
      10: {
        id: 10,
        list_id: 4,
        user_id: 4,
        task_name: 'milk'
        start: '',
        due: '',
        notes: 'for Aunt May',
        completed: false
      },
      11: {
        id: 11,
        list_id: 4,
        user_id: 4,
        task_name: 'suit'
        start: '',
        due: '',
        notes: 'learn how to use the new suit... instant kill mode is bad',
        completed: false
      }
    }
  },
  ui: {
    completed: false
  },
  errors: {
    login: ["Incorrect Username/Password"],
    list: ["Title cannot be blank"],
    Task: ["Task Name cannot be blank"]
  },
  session: { currentUserId: 1 }
}
