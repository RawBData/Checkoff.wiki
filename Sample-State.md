```js
{
  entities: {
    Tasks: {
      1: {
        id: 1,
        title: "Walk the dog",
        notes: "around the block 5 times",
        start_date: 9-1-2019,
        due_date: 9-2-2019,
        author_id: 1,
        list_id: 1,
        completed: false
      },
      2: {
        id: 1,
        title: "Wash the car",
        notes: "inside and out",
        start_date: 9-7-2019,
        due_date: 9-7-2019,
        author_id: 1,
        list_id: 1,
        completed: true
      },
      3: {
        id: 1,
        title: "Go to the dentist",
        notes: "make appointment",
        start_date: null,
        due_date: 10-2-2019,
        author_id: 2,
        list_id: 2,
        completed: false
      },
    },
    users: {
      1: {
        id: 1,
        username: "JabbaTheHutt",
        authoredTasks: [1, 2],        
      },
      2: {
        id: 2,
        username: "HanSolo",
        authoredTasks: [3],
      }
    },
    tags: {
      1:{
        id:1,
        title:"Summer Fun",
      },
      2:{
        id:2,
        title:"First Priority",
      },
      3:{
        id:3,
        title:"Gungam Style",
      }
    },
    taggings: {
      1:{
        id:1,
        task_id:1,
        tag_id:1
      },
      2:{
        id:2,
        task_id:2,
        tag_id:2
      },
      3:{
        id:3,
        task_id:1,
        tag_id:3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Task cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```