# SujhavMitra

**SujhavMitra** is an intelligent recommendation system featuring a Flask backend and React frontend that provides personalized book and movie recommendations using machine learning models. The system features user authentication, JWT-based authorization, collaborative filtering, and content-based recommendation algorithms.

## 🚀 Features

### Core Functionality

- **User Management**: Registration, login, profile updates, and deletion with bcrypt password hashing
- **JWT Authentication**: Secure token-based authentication with role-based access control
- **Book Recommendations**:
  - Content-based filtering using TF-IDF and cosine similarity
  - Collaborative filtering based on user ratings
  - Personalized recommendations based on user rating history
- **Movie Recommendations**:
  - ML-powered movie suggestions with TF-IDF analysis
  - Similarity-based recommendations
  - Detailed feature analysis for recommendations
- **User Ratings System**: Rate books (1-10 scale) with personalized recommendations
- **Wishlist Management**: Save books and movies to personal wishlists
- **Activity Tracking**: Monitor user actions and interactions
- **Popular Content Discovery**: Trending books and movies for new users

### Technical Features

- RESTful API design
- MySQL database with connection pooling
- Pickle-based ML model storage
- Comprehensive error handling
- Input validation and sanitization
- Activity logging system
- Responsive React frontend with modern UI
- Real-time search and filtering

---

## 🛠️ Tech Stack

**Backend**

- **Backend Framework**: Flask (Python 3.7+)
- **Database**: MySQL with mysql-connector
- **Authentication**: JWT (PyJWT) with bcrypt password hashing
- **Machine Learning**: Scikit-learn, Pandas, NumPy
- **Data Processing**: Pickle for model serialization
- **HTTP**: CORS enabled for cross-origin requests

**Frontend**

- **Framework**: React 18+
- **Routing**: React Router DOM
- **HTTP** Client: Axios
- **Styling**: CSS3 with modern design patterns
- **State Management**: React Hooks (useState, useEffect, useContext)
- **Icons**: Custom SVG icons or icon libraries
- **Build Tool**: Create React App / Vite

---

## 🚀 Setup and Installation

### Prerequisites

- Python 3.7 or higher
- MySQL Server 5.7+
- Git (optional, for cloning)
- pip (Python package manager)

### Clone the Repository

```bash
git lfs install  # If using Git LFS for large model files
git clone https://github.com/kaibad/SujhavMitra.git
cd SujhavMitra/backend
```

### Create Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

**Required packages include:**

- Flask
- Flask-CORS
- mysql-connector-python
- PyJWT
- bcrypt
- pandas
- numpy
- scikit-learn

### Configure Application

Update `configs/config.py` with your database credentials:

```python
dbconfig = {
    "host": "localhost",
    "port": 3306,
    "user": "your_mysql_username",
    "password": "your_mysql_password",
    "database": "sujhavmitra_db"
}

JWT_SECRET = "your_secure_jwt_secret_key_here"
```

**Important:** Use a strong, random JWT secret in production!

### Prepare Model Files

Ensure all required pickle files are in the `models/` directory:

- `books.pkl`
- `popular_books_df.pkl`
- `similarity_scores.pkl`
- `book_user_matrix.pkl`
- `movie_list.pkl`
- `movie_homepage_link.pkl`
- `similarity_movies.pkl`
- `tfidf_vectorizer.pkl`
- `tfidf_vectors.pkl`

### Run the Application

```bash
python app.py
```

Or using Flask CLI:

```bash
flask run
```

The server will start at: `http://127.0.0.1:5000/`

---

## 📚 API Documentation

### Authentication

Protected endpoints require a JWT token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

Get a token by logging in via `/user/login`.

---

### 👤 User Management

#### 1. User Registration

```http
POST /user/signup
Content-Type: application/x-www-form-urlencoded

name=John Doe
email=john@example.com
phone=+1234567890
password=securepassword123
```

**Response (201):**

```json
{
  "message": "User registered successfully"
}
```

**Validation Rules:**

- Email must be valid format
- Phone must be at least 10 digits
- Password must be at least 6 characters
- Email must be unique

#### 2. User Login

```http
POST /user/login
Content-Type: application/x-www-form-urlencoded

email=john@example.com
password=securepassword123
```

**Response (200):**

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

Token is valid for 24 hours.

#### 3. Get All Users (Admin Only)

```http
GET /user/all
Authorization: Bearer <admin_token>
```

**Response (200):**

```json
{
  "users": [
    {
      "id": 1,
      "name": "John Doe",
      "phone": "+1234567890",
      "email": "john@example.com",
      "role_id": 3
    }
  ]
}
```

#### 4. Update User Profile

