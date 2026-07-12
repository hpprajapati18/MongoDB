# MongoDB Practical Task: Users & Roles (Music & Food Apps)

## Objective
Practice creating users, assigning roles, authentication, and updating user credentials.

---

## Task 1: Create Read-Only User (Music Playlist App)

use music_playlist_app

db.createUser({
  user: "playlistUser",
  pwd: "music123",
  roles: [
    { role: "read", db: "music_playlist_app" }
  ]
})

---

## Task 2: Create Admin User (Food Delivery App)

use food_delivery

db.createUser({
  user: "foodAdmin",
  pwd: "zomato@2024",
  roles: [
    { role: "dbAdmin", db: "food_delivery" },
    { role: "readWrite", db: "food_delivery" }
  ]
})

---

## Task 3: Test Read-Only Access

// Login as playlistUser
mongosh -u playlistUser -p music123 --authenticationDatabase music_playlist_app

// Try inserting
db.playlists.insertOne({
  name: "Evening Chill",
  songs: []
})

// Expected Error:
// not authorized to execute insert (read-only user)

Explanation:
playlistUser has only read role, so write operations are blocked.

---

## Task 4: List Users

use food_delivery

db.getUsers()

// Observe roles:
// foodAdmin → dbAdmin + readWrite

---

## Task 5: Change Password

use music_playlist_app

db.changeUserPassword("playlistUser", "newmusic456")

// Verify login again
mongosh -u playlistUser -p newmusic456 --authenticationDatabase music_playlist_app

// Test read (should work)
db.playlists.find()

// Test write (should fail)
db.playlists.insertOne({ name: "Test Playlist" })

---

## Submission
- Screenshots of user creation
- Authentication test results
- Password change verification
- Explanation of roles and permissions
