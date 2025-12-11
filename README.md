✨ Online Learning Platform — Backend (FastAPI + PostgreSQL + Docker)

🎓 Бұл жоба онлайн-білім беру платформасының backend бөлігі болып табылады. Жүйе курстарды, сабақтарды, тесттерді, пайдаланушыларды және олардың прогрессін басқаруға арналған. Құрылым толық контейнерленген (Docker), деректер базасы PostgreSQL, API — FastAPI арқылы іске асқан.

<p align="center"> <img src="https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge"> <img src="https://img.shields.io/badge/FastAPI-Framework-brightgreen?style=for-the-badge"> <img src="https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge"> <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge"> </p>
📌 Жобаның мақсаты

Онлайн оқыту жүйесі үшін сенімді backend әзірлеу:
— Пайдаланушыларды тіркеу және аутентификация
— Курстарды, сабақтарды, тесттерді, пікірлерді басқару
— Прогресті бақылау
— ER-диаграмма және архитектураға сәйкес толық функционал
— Docker + docker-compose арқылы толық іске қосу

🚀 Технологиялық стек
Технология	Мақсаты
FastAPI	REST API сервері
PostgreSQL	Реляциялық деректер базасы
SQLAlchemy ORM	Деректермен жұмыс
Docker / Docker Compose	Контейнерлеу
JWT Auth	Аутентификация
Pytest	Интеграциялық тесттер
Mock Server (FastAPI)	Сыртқы сервистерді имитациялау
🏗️ Жоба архитектурасы
online-learning-platform/
│
├── app/
│   ├── main.py
│   ├── db/
│   │   └── database.py
│   ├── models/
│   ├── schemas/
│   ├── routers/
│   ├── services/
│   └── seed/
│
├── mock-server/
│   └── main.py
│
├── tests/
│   └── test_api.py
│
├── Dockerfile
├── docker-compose.yml
└── README.md

🗄️ ER-диаграмма (Қысқаша логика)

User — 1:N → Course

Course — 1:N → Lesson

Course — 1:N → Quiz

Course — 1:N → Review

User ↔ Course — Enrollment (жазылу)

⚙️ Орнату және іске қосу
1️⃣ Репозиторийді жүктеңіз
git clone https://github.com/username/online-learning-platform.git


немесе ZIP архив жүктеу арқылы.

2️⃣ Docker арқылы іске қосу

Тек бір команда жеткілікті:

docker-compose up --build


🎉 API сервері іске қосылады:
http://localhost:8000

📘 Swagger құжаттамасы:
http://localhost:8000/docs

🐘 PostgreSQL:
порт — 5432

🔐 Аутентификация (JWT)

/users/register — тіркелу

/users/login — токен алу

Swagger → Authorize → "Bearer <token>" енгізу

📚 Негізгі API мүмкіндіктері
👤 Пайдаланушы
Route	Description
POST /users/register	Жаңа қолданушы
POST /users/login	JWT токен
GET /users/me	Профиль
🎓 Курстар
Route	Description
POST /courses/	Курс құру
GET /courses/	Курстар тізімі
GET /courses/{id}	Курс ақпарат
PUT /courses/{id}	Курс жаңарту
DELETE /courses/{id}	Курс өшіру
📘 Сабақтар
Route	Description
POST /courses/{id}/lessons	Сабақ қосу
GET /courses/{id}/lessons	Сабақ тізімі
📝 Тесттер
Route	Description
POST /courses/{id}/quizzes	Викторина қосу
GET /courses/{id}/quizzes	Викторина тізімі
⭐ Пікірлер
Route	Description
POST /courses/{id}/reviews	Пікір
GET /courses/{id}/reviews	Пікірлер тізімі
🧿 Enrollment (жазылу)
Route	Description
POST /courses/{id}/enroll	Курске жазылу
GET /courses/{id}/enrollments	Жазылғандардың тізімі
🧪 Интеграциялық тесттер (pytest)

Тесттер tests/test_api.py ішінде.

Жүргізу:

pytest -q

🧪 Mock сервис (сыртқы API имитациясы)

mock-server/main.py
Бұл сервис төлем, email немесе басқа сыртқы функционалды эмуляциялайды.

Іске қосу docker-compose арқылы автоматты түрде жүреді.

🌱 Seed (тесттік мәліметтер)
docker-compose exec api python app/seed/seed_data.py


Бұл команда автоматты түрде курстар, сабақтар және тесттік аккаунттар қосады.

📄 README аяқталуы

Бұл құжат жоба архитектурасын, API құрылымын, іске қосу нұсқаулығын және технологиялық стек логикасын толық сипаттайды. Репозиторийді қорғау/тапсыру үшін толық жеткілікті.
