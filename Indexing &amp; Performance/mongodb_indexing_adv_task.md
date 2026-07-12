# MongoDB Practical Task: Indexing & Performance (Advanced)

## Objective
Understand indexing, performance measurement, and query optimization in MongoDB.

---

## Task 1: Insert Documents

db.restaurants.insertMany([
  { name: "Pizza Palace", cuisine: "Italian", location: "Ahmedabad", rating: 4.5 },
  { name: "Pasta Point", cuisine: "Italian", location: "Surat", rating: 4.2 },
  { name: "Italiano", cuisine: "Italian", location: "Mumbai", rating: 4.1 },
  { name: "Dragon House", cuisine: "Chinese", location: "Ahmedabad", rating: 4.0 },
  { name: "Wok Express", cuisine: "Chinese", location: "Surat", rating: 4.3 },
  { name: "Burger Hub", cuisine: "Fast Food", location: "Ahmedabad", rating: 3.8 },
  { name: "Curry Corner", cuisine: "Indian", location: "Delhi", rating: 4.6 },
  { name: "Spice Villa", cuisine: "Indian", location: "Ahmedabad", rating: 4.4 },
  { name: "Sushi Zen", cuisine: "Japanese", location: "Mumbai", rating: 4.7 },
  { name: "Pizza Hub", cuisine: "Italian", location: "Ahmedabad", rating: 4.3 }
])

---

## Task 2: Query with Execution Stats

db.restaurants.find({ cuisine: "Italian" }).explain("executionStats")

---

## Task 3: Create Index & Compare

db.restaurants.createIndex({ cuisine: 1 })

db.restaurants.find({ cuisine: "Italian" }).explain("executionStats")

// Compare executionTimeMillis before and after index

---

## Task 4: Compound Index & Query

db.restaurants.createIndex({ location: 1, rating: -1 })

db.restaurants.find({
  location: "Ahmedabad",
  rating: { $gt: 4 }
}).explain("executionStats")

---

## Task 5: Drop All Indexes

db.restaurants.dropIndexes()

// Verify indexes
db.restaurants.getIndexes()

---

## Expected Outcome
- Faster queries after indexing
- Use of IXSCAN instead of COLLSCAN
- Understanding of compound indexes

---

## Submission
- Screenshots of explain outputs
- Before vs after comparison
- Short explanation of performance changes
