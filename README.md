# 67030011 นายกฤตนัย บุญน้อย Flask Todo API with CI/CD

---

## แนบรูปผลการทดลองการทดสอบระบบ

![Test Results Screenshot 1](Screenshot%202568-10-09%20at%2010.11.55.png)

![Test Results Screenshot 2](Screenshot%202568-10-09%20at%2010.11.10.png)

![Railway Mockup Screenshot](Screenshot%202568-10-09%20at%2010.25.13.png) - Railway (Mockup)

---

## คำถามการทดลอง

### ให้จับคู่ Code ส่วนของการทดสอบ กับ Code การทำงาน มาอย่างน้อย 3 ฟังก์ชัน พร้อมอธิบายการทำงานของแต่ละกรณี

#### ฟังก์ชันที่ 1: Health Check

**Code การทำงาน** (`app/routes.py`)
```python
@api.route('/health', methods=['GET'])
def health_check():
    try:
        db.session.execute(db.text('SELECT 1'))
        return jsonify({'status': 'healthy', 'database': 'connected'}), 200
    except Exception:
        return jsonify({'status': 'unhealthy', 'database': 'disconnected'}), 503
```

**Code ทดสอบ** (`tests/test_app.py`)
```python
def test_health_endpoint_success(self, client):
    response = client.get('/api/health')
    assert response.status_code == 200
    assert data['status'] == 'healthy'
```

ฟังก์ชันนี้ทำหน้าที่เช็คว่าระบบทำงานปกติหรือไม่ โดยจะลอง query database ถ้า database ตอบได้ก็ return 200 (ปกติ) แต่ถ้า database ตายก็ return 503 (ขัดข้อง) ส่วน test ก็จะลองเรียกมาดูว่าได้ 200 กลับมาจริงหรือเปล่า

---

#### ฟังก์ชันที่ 2 สร้าง Todo

**Code การทำงาน** (`app/routes.py`)
```python
@api.route('/todos', methods=['POST'])
def create_todo():
    data = request.get_json()
    if not data or not data.get('title'):
        return jsonify({'error': 'Title is required'}), 400
    
    todo = Todo(title=data['title'], description=data.get('description', ''))
    db.session.add(todo)
    db.session.commit()
    return jsonify({'success': True, 'data': todo.to_dict()}), 201
```

**Code ทดสอบ** (`tests/test_app.py`)
```python
def test_create_todo_with_full_data(self, client):
    response = client.post('/api/todos', json={
        'title': 'Test Todo',
        'description': 'This is a test'
    })
    assert response.status_code == 201
    assert data['data']['title'] == 'Test Todo'
```

ฟังก์ชันนี้ใช้สร้าง todo ใหม่ โดยจะเช็คก่อนว่ามี title หรือเปล่า ถ้าไม่มีก็ return error 400 แต่ถ้ามีก็จะบันทึกลง database และ return 201 (สร้างสำเร็จ) ส่วน test ก็จะลองส่งข้อมูล todo ไปแล้วเช็คว่าได้ 201 กลับมาและข้อมูลถูกต้องไหม

---

#### ฟังก์ชันที่ 3 ลบ Todo

**Code การทำงาน** (`app/routes.py`)
```python
@api.route('/todos/<int:todo_id>', methods=['DELETE'])
def delete_todo(todo_id):
    todo = Todo.query.get(todo_id)
    if not todo:
        return jsonify({'error': 'Todo not found'}), 404
    
    db.session.delete(todo)
    db.session.commit()
    return jsonify({'success': True, 'message': 'Deleted'}), 200
```

**Code ทดสอบ** (`tests/test_app.py`)
```python
def test_delete_todo(self, client, app):
    # สร้าง todo ก่อน
    with app.app_context():
        todo = Todo(title='To Be Deleted')
        db.session.add(todo)
        db.session.commit()
        todo_id = todo.id
    
    # ลบ todo
    response = client.delete(f'/api/todos/{todo_id}')
    assert response.status_code == 200
    
    # เช็คว่าถูกลบจริง
    response = client.get(f'/api/todos/{todo_id}')
    assert response.status_code == 404
```

ฟังก์ชันนี้ใช้ลบ todo โดยจะหา todo จาก ID ที่ส่งมา ถ้าไม่เจอก็ return 404 (ไม่พบข้อมูล) แต่ถ้าเจอก็จะลบออกจาก database แล้ว return 200 (สำเร็จ) ส่วน test จะสร้าง todo ขึ้นมาก่อน แล้วลองลบมัน แล้วเช็คอีกครั้งว่าลบไปจริงๆ โดยต้องได้ 404 (หาไม่เจอแล้ว)

---

## คำถามทบทวน

### 1 Docker Architecture

**คำถาม เหตุใดจึงต้องแยก database และ application เป็นคนละ containers**

ต้องแยกเป็นคนละ containers เพราะทำให้ระบบมีความยืดหยุ่นมากขึ้น เช่น เวลา application ต้องการ scale up หรือ scale down ก็ทำได้โดยไม่กระทบกับ database หรือถ้า database มีปัญหา application ยังทำงานได้ปกติ และยังช่วยให้แต่ละ service สามารถใช้เทคโนโลยีที่เหมาะสมได้

**คำถาม Multi-stage build มีประโยชน์อย่างไร**

Multi-stage build ช่วยลดขนาดของ Docker image ที่สุดท้าย เพราะสามารถลบ dependencies ที่ใช้ตอน build ออกได้ เช่น gcc หรือ development tools ที่ไม่จำเป็นใน production และยังช่วยให้ security ดีขึ้นเพราะมี packages น้อยลง

### 2 Testing Strategy

**คำถาม การวัด code coverage มีความสำคัญอย่างไร**

