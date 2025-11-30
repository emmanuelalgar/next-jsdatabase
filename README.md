# Next.js MySQL CRUD Application

A simple Next.js project that connects to a MySQL database using REST API on the backend and Axios on the frontend.

## Features

- ✅ MySQL database integration
- ✅ REST API endpoints (GET, POST, PUT, DELETE)
- ✅ Frontend with Axios for API calls
- ✅ Full CRUD operations (Create, Read, Update, Delete)
- ✅ Modern and responsive UI

## Prerequisites

- Node.js (v18 or higher)
- MySQL Server (v8.0 or higher)
- npm or yarn

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Database Setup

Create a MySQL database and table:

```sql
CREATE DATABASE nextjs_users;

USE nextjs_users;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Environment Variables

Create a `.env.local` file in the root directory:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=nextjs_users
```

**Note:** Replace `your_password` with your actual MySQL password.

### 4. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## API Endpoints

### GET /api/users
Fetch all users

**Response:**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
]
```

### POST /api/users
Add a new user

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Response:**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "message": "User created successfully"
}
```

### PUT /api/users/[id]
Update a user by ID

**Request Body:**
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

**Response:**
```json
{
  "id": 1,
  "name": "Jane Doe",
  "email": "jane@example.com",
  "message": "User updated successfully"
}
```

### DELETE /api/users/[id]
Delete a user by ID

**Response:**
```json
{
  "message": "User deleted successfully"
}
```

## Project Structure

```
.
├── lib/
│   └── db.js              # MySQL connection pool
├── pages/
│   ├── api/
│   │   └── users/
│   │       ├── index.js   # GET, POST endpoints
│   │       └── [id].js    # PUT, DELETE endpoints
│   ├── _app.js            # Next.js app component
│   └── index.js           # Frontend page
├── styles/
│   ├── globals.css        # Global styles
│   └── Home.module.css    # Component styles
├── package.json
├── next.config.js
└── README.md
```

## Technologies Used

- **Next.js 14** - React framework
- **React 18** - UI library
- **Axios** - HTTP client for API calls
- **MySQL2** - MySQL client for Node.js
- **CSS Modules** - Component-scoped styling

## Usage

1. **View Users**: All users are displayed automatically on the page
2. **Add User**: Fill in the form and click "Add User"
3. **Edit User**: Click the "Edit" button on any user card, modify the form, and click "Update User"
4. **Delete User**: Click the "Delete" button on any user card and confirm

## Troubleshooting

### Database Connection Issues

- Ensure MySQL server is running
- Verify database credentials in `.env.local`
- Check that the database and table exist

### Port Already in Use

If port 3000 is already in use, Next.js will automatically use the next available port.

## License

MIT

