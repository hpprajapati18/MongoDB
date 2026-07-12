# MongoDB Mini Project Task

## Tasks

### 1. Create Restaurants Collection
Create a collection named `restaurants` and insert 5 documents.

```js
db.restaurants.insertMany([
  { name: "Pizza Hub", cuisine: "Italian", location: "Ahmedabad", average_rating: 4.5 },
  { name: "Spice Villa", cuisine: "Indian", location: "Mumbai", average_rating: 4.2 },
  { name: "Sushi World", cuisine: "Japanese", location: "Delhi", average_rating: 4.8 },
  { name: "Burger Town", cuisine: "Fast Food", location: "Pune", average_rating: 4.0 },
  { name: "Green Bowl", cuisine: "Healthy", location: "Bangalore", average_rating: 4.3 }
])
```

---

### 2. Create Orders Collection
```js
db.orders.insertMany([
  {
    user_id: 1,
    restaurant_id: 1,
    items: [{ item_name: "Pizza", price: 200 }],
    total_amount: 200,
    order_date: new Date()
  },
  {
    user_id: 2,
    restaurant_id: 2,
    items: [{ item_name: "Paneer Curry", price: 250 }],
    total_amount: 250,
    order_date: new Date()
  },
  {
    user_id: 3,
    restaurant_id: 1,
    items: [{ item_name: "Burger", price: 150 }],
    total_amount: 150,
    order_date: new Date()
  }
])
```

---

### 3. Aggregation: Order Count per Restaurant
```js
db.orders.aggregate([
  {
    $group: {
      _id: "$restaurant_id",
      totalOrders: { $sum: 1 }
    }
  }
])
```

---

### 4. Top 2 Restaurants by Average Order Amount
```js
db.orders.aggregate([
  {
    $group: {
      _id: "$restaurant_id",
      avgAmount: { $avg: "$total_amount" }
    }
  },
  { $sort: { avgAmount: -1 } },
  { $limit: 2 }
])
```

---

### 5. Add Delivery Status + Count Pending Orders

#### Update with Random Status
```js
const statuses = ["pending", "out for delivery", "delivered"];

db.orders.find().forEach(order => {
  db.orders.updateOne(
    { _id: order._id },
    { $set: { delivery_status: statuses[Math.floor(Math.random() * statuses.length)] } }
  )
})
```

#### Count Pending Orders
```js
db.orders.countDocuments({ delivery_status: "pending" })
```

---

## Completed Date
2026-07-12
