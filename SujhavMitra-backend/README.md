# SujhavMitra – Flask Backend

**SujhavMitra** is an intelligent recommendation system backend built with Flask that provides personalized book and movie recommendations using machine learning models. The system features user authentication, JWT-based authorization, collaborative filtering, and content-based recommendation algorithms.

---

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

---

## 🛠️ Tech Stack

- **Backend Framework**: Flask (Python 3.7+)
- **Database**: MySQL with mysql-connector
- **Authentication**: JWT (PyJWT) with bcrypt password hashing
- **Machine Learning**: Scikit-learn, Pandas, NumPy
- **Data Processing**: Pickle for model serialization
- **HTTP**: CORS enabled for cross-origin requests

---

## 📁 Project Structure

```
SujhavMitra/backend/
├── app.py                              # Main Flask application
├── requirements.txt                    # Python dependencies
├── README.md                          # This documentation
│
├── configs/
│   └── config.py                      # Database and JWT configuration
│
├── controller/
│   ├── user_controller.py             # User management endpoints
│   ├── book_recommend_controller.py   # Book recommendation endpoints
│   ├── movie_recommend_controller.py  # Movie recommendation endpoints
│   ├── rating_controller.py           # User rating endpoints
│   └── wishlist_controller.py         # Wishlist management endpoints
│
├── model/
│   ├── user_model.py                  # User data operations
│   ├── auth_model.py                  # Authentication logic
│   ├── book_recommend_model.py        # Book recommendation engine
│   ├── movie_recommend_model.py       # Movie recommendation engine
│   ├── rating_model.py                # Rating and collaborative filtering
│   └── wishlist_model.py              # Wishlist operations
│
├── models/                            # Trained ML models (pickle files)
│   ├── books.pkl
│   ├── popular_books_df.pkl
│   ├── similarity_scores.pkl
│   ├── book_user_matrix.pkl
│   ├── movie_list.pkl
│   ├── movie_homepage_link.pkl
│   ├── similarity_movies.pkl
│   ├── tfidf_vectorizer.pkl
│   └── tfidf_vectors.pkl
│
└── data/                              # Raw datasets (optional)
    ├── books.csv
    └── movies.csv
```

---

## 🚀 Setup and Installation

### Prerequisites

- Python 3.7 or higher
- MySQL Server 5.7+
- Git (optional, for cloning)
- pip (Python package manager)

### 1. Clone the Repository

```bash
git lfs install  # If using Git LFS for large model files
git clone <repository-url>
cd SujhavMitra/backend
```

### 2. Create Virtual Environment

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

### 3. Install Dependencies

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

### 4. Database Setup

#### Step 1: Create Database

```sql
CREATE DATABASE sujhavmitra_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

#### Step 2: Create Tables

```sql
USE sujhavmitra_db;

-- Users table
CREATE TABLE sm_users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role_id INT DEFAULT 3,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_role (role_id)
);

-- User ratings table
CREATE TABLE sm_user_ratings (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    isbn VARCHAR(20) NOT NULL,
    book_title VARCHAR(500) NOT NULL,
    rating INT NOT NULL CHECK (rating BETWEEN 1 AND 10),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES sm_users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_isbn (isbn),
    UNIQUE KEY unique_user_book (user_id, isbn)
);

-- Wishlist table
CREATE TABLE sm_wishlist (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    item_type ENUM('book', 'movie') NOT NULL,
    item_id VARCHAR(50) NOT NULL,
    title VARCHAR(500) NOT NULL,
    data JSON,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES sm_users(id) ON DELETE CASCADE,
    INDEX idx_user_type (user_id, item_type),
    UNIQUE KEY unique_user_item (user_id, item_type, item_id)
);

-- User activity log
CREATE TABLE sm_user_activity (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    action VARCHAR(500) NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES sm_users(id) ON DELETE CASCADE,
    INDEX idx_user_timestamp (user_id, timestamp)
);