```http
PATCH /user/updateProfile
Authorization: Bearer <user_token>
Content-Type: application/x-www-form-urlencoded

id=1
name=Updated Name
phone=+1987654321
```

Optional fields: `name`, `phone`, `email`, `password`

**Response (200):**

```json
{
  "message": "User updated successfully"
}
```

#### 5. Delete User Profile

```http
DELETE /user/deleteprofile/<user_id>
Authorization: Bearer <user_token>
```

**Response (200):**

```json
{
  "message": "User deleted successfully"
}
```

---

### 📖 Book Recommendations

#### 1. Get Popular Books

```http
GET /recommend/book
```

**Response (200):**

```json
{
  "popular_books": [
    {
      "title": "The Great Gatsby",
      "author": "F. Scott Fitzgerald",
      "isbn": "9780743273565",
      "publishdate": 1925,
      "publisher": "Scribner",
      "imageurl": "https://example.com/image.jpg"
    }
  ]
}
```

#### 2. Get Book Recommendations by Title

```http
GET /recommend/book?title="The Great Gatsby"
```

**Response (200):**

```json
{
  "recommendations": [
    {
      "title": "To Kill a Mockingbird",
      "author": "Harper Lee",
      "isbn": "9780061120084",
      "publishdate": 1960,
      "publisher": "J.B. Lippincott & Co.",
      "imageurl": "https://example.com/image.jpg"
    }
  ]
}
```

#### 3. Get Book by ISBN

```http
GET /book/<isbn>
```

#### 4. Get Book by Title

```http
GET /book/by-title?title=The Great Gatsby
```

---

### 🎬 Movie Recommendations

#### 1. Get Popular Movies

```http
GET /recommend/movie
```

**Response (200):**

```json
{
  "popular_movie": [
    {
      "id": 550,
      "title": "Fight Club",
      "overview": "An insomniac office worker...",
      "genres": ["Drama", "Thriller"],
      "cast": ["Brad Pitt", "Edward Norton"],
      "crew": "David Fincher",
      "homepage": "http://www.foxmovies.com/movies/fight-club",
      "image": "https://image.tmdb.org/t/p/w500/...",
      "popularity": 63.869,
      "vote_average": 8.4
    }
  ]
}
```

#### 2. Get Movie Recommendations

```http
GET /recommend/movie?title="Fight Club"
```

**Response (200):**

```json
{
  "recommendations": [
    {
      "id": 807,
      "title": "Se7en",
      "overview": "Two homicide detectives...",
      "genres": ["Crime", "Mystery", "Thriller"],
      "similarity": "85.32%"
    }
  ]
}
```

#### 3. Get Movie Recommendations with TF-IDF Analysis

```http
GET /recommend/movie?title="Fight Club"&include_tfidf=true&top_features=10
```

**Response includes:**

- Recommendations with similarity scores
- Common features between movies
- TF-IDF analysis of the query movie

#### 4. Get Movie TF-IDF Analysis

```http
GET /movie/tfidf-analysis?title="Fight Club"&top_n=20
```

Shows detailed feature weights for a specific movie.

#### 5. Get Movie by ID

```http
GET /movie/<movie_id>
```

#### 6. Get All Movie Titles

```http
GET /movies/all
```

Returns first 15 unique movies for autocomplete/dropdown.

---

### ⭐ User Ratings & Personalized Recommendations

#### 1. Add or Update Rating

```http
POST /rating/add
Authorization: Bearer <user_token>
Content-Type: application/json

{
  "isbn": "9780743273565",
  "book_title": "The Great Gatsby",
  "rating": 8
}
```

Rating must be between 1-10.

**Response (200):**

```json
{
  "message": "Rating added successfully",
  "rating_id": 1,
  "user_id": 1,
  "isbn": "9780743273565",
  "book_title": "The Great Gatsby",
  "rating": 8
}
```

#### 2. Get My Ratings

```http
GET /rating/my-ratings
Authorization: Bearer <user_token>
```

**Response (200):**

```json
{
  "user_id": 1,
  "ratings": [
    {
      "id": 1,
      "isbn": "9780743273565",
      "book_title": "The Great Gatsby",
      "rating": 8,
      "author": "F. Scott Fitzgerald",
      "publisher": "Scribner",
      "publishdate": 1925,
      "imageurl": "https://...",
      "created_at": "2025-01-15 10:30:00",
      "updated_at": "2025-01-15 10:30:00"
    }
  ],
  "count": 1
}
```

#### 3. Update Rating

```http
PATCH /rating/update/<rating_id>
Authorization: Bearer <user_token>
Content-Type: application/json

{
  "rating": 9
}
```

#### 4. Delete Rating

