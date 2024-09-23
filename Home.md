# Backend Wis Mulai Hidup

## Introduction

Welcome to the **Backend Wis Mulai Hidup** project Wiki! This project is developed using **Golang** and serves as the backend for the Wis Mulai Hidup platform, a comprehensive application aimed at providing users with tools and resources to enhance their well-being and productivity. The backend is designed to offer a robust API for managing user interactions, content management, and various functionalities essential for the platform.

## Project Overview

### Objective

The primary goal of this project is to build a scalable and secure backend that supports various features of the Wis Mulai Hidup platform. This includes user management, content creation and curation, and other functionalities that facilitate user engagement and progress tracking.

### Key Features

1. **User Management:**
   - Secure user registration, authentication, and profile management.
   - Role-based access control to differentiate between user roles such as admin, content creators, and general users.
   - Support for social login and integration with external identity providers.

2. **Content Management:**
   - CRUD (Create, Read, Update, Delete) operations for various content types like articles, videos, and podcasts.
   - Categorization and tagging of content to improve searchability and user experience.
   - Content approval workflows for maintaining quality and relevance.

3. **User Interaction:**
   - Support for user comments, likes, and feedback on content.
   - Notification system for user activities and platform updates.
   - Integration with third-party services for enhanced user engagement.

4. **Data Analytics:**
   - Tracking user engagement and content performance metrics.
   - Providing insights to administrators and content creators for improving platform offerings.

5. **API Integration:**
   - RESTful API endpoints for managing all functionalities.
   - JSON-based data interchange for seamless integration with the frontend and third-party applications.

## Database Structure

The database schema is structured around several key models, including `User`, `Content`, `Comment`, and `Notification`. Below is a brief description of each model and their relationships:

### User Model

- **Fields:**
  - `Id`: Unique identifier for each user (Primary Key).
  - `Name`: Full name of the user.
  - `Email`: Email address, used for login and communication.
  - `Password`: Encrypted password for authentication.
  - `Role`: Role of the user (e.g., admin, member, creator).
  - `CreatedAt` and `UpdatedAt`: Timestamps for record creation and updates.

- **Relationships:**
  - **Has Many Contents**: A user, particularly content creators, can have multiple contents associated with them.
  - **Has Many Comments**: A user can leave multiple comments on various contents.

### Content Model

- **Fields:**
  - `Id`: Unique identifier for each content item (Primary Key).
  - `UserId`: Foreign key linking the content to a specific user (creator).
  - `Title`: The title of the content.
  - `Description`: Detailed description of the content.
  - `Type`: Type of content (e.g., article, video, podcast).
  - `Status`: Status of the content (e.g., draft, published).
  - `Tags`: Keywords associated with the content for categorization.
  - `CreatedAt` and `UpdatedAt`: Timestamps for record creation and updates.

- **Relationships:**
  - **Belongs to User**: Each content is linked to a user through the `UserId` foreign key.
  - **Has Many Comments**: Each content can have multiple comments associated with it.

### Comment Model

- **Fields:**
  - `Id`: Unique identifier for each comment (Primary Key).
  - `ContentId`: Foreign key linking the comment to a specific content item.
  - `UserId`: Foreign key linking the comment to a specific user.
  - `Text`: The content of the comment.
  - `CreatedAt` and `UpdatedAt`: Timestamps for record creation and updates.

- **Relationships:**
  - **Belongs to User**: Each comment is linked to a user through the `UserId` foreign key.
  - **Belongs to Content**: Each comment is linked to a content item through the `ContentId` foreign key.

### Notification Model

- **Fields:**
  - `Id`: Unique identifier for each notification (Primary Key).
  - `UserId`: Foreign key linking the notification to a specific user.
  - `Message`: The content of the notification message.
  - `Seen`: Boolean indicating whether the notification has been seen.
  - `CreatedAt`: Timestamp for when the notification was created.

- **Relationships:**
  - **Belongs to User**: Each notification is linked to a user through the `UserId` foreign key.

## API Endpoints

### User Endpoints
- **`POST /users/register`**: Register a new user.
- **`POST /users/login`**: Authenticate a user and issue a token.
- **`GET /users/:id`**: Retrieve user profile details.
- **`PUT /users/:id`**: Update user profile information.
- **`DELETE /users/:id`**: Delete a user account.

### Content Endpoints
- **`POST /contents`**: Create new content.
- **`GET /contents`**: Retrieve a list of all content items.
- **`GET /contents/:id`**: Retrieve details of a specific content item.
- **`PUT /contents/:id`**: Update a specific content item.
- **`DELETE /contents/:id`**: Delete a content item.

### Comment Endpoints
- **`POST /comments`**: Add a comment to a content item.
- **`GET /comments`**: Retrieve all comments.
- **`GET /comments/:id`**: Retrieve details of a specific comment.
- **`DELETE /comments/:id`**: Delete a comment.

### Notification Endpoints
- **`GET /notifications`**: Retrieve all notifications for the logged-in user.
- **`PUT /notifications/:id`**: Mark a notification as seen.
- **`DELETE /notifications/:id`**: Delete a notification.

## How to Use

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/indraoverflow/backend-wis-mulai-hidup.git
   ```
   
2. **Install Dependencies:**
   Navigate to the project directory and install the required Go packages:
   ```bash
   cd backend-wis-mulai-hidup
   go mod tidy
   ```
   
3. **Setup the Database:**
   Configure your database connection settings in the `config/database.go` file.

4. **Run the Application:**
   Start the server with:
   ```bash
   go run main.go
   ```
   The application will be available at `http://localhost:8080`.

5. **Testing API Endpoints:**
   Use tools like Postman or cURL to interact with the API endpoints and verify functionality.

## Contributing

We welcome contributions! Please fork the repository and create a pull request with your changes. Make sure to follow the coding standards and include tests for any new features or bug fixes.

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/indraoverflow/backend-wis-mulai-hidup/blob/main/LICENSE) file for details.