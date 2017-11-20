# Sample State    
    {
      entities: {
        photos: {
          1: {
            id: 1,
            img_url: "https://unsplash.com/photos/8Aks2rdGMNE"
            caption: "A beautiful Porsche 911 Turbo S"
            author_id: 11,
            likes: 66,
            current_user_likes: true
          },
          2: {
            id: 2,
            img_url: "https://unsplash.com/photos/5o03oUOP9QE"
            caption: "a timeless classic"
            author_id: 12,
            likes: 72,
            current_user_likes: false
          },
          3: {
            id: 3,
            img_url: "https://unsplash.com/photos/JY_74wxi2dA"
            caption: "That's a ghosty interior if I've ever seen one!"
            author_id: 13,
            likes: 144,
           current_user_likes: true
          }
        },
        users: {
          11: {
             id: 11,
             username: "carsworldwide",
             img_url: "https://unsplash.com/photos/1mn6ERT0XNc"
          },    
          12: {
             id: 12,
             username: "ilovebentleys",
             img_url: "https://unsplash.com/photos/cAbH8B-14Vo"
          },
          13: {
            id: 13,
            username: "artcar123",
            img_url: "https://unsplash.com/photos/Ws6aNcQzlPs"
         }
       }
     },
      ui: {
         loading: true/false
      },
      errors: {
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