```http
DELETE /rating/delete/<rating_id>
Authorization: Bearer <user_token>
```

#### 5. Get Personalized Recommendations

```http
GET /recommend/my-recommendations?limit=10
Authorization: Bearer <user_token>
```

**Response (200):**

```json
{
  "user_id": 1,
  "based_on_ratings": 5,
  "recommendations": [
    {
      "title": "1984",
      "author": "George Orwell",
      "isbn": "9780451524935",
      "publishdate": 1949,
      "publisher": "Signet Classic",
      "imageurl": "https://...",
      "recommendation_score": "87.45%",
      "similar_to": [
        {
          "book": "The Great Gatsby",
          "your_rating": "8/10",
          "similarity": "92.3%",
          "contribution": "73.8%"
        }
      ]
    }
  ]
}
```

**Algorithm:** Uses collaborative filtering with exponential weighting based on user ratings. Higher ratings (8-10) have significantly more influence than lower ratings (1-5).

#### 6. Get User Ratings (Admin)

```http
GET /rating/user/<user_id>
Authorization: Bearer <admin_token>
```

---

### 💝 Wishlist Management

#### 1. Add to Wishlist

```http
POST /wishlist/add
Authorization: Bearer <user_token>
Content-Type: application/json

{
  "item_type": "book",
  "item_id": "9780743273565",
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "imageurl": "https://..."
}
```

`item_type` must be either `"book"` or `"movie"`.

**Response (201):**

```json
{
  "message": "Book added to wishlist successfully",
  "status": "success"
}
```

#### 2. Get Wishlist

```http
GET /wishlist
Authorization: Bearer <user_token>
```

Optional: Filter by type with `?type=book` or `?type=movie`

**Response (200):**

```json
{
  "wishlist": [
    {
      "id": 1,
      "item_type": "book",
      "item_id": "9780743273565",
      "title": "The Great Gatsby",
      "data": {
        "author": "F. Scott Fitzgerald",
        "imageurl": "https://..."
      },
      "added_at": "2025-01-15 10:30:00"
    }
  ],
  "count": 1
}
```

#### 3. Remove from Wishlist

```http
DELETE /wishlist/remove/<wishlist_id>
Authorization: Bearer <user_token>
```

**Response (200):**

```json
{
  "message": "Item removed from wishlist",
  "status": "success"
}
```

#### 4. Clear Wishlist

```http
DELETE /wishlist/clear
Authorization: Bearer <user_token>
```

Optional: Clear specific type with `?type=book` or `?type=movie`

**Response (200):**

```json
{
  "message": "Wishlist cleared successfully",
  "items_removed": 5
}
```

---

### 📊 User Activity

#### Get User Activity

```http
GET /user/activity?limit=50
Authorization: Bearer <user_token>
```

Admins can view all activity or specify `?user_id=<id>` for specific users.

**Response (200):**

```json
{
  "activities": [
    {
      "id": 1,
      "user_id": 1,
      "action": "Added book 'The Great Gatsby' to wishlist",
      "timestamp": "2025-01-15 10:30:00"
    }
  ],
  "count": 1
}
```

---

## 🔒 Security Features

### Password Security

- **bcrypt Hashing**: All passwords hashed with salt
- **Minimum Length**: 6 characters required
- **No Plain Text Storage**: Passwords never stored in plain text
- **Secure Verification**: Constant-time comparison

### JWT Authentication

- **HS256 Algorithm**: Industry-standard token signing
- **24-Hour Expiry**: Automatic token expiration
- **Role-Based Access**: Different permission levels
- **Secure Payload**: User info embedded in token

### Database Security

- **Parameterized Queries**: Prevents SQL injection
- **Connection Pooling**: Fresh connections per request
- **Auto-commit**: Ensures data consistency
- **Foreign Keys**: Referential integrity with cascade delete

### Input Validation

- **Email Validation**: Regex-based format checking
- **Phone Validation**: Format verification
- **Rating Bounds**: 1-10 scale enforcement
- **Type Validation**: Enum constraints for item types

---

## 🤖 Machine Learning Models

### Book Recommendation Engine

**Content-Based Filtering:**

- **Algorithm**: TF-IDF vectorization with cosine similarity
- **Features**: Book titles, authors, publishers
- **Similarity Metric**: Cosine similarity (0-1 scale)
- **Model Files**:
  - `books.pkl` - Complete dataset
  - `similarity_scores.pkl` - Precomputed similarity matrix
  - `book_user_matrix.pkl` - User-item interaction matrix

**Collaborative Filtering:**

- **Algorithm**: User-based collaborative filtering with exponential weighting
- **Input**: User ratings (1-10 scale)
- **Weighting**: Exponential (rating²) to emphasize high ratings
- **Output**: Top-N personalized recommendations with similarity explanations

