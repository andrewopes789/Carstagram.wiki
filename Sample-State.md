# Sample State    
    {
     entities: {
         photos: {
            byId : {
                 1 : {
                    id: 1,
                    img_url: "https://unsplash.com/photos/8Aks2rdGMNE"
                    caption: "A beautiful Porsche 911 Turbo S"
                    author_id: 11,
                    current_user_likes: true
                    likes: 66,
                    comments: [3, 4]
                 },
                 2 : {
                    id: 2,
                    img_url: "https://unsplash.com/photos/5o03oUOP9QE"
                    caption: "a timeless classic"
                    author_id: 12,
                    current_user_likes: false
                    likes: 72,
                    comments: [5, 6]
                 },
                 3 : {
                    id: 3,
                    img_url: "https://unsplash.com/photos/JY_74wxi2dA"
                    caption: "That's a ghosty interior if I've ever seen one!"
                    author_id: 13,
                    current_user_likes: true
                    likes: 144,
                    comments: [1, 2]
                 }
               },
           allIds : [1, 2, 3]
         },
      comments : {
            byId : {
                 1 : {
                   id: 1
                   body: "looks very comfortable"
                   user_id: 1
                 },
                 2 : {
                   id: 2
                   body: "Nightmares of a white interior"
                   user_id: 2
                 },
                 3 : {
                   id: 3
                   body: "Straight from Stuttgart!"
                   user_id: 3
                 },
                 4 : {
                   id: 4
                   body: "a timeless classic"
                   user_id: 1
                 },
                 5 : {
                   id: 5
                   body: "Diablo!!"
                   user_id: 2
                 },
                 6 : {
                   id: 6
                   body: "Dream car"
                   user_id: 3
                 }
            },
          allIds : [1, 2, 3, 4, 5, 6]
         },
      users : {
            byId : {
                11 : {
                     id: 11,
                     username: "carsworldwide",
                     img_url: "https://unsplash.com/photos/1mn6ERT0XNc"
                 },
                12 : {
                     id: 12,
                     username: "carlover",
                     img_url: "https://unsplash.com/photos/cAbH8B-14Vo"
                 },
                13 : {
                     id: 13,
                     username: "artcar123",
                     img_url: "https://unsplash.com/photos/Ws6aNcQzlPs"
                 }
            },
          allIds : [11, 12, 13]
         }
      },
      ui : {
         loading: true/false
      },
      errors : {
         login: ["Incorrect username/password combination"],
         photoForm: ["Caption cannot be blank"]
      },
      session: {
        currentUser: {
           id: 14,
           username: "clslover"
           img_url: "https://unsplash.com/photos/FMbWFDiVRPs"
        }
      }
    }