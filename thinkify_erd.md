# Thinkify - Entity Relationship Diagram

## Database Schema Overview

```mermaid
erDiagram
    %% User Entity (Central Entity)
    User {
        ObjectId _id PK
        String fullName
        String email UK
        String password
        String googleId
        String role
        String image
        String institution
        String subject
        String bio
        Date createdAt
    }

    %% Post Entity
    Post {
        ObjectId _id PK
        String title
        Array tags
        String description
        String visibility
        ObjectId authorId FK
        Date createdAt
    }

    %% Post Reactions (Many-to-Many relationship)
    PostReaction {
        ObjectId userId FK
        String reaction
        Date createdAt
    }

    %% Post Comments
    PostComment {
        ObjectId userId FK
        String comment
        Date createdAt
    }

    %% Product Entity
    Product {
        ObjectId _id PK
        String title
        String image
        Number price
        String description
        ObjectId authorId FK
        Date createdAt
    }

    %% Task Entity
    Task {
        ObjectId _id PK
        String title
        String description
        Date deadline
        String priority
        String taskStatus
        ObjectId authorId FK
        Date createdAt
        Date updatedAt
    }

    %% Test Entity
    Test {
        ObjectId _id PK
        String title
        String description
        String subject
        Number duration
        Number totalMarks
        String status
        Date startDate
        Date endDate
        Array audience
        ObjectId authorId FK
        Date createdAt
        Date updatedAt
    }

    %% Test Questions
    TestQuestion {
        String question
        String type
        Array options
        String correctAnswer
        Number marks
    }

    %% Test Submissions
    TestSubmission {
        ObjectId studentId FK
        Array answers
        Number score
        Date submittedAt
        Number timeTaken
    }

    %% Assignment Entity
    Assignment {
        ObjectId _id PK
        String title
        String description
        String subject
        Date deadline
        Number totalMarks
        String status
        Array audience
        ObjectId authorId FK
        Date createdAt
        Date updatedAt
    }

    %% Assignment Submissions
    AssignmentSubmission {
        ObjectId studentId FK
        String submission
        Date submittedAt
        Number marks
        String feedback
    }

    %% Poll Entity
    Poll {
        ObjectId _id PK
        String title
        String description
        String type
        Array options
        Date deadline
        String status
        Boolean anonymousMember
        Array audience
        ObjectId authorId FK
        Date createdAt
        Date updatedAt
    }

    %% Poll Options
    PollOption {
        String text
        Number votes
    }

    %% Poll Votes
    PollVote {
        ObjectId userId FK
        Array selectedOptions
        Date votedAt
    }

    %% Resource Entity
    Resource {
        ObjectId _id PK
        String title
        String description
        String visibility
        String url
        Array audience
        ObjectId authorId FK
        Number downloads
        String fileType
        Number fileSize
        Date createdAt
        Date updatedAt
    }

    %% Relationships
    User ||--o{ Post : "creates"
    User ||--o{ Product : "creates"
    User ||--o{ Task : "creates"
    User ||--o{ Test : "creates"
    User ||--o{ Assignment : "creates"
    User ||--o{ Poll : "creates"
    User ||--o{ Resource : "creates"

    User ||--o{ PostReaction : "reacts_to"
    User ||--o{ PostComment : "comments_on"
    User ||--o{ TestSubmission : "submits"
    User ||--o{ AssignmentSubmission : "submits"
    User ||--o{ PollVote : "votes_in"

    Post ||--o{ PostReaction : "has"
    Post ||--o{ PostComment : "has"
    Test ||--o{ TestQuestion : "contains"
    Test ||--o{ TestSubmission : "receives"
    Assignment ||--o{ AssignmentSubmission : "receives"
    Poll ||--o{ PollOption : "has"
    Poll ||--o{ PollVote : "receives"
```

## Detailed Entity Descriptions

### 1. **User Entity** (Central Entity)

- **Primary Key**: `_id` (ObjectId)
- **Unique Fields**: `email`
- **Role Types**: user, admin, teacher, institution
- **Relationships**: One-to-Many with all content entities

### 2. **Content Entities** (Posts, Products, Tasks)

- **Posts**: Social content with reactions and comments
- **Products**: Marketplace items for sale
- **Tasks**: Personal task management with priorities

### 3. **Educational Entities** (Tests, Assignments, Polls, Resources)

- **Tests**: Multi-question assessments with submissions
- **Assignments**: Project-based work with grading
- **Polls**: Voting mechanisms with options
- **Resources**: File sharing with download tracking

### 4. **Relationship Types**

#### **One-to-Many Relationships**

- User → Posts (one user creates many posts)
- User → Products (one user creates many products)
- User → Tasks (one user creates many tasks)
- User → Tests (one user creates many tests)
- User → Assignments (one user creates many assignments)
- User → Polls (one user creates many polls)
- User → Resources (one user creates many resources)

#### **Many-to-Many Relationships**

- Users ↔ Posts (through reactions and comments)
- Users ↔ Tests (through submissions)
- Users ↔ Assignments (through submissions)
- Users ↔ Polls (through votes)

#### **One-to-Many within Entities**

- Test → Questions (one test has many questions)
- Test → Submissions (one test receives many submissions)
- Assignment → Submissions (one assignment receives many submissions)
- Poll → Options (one poll has many options)
- Poll → Votes (one poll receives many votes)

## Database Design Patterns

### **Embedded Documents**

- **Test Questions**: Embedded within Test documents
- **Post Reactions/Comments**: Embedded within Post documents
- **Poll Options**: Embedded within Poll documents

### **Referenced Documents**

- **User References**: All content entities reference User by `authorId`
- **Submission References**: Test and Assignment submissions reference User by `studentId`

### **Audience Control**

- **Role-based Access**: Content can be targeted to specific user groups
- **Visibility Settings**: Public/private content control

### **Status Management**

- **Test Status**: draft, active, inactive, expired
- **Assignment Status**: active, inactive, expired
- **Poll Status**: active, inactive, expired
- **Task Status**: todo, ongoing, completed

## Indexing Recommendations

### **Primary Indexes**

- `User.email` (unique)
- `User.googleId` (sparse index)
- `Post.authorId` (for user posts)
- `Test.authorId` (for teacher tests)
- `Assignment.authorId` (for teacher assignments)

### **Compound Indexes**

- `Post.createdAt + Post.visibility` (for public feed)
- `Test.status + Test.audience` (for active tests)
- `Assignment.deadline + Assignment.status` (for active assignments)

### **Text Indexes**

- `Post.title + Post.description` (for search)
- `Product.title + Product.description` (for marketplace search)

## Data Flow Architecture

```
User Authentication → Role Assignment → Content Creation → Audience Filtering → Content Display
     ↓
Content Interaction → Data Collection → Analytics → Dashboard Display
```

## Scalability Considerations

### **Read Operations**

- Public content caching for high-traffic posts
- User-specific content indexing for personalized feeds
- Aggregated statistics for dashboard performance

### **Write Operations**

- Asynchronous submission processing for tests/assignments
- Batch operations for bulk content creation
- Optimistic updates for real-time interactions

### **Storage Optimization**

- Image compression and CDN integration
- File cleanup for expired content
- Archive strategies for old submissions

This ERD represents a well-structured educational platform with clear separation of concerns, proper normalization, and scalable design patterns for handling diverse user interactions and content types.

