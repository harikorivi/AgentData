Absolutely! Below is a comprehensive, detail-oriented Low Level Design (LLD) for the **Database Layer** using **MySQL** to support the Quiz Agent System. This outlines the schema, entity relationships, indexing, constraints, sample queries, migrations, and best practices to facilitate a robust, secure, and maintainable backend.

---

# Quiz Agent Database LLD (MySQL)

---

## 1. **ER Diagram (Textual Representation)**

```
[User] 1——* [QuizAttempt] *——1 [Quiz] 1——* [Question]
                 |
                 *——1 [Feedback]
```

- **User** can have many **QuizAttempt**
- **QuizAttempt** is for one **User** and one **Quiz**
- **Quiz** contains many **Question**
- **QuizAttempt** has many **Feedback** (per question attempt)

---

## 2. **Core Tables & Schema Design**

### ### 2.1 `user`

| Column         | Type           | Constraints                  | Notes            |
|----------------|----------------|------------------------------|------------------|
| user_id        | INT            | PRIMARY KEY, AUTO_INCREMENT  | Unique user      |
| username       | VARCHAR(50)    | NOT NULL, UNIQUE             | Auth, display    |
| password_hash  | VARCHAR(255)   | NOT NULL                     | Store securely   |
| email          | VARCHAR(255)   | NOT NULL, UNIQUE             | For contact      |
| created_at     | DATETIME       | NOT NULL, DEFAULT now()      | Registration     |

### 2.2 `quiz`

| Column         | Type           | Constraints                  | Notes                        |
|----------------|----------------|------------------------------|------------------------------|
| quiz_id        | INT            | PRIMARY KEY, AUTO_INCREMENT  | Unique per quiz              |
| topic          | VARCHAR(255)   | NOT NULL                     | Quiz topic                   |
| created_at     | DATETIME       | NOT NULL, DEFAULT now()      | When quiz was generated      |

### 2.3 `question`

| Column          | Type           | Constraints                  | Notes                  |
|-----------------|----------------|------------------------------|------------------------|
| question_id     | INT            | PRIMARY KEY, AUTO_INCREMENT  | Unique                 |
| quiz_id         | INT            | NOT NULL, FOREIGN KEY        | Parent quiz            |
| question_text   | TEXT           | NOT NULL                     |                        |
| options         | JSON           | NOT NULL                     | Array of choices       |
| correct_answer  | VARCHAR(2)     | NOT NULL                     | e.g., "A", "B"         |
| explanation     | TEXT           |                              | Why answer is correct  |

### 2.4 `quiz_attempt`

| Column         | Type           | Constraints                  | Notes                         |
|----------------|----------------|------------------------------|-------------------------------|
| attempt_id     | INT            | PRIMARY KEY, AUTO_INCREMENT  | Unique attempt                |
| user_id        | INT            | NOT NULL, FOREIGN KEY        | Who took the quiz             |
| quiz_id        | INT            | NOT NULL, FOREIGN KEY        | Which quiz attempted          |
| answers        | JSON           | NOT NULL                     | User’s answers, array         |
| score          | INT            | NOT NULL                     | Number correct                |
| weak_areas     | JSON           |                              | Topics/tags user missed       |
| taken_at       | DATETIME       | NOT NULL, DEFAULT now()      | When attempted                |

### 2.5 `feedback`

| Column         | Type           | Constraints                  | Notes                           |
|----------------|----------------|------------------------------|---------------------------------|
| feedback_id    | INT            | PRIMARY KEY, AUTO_INCREMENT  | Unique per feedback             |
| attempt_id     | INT            | NOT NULL, FOREIGN KEY        | Quiz attempt reference          |
| question_id    | INT            | NOT NULL, FOREIGN KEY        | Question in quiz                |
| user_answer    | VARCHAR(2)     | NOT NULL                     | e.g., "A", "B"                  |
| correct_answer | VARCHAR(2)     | NOT NULL                     |                                 |
| explanation    | TEXT           |                              | Answer explanation              |

---

## 3. **DDL (Table Definitions)**

