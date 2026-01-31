# TalentTap - Job Portal Application

A full-stack job portal application built with Node.js, Express.js, MongoDB, and EJS. TalentTap connects job seekers with employers, providing a comprehensive platform for job searching, application management, and talent acquisition.

## Features

### For Job Seekers
- **User Registration & Profile Management**: Create detailed profiles with skills, education, and work experience
- **CV Builder**: Build professional CVs with multiple templates and download as PDF
- **Job Search**: Advanced search with filters (location, job type, salary, experience level)
- **Job Applications**: One-click apply with stored CV or custom upload
- **Saved Jobs**: Bookmark interesting positions for later
- **Application Tracking**: Monitor application status (Applied, Viewed, Shortlisted, Rejected)
- **Job Recommendations**: Personalized job suggestions based on profile

### For Employers
- **Company Profile**: Create and manage company profiles with logo and details
- **Job Posting**: Post jobs with comprehensive details (title, description, requirements, salary, etc.)
- **Job Management**: Edit, delete, activate/deactivate, and mark jobs as filled
- **Application Management**: Review applications, update status, schedule interviews
- **Talent Search**: Search for candidates by skills, location, and experience
- **Analytics Dashboard**: View statistics on jobs and applications

### General Features
- **Real-time Notifications**: Socket.io integration for instant updates
- **Responsive Design**: Mobile-first, modern UI with smooth animations
- **Secure Authentication**: Password hashing with bcrypt, session management
- **File Uploads**: Support for CVs (PDF) and profile images
- **Advanced Search**: Full-text search with multiple filters
- **Email Integration**: Ready for email notifications (nodemailer configured)

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **View Engine**: EJS (Embedded JavaScript)
- **Authentication**: Express-session with MongoDB store
- **File Upload**: Multer
- **PDF Generation**: PDFKit
- **Real-time**: Socket.io
- **Styling**: Custom CSS with modern design
- **Icons**: Font Awesome

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Setup Steps

1. **Clone the repository**
   ```bash
   cd TalentTap
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/talenttap
   SESSION_SECRET=your_secret_key_change_in_production
   PORT=3000
   NODE_ENV=development
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_email_password
   ```

4. **Start MongoDB**
   Make sure MongoDB is running on your system:
   ```bash
   # For local MongoDB
   mongod
   
   # Or use MongoDB Atlas connection string in .env
   ```

5. **Run the application**
   ```bash
   # Development mode with nodemon
   npm run dev
   
   # Or production mode
   npm start
   ```

6. **Access the application**
   Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## Project Structure

```
TalentTap/
├── public/
│   ├── css/
│   │   └── style.css          # Main stylesheet
│   ├── js/
│   │   └── main.js            # Client-side JavaScript
│   └── uploads/                # Uploaded files (CVs, logos, photos)
│       ├── cvs/
│       ├── logos/
│       └── photos/
├── views/
│   ├── partials/              # Reusable components
│   │   ├── header.ejs
│   │   └── footer.ejs
│   ├── auth/                   # Authentication pages
│   │   ├── login.ejs
│   │   ├── register.ejs
│   │   └── forgot-password.ejs
│   ├── seeker/                 # Job seeker pages
│   │   ├── dashboard.ejs
│   │   ├── profile.ejs
│   │   ├── cv-builder.ejs
│   │   ├── applications.ejs
│   │   └── saved-jobs.ejs
│   ├── employer/               # Employer pages
│   │   ├── dashboard.ejs
│   │   ├── profile.ejs
│   │   ├── post-job.ejs
│   │   ├── jobs.ejs
│   │   ├── applications.ejs
│   │   ├── application-detail.ejs
│   │   └── search-talent.ejs
│   ├── jobs/                   # Job listing pages
│   │   ├── listings.ejs
│   │   └── detail.ejs
│   ├── index.ejs               # Landing page
│   └── error.ejs               # Error page
├── model/                      # MongoDB models
│   ├── User.js
│   ├── EmployerProfile.js
│   ├── SeekerProfile.js
│   ├── Job.js
│   ├── Application.js
│   └── Notification.js
├── routes/                     # Express routes
│   ├── auth.js
│   ├── seeker.js
│   ├── employer.js
│   ├── jobs.js
│   └── api.js
├── middleware/                # Custom middleware
│   ├── auth.js
│   └── upload.js
├── controllers/                # Business logic (optional)
├── index.js                    # Main server file
├── package.json
├── .env                        # Environment variables (create this)
└── README.md
```