-- Accessibility table for role-based access control
CREATE TABLE accessibility_view (
    id INT PRIMARY KEY AUTO_INCREMENT,
    endpoint VARCHAR(255) NOT NULL,
    role_id INT NOT NULL,
    INDEX idx_endpoint (endpoint),
    INDEX idx_role (role_id)
);
```

#### Step 3: Insert Sample Accessibility Rules

```sql
-- Admin (role_id = 1) can access all endpoints
-- Regular user (role_id = 3) has limited access

INSERT INTO accessibility_view (endpoint, role_id) VALUES
-- User management
('/user/all', 1),                          -- Admin only
('/user/updateProfile', 3),                -- Regular users
('/user/deleteprofile/<id>', 3),           -- Regular users

-- Rating endpoints
('/rating/add', 3),
('/rating/my-ratings', 3),
('/rating/update/<int:rating_id>', 3),
('/rating/delete/<int:rating_id>', 3),
('/recommend/my-recommendations', 3),
('/rating/user/<int:user_id>', 1),         -- Admin only
('/recommend/user/<int:user_id>', 1),      -- Admin only

-- Wishlist endpoints
('/wishlist/add', 3),
('/wishlist', 3),
('/wishlist/remove/<int:wishlist_id>', 3),
('/wishlist/clear', 3),
('/user/activity', 3);
```

### 5. Configure Application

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

### 6. Prepare Model Files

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

### 7. Run the Application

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

| Code | Meaning | Example |
|------|---------|---------|
| 200 | Success | Request completed successfully |
| 201 | Created | New resource created (signup, rating added) |
| 400 | Bad Request | Invalid input, missing required fields |
| 401 | Unauthorized | Invalid/missing token, wrong credentials |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 500 | Server Error | Database connection failed, internal error |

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

## 🚀 Deployment

### Production Checklist

- [ ] Use environment variables for sensitive data
- [ ] Enable HTTPS/SSL certificates
- [ ] Configure CORS for your frontend domain
- [ ] Set up database connection pooling
- [ ] Implement rate limiting (Flask-Limiter)
- [ ] Add comprehensive logging
- [ ] Use production WSGI server (Gunicorn/uWSGI)
- [ ] Set up monitoring and alerts
- [ ] Configure backup strategy
- [ ] Enable database replication
- [ ] Use strong JWT secret (32+ characters)
- [ ] Implement API versioning

### Environment Variables (Production)

```bash
export FLASK_ENV=production
export DB_HOST=your-db-host
export DB_PORT=3306
export DB_USER=your-db-user
export DB_PASSWORD=your-secure-password
export DB_NAME=sujhavmitra_db
export JWT_SECRET=your-very-secure-jwt-secret
export FLASK_SECRET_KEY=your-flask-secret-key
```

### Example: Deploy with Gunicorn

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### Example: Deploy with Docker

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]
```

---

## 📊 Database Schema

### Table Relationships

```
sm_users (1) ─────< (N) sm_user_ratings
    │
    └────────────< (N) sm_wishlist
    │
    └────────────< (N) sm_user_activity
```

### Key Indexes

- `sm_users`: email, role_id
- `sm_user_ratings`: user_id, isbn, unique(user_id, isbn)
- `sm_wishlist`: user_id + item_type, unique(user_id, item_type, item_id)
- `sm_user_activity`: user_id + timestamp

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

## 📝 API Rate Limits

Recommended rate limits for production:

- **Authentication**: 5 requests/minute
- **Recommendations**: 30 requests/minute
- **Ratings**: 20 requests/minute
- **Wishlist**: 30 requests/minute

Implement using Flask-Limiter or nginx.

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Add tests if applicable
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Code Style Guidelines

- Follow PEP 8 for Python code
- Use meaningful variable names
- Add docstrings to functions
- Comment complex logic
- Keep functions focused and small

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👥 Authors

- **Your Name** - Initial work

---

## 🙏 Acknowledgments

- Dataset sources: [Goodreads](https://www.goodreads.com/), [TMDb](https://www.themoviedb.org/)
- Flask documentation and community
- Scikit-learn for ML algorithms
- All contributors and users

---

## 📞 Support

For issues and questions:
- Open an issue on GitHub
- Email: support@sujhavmitra.com
- Documentation: [Link to docs]

---

**Happy Recommending! 🎉📚🎬**