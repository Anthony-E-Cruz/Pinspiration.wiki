```Javascript
{
  entities: {  
    users: {
      1: {
        id: 1, 
        username: "Tripster"
        collagesCreated: [1, 3]
      }
      2: {
        id: 2, 
        username: "Spacer"
        collagesCreated: [2]
      }
    }
    collages: {  
      1: {  
        id: 1,  
        title: "Destination Bucket List",  
        Description: "places I want to visit",  
        creator_id: 1,
      },  
      2: {  
        id: 2,  
        title: "Engineering Marvels",  
        Description: "impressive feats of mankind",  
        creator_id: 2,
      },  
      3: {  
        id: 3,  
        title: "Creative Workspaces",  
        Description: "workspaces designed to inspire",  
        creator_id: 2,
      }  
    } 
    images: {  
      1: {  
        id: 1,  
        title: "The Burj Khalifa",  
        Description: "worlds tallest building",  
        uploader_id: 1,
        collage_id: 1,
      },  
      2: {  
        id: 2,  
        title: "SpaceX Falcon 9 Launch",  
        Description: "SpaceX launches from Kennedy Space Center",  
        uploader_id: 2,
        collage_id: 2,
      },  
      3: {  
        id: 3,  
        title: "Modern Workstation",  
        Description: "minimalist design with hardwood mahogany desk",  
        uploader_id: 1,
        collage_id: 3,
      }  
    }
    ui: {
      loading: true/false,
    }
    errors: {
      session: [invalid login credentials],
      collageForm: [description cannot be blank],
      imageForm: [description cannot be blank],
    }
  }  
  session: { currentUserId: 2 }
}  
