# MongoDB Practical Task: Spotify Playlists Queries

## Objective
Learn inserting documents and using MongoDB query operators like $gt, $in, $gte, $lte, sorting, projection, and limiting.

---

## Task 1: Insert Documents

Insert at least 5 playlist documents:

db.playlists.insertMany([
  { name: "Top Hits", likes: 1500, genre: "Pop", followers: 8000 },
  { name: "Chill Vibes", likes: 700, genre: "Lo-fi", followers: 2000 },
  { name: "Rap Kings", likes: 2500, genre: "Hip-Hop", followers: 12000 },
  { name: "Workout Mix", likes: 1800, genre: "EDM", followers: 6000 },
  { name: "Old Classics", likes: 900, genre: "Retro", followers: 1500 }
])

---

## Task 2: Find followers > 1000

db.playlists.find(
  { followers: { $gt: 1000 } },
  { name: 1, followers: 1, _id: 0 }
)

---

## Task 3: Use $in and sort

db.playlists.find(
  { genre: { $in: ["Pop", "Hip-Hop"] } }
).sort({ likes: -1 })

---

## Task 4: Likes between 500 and 2000

db.playlists.find(
  { likes: { $gte: 500, $lte: 2000 } }
)
.sort({ followers: -1 })
.limit(3)

---

## Task 5: Trending playlists

db.playlists.find(
  { followers: { $gt: 5000 }, likes: { $gte: 1000 } },
  { name: 1, genre: 1, _id: 0 }
)

Explanation:
Multiple conditions are combined in a single query using logical AND (default behavior).

---

## Submission
- Screenshot of all queries executed
- Output results