```sql
CREATE TABLE user (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE quiz (
    quiz_id INT AUTO_INCREMENT PRIMARY KEY,
    topic VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE question (
    question_id INT AUTO_INCREMENT PRIMARY KEY,
    quiz_id INT NOT NULL,
    question_text TEXT NOT NULL,
    options JSON NOT NULL,
    correct_answer VARCHAR(2) NOT NULL,
    explanation TEXT,
    FOREIGN KEY (quiz_id) REFERENCES quiz(quiz_id) ON DELETE CASCADE
);

CREATE TABLE quiz_attempt (
    attempt_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    quiz_id INT NOT NULL,
    answers JSON NOT NULL,
    score INT NOT NULL,
    weak_areas JSON,
    taken_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES user(user_id) ON DELETE CASCADE,
    FOREIGN KEY (quiz_id) REFERENCES quiz(quiz_id) ON DELETE CASCADE
);

CREATE TABLE feedback (
    feedback_id INT AUTO_INCREMENT PRIMARY KEY,
    attempt_id INT NOT NULL,
    question_id INT NOT NULL,
    user_answer VARCHAR(2) NOT NULL,
    correct_answer VARCHAR(2) NOT NULL,
    explanation TEXT,
    FOREIGN KEY (attempt_id) REFERENCES quiz_attempt(attempt_id) ON DELETE CASCADE,
    FOREIGN KEY (question_id) REFERENCES question(question_id) ON DELETE CASCADE
);
```

---

## 4. **Indexes & Performance**

- UNIQUE indexes enforced on `username`, `email`
- Indexes on foreign keys: `quiz_id`, `user_id` in child tables
- Composite index on (`user_id`, `quiz_id`) in `quiz_attempt` for efficient user history lookup
- Consider `FULLTEXT` index on `question_text` for advanced search (optional)

---

## 5. **Migration/Seed Scripts (Dev/Prod)**

- Use **Liquibase** or **Flyway** for migration versioning
- Development seed data: example users, quizzes, and questions
- Use hashed passwords in seed data (`bcrypt`)
- **Prod**: Deploy schema only, no users/answers

---

## 6. **Sample Data Entry**

```sql
INSERT INTO user (username, password_hash, email)
VALUES ('alice', '$2b$12$...hashed...', 'alice@example.com');

INSERT INTO quiz (topic) VALUES ('Java Generics');

INSERT INTO question (quiz_id, question_text, options, correct_answer, explanation)
VALUES (1, 'Which of these describes ...?', '["A. Option1", "B. Option2", "C. Option3", "D. Option4"]', 'B', 'Because...');

-- After quiz attempt:
INSERT INTO quiz_attempt (user_id, quiz_id, answers, score, weak_areas)
VALUES (1, 1, '["A","B","C","D","B"]', 3, '["Wildcards"]');
```

---

## 7. **Sample Queries**

- **Get user’s quiz history:**
  ```sql
  SELECT a.attempt_id, q.topic, a.score, a.taken_at
  FROM quiz_attempt a
  JOIN quiz q ON a.quiz_id = q.quiz_id
  WHERE a.user_id = ? ORDER BY a.taken_at DESC
  ```

- **Get quiz questions and correct answers:**
  ```sql
  SELECT question_text, options, correct_answer, explanation
  FROM question WHERE quiz_id = ?
  ```

- **Get feedback for a quiz attempt:**
  ```sql
  SELECT q.question_text, f.user_answer, f.correct_answer, f.explanation
  FROM feedback f
  JOIN question q ON f.question_id = q.question_id
  WHERE f.attempt_id = ?
  ```

---

## 8. **Best Practices & Security**

- All passwords are hashed; never store plaintext.
- Use parameterized queries or ORM (JPA/Hibernate) to avoid SQL injection.
- Store tokens, API keys, and credentials outside the DB (`.env`, vault, KMS etc).
- Restrict `SELECT *`; only fetch/return required columns.
- Foreign keys with `ON DELETE CASCADE` reduce orphaned rows.
- Back up database regularly; use cloud backup in production.
- Encrypt sensitive backups at rest.

---

## 9. **Extensibility Notes**

- JSON columns (for answers/options/weak_areas) allow flexibility for multi-answer cases and evolving quiz formats.
- New columns (e.g., difficulty, tags, hints) can be added to `quiz` or `question` as needed.
- For very large-scale use, consider partitioning or read replicas.

---

## 10. **Hand-off/Checklist**

- [ ] All DDL scripts versioned and reviewed
- [ ] Tables and columns match the domain/entity model
- [ ] Referential and unique integrity tested
- [ ] Sample seed and query scripts supplied
- [ ] Security hardening checklist reviewed

---