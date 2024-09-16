### 1. User Registration and Login
- As a User I should be able to provide a `name`, `email`, and `role` (_student or teacher_), so that I can register and log into the platform.
- **Acceptance Criteria:** 
  > - A new user can create an account by providing the required information (`name`, `email`, `password`, `role`).
  > - The user can log in using their `email` and `password`.
  > - The user should see a confirmation message upon successful registration and login.

### 2. Create a Course
- As a teacher I should be able to provide a `title`, `description`, so that I can create a new course and assign myself as the teacher.
- **Acceptance Criteria:** 
  > - A logged-in teacher can create a new course.
  > - The course must have a `title` and `description`.
  > - The system should associate the `course` with the teacher who created it.
  > - The course will be saved, and the teacher can see it in their list of courses.

### 3. Enroll in a Course
- As a student I can select a course from the available list, so that I can enroll in it.
- **Acceptance Criteria:** 
  > - A logged-in student can view a list of available courses.
  > - The student can click "Enroll" to join the course.
  > - The system records the enrollment with the `user ID`, `course ID`, and `enrollment timestamp`.
  > - The student can now view and access the course lessons.

### 4. Add a Lesson to a Course
- As a teacher I should be able to specify a `title`, `content`, and `lesson type`, so that I can add lessons to my courses.
- **Acceptance Criteria:** 
  > - A teacher can add a lesson to one of their courses.
  > - The lesson requires a `title`, `content`, and `type` (_video or text_).
  > - The system associates the lesson with the appropriate course.
  > - The lesson appears under the course in the list of lessons.

### 5. Ask Questions in a Lesson
- As a student I should be able to ask a question related to a lesson, so that they are visible to other students and the teacher.
- **Acceptance Criteria:** 
  > - A student can ask a question in the forum section of a lesson.
  > - The question is saved and associated with the student and lesson.
  > - The question is visible to other students and the teacher.
  > - The question appears with a `timestamp` and the `student’s name`.

### 6. Answer Questions in a Lesson
- As a teacher or student I should be able to see questions asked in a lesson's forum, so that I can respond to them.
- **Acceptance Criteria:** 
  > - A logged-in user can provide an answer to an existing question.
  > - The answer is associated with the specific question and user.
  > - The answer is displayed beneath the corresponding question.
  > - Answers have a `timestamp` and show the `responder's name`.

### 7. View Course Progress
- As a student I should be able to view my `progress` in a course so that I see which lessons are completed and what percentage of the course is done.
- **Acceptance Criteria:** 
  > - The student can view a progress bar or percentage for each enrolled course.
  > - Completed lessons are marked clearly in the lesson list.
  > - The progress information is updated in real time as lessons are completed.
