Certainly! Below is a complete and well-organized markdown file for your documentation. You can save this text as `quiz-agent-design.md`.

---

# Quiz Agent System – Low Level Design

## 1. Class Diagram (Text UML)

```
+------------------+         +-----------------+         +---------------------+
|      User        |<>------>|      Quiz       |<--------|   QuizAttempt       |
+------------------+   1   * +-----------------+   1   * +---------------------+
| -userId: int     |         | -quizId: int    |         | -attemptId: int     |
| -username: str   |         | -topic: str     |         | -userId: int        |
| -password: str   |         | -questions: List|         | -quizId: int        |
| -email: str      |         | -createdAt: Date|         | -answers: List      |
+------------------+         +-----------------+         | -score: int         |
                                                         | -weakAreas: List    |
+-------------------+                                   +---------------------+
|    Question       |
+-------------------+
| -questionId: int  |
| -quizId: int      |
| -questionText: str|
| -options: List    |
| -correctAnswer: str|
| -explanation: str |
+-------------------+

+-------------------+
|     Feedback      |
+-------------------+
| -questionId: int  |
| -userAnswer: str  |
| -correctAnswer: str|
| -explanation: str |
+-------------------+
```

---

## 2. UML Diagram (PlantUML)

```plantuml
@startuml

class User {
  int userId
  String username
  String passwordHash
  String email
}

class Quiz {
  int quizId
  String topic
  List<Question> questions
  Date createdAt
}

class Question {
  int questionId
  int quizId
  String questionText
  List<String> options
  String correctAnswer
  String explanation
}

class QuizAttempt {
  int attemptId
  int userId
  int quizId
  List<String> answers
  int score
  List<Feedback> feedback
  List<String> weakAreas
  Date takenAt
}

class Feedback {
  int questionId
  String userAnswer
  String correctAnswer
  String explanation
}

User "1" -- "many" QuizAttempt
Quiz "1" -- "many" Question
Quiz "1" -- "many" QuizAttempt
QuizAttempt "1" -- "many" Feedback

@enduml
```
> To visualize, paste this in [PlantUML online editor](https://www.plantuml.com/plantuml/).

---

## 3. Entity Code Samples

### User

```java
public class User {
    private int userId;
    private String username;
    private String passwordHash;
    private String email;
    // getters, setters, constructors
}
```

### Question

```java
public class Question {
    private int questionId;
    private int quizId;
    private String questionText;
    private List<String> options;
    private String correctAnswer;
    private String explanation;
    // getters, setters, constructors
}
```

### Quiz

```java
public class Quiz {
    private int quizId;
    private String topic;
    private List<Question> questions;
    private Date createdAt;
    // getters, setters, constructors
}
```

### Feedback

```java
public class Feedback {
    private int questionId;
    private String userAnswer;
    private String correctAnswer;
    private String explanation;
    // getters, setters, constructors
}
```

### QuizAttempt

```java
public class QuizAttempt {
    private int attemptId;
    private int userId;
    private int quizId;
    private List<String> answers;
    private int score;
    private List<Feedback> feedback;
    private List<String> weakAreas;
    private Date takenAt;
    // getters, setters, constructors
}
```

---

## 4. REST API Sample Skeleton (Java/Spring Boot)

```java
@RestController
@RequestMapping("/api/quiz")
public class QuizController {
    @Autowired
    private QuizService quizService;

    @PostMapping
    public Quiz generateQuiz(@RequestBody Map<String, String> payload) {
        String topic = payload.get("topic");
        return quizService.generateQuiz(topic);
    }

    @PostMapping("/submit")
    public QuizResult submitQuiz(@RequestBody QuizSubmission submission) {
        return quizService.gradeQuiz(submission);
    }
}
```

---

## 5. Quiz Service Skeleton

```java
@Service
public class QuizService {
    public Quiz generateQuiz(String topic) {
        // Build prompt, call LLM API, parse and build Quiz & Questions
    }

    public QuizResult gradeQuiz(QuizSubmission submission) {
        // Compare answers, score, build feedback and detect weak areas
    }
}
```

### Submission and Result DTOs

```java
public class QuizSubmission {
    private int quizId;
    private List<String> answers;
    // getters/setters
}

public class QuizResult {
    private int score;
    private List<Feedback> feedback;
    private List<String> weakAreas;
    // getters/setters
}
```

---

## 6. Database Design (MySQL)

```sql
CREATE TABLE user (
  user_id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) UNIQUE,
  password_hash VARCHAR(255),
  email VARCHAR(255) UNIQUE
);

CREATE TABLE quiz (
  quiz_id INT AUTO_INCREMENT PRIMARY KEY,
  topic VARCHAR(255),
  created_at DATETIME
);

CREATE TABLE question (
  question_id INT AUTO_INCREMENT PRIMARY KEY,
  quiz_id INT,
  question_text TEXT,
  options JSON,
  correct_answer VARCHAR(2),
  explanation TEXT,
  FOREIGN KEY (quiz_id) REFERENCES quiz(quiz_id)
);

CREATE TABLE quiz_attempt (
  attempt_id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  quiz_id INT,
  answers JSON,
  score INT,
  feedback JSON,
  weak_areas JSON,
  taken_at DATETIME,
  FOREIGN KEY (user_id) REFERENCES user(user_id),
  FOREIGN KEY (quiz_id) REFERENCES quiz(quiz_id)
);
```

---

## 7. Security & Compliance Notes

- Use token-based authentication (JWT or session management)
- Secure API keys and user data (encryption in transit and at rest)
- Validate and sanitize all client inputs
- Comply with Oracle privacy, security, and compliance guidelines

---
