# MongoDB Practical Task: Update Operators

## Objective
Learn how to use MongoDB update operators: $set, $unset, $push, $addToSet, and $inc.

---

## Task 1: Update Genre using $set

db.playlists.updateOne(
  { name: "Evening Vibes" },
  { $set: { genre: "Chill" } }
)

---

## Task 2: Remove Field using $unset

db.restaurants.updateMany(
  { temporaryOffer: { $exists: true } },
  { $unset: { temporaryOffer: "" } }
)

---

## Task 3: Add Song using $push

db.playlists.updateOne(
  { _id: 101 },
  { $push: { songs: "Calm Waters" } }
)

---

## Task 4: Add Unique Tag using $addToSet

db.products.updateOne(
  { sku: "F12345" },
  { $addToSet: { tags: "trending" } }
)

---

## Task 5: Decrease Stock using $inc

db.products.updateOne(
  { name: "Wireless Earbuds", stock: { $gt: 0 } },
  { $inc: { stock: -1 } }
)

---

## Constraint Explanation
The condition { stock: { $gt: 0 } } ensures stock never goes below zero.

---

## Submission
- Screenshots of all updates
- Before and after results
- Explanation of each operator