## Usage

### For Job Seekers

1. **Register**: Create an account selecting "Job Seeker" role
2. **Complete Profile**: Add your information, skills, education, and experience
3. **Build CV**: Use the CV builder to create a professional resume
4. **Search Jobs**: Browse available positions with advanced filters
5. **Apply**: Click "Apply Now" on job listings
6. **Track Applications**: Monitor your application status in the dashboard

### For Employers

1. **Register**: Create an account selecting "Employer" role
2. **Company Profile**: Complete your company information and upload logo
3. **Post Jobs**: Create job listings with all necessary details
4. **Manage Applications**: Review and manage candidate applications
5. **Search Talent**: Find candidates matching your requirements

## API Endpoints

### Authentication
- `GET /register` - Registration page
- `POST /register` - Create new account
- `GET /login` - Login page
- `POST /login` - Authenticate user
- `GET /logout` - Logout user

### Job Seeker Routes
- `GET /seeker/dashboard` - Seeker dashboard
- `GET /seeker/profile` - Profile page
- `POST /seeker/profile` - Update profile
- `GET /seeker/cv-builder` - CV builder page
- `POST /seeker/cv-builder/generate` - Generate CV PDF
- `POST /seeker/upload-cv` - Upload CV file
- `GET /seeker/applications` - View applications
- `GET /seeker/saved-jobs` - Saved jobs
- `POST /seeker/save-job/:id` - Save/unsave job

### Employer Routes
- `GET /employer/dashboard` - Employer dashboard
- `GET /employer/profile` - Company profile
- `POST /employer/profile` - Update company profile
- `GET /employer/post-job` - Post job page
- `POST /employer/post-job` - Create job
- `GET /employer/jobs` - Manage jobs
- `GET /employer/applications` - View applications
- `GET /employer/application/:id` - Application details
- `POST /employer/application/:id/status` - Update application status
- `GET /employer/search-talent` - Search candidates

### Job Routes
- `GET /jobs` - Job listings with search
- `GET /jobs/:id` - Job details
- `POST /jobs/:id/apply` - Apply to job

### API Routes
- `GET /api/jobs/search` - Search jobs API
- `GET /api/jobs/recommendations` - Get job recommendations
- `GET /api/notifications` - Get notifications
- `POST /api/notifications/:id/read` - Mark notification as read

## Database Schema

### User
- Role (employer/seeker)
- Email
- Password (hashed)
- Profile completion status

### SeekerProfile
- Personal information
- Skills array
- Education array
- Experience array
- Resume URL
- Saved jobs

### EmployerProfile
- Company name
- Logo
- Industry
- Description
- Contact information

### Job
- Title, description, requirements
- Salary range
- Location, job type
- Experience level
- Tags for search
- Application count

### Application
- Job reference
- Seeker reference
- Status (Applied, Viewed, Shortlisted, etc.)
- Cover letter
- CV URL
- Notes

## Security Features

- Password hashing with bcrypt
- Session-based authentication
- Input validation
- File upload validation (type and size)
- Helmet.js for security headers
- Environment variables for sensitive data

## Future Enhancements

- Email notifications (configure nodemailer)
- Dark mode toggle
- Multi-language support
- Advanced analytics with charts
- Interview scheduler with calendar
- Chat/messaging system
- Skill assessment tests
- Company reviews and ratings
- Salary insights
- Job alert subscriptions
- Social media sharing

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the ISC License.

## Support

For issues and questions, please open an issue on the repository.

---

**Built with ❤️ using Node.js and Express.js**
#   T a l e n t - T a p  
 #   T a l e n t - T a p  
 