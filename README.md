# Mindshare

Mindshare is a platform for sharing and collaborating on ideas. Users can create ideas, comment on them, vote, and manage team members. It's built with a GraphQL backend and a modern React frontend.

## Features

- **Idea Management**: Create, view, and manage ideas with rich descriptions.
- **Comments**: Add comments to ideas for discussions.
- **Voting**: Upvote or downvote ideas to gauge popularity.
- **User Authentication**: Register and login with JWT-based auth.
- **Member Management**: Invite, edit, and remove team members (admin features).
- **Responsive UI**: Built with React, TypeScript, and Tailwind CSS for a smooth user experience.

## Screenshots
![Screenshot 1](/frontend/public/MainScreen.png)
![Screenshot 2](/frontend/public/NewIdea.png)

## Tech Stack

### Backend
- **Node.js** with TypeScript
- **GraphQL** with Apollo Server
- **Prisma** ORM for database management
- **PostgreSQL** database
- **JWT** for authentication
- **bcrypt** for password hashing

### Frontend
- **React** with TypeScript
- **Vite** for build tooling
- **Apollo Client** for GraphQL queries/mutations
- **Tailwind CSS** for styling
- **shadcn/ui** components
- **Zustand** for state management

## Project Structure

```
mindshare/
├── backend/          # GraphQL API server
│   ├── prisma/       # Database schema and migrations
│   ├── src/
│   │   ├── resolvers/  # GraphQL resolvers
│   │   ├── services/   # Business logic
│   │   ├── models/     # Prisma models
│   │   └── ...
│   └── package.json
├── frontend/         # React client application
│   ├── src/
│   │   ├── pages/      # Page components
│   │   ├── components/ # Reusable UI components
│   │   ├── lib/        # GraphQL client and utilities
│   │   └── ...
│   └── package.json
└── README.md         # This file
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- PostgreSQL database

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/DiegoCAntunes/Mindshare.git
   cd Mindshare
   ```

2. **Set up the backend:**
   ```bash
   cd backend
   npm install
   ```

   - Copy `.env.example` to `.env` and configure your database URL and JWT secret.
   - Run Prisma migrations:
     ```bash
     npx prisma migrate dev
     ```
   - (Optional) Seed the database:
     ```bash
     npx prisma db seed
     ```

3. **Set up the frontend:**
   ```bash
   cd ../frontend
   npm install
   ```

   - The frontend connects to the backend via Apollo Client. Ensure the backend is running.

### Running the Application

1. **Start the backend server:**
   ```bash
   cd backend
   npm run dev
   ```
   The GraphQL server will run on `http://localhost:4000` (or as configured).

2. **Start the frontend development server:**
   ```bash
   cd frontend
   npm run dev
   ```
   The app will be available at `http://localhost:5173` (Vite default).

### Building for Production

- **Backend:** Run `npm run build` in the backend folder to compile TypeScript.
- **Frontend:** Run `npm run build` in the frontend folder to create a production build in `dist/`.

## Usage

- Register a new account or log in.
- Create ideas, add comments, and vote on them.
- Admins can manage members via the Members page.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -am 'Add some feature'`.
4. Push to the branch: `git push origin feature/your-feature`.
5. Submit a pull request.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Contact

For questions or support, please open an issue on GitHub.</content>
<parameter name="filePath">/Users/diegoantunes/Desktop/Coding/Pos-Rocket/Fase3/Mindshare/README.md