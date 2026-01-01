# 🚀 Express React Blog

> **Note:** This is a demo repository. The full source code is available for purchase at [https://justcodeit.net/courses/expressjs](https://justcodeit.net/courses/expressjs)

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)


A full-stack blog application built with the MERN stack. Users can register, create articles, comment on articles, and manage their profiles.

**🌐 Live Demo:** [https://express-react-blog.justcodeit.net](https://express-react-blog.justcodeit.net)

## ✨ Features 

- **🔐 Authentication:** JWT-based login and registration system.
- **📝 Article Management:** Create, read, update, and delete (CRUD) articles.
- **💬 Interactivity:** Users can comment on specific articles.
- **👤 Profile Management:** Update bio, passwords, and profile pictures.
- **☁️ Cloud Storage:** Profile image uploads handled via Google Cloud Platform (GCP).


## 🛠️ Technologies Used

- **Frontend:** React.js, React Router, Tailwind CSS, Vite
- **Backend:** Node.js, Express.js, JWT (JSON Web Tokens)
- **Database:** MongoDB (Atlas)
- **Storage:** Google Cloud Platform (Storage Buckets)
- **Deployment:** Render


## 🚀 Getting Started



Follow these instructions to get a copy of the project up and running on your local machine for development and learning purposes.


### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/justcodeit0806/express-react-blog.git
    cd express-react-blog
    ```

2.  **Install both backend and frontend dependencies:**
    ```sh
    npm install --prefix backend && npm install --prefix frontend 
    ```

3.  **Set up Environment Variables:**
    The backend requires environment variables for configuration. Create a `.env` file in the `backend` directory.
    ```sh
    # backend/.env

    PORT=5001
    MONGODB_URI="your_mongodb_uri"
    JWT_SECRET="your_jwt_secret_key"
    GOOGLE_APPLICATION_CREDENTIALS="the_path_to_your_google_application_credentials"
    ```
    
    **⚠️ GCP Configuration Note:**
    If you don't specify `GOOGLE_APPLICATION_CREDENTIALS`, the application will still run, but **"Update Profile Picture"** feature will not work. To obtain `GOOGLE_APPLICATION_CREDENTIALS`, please refer to chapters **59 and 60** of the course for setup instructions. 
    

4.  **(optional) Build the frontend project for production:**
    ```sh
    # go to the frontend directory from the backend directory
    cd ../frontend  

    # Build a dist folder in the frontend
    npm run build
    ```

### Running the Application

1.  **(For developement)From the backend directory, run:**
    ```sh
    # make sure your are in the backend directory

    npm run dev
    ```
     This command will simultaneously start the Express backend server on http://localhost:5001, and the Vite dev server for the React client on http://localhost:5173.

2.  **(For production)From the backend directory, run:**
    ```sh
    # make sure your are in the backend directory

    npm run start
    ```
     This command will start the Express backend server on http://localhost:5001, and the React client(the dist folder in the frontend) will also be served via this URL.




## ⚙️ API Endpoints

**Auth**

*   `GET /api/auth/:userId` - Fetches a single user by its Id.
*   `GET /api/auth/verify-jwt` - Verify a token and returns a user.
*   `POST /api/auth/register` - Registers a new user.
*   `POST /api/auth/login` - Authenticates a user and returns a token.
*   `PUT /api/auth/update-profile-photo` - Update a profile photo in GCP cloud storage.
*   `PUT /api/auth/update-username` - Update a username.
*   `PUT /api/auth/update-password` - Updatea a password.
*   `PUT /api/auth/update-bio` - Update a bio.
*   `DELETE /api/auth/reset-profile-photo` - Reset a profile photo to default.


**Articles**
*   `GET /api/articles` - Fetches all articles.
*   `GET /api/articles/:articleId` - Fetches a single article by its Id.
*   `POST /api/articles` - Create a new article.
*   `PUT /api/articles/:articleId` - Update an article.
*   `DELETE /api/articles/:articleId` - Delete a single article.

**Comments**
*   `GET /api/comments` - Fetches all comments.
*   `POST /api/comments` - Create a new comment.
*   `PUT /api/comments/:commentId` - Update a comment.
*   `DELETE /api/comments/:commentId` - Delete a comment.

## 🎓 About the Course

This repository represents **Project 2** of the **Master Express.js** curriculum at [https://justcodeit.net/courses/expressjs](https://justcodeit.net/courses/expressjs).



**What we build in the full course:**

*   **Project 1:** A functional SSR blog using Express, EJS, and local auth.
*   **Project 2:** A complete **Full-Stack Application** separated into a Backend API and a modern Frontend.
    *   **Backend:** Advanced REST API with Express, Mongoose, and JWT.
    *   **Frontend:** React.js & Tailwind CSS.
    *   **Cloud:** Learn how to work with **Google Cloud Platform (GCP)**.
    *   **Best Practices:** Error handling, input validation, and security headers.

**Ready to become a Full Stack Engineer?**

[**🚀 Start the Full Master Express.js Course**](https://justcodeit.net/courses/expressjs)

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://justcodeit.net">justcodeIt.net</a></sub>
</div>


