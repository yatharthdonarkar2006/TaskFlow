# Project Management API

This is a RESTful API for a project management application built with Node.js, Express.js, and MySQL.

## Features

- Multi-level projects and hierarchies
- Teams with role assignments
- Timeline and milestone tracking
- Resource/capacity planning
- Task creation (priority, category), multi-assignee support, dependencies, custom status workflow
- Threaded comments and file attachments on tasks/projects
- Real-time activity feed and notification system using WebSockets
- Analytics endpoints: project progress, team productivity, burndown charts, time tracking, custom reports
- Integration options: GitHub, Slack, and cloud storage
- Mobile-optimized API responses
- Advanced predictive analytics (extra credit)

## Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/project-management-api.git
   cd project-management-api
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create a `.env` file** in the root of the project and add the following environment variables:
   ```
   PORT=3000
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=password
   DB_NAME=project_management
   JWT_SECRET=your_jwt_secret
   ```

4. **Set up the database:**
   - Make sure you have MySQL installed and running.
   - Create a database named `project_management`.
   - Run the `schema.sql` file to create the tables:
     ```bash
     mysql -u your_mysql_user -p project_management < src/config/schema.sql
     ```
   - (Optional) Run the `seeds.sql` file to populate the database with sample data:
     ```bash
     mysql -u your_mysql_user -p project_management < src/config/seeds.sql
     ```

5. **Start the server:**
   ```bash
   npm start
   ```

   The server will be running at `http://localhost:3000`.

## API Documentation

### Projects

- `GET /api/projects` - Get all projects
- `GET /api/projects/:id` - Get a single project
- `POST /api/projects` - Create a new project
- `PUT /api/projects/:id` - Update a project
- `DELETE /api/projects/:id` - Delete a project

### Teams

- `GET /api/teams/project/:projectId` - Get all teams for a project
- `POST /api/teams` - Create a new team
- `POST /api/teams/:teamId/members` - Add a member to a team
- `GET /api/teams/:teamId/members` - Get all members of a team

### Tasks

- `GET /api/tasks/project/:projectId` - Get all tasks for a project
- `POST /api/tasks` - Create a new task
- `GET /api/tasks/:id` - Get a single task
- `PUT /api/tasks/:id` - Update a task
- `DELETE /api/tasks/:id` - Delete a task
- `POST /api/tasks/:taskId/assignees` - Assign a user to a task