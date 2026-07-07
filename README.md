# FastAPI Product CRUD API

A simple FastAPI project that provides CRUD endpoints for products and stores data in a SQLite database using SQLAlchemy ORM.

## Features
- Create, read, update, and delete products
- SQLite database storage
- SQLAlchemy ORM-based data access
- FastAPI automatic API documentation

## Project Structure
- `main.py` - FastAPI application and routes
- `models.py` - SQLAlchemy ORM models and Pydantic schemas
- `products.db` - SQLite database file created automatically

## Requirements
Install dependencies in your virtual environment:

```bash
source myenv/bin/activate
pip install fastapi uvicorn sqlalchemy
```

## Run the Project
```bash
cd /Users/pratikpremchandnarkhede/Documents/FastAPI
source myenv/bin/activate
uvicorn main:app --reload
```

Then open:
- http://127.0.0.1:8000/docs for Swagger UI
- http://127.0.0.1:8000/redoc for ReDoc

## API Endpoints
- `GET /products` - List all products
- `GET /products/{product_id}` - Get one product
- `POST /products` - Create a new product
- `PUT /products/{product_id}` - Update a product
- `DELETE /products/{product_id}` - Delete a product

## Example Product JSON
```json
{
  "name": "Laptop",
  "description": "Gaming laptop",
  "price": 999.99,
  "quantity": 10
}
```
