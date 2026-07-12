# MongoDB Practical Task: Insta Clone Database

## Objective
Understand MongoDB database, collections, insert, and delete operations.

## Steps

### 1. Create Database
use insta_clone_db

### 2. Create Collection
db.createCollection("posts")

### 3. Create stories collection and insert document
db.stories.insertOne({
  username: "hanjari",
  image_url: "https://example.com/story.jpg",
  timestamp: new Date()
})

### 4. Drop stories collection
db.stories.drop()
show collections

### 5. Drop Database
db.dropDatabase()
show dbs
