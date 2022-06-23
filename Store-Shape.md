# Store Shape

```store = {
       session: {},
       tribes: {
           tribeId: {
               tribeData,
               cards: {
                   cardId: {
                       cardData,
                       user: {userData of whoever uploaded card}
                   }
               },
               optionalOrderedList: []
           },
       singleCard: { //optional
               cardData,
               user: {userData of whoever uploaded card},
               comments: {
                   normalizedComments,
                   user: {user who left review}
               },
               optionalOrderedList: []
           },
       allCards: [array of cards for a specific album, or all cards currently made]
   }