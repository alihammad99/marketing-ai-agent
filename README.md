# AI Marketing Strategist Platform

A comprehensive AI-powered marketing strategy platform that generates personalized marketing plans using advanced AI models. Built with a modern tech stack including React, FastAPI, and Supabase.

## 🚀 Features

- **AI-Powered Strategy Generation**: Uses NazareAI Senior Marketing Strategist for comprehensive marketing plan generation
- **Multi-Language Support**: Automatic translation to Arabic using DeepSeek R1 Distill Llama 8B
- **User Authentication**: Secure authentication system powered by Supabase Auth
- **Plan History**: Store and view previously generated marketing strategies
- **Modern UI**: Clean, responsive interface built with React and Tailwind CSS
- **Real-time Processing**: Fast API responses with optimized AI model integration

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI framework
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **Vite** - Fast development server
- **Lucide React** - Beautiful icons
- **React Router** - Client-side routing

### Backend
- **FastAPI** - Modern Python web framework
- **Python 3.10+** - Backend runtime
- **Supabase** - Database and authentication
- **Hugging Face Hub** - AI model integration

### AI Models
- **NazareAI Senior Marketing Strategist** - Primary marketing strategy generation
- **DeepSeek R1 Distill Llama 8B** - Translation and content improvement

### Database
- **Supabase PostgreSQL** - Scalable database with RLS policies

## 📋 Prerequisites

- Node.js 18+ and npm
- Python 3.10+
- Hugging Face account and API token
- Supabase account

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone <repository-url>
cd marketing-ai-strategist
```

### 2. Frontend Setup
```bash
cd client
npm install
```

### 3. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install .
```

### 4. Environment Configuration

**Backend (.env):**
```env
HF_TOKEN=your_huggingface_token_here
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
```

**Frontend (.env):**
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 5. Database Setup
Run the provided SQL schema in your Supabase SQL Editor to create the required tables and RLS policies.

### 6. Start Development Servers

**Backend:**
```bash
cd backend
python main.py
```
Server runs on `http://localhost:5001`

**Frontend:**
```bash
cd client
npm run dev
```
Application runs on `http://localhost:5173`

## 📊 Database Schema

### Tables
- **businesses**: Stores business information and requirements
- **marketing_plans**: Contains generated marketing strategies and translations

### Security
- Row Level Security (RLS) policies implemented
- User-specific data isolation
- Secure authentication flow

## 🔧 API Endpoints

### Marketing Plan Generation
- `POST /api/generate-plan` - Generate a new marketing plan
  - Request: Business information and user ID
  - Response: Generated plan with metadata

### Plan Retrieval
- `GET /api/plans/{user_id}` - Get all plans for a user
  - Response: List of marketing plans with business details

## 🎯 Usage Flow

1. **Authentication**: Users sign up/in via Supabase Auth
2. **Business Input**: Fill comprehensive business information form
3. **AI Processing**: System generates marketing strategy using AI models
4. **Translation**: Optional translation to Arabic
5. **Storage**: Plans are saved with full metadata
6. **History**: Users can access and review previous strategies

## 🏗️ Project Structure

```
marketing-ai-strategist/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── lib/           # Supabase client
│   │   ├── types/         # TypeScript types
│   │   └── App.tsx        # Main application
│   ├── public/            # Static assets
│   └── package.json       # Frontend dependencies
├── backend/               # FastAPI backend
│   ├── utils/            # Utility modules
│   │   ├── db.py         # Database operations
│   │   ├── class_list.py # Pydantic models
│   │   └── prompt.py     # AI prompt generation
│   ├── main.py           # FastAPI application
│   └── pyproject.toml    # Python dependencies
└── README.md            # This file
```

## 🔑 Environment Variables

### Required Tokens
- **HF_TOKEN**: Hugging Face API token for AI model access
- **SUPABASE_URL**: Supabase project URL
- **SUPABASE_ANON_KEY**: Supabase anonymous key

### Getting Hugging Face Token
1. Visit https://huggingface.co/settings/tokens
2. Create a new token with read access
3. Add to your backend `.env` file

## 🚀 Deployment

### Vercel Deployment (Recommended)
1. Connect repository to Vercel
2. Configure environment variables
3. Deploy automatically

### Manual Deployment
- **Frontend**: Build with `npm run build` and deploy to any static hosting
- **Backend**: Deploy FastAPI app to your preferred cloud platform

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Check the existing documentation
- Review the code comments
- Open an issue in the repository

## 🔄 Version History

- **v1.0.0** - Initial release with core functionality
  - AI-powered marketing plan generation
  - Multi-language support
  - User authentication
  - Plan history management
