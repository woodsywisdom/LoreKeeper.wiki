* auth
  ```
  {
     id: 1,
     email: "demo@example.com",
     username: "Demo-lition",
  }
  ```
* campaigns
  ```
  [
    {
      id: 1,
      title: "Lost Mine of Phandelver",
      description: "A great introductory adventure",
      created_at: "2020-09-07T22:10:11.899Z",
    },
    {
      id: 2,
      title: "Rime of the Frostmaiden",
      description: "Do you like snow?",
      created_at: "2020-10-07T22:10:11.899Z",
    },
  ]
  ```
* currentCampaign
  ```
    {
      id: 1,
      title: "Lost Mine of Phandelver",
    }
  ```
* categories
  ```
    {
      1: {
        id: 1,
        name: "Sessions",
        tags: {1},
      },
      2: {
        id: 2,
        name: "Player Characters",
        tags: {2},
      },
      3: {
        id: 3,
        name: "NPCs",
        tags: {3},
      },
      4: {
        id: 4,
        name: "Locales",
        tags: {4},
      },
    }
  ```
* tags
  ```
    {
      1: {
        id: 1,
        name: "Session-1",
        description: "the beginning",
        categoryId: 1,
        notes: {1,2,3,4,5,6},
      },
      2: {
        id: 2,
        name: "Deathshadow",
        description: "Deathshadow the Unclean, an edgelord",
        categoryId: 2,
        notes: {1,2,3,5,6},
      },
      3: {
        id: 3,
        name: "Boblin",
        description: "a goblin",
        categoryId: 3,
        notes: {4,5,6},
      },
      4: {
        id: 4,
        name: "thenaughtyelf",
        description: "a tavern of ill-repute",
        categoryId: 4,
        notes: {1,2},
      },
      5: {
        id: 5,
        name: "#thechickensmaw",
        description: "a damp hole in a hillside",
        categoryId: 4,
        notes: {3,4,5},
      },
    }
  ```
* notes
  ```
    {
      1: {
        id: 1,
        content: "#Session-1 #Deathshadow wakes up hungover in #TheNaughtyElf tavern.  He is currently under the poisoned condition",
        createdAt: "2020-09-07T22:10:11.899Z",
      },
      2: {
        id: 2,
        content: "#Session-1 #Deathshadow owes 5 gold to the innkeeper of #thenaughtyelf",
        createdAt: "2020-09-07T22:10:11.899Z",
      },
      3: {
        id: 3,
        content: "#Session-1 #Deathshadow learns he can earn 10 gold if he kills any monsters in #thechickensmaw, the caverns behind town",
        createdAt: "2020-09-07T22:10:11.899Z",
      },
      4: {
        id: 4,
        content: "#Session-1 #thechickensmaw contains 1d4 goblins edit:(1 goblin named Boblin)",
        createdAt: "2020-09-07T22:10:11.899Z",
      },
      5: {
        id: 5,
        content: "#Session-1 #Deathshadow rolls a 1 sneaking into #thechickensmaw and trips over a sleeping #boblin",
        createdAt: "2020-09-07T22:10:11.899Z",
      },
      1: {
        id: 1,
        content: "#Session-1 #boblin crits on #deathshadow and stabs him in the heart.  RIP Deathshadow",
        createdAt: "2020-09-07T22:10:11.899Z",
      },
    }
  ```
* statBlocks
  ```
    {
      2: {
        id: 1,
        ac: 9,
        max_hp: 7,
        dex_mod: 2,
        pp: 8,
        tag_id: 2,
      },
      3: {
        id: 2,
        ac: 13,
        max_hp: 7,
        dex_mod: 2,
        pp: 11,
        tag_id: 3,
      },
    }
  ```