Code coverage ช่วยให้รู้ว่าโค้ดส่วนไหนที่ยังไม่ได้ทดสอบ ทำให้มั่นใจได้ว่าโค้ดส่วนใหญ่ได้รับการทดสอบแล้วและมีโอกาสเกิด bug น้อยลง แต่ต้องระวังว่าควรเน้นที่การทดสอบที่มีคุณภาพมากกว่าตัวเลข coverage สูงๆ เพียงอย่างเดียว

### 3 Deployment

**คำถาม Health check endpoint มีความสำคัญอย่างไร**

Health check endpoint สำคัญมากเพราะช่วยให้ระบบ monitoring สามารถตรวจสอบได้ว่า application ยังทำงานอยู่หรือไม่ และสามารถ restart service อัตโนมัติได้เมื่อเกิดปัญหา ทำให้ระบบมีความเสถียรและใช้งานได้ตลอดเวลา

**คำถาม Render และ Railway มีความแตกต่างกันอย่างไร**

Render เป็น platform ที่เน้น simplicity และเหมาะสำหรับ static sites กับ web services ส่วน Railway เน้นที่ developer experience และมี features หลายอย่างที่ช่วยในการ development เช่น preview deployments และ built-in monitoring แต่ในโปรเจคนี้เราใช้ Render เป็นหลักและทำ Railway เป็น mock เพื่อแสดงให้เห็นว่า CI/CD pipeline สามารถ deploy ไปหลาย platform ได้

---

## Flask Todo API with CI/CD

### Overview
This is a production-ready Flask Todo List application with automated CI/CD pipeline using GitHub Actions. The application provides a RESTful API for managing todo items with full CRUD operations.

### Features
- **RESTful API** - Complete CRUD operations for todo management
- **PostgreSQL Database** - Reliable data storage with SQLAlchemy ORM
- **Docker Containerization** - Multi-stage Docker build for optimization
- **CI/CD Pipeline** - Automated testing, building, and deployment with GitHub Actions
- **Automated Testing** - 98.52% code coverage with 40 test cases
- **Security Features** - Rate limiting, CORS, input validation
- **Multi-environment Support** - Development, testing, and production configurations

### Tech Stack
- **Backend**: Flask 3.0.0, SQLAlchemy
- **Database**: PostgreSQL
- **Testing**: pytest, pytest-cov, pytest-mock
- **Containerization**: Docker, Docker Compose
- **CI/CD**: GitHub Actions
- **Deployment**: Render, Railway (Mock)
- **Security**: Flask-Limiter, Flask-CORS

### Quick Start

#### Prerequisites
- Python 3.11+
- Docker & Docker Compose
- PostgreSQL (for local development)

#### Local Development
```bash
# Clone the repository
git clone https://github.com/your-username/flask-todo-cicd.git
cd flask-todo-cicd

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your database configuration

# Run the application
python run.py
```

#### Using Docker
```bash
# Start the application with Docker Compose
docker-compose up -d

# The API will be available at http://localhost:9999
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/todos` | Get all todos |
| `POST` | `/api/todos` | Create new todo |
| `GET` | `/api/todos/{id}` | Get todo by ID |
| `PUT` | `/api/todos/{id}` | Update todo |
| `DELETE` | `/api/todos/{id}` | Delete todo |

### Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `FLASK_ENV` | Flask environment | `development` | No |
| `DATABASE_URL` | PostgreSQL connection string | - | Yes (Production) |
| `SECRET_KEY` | Flask secret key | `dev-secret-key` | No |
| `PORT` | Server port | `5000` | No |

### Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run linting
flake8 app/ tests/ --max-line-length=100
```

### Docker

#### Build Docker Image
```bash
docker build -t flask-todo-app .
```

#### Run with Docker Compose
```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### CI/CD Pipeline

The application uses GitHub Actions for automated CI/CD:

1. **Test Job** - Runs linting, tests, and coverage checks
2. **Build Job** - Builds and pushes Docker image to GitHub Container Registry
3. **Deploy to Render** - Automated deployment to Render platform
4. **Deploy to Railway** - Mock deployment for demonstration

### Deployment

#### Render
- **URL**: `https://your-app.onrender.com`
- **Database**: PostgreSQL service
- **Auto-deploy**: On push to main branch

#### Railway (Mock)
- **Status**: Mock deployment for demonstration
- **Purpose**: Shows CI/CD pipeline capability

### Project Structure
```
flask-todo-cicd/
├── app/
│   ├── __init__.py          # Application factory
│   ├── config.py            # Configuration classes
│   ├── models.py            # Database models
│   ├── routes.py            # API routes
│   └── logging_config.py    # Logging configuration
├── tests/
│   ├── test_app.py          # Main application tests
│   └── test_config.py       # Configuration tests
├── .github/
│   └── workflows/
│       └── ci-cd.yml        # GitHub Actions workflow
├── Dockerfile               # Multi-stage Docker build
├── docker-compose.yml       # Local development setup
├── requirements.txt         # Python dependencies
└── pytest.ini              # Pytest configuration
```

### Security Features

- **Rate Limiting**: 200 requests/day, 50 requests/hour per IP
- **CORS Configuration**: Controlled cross-origin access
- **Input Validation**: Required field validation and data type checking
- **Error Handling**: Comprehensive error handling with database rollback
- **Environment-based Configuration**: Secure secret management

### Performance Metrics

- **Test Coverage**: 98.52%
- **Test Cases**: 40 tests
- **Linting**: Zero errors
- **Build Time**: ~2-3 minutes
- **Deploy Time**: ~1-2 minutes

### Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### Acknowledgments

- Flask community for the excellent framework
- GitHub Actions for CI/CD capabilities
- Render and Railway for deployment platforms
- All contributors and testers

---

**Made with Flask, Docker, and GitHub Actions**
