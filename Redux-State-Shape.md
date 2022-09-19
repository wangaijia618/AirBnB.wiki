```
store = {
  // To keep things simple and not have nested objects/arrays we are going to
  // separate the route logic. (Refer to API Docs for more information)
  session: {},
  allSpots: {
    [spotId]: {
      spotData,
    },
    optionalOrderedList: [],
  },
  // Notice how singleSpot has more information than the allSpots slice.
  // Refer to your API Docs to find out what your response is for each route and match accordingly.
  singleSpot: {
    spotData,
    SpotImages: [imagesData],
    Owner: {
      ownerData,
    },
  },
  // This slice of state can be used for a single spot component of some sort.
  spotReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    },
    optionalOrderedList: [],
  },
  // While this slice of state can be used for a component showing all of the user's own reviews.
  // Note the difference between the two data structures and make changes according to your API Docs.
  userReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      Spot: {
        spotData,
      },
      ReviewImages: [imagesData],
    },
  },

```