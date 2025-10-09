# Flask Todo API with CI/CD

A production-ready Flask Todo List application with automated CI/CD pipeline using GitHub Actions.

---

## 📋 แนบรูปผลการทดลองการทดสอบระบบ

```plaintext
![alt text](<Screenshot 2568-10-09 at 10.11.55.png>)

![alt text](<Screenshot 2568-10-09 at 10.11.10.png>)
```

---

## 💬 คำถามการทดลอง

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

**อธิบาย:** ฟังก์ชันนี้ทำหน้าที่เช็คว่าระบบทำงานปกติหรือไม่ โดยจะลอง query database ถ้า database ตอบได้ก็ return 200 (ปกติ) แต่ถ้า database ตายก็ return 503 (ขัดข้อง) ส่วน test ก็จะลองเรียกมาดูว่าได้ 200 กลับมาจริงหรือเปล่า

---

#### ฟังก์ชันที่ 2: สร้าง Todo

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

**อธิบาย:** ฟังก์ชันนี้ใช้สร้าง todo ใหม่ โดยจะเช็คก่อนว่ามี title หรือเปล่า ถ้าไม่มีก็ return error 400 แต่ถ้ามีก็จะบันทึกลง database และ return 201 (สร้างสำเร็จ) ส่วน test ก็จะลองส่งข้อมูล todo ไปแล้วเช็คว่าได้ 201 กลับมาและข้อมูลถูกต้องไหม

---

#### ฟังก์ชันที่ 3: ลบ Todo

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

**อธิบาย:** ฟังก์ชันนี้ใช้ลบ todo โดยจะหา todo จาก ID ที่ส่งมา ถ้าไม่เจอก็ return 404 (ไม่พบข้อมูล) แต่ถ้าเจอก็จะลบออกจาก database แล้ว return 200 (สำเร็จ) ส่วน test จะสร้าง todo ขึ้นมาก่อน แล้วลองลบมัน แล้วเช็คอีกครั้งว่าลบไปจริงๆ โดยต้องได้ 404 (หาไม่เจอแล้ว)

---

## 🤔 คำถามทบทวน

### 1. Docker Architecture

**คำถาม: เหตุใดจึงต้องแยก database และ application เป็นคนละ containers?**

```plaintext
# ตอบคำถามที่นี่

```

**คำถาม: Multi-stage build มีประโยชน์อย่างไร?**

```plaintext
# ตอบคำถามที่นี่

```

### 2. Testing Strategy

**คำถาม: การวัด code coverage มีความสำคัญอย่างไร?**

```plaintext
# ตอบคำถามที่นี่

```

### 3. Deployment

**คำถาม: Health check endpoint มีความสำคัญอย่างไร?**

```plaintext
# ตอบคำถามที่นี่

```

**คำถาม: Render และ Railway มีความแตกต่างกันอย่างไร?**

```plaintext
# ตอบคำถามที่นี่

```