### Movie Recommendation Engine

**Content-Based Filtering:**

- **Algorithm**: TF-IDF with cosine similarity
- **Features**:
  - Movie genres
  - Cast members
  - Crew (directors, writers)
  - Plot overview
  - Keywords
- **Similarity Metric**: Cosine similarity
- **Model Files**:
  - `movie_list.pkl` - Complete dataset
  - `similarity_movies.pkl` - Similarity matrix
  - `tfidf_vectorizer.pkl` - Trained vectorizer
  - `tfidf_vectors.pkl` - Precomputed vectors
  - `movie_homepage_link.pkl` - Additional metadata

**TF-IDF Analysis Features:**

- Extract top features for any movie
- Compare feature overlap between similar movies
- Explain why movies are recommended together
- View contribution scores for each feature

---

## 🛠️ Error Handling

### HTTP Status Codes

| Code | Meaning      | Example                                     |
| ---- | ------------ | ------------------------------------------- |
| 200  | Success      | Request completed successfully              |
| 201  | Created      | New resource created (signup, rating added) |
| 400  | Bad Request  | Invalid input, missing required fields      |
| 401  | Unauthorized | Invalid/missing token, wrong credentials    |
| 403  | Forbidden    | Insufficient permissions                    |
| 404  | Not Found    | Resource doesn't exist                      |
| 500  | Server Error | Database connection failed, internal error  |

### Common Error Responses

**400 Bad Request:**

```json
{
  "error": "Email and password are required"
}
```

**401 Unauthorized:**

```json
{
  "ERROR": "INVALID_TOKEN"
}
```

**403 Forbidden:**

```json
{
  "ERROR": "ACCESS_DENIED"
}
```

**404 Not Found:**

```json
{
  "error": "Movie not found"
}
```

**500 Internal Server Error:**

```json
{
  "error": "Database connection failed"
}
```

---

## 🧪 Testing

### Manual Testing with cURL

**1. Register a new user:**

```bash
curl -X POST http://127.0.0.1:5000/user/signup \
  -d "name=Test User" \
  -d "email=test@example.com" \
  -d "phone=+1234567890" \
  -d "password=password123"
```

**2. Login and save token:**

```bash
TOKEN=$(curl -X POST http://127.0.0.1:5000/user/login \
  -d "email=test@example.com" \
  -d "password=password123" \
  | jq -r '.token')
```

**3. Get book recommendations:**

```bash
curl "http://127.0.0.1:5000/recommend/book?title=The+Great+Gatsby"
```

**4. Rate a book:**

```bash
curl -X POST http://127.0.0.1:5000/rating/add \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"isbn": "9780743273565", "book_title": "The Great Gatsby", "rating": 9}'
```

**5. Get personalized recommendations:**

```bash
curl http://127.0.0.1:5000/recommend/my-recommendations \
  -H "Authorization: Bearer $TOKEN"
```

**6. Add to wishlist:**

```bash
curl -X POST http://127.0.0.1:5000/wishlist/add \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"item_type": "book", "item_id": "9780743273565", "title": "The Great Gatsby"}'
```

### Testing with Postman

1. Import endpoints as a collection
2. Set up environment variable for JWT token
3. Use Pre-request Script to auto-add Bearer token:

```javascript
pm.environment.set("token", pm.response.json().token);
```

---

## 🆘 Troubleshooting

### Common Issues

**1. Database Connection Error**

```
Error: Database connection not established
```

**Solution:**

- Verify MySQL server is running
- Check credentials in `configs/config.py`
- Ensure database exists
- Check firewall settings

**2. Import Errors**

```
ModuleNotFoundError: No module named 'flask'
```

**Solution:**

- Activate virtual environment
- Install dependencies: `pip install -r requirements.txt`

**3. Model Files Missing**

```
FileNotFoundError: [Errno 2] No such file or directory: 'models/books.pkl'
```

**Solution:**

- Ensure all `.pkl` files are in `models/` directory
- Check file permissions
- Verify Git LFS is set up for large files

**4. JWT Token Issues**

```
ERROR: INVALID_TOKEN
```

**Solution:**

- Verify JWT_SECRET is set correctly
- Check token hasn't expired (24 hours)
- Ensure proper Authorization header format: `Bearer <token>`
- Don't include quotes around the token

**5. Connection Timeout**

```
Error: Lost connection to MySQL server
```

**Solution:**

- Increase `connect_timeout` in database config
- Use connection pooling
- Check network stability
- Fresh connections are created per request to avoid stale connections

---

## 👥 Authors

- **Your Name** - Kailash Badu
