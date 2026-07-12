# MongoDB Practical Task: Indexing & Performance

## Objective
Learn how indexing improves query performance in MongoDB.

---

## Task 1: Insert Documents & Query

db.restaurants.insertMany([
  { name: "Pizza Palace", cuisine: "Italian", location: "Ahmedabad", rating: 4.5 },
  { name: "Pasta Point", cuisine: "Italian", location: "Surat", rating: 4.2 },
  { name: "Dragon House", cuisine: "Chinese", location: "Ahmedabad", rating: 4.0 },
  { name: "Wok Express", cuisine: "Chinese", location: "Surat", rating: 4.3 },
  { name: "Burger Hub", cuisine: "Fast Food", location: "Ahmedabad", rating: 3.8 },
  { name: "Taco Town", cuisine: "Mexican", location: "Mumbai", rating: 4.1 },
  { name: "Curry Corner", cuisine: "Indian", location: "Delhi", rating: 4.6 },
  { name: "Spice Villa", cuisine: "Indian", location: "Ahmedabad", rating: 4.4 },
  { name: "Sushi Zen", cuisine: "Japanese", location: "Mumbai", rating: 4.7 },
  { name: "Pizza Hub", cuisine: "Italian", location: "Ahmedabad", rating: 4.3 }
])

// Query
db.restaurants.find({ cuisine: "Italian" })

---

## Task 2: Create Index & Compare Performance

db.restaurants.createIndex({ cuisine: 1 })

// Check execution stats
db.restaurants.find({ cuisine: "Italian" }).explain("executionStats")

---

## Task 3: Compound Index

db.restaurants.createIndex({ cuisine: 1, location: 1 })

// Query
db.restaurants.find({ cuisine: "Chinese", location: "Ahmedabad" }).explain("executionStats")

---

## Task 4: Drop Index & Observe

db.restaurants.dropIndex({ cuisine: 1 })

// Run again
db.restaurants.find({ cuisine: "Italian" }).explain("executionStats")

// Observation:
// Without index, query scans more documents (COLLSCAN), slower performance.
// With index, query uses IXSCAN, faster execution.

---

## Task 5: Top 5 Pizza Restaurants in Surat

db.restaurants.find({ cuisine: "Pizza", location: "Surat" })
  .sort({ rating: -1 })
  .limit(5)

// Explanation:
// Indexing helps MongoDB quickly locate filtered data and sort efficiently.

---

## Submission
- Screenshots of queries
- Before/after performance comparison
- Explanation of indexing impact
