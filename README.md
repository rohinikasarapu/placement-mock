# 🎯 Placement Mock Test Platform

A comprehensive placement preparation platform designed to help students practice company-oriented mock examinations through structured tests, topic-wise question banks, timed assessments, and automated evaluation.

The platform follows a predefined placement examination pattern and provides a systematic way to prepare for aptitude, reasoning, verbal ability, pseudocode, numerical puzzles, and English assessments.

## 🚀 Key Features

- **Structured Mock Tests:** Company-style examinations with predefined sections, marks, and time limits.
- **Topic-Wise Question Bank:** Organizes questions across multiple subjects and topics.
- **MongoDB Integration:** Stores tests, sections, questions, options, and correct answers.
- **Automated Answer Validation:** Evaluates objective questions using verified correct answers.
- **Timed Assessments:** Individual time limits for each examination section.
- **Multiple Difficulty Levels:** Easy, Medium, and Hard questions.
- **Pseudocode Practice:** Tests programming logic and output prediction skills.
- **Numerical Puzzles:** Improves analytical and problem-solving abilities.
- **Written Assessment:** Includes descriptive English writing questions.
- **Reusable Seed Scripts:** Creates mock tests and populates MongoDB with questions.
- **Topic Coverage Tracking:** Helps identify completed and remaining topics.
- **Performance Evaluation:** Supports assessment of student performance.

## 📚 Examination Pattern

| S.No | Section | Questions | Marks | Duration |
|---|---|---:|---:|---:|
| 1 | Reasoning Ability | 15 | 15 | 25 min |
| 2 | Technical Ability (Quant) | 10 | 10 | 35 min |
| 3 | Verbal Ability | 20 | 20 | 20 min |
| 4 | Pseudocode | 5 | 10 | 10 min |
| 5 | Numerical Puzzle | 4 | 10 | 10 min |
| 6 | English Grammar | 5 | 10 | 10 min |
| 7 | English Written Test | 1 | NA | 10 min |

**Total:** 60 Questions | 75 Objective Marks | 120 Minutes

## 🛠️ Technology Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **ODM:** Mongoose
- **Environment Management:** dotenv
- **Version Control:** Git & GitHub

## 📂 Project Structure

```text
Placement-Mock-Test/
│
├── config/
│   ├── db.js
│   └── pattern.js
│
├── models/
│   ├── Test.js
│   └── Question.js
│
├── seed/
│   ├── sampleTest.js
│   ├── mockTest1.js
│   ├── mockTest2.js
│   └── mockTest3.js
│
├── utils/
│   └── schedule.js
│
├── .env
├── .gitignore
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd Placement-Mock-Test
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
MONGODB_URI=your_mongodb_connection_string
```

Replace the placeholder with your MongoDB connection string.

### 5. Run the Seed File

```bash
node seed/sampleTest.js
```

To generate additional mock tests:

```bash
node seed/mockTest1.js
node seed/mockTest2.js
node seed/mockTest3.js
```

## 🗄️ Database Design

The application uses MongoDB collections to manage examination data.

### Test Collection

Stores examination information:

- Test name
- Description
- Scheduled date
- Examination sections
- Active status
- Total marks
- Total duration

### Question Collection

Stores individual questions:

- Test ID
- Section
- Question order
- Question text
- Difficulty level
- Question type
- Options
- Correct answer
- Marks

## 🧠 Mock Test Generation Workflow

1. Collect questions from different subjects and question banks.
2. Categorize questions according to topics and sections.
3. Verify correct answers and option indices.
4. Configure examination sections using `normalizeSections()`.
5. Create the examination record in MongoDB.
6. Insert questions using `Question.insertMany()`.
7. Activate the examination after successful question insertion.
8. Conduct the mock test and evaluate objective answers.

## 🎯 Project Objectives

- Provide structured preparation for campus placement examinations.
- Improve aptitude, logical reasoning, and verbal skills.
- Strengthen programming logic through pseudocode questions.
- Help students practice under real examination time constraints.
- Maintain an organized and reusable question bank.
- Identify strengths and weaknesses through assessment.

## 🔮 Future Enhancements

- AI-powered personalized mock test generation.
- Adaptive difficulty based on student performance.
- Company-specific examination patterns.
- Detailed performance analytics and dashboards.
- Topic-wise progress reports.
- Leaderboards and student rankings.
- Excel/PDF performance report generation.
- Support for large-scale concurrent examinations.

## 👩‍💻 Author

**Kasarapu Rohini**

B.Tech – Computer Science and Engineering

Vignan's Institute of Engineering for Women

---

⭐ If you find this project useful, consider giving the repository a star!
