# MongoDB Practical Task: CRUD Operations

## Objective
Practice MongoDB CRUD operations: insert, find, update, and delete.

---

## Task 1: Insert One Document

Create a collection 'restaurants' and insert one document:

db.restaurants.insertOne({
  name: "Burger Hub",
  cuisine: "Fast Food",
  location: "Ahmedabad",
  rating: 4.2
})

---

## Task 2: Insert Multiple Documents

Insert 3 movie documents:

db.movies.insertMany([
  { title: "Jawan", genre: "Action", releaseYear: 2023, imdbRating: 7.0 },
  { title: "Stranger Things", genre: "Sci-Fi", releaseYear: 2022, imdbRating: 8.7 },
  { title: "KGF Chapter 2", genre: "Action", releaseYear: 2022, imdbRating: 8.3 }
])

---

## Task 3: Find Products with Price < 1000

db.flipkart_products.find({
  price: { $lt: 1000 }
})

---

## Task 4: Update Restaurant Rating

db.restaurants.updateOne(
  { name: "Burger Hub" },
  { $set: { rating: 4.7 } }
)

---

## Task 5: Delete Cancelled Orders

db.orders.deleteMany({
  status: "cancelled"
})

---

## Submission
- Screenshots of all queries
- Output results
- Short explanation of each operation
