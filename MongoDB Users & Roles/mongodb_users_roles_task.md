# MongoDB Practical Task: Users & Roles

## Objective
Learn how to create users, assign roles, and understand authentication in MongoDB.

---

## Task 1: Create Database

use insta_clone

---

## Task 2: Create Admin User

db.createUser({
  user: "storyAdmin",
  pwd: "password123",
  roles: [
    { role: "dbAdmin", db: "insta_clone" }
  ]
})

---

## Task 3: Create Read-Only User

db.createUser({
  user: "feedViewer",
  pwd: "password123",
  roles: [
    { role: "read", db: "insta_clone" }
  ]
})

---

## Task 4: Test Authentication

// Login as feedViewer (run in terminal)
mongosh -u feedViewer -p password123 --authenticationDatabase insta_clone

// Try inserting document
db.posts.insertOne({
  username: "testUser",
  caption: "Test post"
})

// Expected:
// Error: not authorized (because read-only user cannot write data)

---

## Task 5: List Users & Roles

db.getUsers()

// Explanation:
// read → can only view data
// dbAdmin → can manage database structure (indexes, users, etc.)

---

## Submission
- Screenshots of user creation
- Authentication test output
- Explanation of roles
