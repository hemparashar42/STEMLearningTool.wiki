Welcome to the STEMLearningTool wiki!

I've created a comprehensive backend for your educational platform! Here's what's included:
Key Features:
1. Authentication System

User registration and login with JWT tokens
Password hashing with bcrypt
Grade-based user profiles (9-12)

2. Subject Management

Physics, Chemistry, Mathematics, and Biology
Each subject has topics organized by grade level
Progress tracking per subject

3. Content Types

Lessons: Main learning content with interactive elements
Exercises: Practice problems
Quizzes: Timed assessments with scoring
Experiments: Virtual and physical lab activities
Simulations: Interactive visualizations

4. Learning Features

Topic prerequisites and learning paths
Difficulty levels (Easy, Medium, Hard)
Interactive elements and visualizations
Key points and examples for each lesson
Step-by-step experiment procedures

5. Progress Tracking

Lesson completion tracking
Time spent on each lesson
Quiz scores and attempts
Personal analytics dashboard
Leaderboard system

6. Advanced Functionality

Search across all content
User progress analytics
Quiz submission and automatic grading
Safety precautions for experiments

Database Models:
Core Models:

User - Student profiles with authentication
Topic - Subject chapters/units
Lesson - Individual learning content
Question - Practice questions
Quiz - Timed assessments
QuizAttempt - Quiz submission records
UserProgress - Learning progress tracking
Experiment - Lab activities

Additional Features:
9. Bookmark - Save favorite lessons
10. Note - Personal study notes
11. Achievement - Gamification badges
12. StudyStreak - Daily learning streaks
13. Discussion - Community Q&A forum
14. DiscussionReply - Forum responses
Key Features:

Rich JSON fields for flexible content (interactive elements, examples, visualizations)
Many-to-many relationships (quizzes ↔ questions, users ↔ achievements)
Automatic timestamps (created_at, updated_at)
Cascade deletes for data integrity
Indexes on frequently queried fields
Enums for consistent data types
Setup Instructions:

# Install dependencies
pip install sqlalchemy pymysql

# Create MySQL database
mysql -u root -p
CREATE DATABASE edulearn CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# Update connection string in the code:
DATABASE_URL = "mysql+pymysql://root:your_password@localhost:3306/edulearn"

# Run the script to create tables
python database_models.py
