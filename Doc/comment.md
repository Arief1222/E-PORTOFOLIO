
### API Documentation

#### Base URL: `/api`
---

### Comment Endpoints

#### Create comment
- **URL**: `/comments`
- **Method**: `POST`
- **Request Body**:
  ```json
    {
    "portfolio_id": 1,
    "student_id": 1,
    "content": "Great portfolio!"
    }
  ```
- **Response**:
  ```json
    {
    "comment_id": 1,
    "portfolio_id": 1,
    "student_id": 1,
    "content": "Great portfolio!",
    "created_at": "2023-06-01T10:00:00.000Z",
    "updated_at": "2023-06-01T10:00:00.000Z"
    }

  ```

#### Get comment by ID
- **URL**: `/comments/:comment_id`
- **Method**: `GET`
- **URL Parameters**:
  - `comment_id` (integer): ID of the comment to retrieve.
- **Response**:
  ```json
  {
  "comment_id": 1,
  "portfolio_id": 1,
  "student_id": 1,
  "content": "Great portfolio!",
  "created_at": "2023-06-01T10:00:00.000Z",
  "updated_at": "2023-06-01T10:00:00.000Z"
  }
  ```

#### Update comment
- **URL**: `/comments/:comment_id`
- **Method**: `PUT`
- **URL Parameters**:
  - `comment_id` (integer): ID of the comment to update.
- **Request Body**:
  ```json
    {
    "portfolio_id": 1,
    "student_id": 1,
    "content": "Great portfolio!"
    }
  ```
- **Response**:
  ```json
   {
  "comment_id": 1,
  "portfolio_id": 1,
  "student_id": 1,
  "content": "Great portfolio!",
  "created_at": "2023-06-01T10:00:00.000Z",
  "updated_at": "2023-06-01T10:00:00.000Z"
  }
  ```

#### Delete comment
- **URL**: `/comments/:comment_id`
- **Method**: `DELETE`
- **URL Parameters**:
  - `comment_id` (integer): ID of the comment to delete.
- **Response**:
  ```json
  {
    "message": "comment deleted successfully."
  }
  ```
