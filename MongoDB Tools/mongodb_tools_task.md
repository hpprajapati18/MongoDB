# MongoDB Practical Task: MongoDB Tools (Compass, Atlas, Import/Export)

## Objective
Learn to use MongoDB Compass, MongoDB Atlas, and CLI tools (mongoexport & mongoimport).

---

## Task 1: Install Compass & Create DB

1. Install MongoDB Compass
2. Connect to local MongoDB (mongodb://localhost:27017)
3. Create database: spotifyDB
4. Create collection: playlists

---

## Task 2: Import JSON Data (Compass)

1. Create collection: zomatoRestaurants
2. Import JSON file with at least 10 documents

Sample format:
[
  { "name": "Spice Villa", "cuisine": "Indian", "rating": 4.5 },
  { "name": "Pizza Hub", "cuisine": "Italian", "rating": 4.2 }
]

---

## Task 3: MongoDB Atlas Setup

1. Create free account on MongoDB Atlas
2. Create cluster
3. Create database: instaClone

---

## Task 4: Export & Import Data

# Export (local)
mongoexport --db=spotifyDB --collection=zomatoRestaurants --out=restaurants.json

# Import (Atlas)
mongoimport --uri="YOUR_ATLAS_CONNECTION_STRING" --db=instaClone --collection=zomatoRestaurants --file=restaurants.json --jsonArray

---

## Task 5: Verify in Compass

1. Connect Compass to Atlas
2. Open instaClone database
3. Open zomatoRestaurants collection
4. Verify documents count

---

## Submission
- Screenshot of Compass (local DB)
- Screenshot of Atlas cluster
- Export/import commands
- Final data verification
