# AI Interview Coach - Stage 2

An intelligent interview preparation platform that provides personalized coaching, adaptive questioning, and comprehensive performance analytics to help you ace your next interview.

## 🚀 Features

- **Adaptive Interview Engine**: Dynamic questions based on your role and performance
- **Real-time Analysis**: Advanced NLP feedback on response quality, structure, and confidence
- **Performance Dashboard**: Track progress with detailed analytics and improvement insights
- **Multi-Interview Types**: Behavioral, technical, case study, and panel interview simulations
- **Industry-Specific**: Tailored question banks for different career fields
- **Smart Coaching**: STAR method compliance, pacing alerts, and personalized recommendations

## 🛠️ Tech Stack

**Backend**: Flask, SQLAlchemy, NLTK, spaCy  
**Frontend**: React.js, Chart.js, Tailwind CSS  
**Database**: SQLite (dev), PostgreSQL (prod)  
**Analysis**: Custom NLP pipeline with sentiment analysis

## 📦 Quick Setup

1. **Clone and Install**
   ```bash
   git clone <repository-url>
   cd ai-interview-coach
   pip install -r requirements.txt
   npm install --prefix frontend
   ```

2. **Initialize Database**
   ```bash
   cd backend
   python app.py init-db
   ```

3. **Start Development Servers**
   ```bash
   # Backend (Terminal 1)
   cd backend && python app.py
   
   # Frontend (Terminal 2)
   cd frontend && npm start
   ```

4. **Access Application**
   - Frontend: `http://localhost:3000`
   - API: `http://localhost:5000`

## 📁 Project Structure

```
ai-interview-coach/
├── backend/           # Flask API server
├── frontend/          # React.js application
├── analysis/          # NLP and scoring engines
├── database/          # Database models and migrations
└── data/             # Question banks and configurations
```

## 🎯 Usage

1. **Create Profile**: Set your industry and experience level
2. **Start Interview**: Choose interview type and difficulty
3. **Answer Questions**: Respond naturally with real-time guidance
4. **Review Feedback**: Get detailed analysis and improvement tips
5. **Track Progress**: Monitor your growth over multiple sessions

## 🔧 Development

- **Add Questions**: Update JSON files in `data/questions/`
- **Modify Analysis**: Customize scoring in `analysis/scoring_engine.py`
- **UI Components**: React components in `frontend/src/components/`
- **API Endpoints**: Flask routes in `backend/app.py`

## 📊 Performance Metrics

The platform tracks 5 key performance indicators:
- **Content Quality** (0-100): Relevance and completeness
- **Structure Score** (0-100): Organization using STAR method  
- **Confidence Level** (0-100): Language certainty markers
- **Technical Accuracy** (0-100): Domain-specific knowledge
- **Overall Grade** (A-F): Composite interview readiness

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

MIT License - feel free to use this project for learning and development.

---

**Built with ❤️ for interview success**
