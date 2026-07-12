# MongoDB Practical Task: Aggregation Framework

## Objective
Learn how to use MongoDB aggregation stages like $match, $group, $sort, $limit, and $project.

---

## Task 1: Orders in Last 30 Days

db.orders.aggregate([
  {
    $match: {
      orderDate: {
        $gte: new Date(new Date().setDate(new Date().getDate() - 30))
      }
    }
  }
])

---

## Task 2: Total Amount Spent by Each User

db.orders.aggregate([
  { $unwind: "$items" },
  {
    $group: {
      _id: "$userId",
      totalSpent: {
        $sum: { $multiply: ["$items.quantity", "$items.price"] }
      }
    }
  }
])

---

## Task 3: Top 3 Cafes in Ahmedabad

db.restaurants.aggregate([
  { $match: { cuisine: "Cafe", city: "Ahmedabad" } },
  { $sort: { rating: -1 } },
  { $limit: 3 }
])

---

## Task 4: Total Box Office by Genre

db.movies.aggregate([
  {
    $group: {
      _id: "$genre",
      totalCollection: { $sum: "$boxOffice" }
    }
  },
  {
    $project: {
      _id: 0,
      genre: "$_id",
      totalCollection: 1
    }
  }
])

---

## Task 5: Daily Sales Report (Last 7 Days)

db.payments.aggregate([
  {
    $match: {
      paymentDate: {
        $gte: new Date(new Date().setDate(new Date().getDate() - 7))
      }
    }
  },
  {
    $group: {
      _id: {
        $dateToString: { format: "%Y-%m-%d", date: "$paymentDate" }
      },
      totalSales: { $sum: "$amount" }
    }
  },
  {
    $project: {
      _id: 0,
      date: "$_id",
      totalSales: 1
    }
  },
  { $sort: { date: 1 } }
])

Explanation:
Used $match to filter recent data, $group to aggregate totals, and $project to format output.

---

## Submission
- Screenshots of aggregation queries
- Output results
- Explanation of each stage
