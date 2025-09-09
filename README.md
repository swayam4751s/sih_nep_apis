# AI Timetable Generator API

A complete REST API for AI-based Timetable Generation aligned with NEP 2020, built with Next.js and MongoDB.

## 🚀 Features

- **Authentication & User Management** (Admin, Faculty, Student roles)
- **Data Management** (Students, Faculty, Courses, Rooms, Timeslots)
- **Bulk Upload** (CSV/Excel support)
- **AI-based Timetable Generation** with conflict detection
- **Export Functionality** (PDF, Excel)
- **Simulation & What-if Scenarios**
- **Dashboard & Analytics**
- **JWT-based Authentication**
- **MongoDB Atlas Integration**

## 📋 API Endpoints

### 1. Authentication & User Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register user (role: admin, faculty, student) |
| POST | `/api/auth/login` | Login, returns JWT token |
| GET | `/api/auth/profile` | Get logged-in user profile |
| POST | `/api/auth/logout` | Logout (invalidate token) |

### 2. Data Management APIs

#### Students
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students` | Get all students (with pagination & search) |
| POST | `/api/students` | Add new student |
| GET | `/api/students/:id` | Get student by ID |
| PUT | `/api/students/:id` | Update student |
| DELETE | `/api/students/:id` | Delete student |

#### Faculty
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/faculty` | Get all faculty (with pagination & search) |
| POST | `/api/faculty` | Add new faculty |
| GET | `/api/faculty/:id` | Get faculty by ID |
| PUT | `/api/faculty/:id` | Update faculty |
| DELETE | `/api/faculty/:id` | Delete faculty |

#### Courses
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/courses` | Get all courses (with pagination & search) |
| POST | `/api/courses` | Add new course |
| GET | `/api/courses/:id` | Get course by ID |
| PUT | `/api/courses/:id` | Update course |
| DELETE | `/api/courses/:id` | Delete course |

#### Rooms
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/rooms` | Get all rooms (with pagination & search) |
| POST | `/api/rooms` | Add new room |
| GET | `/api/rooms/:id` | Get room by ID |
| PUT | `/api/rooms/:id` | Update room |
| DELETE | `/api/rooms/:id` | Delete room |

#### Timeslots
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/timeslots` | Get all timeslots (with pagination & search) |
| POST | `/api/timeslots` | Add new timeslot |
| GET | `/api/timeslots/:id` | Get timeslot by ID |
| PUT | `/api/timeslots/:id` | Update timeslot |
| DELETE | `/api/timeslots/:id` | Delete timeslot |

### 3. Bulk Upload

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/upload/csv` | Upload data (students, faculty, courses, rooms, timeslots) |

**Query Parameters:**
- `type`: students, faculty, courses, rooms, timeslots

### 4. Timetable Generation

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/timetable/generate` | Generate timetable using AI/OR-Tools |
| GET | `/api/timetable` | List all generated timetables |
| GET | `/api/timetable/:id` | Get specific timetable (JSON) |
| DELETE | `/api/timetable/:id` | Delete a timetable |

### 5. Exports & Reports

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/timetable/:id/pdf` | Export timetable as PDF |
| GET | `/api/timetable/:id/excel` | Export timetable as Excel |
| GET | `/api/timetable/:id/analytics` | Get analytics (faculty load, room utilization, conflicts) |

### 6. Simulation & What-If Scenarios

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/simulation/faculty-availability` | Change faculty availability & regenerate |
| POST | `/api/simulation/add-course` | Add a new course & re-run scheduler |

### 7. Dashboard Stats (Admin Only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboard/summary` | Overview (total students, faculty, rooms, courses) |
| GET | `/api/dashboard/utilization` | Room/faculty utilization report |

## 🛠️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-timetable-generator
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create a `.env.local` file with:
   ```env
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/database
   JWT_SECRET=your_jwt_secret_here
   JWT_EXPIRE=7d
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your_nextauth_secret
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Access the API**
   - API Base URL: `http://localhost:3000/api`
   - Frontend Interface: `http://localhost:3000`

## 📊 Database Schema

### User
```typescript
{
  email: string;
  password: string;
  role: 'admin' | 'faculty' | 'student';
  firstName: string;
  lastName: string;
  phone?: string;
  isActive: boolean;
}
```

### Student
```typescript
{
  studentId: string;
  firstName: string;
  lastName: string;
  email: string;
  course: string;
  semester: number;
  year: number;
  subjects: string[];
  isActive: boolean;
}
```

### Faculty
```typescript
{
  facultyId: string;
  firstName: string;
  lastName: string;
  email: string;
  department: string;
  designation: string;
  subjects: string[];
  availability: Array<{
    day: string;
    startTime: string;
    endTime: string;
  }>;
  maxHoursPerWeek: number;
  isActive: boolean;
}
```

### Course
```typescript
{
  courseCode: string;
  courseName: string;
  department: string;
  credits: number;
  semester: number;
  year: number;
  type: 'core' | 'elective' | 'lab' | 'project';
  prerequisites: string[];
  maxStudents: number;
  hoursPerWeek: number;
  isActive: boolean;
}
```

### Room
```typescript
{
  roomNumber: string;
  roomName: string;
  building: string;
  floor: number;
  capacity: number;
  type: 'lecture' | 'lab' | 'seminar' | 'conference';
  equipment: string[];
  isActive: boolean;
}
```

### Timeslot
```typescript
{
  day: string;
  startTime: string;
  endTime: string;
  duration: number; // in minutes
  isActive: boolean;
}
```

## 🔐 Authentication

All API endpoints (except registration) require authentication via JWT token:

```javascript
// Include token in request headers
headers: {
  'Authorization': `Bearer ${token}`,
  'Content-Type': 'application/json'
}
```

## 📝 Usage Examples

### 1. Register a new user
```javascript
const response = await fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'admin@example.com',
    password: 'password123',
    role: 'admin',
    firstName: 'John',
    lastName: 'Doe'
  })
});
```

### 2. Login
```javascript
const response = await fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'admin@example.com',
    password: 'password123'
  })
});
const { data } = await response.json();
const token = data.token;
```

### 3. Generate Timetable
```javascript
const response = await fetch('/api/timetable/generate', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    semester: 3,
    year: 2,
    courses: ['course1', 'course2'],
    faculty: ['faculty1', 'faculty2'],
    rooms: ['room1', 'room2'],
    timeslots: ['timeslot1', 'timeslot2']
  })
});
```

### 4. Export PDF
```javascript
const response = await fetch('/api/timetable/timetableId/pdf', {
  headers: { 'Authorization': `Bearer ${token}` }
});
const blob = await response.blob();
// Handle PDF download
```

## 🎯 Hackathon Ready Features

For hackathon presentation, focus on these key endpoints:

1. **`/api/upload/csv`** - Bulk data upload
2. **`/api/timetable/generate`** - AI timetable generation
3. **`/api/timetable/:id`** - View generated timetable
4. **`/api/timetable/:id/pdf`** - Export to PDF
5. **`/api/dashboard/summary`** - Analytics dashboard

## 🚀 Future Enhancements

- Integration with Academic ERP systems
- Machine Learning recommendations
- Real-time conflict resolution
- Mobile app support
- Advanced reporting features
- Multi-institution support

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📞 Support

For support and questions, please contact the development team.

---

**Built with ❤️ for NEP 2020 compliance and hackathon excellence!**

#   s i h _ n e p _ a p i s  
 #   s i h _ n e p _ a p i s  
 #   s i h _ n e p _ a p i s  
 