# Order Processing System - MongoDB

A comprehensive web-based order processing system built with Flask and MongoDB. This application provides a complete solution for managing customers, products, and orders with a modern, responsive web interface.

## 🚀 Features

- **Customer Management**: View and manage customer information
- **Product Catalog**: Browse products with stock management
- **Order Processing**: Place orders with automatic stock updates
- **Order Tracking**: View order history and detailed order information
- **Responsive Design**: Modern web interface that works on all devices
- **Real-time Updates**: Automatic stock management on order placement

## 🛠 Tech Stack

- **Backend**: Flask (Python Web Framework)
- **Database**: MongoDB
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap
- **Python Driver**: PyMongo for MongoDB connectivity

## 📋 Prerequisites

- Python 3.7+
- MongoDB 4.0+
- pip (Python package manager)

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/ig-Lynx/order-processing-mongodb.git
cd order-processing-mongodb
```

### 2. Set Up Virtual Environment
```bash
python -m venv opsmdb
# On Windows:
opsmdb\Scripts\activate
# On macOS/Linux:
source opsmdb/bin/activate
```

### 3. Install Dependencies
```bash
pip install flask pymongo
```

### 4. MongoDB Setup
- Ensure MongoDB is running on `localhost:27017`
- The application will automatically create/use a database named `order_process_sys`
- Collections will be created automatically: `customers`, `products`, `orders`

### 5. Run the Application
```bash
python app.py
```

The application will be available at `http://localhost:5000`

## 📁 Project Structure

```
order-processing-mongodb/
├── app.py                 # Main Flask application
├── templates/             # HTML templates
│   ├── base.html         # Base template with navigation
│   ├── index.html        # Home page
│   ├── customers.html    # Customer listing
│   ├── products.html     # Product catalog
│   ├── place_order.html  # Order placement form
│   ├── list_orders.html  # Order history
│   ├── order_details.html # Order details
│   └── customer_summary.html # Customer summary
├── opsmdb/               # Virtual environment directory
├── .gitignore           # Git ignore file
└── README.md            # This file
```

## 🎯 Application Routes

| Route | Description |
|-------|-------------|
| `/` | Home page |
| `/customers` | View all customers |
| `/products` | View product catalog |
| `/place_order` | Place new orders |
| `/orders/<customer_id>` | View order history for a customer |
| `/order/<order_id>` | View detailed order information |

## 📊 Database Schema

### Customers Collection
```json
{
  "_id": ObjectId,
  "CustomerID": Number,
  "CustomerName": String,
  "Email": String,
  "Phone": String,
  "Address": String
}
```

### Products Collection
```json
{
  "_id": ObjectId,
  "ProductID": Number,
  "product_name": String,
  "price": Number,
  "stock": Number,
  "description": String
}
```

### Orders Collection
```json
{
  "_id": ObjectId,
  "customer_id": ObjectId,
  "orderDate": Date,
  "status": String,
  "items": [
    {
      "product_id": ObjectId,
      "productName": String,
      "price": Number,
      "quantity": Number
    }
  ]
}
```

## 🔧 Configuration

The application connects to MongoDB using the default connection string:
```python
mongodb://localhost:27017/
```

To modify the connection, edit the connection string in `app.py`:
```python
client = MongoClient("mongodb://localhost:27017/", serverSelectionTimeoutMS=5000)
```

## 🌐 Usage

1. **Start the Application**: Run `python app.py`
2. **Browse Products**: Navigate to `/products` to view available items
3. **View Customers**: Navigate to `/customers` to see customer information
4. **Place Orders**: Use `/place_order` to create new orders
5. **Track Orders**: View order history at `/orders/<customer_id>`

## 🔄 Sample Data

The application works with existing data in your MongoDB database. Ensure you have:
- Customer records in the `customers` collection
- Product records in the `products` collection
- Orders will be created automatically when placing orders

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB service is running
- Check if MongoDB is accessible at `localhost:27017`
- Verify MongoDB authentication settings if applicable

### Virtual Environment Issues
- Make sure you're using Python 3.7+
- Delete and recreate the virtual environment if needed
- Install all required dependencies

### Port Conflicts
- If port 5000 is in use, modify the Flask app port:
```python
if __name__ == '__main__':
    app.run(debug=True, port=5001)  # Use different port
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Support

For issues and questions:
- Create an issue on GitHub
- Check existing issues for solutions
- Review the troubleshooting section above

---

**Note**: This is the MongoDB version of the order processing system. For the SQL version, please check the separate repository.
