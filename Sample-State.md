```
{ 
  entities: { 
    movies: {
      1: {
        id: 1,
        title: "101 Dalmations",
        description: "The dastardly Cruella De Vil decides dalmation skins will make her the perfect new coat.",
        rating: "PG"
        year: 1900
        imageUrl: "someurl.jpg",
        videoUrl: "somevideo.mp4"
      },
      2: {
        id: 2
        title: "Finding Nemo",
        description: "When Nemo swims too close to the surface to prove himself, he is caught by a diver, and horrified Marlin must set out to find him.",
        rating: "PG"
        year: 1900
        imageUrl: "someurl.jpg",
        videoUrl: "somevideo.mp4"
      },
      3: {
        id: 3
        title: "Lion King",
        description: "Young Simba, a lonely lion cub, learns to be a king.",
        rating: "PG"
        year: 1900
        imageUrl: "someurl.jpg",
        videoUrl: "somevideo.mp4"
      }
    },
    genres: {
      1: {
        id: 1,
        name: "romance"
      },
      2: {
        id: 2,
        name: "thriller"
      },
      3: {
        id: 3,
        name: "comedy"
      }
    },
    movieGenres: {
      1: {
        id: 1,
        movieId: 3,
        genreId: 1
      },
      2: {
        id: 2,
        movieId: 3,
        genreId: 2
      },
      3: {
        id: 3,
        movieId: 1,
        genreId: 3
      }
    }
  },
  lists: {
    1: {
      id: 1,
      title: "Rainy Days In",
      userId: 1
    }
    2: {
      id: 2,
      title: "For Kelly's Holiday Party",
      userId: 1
    }
    3: {
      id: 3,
      title: "To show the BF",
      userId: 2
    }
  },
  listItems: {
    1: {
      id: 1,
      listId: 1,
      movieId: 3
    },
    2: {
      id: 2,
      listId: 1,
      movieId: 16
    },
    3: {
      id: 2,
      listId: 1,
      movieId: 54
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Invalid username or password"]
  },
  session: {
    currentUser: {
      id: 1,
      username: "skittlydoo",
      email: "iloveskittles@email.com"
    }
  }
}