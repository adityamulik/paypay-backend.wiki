## Welcome to the paypay-backend wiki!

### Description:
This is a Full Stack Application built using the MERN stack (MySQL Relational Database used in this case). This repository consists of the code related to the backend framework of this Full Stack Application.
To begin with, the backend is setup with an Express Server running on AWS EC2 Instance. MySQL instance running on AWS RDS supports for data persistence for this application. Several API endpoints are created to serve to the frontend (built using ReactJS) for this application.

#### 1. API EndPoints:

- [GET] /api/employees/ (Retrieves all employee details from the database.)
- [GET] /api/employee/:id/feedback/ (Retrieves all feedbacks for a user from database.)
- [POST] /api/employee/:id/create/feedback/ (Create a new feedback for an employee in database.)
- [POST] /api/admin/employee (Create new employee in database.)
- [DELETE] /api/admin/employee/:id/remove/ (Delete Employee from database.)
- [PUT] /api/admin/employee/:id/update/ (Update Record of Employee in Database.)

#### 2. Tech Stack Requirements:

- ExpressJS - To setup backend server
- NodeJS & NPM - To install node dependencies for the project.
- MySQL - To persist data on a relational database.
- AWS - EC2 instance running with Ubuntu OS for serving backend.

#### 3. Database Details.

- Employee Table (To store employee related details.)
- Feedback Table (To store feedbacks related to an employee.)

#### Author: Aditya Mulik