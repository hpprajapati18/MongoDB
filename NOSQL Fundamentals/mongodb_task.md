# MongoDB Practical Task: Foodie App Database

## Objective
Learn MongoDB installation, database creation, inserting documents, and BSON types.

## Steps

### 1. Create Database
use foodieApp

### 2. Insert First Document
db.restaurants.insertOne({
  name: "Spice Villa",
  cuisine: "Indian",
  rating: 4.5,
  location: "Ahmedabad"
})

### 3. Insert Multiple Documents
db.restaurants.insertMany([
  {
    name: "Pizza Hub",
    cuisine: "Italian",
    rating: 4.2,
    location: "Mumbai",
    menu: ["Margherita", "Farmhouse Pizza", "Garlic Bread"]
  },
  {
    name: "Dragon Bowl",
    cuisine: "Chinese",
    rating: 4.0,
    location: "Delhi",
    menu: ["Noodles", "Fried Rice", "Spring Rolls"]
  },
  {
    name: "Burger Town",
    cuisine: "Fast Food",
    rating: 3.8,
    location: "Pune",
    menu: ["Cheese Burger", "Veg Burger", "Fries"]
  }
])

### 4. Retrieve Data
db.restaurants.find().pretty()

## BSON Types
- String: name, cuisine, location
- Number: rating
- Array: menu
- Object: _id
