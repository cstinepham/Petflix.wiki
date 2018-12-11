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
        image_url: "someurl.jpg",
        video_url: "somevideo.mp4"
      },
      2: {
        id: 2
        title: "Finding Nemo",
        description: "When Nemo swims too close to the surface to prove himself, he is caught by a diver, and horrified Marlin must set out to find him.",
        rating: "PG"
        year: 1900
        image_url: "someurl.jpg",
        video_url: "somevideo.mp4"
      },
      3: {
        id: 3
        title: "Lion King",
        description: "Young Simba, a lonely lion cub, learns to be a king.",
        rating: "PG"
        year: 1900
        image_url: "someurl.jpg",
        video_url: "somevideo.mp4"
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
        movie_id: 3,
        genre_id: 1
      },
      2: {
        id: 2,
        movie_id: 3,
        genre_id: 2
      },
      3: {
        id: 3,
        movie_id: 1,
        genre_id: 3
      }
    }
  },
  lists: {
    1: {
      id: 1,
      title: "Rainy Days In",
      user_id: 1
    }
    2: {
      id: 2,
      title: "For Kelly's Holiday Party",
      user_id: 1
    }
    3: {
      id: 3,
      title: "To show the BF",
      user_id: 2
    }
  },

   // CHANGE movies to movieId, and change listIds to be the same


  listItems: {
    1: {
      id: 1,
      list_id: 1,
      movies: {{movie1}, {movie2}, {movie3}}
    },
    2: {
      id: 2,
      list_id: 3,
      movies: {{movie1}, {movie2}, {movie3}}
    },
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