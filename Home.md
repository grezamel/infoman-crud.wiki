## 📍 Base URL
_http://localhost:8000/_

***

## 🧑‍🎓 Create Student
* Method: POST
* Endpoint: /create.php
* Description: Adds a new student to the database.

### 🔸 Input
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 20,
  "course": "Computer Science"
}
```

### 🔹 Output
```json
{
  "message": "Student created successfully",
  "id": "6819ba74ec228809a0089d52"
}
```

***

## 📋 Read Students
* Method: GET
* Endpoint: /read.php
* Description: Fetches all student records.

### 🔹 Output
```json
[
  {
    "_id": "6819ba74ec228809a0089d52",
    "name": "John Doe",
    "email": "john@example.com",
    "age": 20,
    "course": "Computer Science",
    "enrolled_at": {
      "$date": {
        "$numberLong": "1746516596374"
      }
    }
  }
]
```

***

## ✏️ Update Student
* Method: PUT
* Endpoint: /update.php
* Description: Updates student details by ID.

### 🔸 Input
```json
{
  "id": "6819ba74ec228809a0089d52",
  "name": "Jane Doe",
  "email": "jane@example.com",
  "age": 20,
  "course": "Computer Science"
}
```

### 🔹 Output
```json
{
  "message": "Student updated successfully"
}
```

***

## ❌ Delete Student
* Method: DELETE
* Endpoint: /delete.php
* Description: Deletes a student by ID.

### 🔸 Input
```json
{
  "id": "6819ba74ec228809a0089d52"
}
```

### 🔹 Output
```json
{
  "message": "Student deleted successfully"
}
```