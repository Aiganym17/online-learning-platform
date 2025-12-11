🌐 Online Learning Platform — Backend Service

FastAPI • PostgreSQL • Docker • JWT Authentication

Бұл жоба — "Online Learning Platform" жүйесінің backend бөлігі.
Жүйе пайдаланушыларды тіркеуге, авторизацияға, курстарды басқаруға, сабақтар мен тесттер қосуға, пікірлер қалдыруға және курстарға жазылуға мүмкіндік береді.

Жоба толығымен контейнерленген, сыртқы тәуелділіктерден оқшауланған және толық жұмыс істеуі үшін тек Docker қажет.

🚀 Функционалдық мүмкіндіктер
🔐 Аутентификация (JWT)

Пайдаланушыны тіркеу

Жүйеге кіру

Access Token генерациялау

Қолданушы профилін алу (/users/me)

🎓 Курстар (CRUD)

Курс құру

Курс тізімін шығару

Курсты ID арқылы алу

Курсты жаңарту

Курсты өшіру

📚 Сабақтар (Lessons)

Курстың сабақтарын қосу

Сабақтар тізімі

📝 Викториналар (Quizzes)

Қарапайым сұрақ–жауап түріндегі тест құру

Quiz тізімі

⭐ Пікірлер (Reviews)

Курстарға пікір қалдыру

Пікірлерді қарау

🎯 Курстарға жазылу (Enrollment)

Курсты бастау (enroll)

Жазылған студенттер тізімі

🗂 Технологиялар
Технология	Мақсаты
FastAPI	Негізгі backend фреймворк
PostgreSQL	Мәліметтер базасы
SQLAlchemy	ORM және моделдер
JWT (python-jose)	Авторизация
Passlib + bcrypt	Қауіпсіз пароль хештеу
Docker & docker-compose	Контейнерлеу және толық орта
pytest	API тесттері
Mock сервис (FastAPI)	Сыртқы сервистерді имитациялау
🧱 Архитектура құрылымы
online-learning-platform/
│
├── app/
│   ├── db/
│   │   └── database.py
│   ├── models/
│   │   ├── user.py
│   │   ├── course.py
│   │   ├── lesson.py
│   │   ├── quiz.py
│   │   ├── review.py
│   │   └── enrollment.py
│   ├── routers/
│   │   ├── user.py
│   │   └── course.py
│   ├── schemas/
│   │   ├── user.py
│   │   └── course.py
│   ├── services/
│   │   └── auth.py
│   ├── seed.py      ← Seed Script
│   └── main.py
│
├── mock_service/
│   └── main.py      ← Mock API (сыртқы сервис имитациясы)
│
├── tests/
│   └── test_api.py  ← Pytest тесттері
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md

🐳 Жобаны іске қосу (Docker арқылы)

Жобаны толық іске қосу үшін тек 1 команда жеткілікті:

docker-compose up --build


Барлық контейнерлер іске қосылады:

Қызмет	Мекенжай
Backend API	http://localhost:8000

Swagger UI	http://localhost:8000/docs

PostgreSQL	localhost:5432
Mock Service	http://localhost:8001
🔑 Аутентификация — Қалай тестілеу керек
1) Пайдаланушы тіркеу:
POST /users/register
{
  "username": "Aiganym",
  "email": "test@example.com",
  "password": "123456"
}

2) Жүйеге кіру:
POST /users/login
{
  "email": "test@example.com",
  "password": "123456"
}


Жауап:

{
  "access_token": "xxxxxx",
  "token_type": "bearer"
}

3) Токенді пайдаланып /users/me:

Authorization → Bearer Token → <token>

🧪 Seed Script (МБ толтыру)

/app/seed.py автоматты түрде:

Тесттік пайдаланушы

Үлгі курс

Сабақтар

Quiz

Пікірлер

Enrollment

қосады.

Іске қосу:

docker-compose exec online-learning-api python app/seed.py

🧪 Mock Service (сыртқы API имитациясы)

Мысалы, төлем сервисі, email сервисі, хабарлама сервисі имитацияланады.

Орналасқан жері:

mock_service/main.py


Мысалы endpoint:

GET /mock/payment-status
→ { "status": "success", "transaction_id": 123 }

🧪 Pytest тесттері

Тесттер tests/test_api.py ішінде.

Іске қосу:

docker-compose exec online-learning-api pytest -q


Тест сценарийлері:

Пайдаланушы тіркеу

Логин

Курстар жасау

Сабақ қосу

Quiz қосу

Enrollment

Mock сервиске сұраныс

📄 Құжаттама — Swagger UI

FastAPI автоматты түрде OpenAPI документация жасайды:

👉 http://localhost:8000/docs

Онда толық API мысалдары бар:

Request body

Response payload

Error messages

Авторизация

🧾 Отчет (қысқаша мазмұндама)

📌 ER-диаграммаға сәйкес барлық кестелер толық іске асырылды.
📌 Барлық модельдерде created_at, updated_at бар.
📌 JWT авторизациясы жасалды.
📌 Парольдер bcrypt арқылы хештеледі.
📌 Курстар, сабақтар, пікірлер, тесттер, enrollment — толық CRUD бар.
📌 Dockerfile және docker-compose толық дайын.
📌 Mock сервис қосылған.
📌 Seed Script дайын.
📌 Pytest тесттері жазылған.
📌 README толық жазылған.

🎯 Қорытынды

Бұл репозиторий толық жұмыс істейтін, өндіріс логикасына жақын backend жүйесі.
Барлық талаптар бойынша:

Талап	Орындалу
Функционалдық талаптар	✔ Толық
Функционалдық емес талаптар	✔ Минималды деңгейде
ER-диаграммаға сәйкестік	✔ Толық
Docker контейнерлеу	✔
Mock service	✔
Seed script	✔
Swagger	✔
Pytest	✔
