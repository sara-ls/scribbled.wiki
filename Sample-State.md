```javascript
{
  entities: {
    documents: {
      1: {
        id: 1,
        format: "epub",
        title: "Grunt",
        description: "Bestselling author Mary Roach explores the science of keeping human beings intact, awake, 
                      sane, and uninfected in the bizarre and extreme circumstances of war.",
        author: "Mary Roach",
        length: 296,
        rating: 4.5
     },
      2: {
        id: 1,
        format: "pdf",
        title: "Consider the Lobster",
        description: "Whether covering the three-ring circus of a vicious presidential race, plunging into the
                      wars between dictionary writers, or confronting the World's Largest Lobster Cooker at the 
                      annual Maine Lobster Festival, Wallace projects a quality of thought that is uniquely his 
                      and a voice as powerful and distinct as any in American letters.",
        author: "David Foster Wallace",
        length: 353,
        rating: 4.9
     }
    },
    users: {
      11: {
        id: 11,
        email: "demo@demo.demo",
        full_name: "Demo User",
        uploadedDocIds: [1]        
      },
      25: {
        id: 25,
        email: "sara@demo.com",
        full_name: "Sara Sampson",
        uploadedDocIds: []
      }
    },
  ui: {
    loading: false,
    modal: null,
    sidebar: null
  },
  errors: {
    session: ["No account found with that email/password combination. Please try again or sign up."]
  },
  session: { currentUserId: 25 }
}
```