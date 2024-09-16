### 1. User Registration and Login
- Users should be able to register by providing a `name`, `email`, and `role` (_student or teacher_) and log into the platform.
- **Acceptance Criteria:** 
  > - A new user can create an account by providing the required information (`name`, `email`, `password`, `role`).
  > - The user can log in using their `email` and `password`.
  > - The user should see a confirmation message upon successful registration and login.

### 2. Create a Course
- A teacher should be able to create a new course by providing a `title`, `description`, and assigning themselves as the teacher.
- **Acceptance Criteria:** 
  > - A logged-in teacher can create a new course.
  > - The course must have a `title` and `description`.
  > - The system should associate the `course` with the teacher who created it.
  > - The course will be saved, and the teacher can see it in their list of courses.

### 3. Enroll in a Course
- A student can enroll in a course by selecting it from the available list.
- **Acceptance Criteria:** 
  > - A logged-in student can view a list of available courses.
  > - The student can click "Enroll" to join the course.
  > - The system records the enrollment with the `user ID`, `course ID`, and `enrollment timestamp`.
  > - The student can now view and access the course lessons.

### 4. Add a Lesson to a Course
- A teacher should be able to add lessons to their courses by specifying a `title`, `content`, and `lesson type`.
- **Acceptance Criteria:** 
  > - A teacher can add a lesson to one of their courses.
  > - The lesson requires a `title`, `content`, and `type` (_video or text_).
  > - The system associates the lesson with the appropriate course.
  > - The lesson appears under the course in the list of lessons.

### 5. Track Lesson Progress
- The platform should track the `progress` of each student in each course and update it as they complete lessons.
- **Acceptance Criteria:** 
  > - When a student completes a lesson, their `progress` percentage in the course is updated.
  > - Progress is stored and can be viewed by the student in the course dashboard.
  > - The system marks completed lessons and provides a progress percentage for the overall course.

### 6. Ask Questions in a Lesson
- A student should be able to ask a question related to a lesson, which will be visible to other students and the teacher.
- **Acceptance Criteria:** 
  > - A student can ask a question in the forum section of a lesson.
  > - The question is saved and associated with the student and lesson.
  > - The question is visible to other students and the teacher.
  > - The question appears with a `timestamp` and the `student’s name`.

### 7. Answer Questions in a Lesson
- A teacher or student should be able to respond to questions asked in a lesson's forum.
- **Acceptance Criteria:** 
  > - A logged-in user can provide an answer to an existing question.
  > - The answer is associated with the specific question and user.
  > - The answer is displayed beneath the corresponding question.
  > - Answers have a `timestamp` and show the `responder's name`.

### 8. View Course Progress
- A student should be able to view their `progress` in a course, seeing which lessons are completed and what percentage of the course is done.
- **Acceptance Criteria:** 
  > - The student can view a progress bar or percentage for each enrolled course.
  > - Completed lessons are marked clearly in the lesson list.
  > - The progress information is updated in real time as lessons are completed.
