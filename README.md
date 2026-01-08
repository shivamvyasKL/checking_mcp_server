# Products CRUD Application

A simple and elegant CRUD (Create, Read, Update, Delete) application for managing products, built with modern web technologies.

## 🚀 Features

- **Create** new products with details (name, description, price, category, stock)
- **Read** and display all products in a responsive table
- **Update** existing product information
- **Delete** products with confirmation
- **MongoDB Atlas** cloud database integration
- **RESTful API** with FastAPI
- **Responsive UI** with React

## 🛠️ Tech Stack

### Backend
- **FastAPI** - Modern, fast Python web framework
- **Motor** - Async MongoDB driver for Python
- **PyMongo** - MongoDB integration
- **Pydantic** - Data validation

### Frontend
- **React** - UI library
- **JavaScript (ES6+)** - Modern JavaScript
- **CSS3** - Styling with gradients and animations

### Database
- **MongoDB Atlas** - Cloud-hosted MongoDB database

## 📦 Project Structure

```
.
├── backend/
│   ├── server.py           # FastAPI server with CRUD endpoints
│   ├── requirements.txt    # Python dependencies
│   └── .env               # Environment variables (MongoDB URI)
├── frontend/
│   ├── src/
│   │   ├── App.js         # Main React component
│   │   └── App.css        # Styling
│   ├── package.json       # Node dependencies
│   └── .env              # Frontend environment variables
└── README.md
```

## 🔧 Setup Instructions

### Prerequisites
- Python 3.8+
- Node.js 14+
- MongoDB Atlas account (or local MongoDB)

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure environment variables in `.env`:
   ```
   MONGO_ATLAS_URI=your_mongodb_atlas_connection_string
   ATLAS_DB_NAME=Products
   CORS_ORIGINS=*
   ```

4. Run the FastAPI server:
   ```bash
   uvicorn server:app --reload --port 8001
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install Node dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Configure environment variables in `.env`:
   ```
   REACT_APP_BACKEND_URL=http://localhost:8001
   ```

4. Start the React development server:
   ```bash
   npm start
   # or
   yarn start
   ```

5. Open your browser and navigate to `http://localhost:3000`

## 🌐 API Endpoints

### Products API

- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get a single product by ID
- `POST /api/products` - Create a new product
- `PUT /api/products/{id}` - Update a product
- `DELETE /api/products/{id}` - Delete a product

### Request/Response Examples

**Create Product (POST /api/products):**
```json
{
  "name": "Laptop",
  "description": "High-performance laptop",
  "price": 999.99,
  "category": "Electronics",
  "stock": 50
}
```

**Response:**
```json
{
  "id": "507f1f77bcf86cd799439011",
  "name": "Laptop",
  "description": "High-performance laptop",
  "price": 999.99,
  "category": "Electronics",
  "stock": 50
}
```

## 🎨 UI Features

- Clean and modern gradient background
- Responsive form for adding/editing products
- Data table with edit and delete actions
- Confirmation dialogs for delete operations
- Real-time updates after CRUD operations
- Category badges for product classification

## 🔒 Environment Variables

### Backend (.env)
```
MONGO_ATLAS_URI=mongodb+srv://username:password@cluster.mongodb.net/Products
ATLAS_DB_NAME=Products
CORS_ORIGINS=*
```

### Frontend (.env)
```
REACT_APP_BACKEND_URL=http://localhost:8001
```

## 🚀 Deployment

### Backend Deployment
- Can be deployed to services like Heroku, Railway, or AWS
- Ensure MongoDB Atlas connection string is configured
- Set appropriate CORS origins

### Frontend Deployment
- Can be deployed to Vercel, Netlify, or any static hosting
- Update `REACT_APP_BACKEND_URL` to point to deployed backend

## 📝 License

MIT License - feel free to use this project for learning or production!

## 👨‍💻 Author

Created by shivamvyasKL

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

**Happy Coding! 🎉**