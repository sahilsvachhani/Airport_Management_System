# Airport Management System

A comprehensive web-based airport management system built with Python, Streamlit, and SQL database integration for efficient airport operations management.

## ✈️ Project Overview

This Airport Management System provides a complete solution for managing airport operations including flight scheduling, passenger management, gate assignments, and operational analytics. The system features a modern web interface built with Streamlit and robust backend database operations.

## 📁 Project Structure

```
airport_management_system/
├── .devcontainer/          # Development container configuration
├── .streamlit/            # Streamlit app configuration
├── Create_query/          # Database schema and table creation scripts
├── Datasets/              # Sample data and test datasets
├── SQL/                   # SQL queries and database operations
├── utils/                 # Utility functions and helper modules
├── app.py                 # Main Streamlit application
├── README.md             # Project documentation
├── requirements.txt      # Python dependencies
└── secrets.toml          # Configuration secrets (not in version control)
```

## 🚀 Features

- **Flight Management**: Schedule, update, and track flight operations
- **Passenger Services**: Manage passenger bookings and check-ins
- **Gate Management**: Assign and manage airport gates
- **Real-time Dashboard**: Live updates on airport operations
- **Database Integration**: Robust SQL database backend
- **Web Interface**: User-friendly Streamlit web application
- **Containerized Development**: Docker dev container support

## 🛠️ Installation

### Prerequisites
- Python 3.8+
- SQL Database (PostgreSQL/MySQL/SQLite)
- Docker (optional, for containerized development)

### Local Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/siddhyaaddy/airport_management_system.git
   cd airport_management_system
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Database Setup:**
   ```bash
   # Run database creation scripts
   python -m SQL.setup_database
   
   # Load sample data
   python -m utils.load_sample_data
   ```

5. **Configure secrets:**
   ```bash
   # Copy and edit the secrets configuration
   cp .streamlit/secrets.toml.example .streamlit/secrets.toml
   # Edit with your database credentials
   ```

### Docker Development

1. **Open in dev container:**
   - Use VS Code with Dev Containers extension
   - Open Command Palette → "Dev Containers: Reopen in Container"

2. **Or run with Docker:**
   ```bash
   docker-compose up --build
   ```

## 🚀 Usage

### Running the Application

1. **Start the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

2. **Access the application:**
   - Open your browser to `http://localhost:8501`
   - Use the web interface to manage airport operations

### Database Operations

- **Create Tables**: Run scripts in `Create_query/` folder
- **Sample Data**: Load test data from `Datasets/` folder
- **Custom Queries**: Use SQL scripts in `SQL/` folder

## 📊 Key Modules

### Flight Management
- Schedule new flights
- Update flight status
- Track delays and cancellations
- Manage flight routes

### Passenger Services
- Passenger registration
- Booking management
- Check-in processing
- Baggage tracking

### Operations Dashboard
- Real-time flight status
- Gate availability
- Airport capacity monitoring
- Performance analytics

## 🔧 Development

### Project Structure Details

- **`app.py`**: Main Streamlit application entry point
- **`utils/`**: Helper functions and database utilities
- **`SQL/`**: Database queries and operations
- **`Create_query/`**: Database schema definitions
- **`Datasets/`**: Sample data for testing
- **`.streamlit/`**: Streamlit configuration and secrets

### Adding New Features

1. Create new modules in appropriate directories
2. Update database schema in `Create_query/`
3. Add corresponding UI components in `app.py`
4. Test with sample data from `Datasets/`

## 📋 Requirements

- **Python**: 3.8+
- **Streamlit**: For web interface
- **Database**: SQL database system
- **Additional dependencies**: Listed in `requirements.txt`

## 🔒 Configuration

Configure your database connection and other secrets in `.streamlit/secrets.toml`:

```toml
[database]
host = "localhost"
port = 5432
database = "airport_db"
username = "your_username"
password = "your_password"
```

## 🚀 Deployment

### Local Deployment
```bash
streamlit run app.py --server.port 8501
```

### Production Deployment
- Configure production database
- Set environment variables
- Use process manager (PM2, supervisord)
- Set up reverse proxy (nginx)

## 📈 Performance

- **Database**: Optimized SQL queries
- **Caching**: Streamlit caching for improved performance
- **Scalability**: Modular architecture for easy scaling

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Make your changes
4. Add tests for new functionality
5. Commit your changes (`git commit -am 'Add new feature'`)
6. Push to the branch (`git push origin feature/new-feature`)
7. Create a Pull Request

