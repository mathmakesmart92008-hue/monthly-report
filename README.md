# Company Software - Online Teaching Platform

A comprehensive web application for managing online teaching, student records, daily reports, and teacher schedules with role-based access control.

## Features

- **Authentication**: Signup/login with role selection (CEO, Manager, TeamLead, Member, Admin)
- **Role-Based Dashboards**: Different views for CEO, managers, team leads, and members
- **Student Records**: Create, manage, and view student data with department-level access
- **Daily Reports**: Members submit daily/weekly/monthly/yearly reports on work done
- **Teacher Schedules**: Track teacher availability (9 AM–5 PM slots) and booking status
- **CEO Comments**: CEOs can leave private comments on user records; only CEO and user can see
- **Analytics**: Daily, weekly, monthly, and yearly summaries of hours, bookings, and availability

## Tech Stack

- **Framework**: Next.js 16+ with TypeScript
- **Database**: MongoDB (Mongoose)
- **Auth**: JWT + bcrypt for secure passwords
- **UI**: React (minimal styling for now, can integrate Tailwind/Shadcn later)
- **Tools**: pnpm

## Setup

### Prerequisites

- Node.js 18+
- MongoDB Atlas account or local MongoDB instance
- pnpm or npm

### Installation

1. **Clone and install dependencies**:

```bash
cd company-software-requirements21
pnpm install
# or
npm install
```

2. **Create `.env` file** at the project root:

```bash
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/company-db
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
```

Replace:
- `mongodb+srv://...` with your MongoDB Atlas connection string
- `your-super-secret-jwt-key-...` with a strong random string

3. **Run development server**:

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000)

## Usage

### Signup & Login

- **Signup** at `/signup`: Select role, department, designation
- **Login** at `/login`: Email + password
- Token stored in localStorage (use HTTP-only cookies in production)

### Pages

| Route | Purpose |
|-------|---------|
| `/login` | User login |
| `/signup` | New user registration |
| `/dashboard` | Role-based dashboard (CEO, manager, member stats) |
| `/students` | View & add student records |
| `/schedules` | Teacher availability (add, view time slots) |
| `/comments` | Private CEO comments on users |

### API Endpoints

#### Auth
- `POST /api/auth/signup` - Register user
- `POST /api/auth/login` - Login (returns JWT)

#### Students
- `GET /api/Students` - List students (role-filtered)
- `POST /api/Students` - Add student
- `GET /api/Students/[id]` - Get single student

#### Reports
- `GET /api/reports` - Fetch reports (filter by type: daily, weekly, monthly)
- `POST /api/reports` - Create report

#### Schedules
- `GET /api/schedules` - Get schedules (filter by date)
- `POST /api/schedules` - Add time slot

#### Teacher Availability
- `GET /api/teacher-availability?period=daily|weekly|monthly|yearly` - Summary stats

#### Comments
- `POST /api/comments` - Add private comment
- `GET /api/comments?target={userId}` - Fetch comments (CEO only or self)

#### Dashboard
- `GET /api/dashboard` - Role-aware dashboard summary

## Database Schema

### User
```
{
  name?: string
  email: string (unique)
  passwordHash: string
  role: 'Member' | 'TeamLead' | 'Manager' | 'CEO' | 'Admin'
  department: string
  designation: string
  createdAt: Date
}
```

### StudentRecord
```
{
  studentName: string
  department: string
  teacherId?: ObjectId (ref User)
  status?: string
  notes?: string
  createdAt: Date
}
```

### Report
```
{
  userId: ObjectId (ref User)
  department: string
  date: Date
  type: 'daily' | 'weekly' | 'monthly' | 'yearly'
  summary: string
  entries: []
  createdAt: Date
}
```

### Schedule
```
{
  teacherId: ObjectId (ref User)
  date: Date
  start: string (HH:MM)
  end: string (HH:MM)
  studentId?: ObjectId
  subject?: string
  status: 'booked' | 'free' | 'cancelled'
  createdAt: Date
}
```

### Comment
```
{
  authorId: ObjectId (ref User)
  targetUserId: ObjectId (ref User)
  content: string
  private: boolean (default true)
  createdAt: Date
}
```

## Access Control

- **CEO**: See all students, reports, schedules, and add comments to any user
- **Manager/TeamLead**: See department-level data; manage team members
- **Member**: See own data; submit reports; manage own schedule
- **Comments**: Only CEO or the target user can view private comments

## Next Steps / Enhancements

- [ ] Add file upload for bulk student imports
- [ ] Email notifications for schedule changes
- [ ] Calendar UI for teacher schedules
- [ ] Advanced analytics & charts
- [ ] Mobile-responsive UI with Tailwind/Shadcn
- [ ] Session cookie (replace localStorage JWT)
- [ ] Rate limiting on APIs
- [ ] Audit logs for changes
- [ ] Export reports to PDF/Excel

## Troubleshooting

**MongoDB connection error**:
- Verify `MONGODB_URI` in `.env`
- Check IP allowlist in MongoDB Atlas

**JWT errors**:
- Ensure `JWT_SECRET` is set
- Check token is in `Authorization: Bearer <token>` header

**Build errors**:
- Run `npm install` again
- Clear `.next` folder: `rm -rf .next`

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Import project in Vercel dashboard
3. Add env variables: `MONGODB_URI`, `JWT_SECRET`
4. Deploy

### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

## License

MIT

## Questions?

Reach out or check the code comments for implementation details.
