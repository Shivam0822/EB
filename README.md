# Electrical Schematic & BOM Management System

A comprehensive web application for managing electrical schematics, Bill of Materials (BOM), component databases, and cost validation for automation industries.

## 🎯 Features

### Core Functionality
- **Schematic Management**: Upload, view, and manage electrical schematics
- **BOM Creation & Validation**: Create and validate Bills of Materials
- **Component Database**: Maintain a catalog of electrical components
- **Cost Calculation**: Dynamic costing based on component quantities
- **Machine Multiplier**: Scale components for multiple machines/installations
- **Validation Engine**: Validate schematics and BOMs against rules
- **Export Options**: Generate PDF and Excel reports

### Admin Features
- Component inventory management
- Validation rule configuration
- User and project management
- Cost analysis and reporting

## 📚 Tech Stack

### Backend
- Node.js with Express.js
- MongoDB/PostgreSQL for data storage
- JWT authentication
- RESTful API architecture

### Frontend
- React.js
- Ant Design for UI components
- Zustand for state management
- React Flow for schematic visualization

## 🚀 Quick Start

### Prerequisites
- Node.js v14+
- MongoDB or PostgreSQL
- npm or yarn

### Installation

#### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

#### Frontend Setup
```bash
cd frontend
npm install
npm start
```

## 📁 Project Structure

```
EB/
├── backend/              # Express API server
│   ├── src/
│   │   ├── models/      # Database models
│   │   ├── routes/      # API endpoints
│   │   ├── controllers/ # Business logic
│   │   ├── services/    # Utility services
│   │   └── middleware/  # Auth, validation
│   └── package.json
├── frontend/            # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.js
│   └── package.json
└── database/            # Database schemas
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile

### Projects
- `GET /api/projects` - List projects
- `POST /api/projects` - Create project
- `GET /api/projects/:id` - Get project details

### Schematics
- `GET /api/schematics` - List schematics
- `POST /api/schematics` - Upload schematic
- `GET /api/schematics/:id` - Get schematic

### BOM
- `GET /api/bom` - List BOMs
- `POST /api/bom` - Create BOM
- `PUT /api/bom/:id` - Update BOM
- `POST /api/bom/:id/validate` - Validate BOM

### Components
- `GET /api/components` - List components
- `POST /api/components` - Add component
- `PUT /api/components/:id` - Update component

### Costing
- `POST /api/costing/calculate` - Calculate costs
- `GET /api/costing/:bomId` - Get cost details

## 🛠️ Development

### Running Tests
```bash
npm test
```

### Code Structure Guidelines
- Keep controllers thin, move logic to services
- Use middleware for authentication and validation
- Separate concerns: models, routes, controllers, services
- Write reusable components in React

## 📝 Contributing

1. Create a feature branch from `main`
2. Make your changes
3. Test thoroughly
4. Create a Pull Request

## 📄 License

This project is proprietary to [Your Company].

## 📞 Support

For issues and questions, please create an issue in the repository.
