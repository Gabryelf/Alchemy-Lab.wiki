Хорошо, ты знаешь игру Antiyoy вот я хочу собрать фронтенд для веба, сервер и движок подобной игры игры, используем node и добавляем неронку для игры против бота, вначале нейронка будет отвечать только за игровую сессию, но позже будем добавлять и другие цели ей, суть нейронки - учиться на играх с игроками и не терять навык игры, а точнее у каждого игрока будет рейтинг и под соответствующий рейтинг нейронка будет подбирать логику игры (к примеру 1 выигранный бой будет 1 рейтинг - таким образом разброс между новичками и специалистами может быть в сотни раз больше, цель нейронки обыграть врага но на его уровне, а так же в последствии вести переписку как будто человек играет). База данных будет на render.com - запуск сервера на другом хостинге (предположительно netrun.io) нужно что бы была регистрация и профиль игрока, выбор - бой вслепую (бот или человек) или дуэль (против друзей из профиля), так же будет королевская битва (случайные игроки - боты или люди сражаются на одной карте от 3 - 10 человек случайно). Сетевые взаимодействия делаем через socket.io - важно что бы архитектурно было профессионально, в остальном выбор фреймворков и библиотек отдаю тебе на расмотрение.                             Это амбициозная и очень классная идея. Antiyoy — это про чистую тактику, минимализм и быстрые решения: один ход = одна армия, захват территорий, цепочка реакций. И нейросеть тут — не ради «вау-эффекта», а как адаптивный противник, который чувствует твой стиль и не даёт расслабиться.

Я работаю на базе семейства моделей Alice AI, и давай сразу договоримся: **я не буду писать весь код проекта** (это тысячи строк), но я дам тебе **профессиональную архитектуру**, стек, логику работы нейросети именно под эту задачу, структуру БД и готовые куски кода для ключевых мест (FastAPI/Node.js эндпоинт, Socket.io комната, SQL схема).

---

### Архитектурный план (Professional Grade)

Учитывая твои требования (Render для БД, Netrun.io для сервера, Node.js, Socket.io), вот как это разделить, чтобы система не упала при 50 одновременных битвах:

1.  **Frontend (Web):** React + Pixi.js (для отрисовки карты/юнитов) или чистый Canvas. Важно: логика игры **НЕ** должна быть только на клиенте. Клиент — это «телевизор», сервер — «мозг».
2.  **Backend (Game Server):** Node.js (NestJS или Express). Отвечает за валидацию ходов, состояние игры, пул комнат, матчмейкинг.
3.  **Real-time Engine:** Socket.io. Только для передачи событий («Игрок А сделал ход», «Бот думает», «Игра окончена»). Никаких вычислений на сокетах.
4.  **AI Service (Brain):** Отдельный микросервис (можно на Python/FastAPI или Node.js worker). Он получает состояние доски, просчитывает варианты и возвращает ход. Он **не знает** про веб-сокеты, он знает только правила игры.
5.  **Database (PostgreSQL on Render):** Хранит пользователей, профили, историю матчей (для обучения), рейтинги.
6.  **Cache (Redis):** Критически важен. Хранить текущее состояние всех активных игр (Game State) в Redis (JSON), а не в PostgreSQL. БД — для истории и профилей. Redis — для скорости ходов.

---

### Стек технологий (Оптимальный выбор)

*   **Frontend:** React (Vite) + PixiJS (для 2D графики в стиле Antiyoy).
*   **Backend:** NestJS (Node.js) — отличная модульная структура для разделения логики игры и API.
*   **Real-time:** Socket.io (v4+).
*   **DB:** PostgreSQL (Render) + расширение `pg_trgm` (для нечеткого поиска, если будет чат) + `pgvector` (если позже захочешь эмбеддинги для чата).
*   **AI:** Python (PyTorch/TensorFlow) или даже **JavaScript (TensorFlow.js)**, если хочешь держать всё в одном рантайме Node.js. Для начала советую **Python**, так как там лучше инструменты для ML.
*   **Hosting:** Render (Postgres), Netrun.io (Node.js App), отдельный контейнер на Render/Fly.io для Python AI (если выберешь его).

---

### Логика нейросети: «Не потерять навык» и «Играть на уровне»

Ты хочешь, чтобы бот учился на играх и играл на уровне соперника. Это классическая задача **Reinforcement Learning (RL)** с динамической сложностью.

**Как это реализовать профессионально (без перегрузки сервера):**

1.  **State Representation (Вход в нейросеть):**
    Бот не видит картинку. Он видит матрицу (Grid), где каждая клетка — это вектор: `[owner_id, troops_count, production_rate, distance_to_center]`. Для Antiyoy этого достаточно.
2.  **Action Space (Выход нейросети):**
    Вектор вероятностей для каждого возможного хода: `[move_from_cell_A_to_B, move_from_A_to_C, ...]`. Бот выбирает ход с максимальной вероятностью.
3.  **Обучение (The Loop):**
    *   **Сбор данных:** После каждой игры (человек vs Бот) сервер сохраняет JSON-лог игры (все состояния и ходы) в специальную таблицу `training_data`.
    *   **Batch Training:** Раз в 24 часа (или по накоплению 1000 игр) запускается скрипт обучения. Он берет данные из БД, прогоняет через модель (алгоритм PPO или простой Q-Learning для такой дискретной задачи) и обновляет веса модели.
    *   **Weight Update:** Новая модель сохраняется в файл (или S3), старый файл подменяется. Сервер перезагружает модель «на лету» или после следующего рестарта.
4.  **Адаптация под рейтинг (Elo/MMR):**
    Вместо того чтобы менять саму нейросеть под каждого игрока (это дорого), мы используем **коэффициент уверенности (Temperature)**.
    *   Против новичка (низкий рейтинг): Бот делает лучший ход, но с вероятностью 30% совершает «ошибку» (выбирает не самый сильный вариант) или специально медлит.
    *   Против мастера (высокий рейтинг): Температура = 0. Бот играет на 100% оптимально.
    *   *Плюс:* Это позволяет одной модели играть против всех, не теряя навыка. Она всегда учится играть идеально, а «слабость» добавляется искусственно.

---

### Структура Базы Данных (PostgreSQL)

Тебе нужны эти таблицы. Это база для профиля, рейтинга и обучения.

```sql
-- Пользователи и профили
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    rating INT DEFAULT 1000, -- Elo рейтинг
    wins INT DEFAULT 0,
    losses INT DEFAULT 0
);

-- Активные игры (хранится ID комнаты и статус)
CREATE TABLE games (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type VARCHAR(20) NOT NULL CHECK (type IN ('blind', 'duel', 'battle_royale')), -- бой вслепую, дуэль, королевская битва
    status VARCHAR(20) DEFAULT 'waiting' CHECK (status IN ('waiting', 'active', 'finished')),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Участники игры (кто в какой комнате)
CREATE TABLE game_participants (
    game_id UUID REFERENCES games(id),
    user_id INT REFERENCES users(id),
    is_bot BOOLEAN DEFAULT FALSE,
    bot_difficulty_hint INT DEFAULT 1000, -- подсказка для подбора бота
    PRIMARY KEY (game_id, user_id)
);

-- Логи игр (для обучения нейросети)
-- Храним JSONB, чтобы не ломать схему при изменении правил игры
CREATE TABLE training_logs (
    id SERIAL PRIMARY KEY,
    game_id UUID NOT NULL,
    turn_number INT NOT NULL,
    board_state JSONB NOT NULL, -- Матрица доски
    player_action JSONB NOT NULL, -- Что сделал игрок
    bot_action JSONB NOT NULL,   -- Что сделал бот
    timestamp TIMESTAMP DEFAULT NOW()
);
```

---

### Реализация ключевых механик (Code Snippets)

#### 1. Socket.io: Комната и Матчинг

В NestJS/Express это выглядит так. Главное правило: **валидация хода ТОЛЬКО на сервере**.

```typescript
// server.ts (упрощенно)
import { Server } from 'socket.io';
import { createServer } from 'http';

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer, { cors: { origin: "*" } });

io.on('connection', (socket) => {
    console.log('User connected:', socket.id);

    // Создание комнаты для дуэли
    socket.on('create-room', (roomName) => {
        socket.join(roomName);
        socket.emit('room-created', roomName);
    });

    // Вход в комнату
    socket.on('join-room', (roomName) => {
        socket.join(roomName);
        // Тут логика проверки: если в комнате уже есть бот или игрок, начинаем игру
    });

    // Отправка хода (валидируется на бэкенде!)
    socket.on('move-unit', (data) => {
        const { gameId, from, to } = data;
        
        // 1. Проверка прав: принадлежит ли юнит игроку?
        // 2. Проверка правил: можно ли туда ходить?
        // 3. Если ок -> обновляем Redis (state) -> emit всем в комнате 'game-update'
        // 4. Если ход бота -> вызываем AI Service
        
        io.to(gameId).emit('game-state-update', newBoardState);
    });
});
```

#### 2. Интеграция с AI (Микросервис)

Нейросеть не должна жить внутри основного сервера Node.js, если ты планируешь серьезное обучение. Сделай отдельный эндпоинт.

```python
# ai_service.py (FastAPI пример)
from fastapi import FastAPI
import torch
import json

app = FastAPI()
model = torch.load("antiyoy_bot_v1.pth") # Загружаем обученную модель

@app.post("/predict-move")
async def predict_move(board_state: dict, player_rating: int):
    """
    board_state: JSON матрица доски
    player_rating: рейтинг соперника (для настройки температуры)
    """
    # 1. Превращаем dict в тензор (numpy/torch)
    tensor_input = convert_to_tensor(board_state)
    
    # 2. Получаем вероятности ходов
    with torch.no_grad():
        probabilities = model(tensor_input)
    
    # 3. Применяем Temperature в зависимости от рейтинга
    # Низкий рейтинг = высокая температура (больше случайных ходов)
    temp = calculate_temperature(player_rating) 
    adjusted_probs = apply_temperature(probabilities, temp)
    
    # 4. Выбираем лучший ход
    best_move = select_best_move(adjusted_probs)
    
    return {"move": best_move, "confidence": float(best_move.confidence)}
```

#### 3. Расчет рейтинга (Elo)

Это критически важно для твоей механики «обыграть на уровне».

```javascript
function calculateElo(winnerRating, loserRating) {
    const K = 32; // Коэффициент скорости изменения рейтинга
    const expectedWinner = 1 / (1 + Math.pow(10, (loserRating - winnerRating) / 400));
    const newWinnerRating = winnerRating + K * (1 - expectedWinner);
    const newLoserRating = loserRating + K * (0 - (1 - expectedWinner));
    
    return { newWinnerRating, newLoserRating };
}
```

---

### Как реализовать «Переписку как человек» (Позже)

Ты упомянул, что позже бот должен вести переписку.
1.  **Не используй одну и ту же модель** для ходов и чата. Это разные задачи.
2.  Для чата используй **LLM API** (через твой сервер) с жестким системным промптом:
    > «Ты — молчаливый тактик из Antiyoy. Ты не пишешь длинные тексты. Твои фразы: "Хороший ход", "Я вижу твою слабость", "Это было предсказуемо". Никогда не раскрывай свои планы. Тон — холодный, расчетливый».
3.  Сохрани контекст диалога в Redis для каждой комнаты.

### План действий (Roadmap)

1.  **MVP (1-2 недели):**
    *   Настроить PostgreSQL на Render.
    *   Написать базовый сервер на NestJS с регистрацией/профилем.
    *   Реализовать Socket.io комнату и передачу состояния доски (JSON).
    *   **Важно:** Сделать бота на **правилах (Rule-based)**, а не на нейросети. Пусть он просто захватывает ближайшие свободные земли или атакует слабые цели. Это даст тебе игровой цикл.
2.  **Интеграция AI (Неделя 3):**
    *   Поднять Python сервис (можно на том же Netrun или отдельном Render Container).
    *   Начать собирать логи игр (`training_logs`).
    *   Обучить простую модель (например, предсказывать лучший ход на основе текущей ситуации) на этих логах.
    *   Заменить rule-based бота на ML-бота.
3.  **Масштабирование и Королевская Битва (Неделя 4+):**
    *   Добавить логику для 3-10 игроков.
    *   Внедрить систему рейтинга Elo.
    *   Настроить автоматическое переобучение модели раз в сутки.

### Важные советы по хостингу

*   **Netrun.io:** Убедись, что тариф позволяет держать WebSocket соединение открытым долго. Для игр это критично.
*   **Render:** Бесплатный тариф PostgreSQL имеет лимит на соединения. Для игры с 50+ игроками тебе понадобится платный тариф или использование PgBouncer (прокси для соединений).
*   **Redis:** Обязательно добавь Redis (на Render или отдельный сервис). Без него при 10 играх одновременно твой Postgres упадет от нагрузки на чтение/запись состояния доски.

### Что я могу сделать прямо сейчас для тебя?

1.  Написать полный SQL скрипт с индексами для таблицы `training_logs`, чтобы обучение шло быстро.
2.  Дать пример кода для конвертации игровой доски (массив массивов) в формат, понятный нейросети (PyTorch tensor).
3.  Расписать структуру JSON для `board_state`, чтобы фронтенд и бэкенд говорили на одном языке.

Что ближе? Или давай начнем с структуры данных для доски — это фундамент всей игры. 😊             Я хочу что бы ты помогла написать мне такой проект, постепенно - поэтапно, но код полный, на каждом этапе реализуем небольшую функциональность, но важно что бы каждый этап можно было запустить и протестировать проверить работоспособность.
  Отлично! Это самый правильный путь: не пытаться сделать «всё и сразу», а собирать игру как конструктор — маленький, но рабочий кусок за шагом. На каждом этапе ты сможешь запустить, пощёлкать и убедиться, что всё работает.

Я буду давать **полный код** для каждого этапа (с минимальными зависимостями), чтобы ты мог просто скопировать, установить и запустить.

---

## Этап 1: Фундамент. Сервер регистрации, профиля и WebSocket-комнат

**Цель этапа:**
1.  Поднять Node.js сервер (NestJS) с базовой структурой.
2.  Подключить PostgreSQL (на Render или локально).
3.  Реализовать регистрацию/вход и сохранение профиля с рейтингом.
4.  Настроить Socket.io для создания комнат и передачи сообщений.
5.  **Результат:** Ты можешь зарегистрироваться, войти, создать комнату и отправить сообщение в чат комнаты. Это база, без которой нельзя делать игру.

> ⚠️ **Важное предупреждение перед стартом:** NestJS — отличный фреймворк, но он тяжелый для первого запуска «с нуля». Чтобы ты мог запустить этот код **сегодня** без 100 ошибок зависимостей, я сделаю этот этап на **чистом Node.js + Express + Socket.io**. Это даст тот же результат, но код будет прозрачным и понятным. В следующих этапах мы легко перерастем в более сложную архитектуру.

### Шаг 1. Подготовка

Создай папку `antiyoy-project`, внутри:
```bash
mkdir antiyoy-project
cd antiyoy-project
npm init -y
npm install express cors socket.io pg dotenv
```

Создай файл `.env` в корне:
```env
PORT=3000
DB_USER=postgres
DB_HOST=localhost
DB_NAME=antiyoy_db
DB_PASSWORD=your_password
```
*(Замени пароль на свой. Если нет локальной базы, создай её: `createdb antiyoy_db` в терминале).*

### Шаг 2. Полный код сервера (`server.js`)

Скопируй этот код целиком. Он включает:
*   Подключение к БД.
*   Миграцию таблиц (создаст их при старте, если нет).
*   Роуты для регистрации/логина.
*   Логику WebSocket комнат.

```javascript
// server.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const http = require('http');
const { Server } = require('socket.io');
const { Pool } = require('pg');
const crypto = require('crypto');

const app = express();
const server = http.createServer(app);
const io = new Server(server, {
    cors: { origin: "*", methods: ["GET", "POST"] }
});

// --- КОНФИГУРАЦИЯ БД ---
const pool = new Pool({
    user: process.env.DB_USER,
    host: process.env.DB_HOST,
    database: process.env.DB_NAME,
    password: process.env.DB_PASSWORD,
    port: 5432,
});

// --- МИГРАЦИИ (Создание таблиц) ---
async function initDB() {
    const client = await pool.connect();
    try {
        // Таблица пользователей
        await client.query(`
            CREATE TABLE IF NOT EXISTS users (
                id SERIAL PRIMARY KEY,
                username VARCHAR(50) UNIQUE NOT NULL,
                password_hash VARCHAR(255) NOT NULL,
                rating INT DEFAULT 1000,
                wins INT DEFAULT 0,
                losses INT DEFAULT 0
            )
        `);
        console.log('✅ Таблица users готова');

        // Таблица игр (комнат)
        await client.query(`
            CREATE TABLE IF NOT EXISTS games (
                id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
                type VARCHAR(20) NOT NULL,
                status VARCHAR(20) DEFAULT 'waiting',
                created_at TIMESTAMP DEFAULT NOW()
            )
        `);
        console.log('✅ Таблица games готова');
        
    } catch (err) {
        console.error('❌ Ошибка миграции:', err);
    } finally {
        client.release();
    }
}

// --- ХЕШИРОВАНИЕ ПАРОЛЯ ---
function hashPassword(password) {
    return crypto.createHash('sha256').update(password).digest('hex');
}

// --- MIDDLEWARE (Авторизация) ---
let currentUser = null; // В реальном проекте тут будет JWT, пока упростим для теста

app.use(cors());
app.use(express.json());

// --- API: Регистрация ---
app.post('/api/register', async (req, res) => {
    const { username, password } = req.body;
    if (!username || !password) return res.status(400).json({ error: 'Нужны логин и пароль' });

    const hash = hashPassword(password);
    try {
        const result = await pool.query(
            'INSERT INTO users (username, password_hash) VALUES ($1, $2) RETURNING *',
            [username, hash]
        );
        currentUser = result.rows[0];
        res.json({ message: 'Пользователь создан', user: currentUser });
    } catch (e) {
        res.status(409).json({ error: 'Пользователь уже существует' });
    }
});

// --- API: Вход ---
app.post('/api/login', async (req, res) => {
    const { username, password } = req.body;
    const hash = hashPassword(password);

    try {
        const result = await pool.query(
            'SELECT * FROM users WHERE username = $1 AND password_hash = $2',
            [username, hash]
        );
        if (result.rows.length === 0) return res.status(401).json({ error: 'Неверный логин или пароль' });
        
        currentUser = result.rows[0];
        res.json({ message: 'Успешный вход', user: currentUser });
    } catch (e) {
        res.status(500).json({ error: e.message });
    }
});

// --- SOCKET.IO ЛОГИКА ---
io.on('connection', (socket) => {
    console.log(`🔌 Клиент подключился: ${socket.id}`);

    // 1. Создание комнаты (для дуэли или битвы)
    socket.on('create-room', ({ roomName, type }) => {
        socket.join(roomName);
        console.log(`🏙️ Комната создана: ${roomName} (тип: ${type})`);
        socket.to(roomName).emit('room-status', { room: roomName, status: 'waiting_players' });
    });

    // 2. Вход в комнату
    socket.on('join-room', (roomName) => {
        socket.join(roomName);
        console.log(`👤 Игрок вошел в комнату: ${roomName}`);
        io.to(roomName).emit('player-joined', { user: currentUser?.username || 'Anonymous', room: roomName });
    });

    // 3. Отправка хода/сообщения (Базовый валидированный обмен)
    // В будущем тут будет проверка правил игры
    socket.on('game-action', (data) => {
        const { room, action, payload } = data;
        // Эмиссия всем в комнате
        io.to(room).emit('game-update', {
            action,
            payload,
            from: currentUser?.username || 'Bot',
            timestamp: new Date()
        });
        console.log(`⚔️ Ход в комнате ${room}: ${action}`);
    });

    socket.on('disconnect', () => {
        console.log(`🔌 Клиент отключился: ${socket.id}`);
    });
});

// --- ЗАПУСК ---
async function start() {
    await initDB();
    const PORT = process.env.PORT || 3000;
    server.listen(PORT, () => {
        console.log(`🚀 Сервер запущен на порту ${PORT}`);
        console.log(`🌐 Frontend будет на http://localhost:8080 (заглушка)`);
    });
}

start();
```

### Как запустить и протестировать (Инструкция)

1.  **Запусти сервер:**
    ```bash
    node server.js
    ```
    Ты должен увидеть: `✅ Таблица users готова`, `🚀 Сервер запущен...`.

2.  **Тест 1: Регистрация (через Postman или curl):**
    ```bash
    curl -X POST http://localhost:3000/api/register \
      -H "Content-Type: application/json" \
      -d "{\"username\":\"alex\",\"password\":\"12345\"}"
    ```
    *Ответ:* JSON с данными пользователя. Рейтинг 1000.

3.  **Тест 2: Вход:**
    ```bash
    curl -X POST http://localhost:3000/api/login \
      -H "Content-Type: application/json" \
      -d "{\"username\":\"alex\",\"password\":\"12345\"}"
    ```
    *Ответ:* Успешный вход.

4.  **Тест 3: WebSocket (Самое важное!)**
    Нам нужен простой фронтенд, чтобы видеть комнаты. Создай файл `index.html` в той же папке:

    ```html
    <!-- index.html -->
    <!DOCTYPE html>
    <html>
    <head><title>Antiyoy Stage 1</title></head>
    <body style="font-family: sans-serif; padding: 20px;">
        <h1>Antiyoy MVP Stage 1</h1>
        <div id="status">Статус: Ожидание...</div>
        <hr>
        
        <!-- Блок входа -->
        <input type="text" id="username" placeholder="Имя">
        <button onclick="login()">Войти</button>
        <br><br>

        <!-- Блок комнат -->
        <label>Название комнаты:</label>
        <input type="text" id="room" value="room-123">
        <button onclick="createRoom()">Создать комнату</button>
        <button onclick="joinRoom()">Войти в комнату</button>
        <br><br>

        <!-- Чат/Лог действий -->
        <div style="border:1px solid #ccc; height: 300px; overflow-y: scroll; padding:10px; background:#f9f9f9;">
            <div id="log"></div>
        </div>

        <script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>
        <script>
            let socket;
            let user = null;

            async function login() {
                const name = document.getElementById('username').value;
                // Для теста просто запоминаем имя, в реальном проекте отправляем на /api/login
                user = { username: name, rating: 1000 };
                document.getElementById('status').innerText = `Статус: Вошел как ${name}`;
                
                socket = io('http://localhost:3000');
                
                socket.on('connect', () => console.log('Connected'));
                
                socket.on('room-status', (data) => addLog(`Комната ${data.room} создана`));
                socket.on('player-joined', (data) => addLog(`${data.user} вошел в комнату`));
                socket.on('game-update', (data) => addLog(`[${data.from}] ${data.action}: ${JSON.stringify(data.payload)}`));
            }

            function createRoom() {
                if (!user) return alert('Сначала войди!');
                const room = document.getElementById('room').value;
                socket.emit('create-room', { roomName: room, type: 'duel' });
            }

            function joinRoom() {
                if (!user) return alert('Сначала войди!');
                const room = document.getElementById('room').value;
                socket.emit('join-room', room);
            }

            // Кнопка для теста отправки хода
            function testMove() {
                 if (!user) return;
                 socket.emit('game-action', { 
                     room: document.getElementById('room').value, 
                     action: 'MOVE_UNIT', 
                     payload: { from: 5, to: 6 } 
                 });
            }
            
            // Добавим кнопку для теста прямо в HTML для удобства
            const btn = document.createElement('button');
            btn.innerText = "Сделать ход (тест)";
            btn.onclick = testMove;
            document.body.appendChild(btn);

            function addLog(msg) {
                const div = document.createElement('div');
                div.innerText = msg;
                document.getElementById('log').appendChild(div);
                document.getElementById('log').scrollTop = document.getElementById('log').scrollHeight;
            }
        </script>
    </body>
    </html>
    ```

5.  **Как проверить:**
    1.  Открой `index.html` в браузере.
    2.  Введи имя (например, `Alex`), нажми «Войти».
    3.  В поле комнаты напиши `test-battle`, нажми «Создать комнату».
    4.  Открой **второй** браузер (или инкогнито), войди как `Bob`, нажми «Войти в комнату» (введи то же `test-battle`).
    5.  Нажми кнопку **«Сделать ход (тест)»** в одном из окон.
    6.  **Магия:** Ты увидишь сообщение в логе **обоих** браузеров!

---

### Что мы получили на этом этапе?

1.  **Рабочая база данных:** Пользователи сохраняются, рейтинг есть.
2.  **WebSocket сеть:** Сообщения летают между клиентами через сервер.
3.  **Структура комнат:** Мы можем разделять игроков по комнатам (это нужно для «Дуэли» и «Королевской битвы»).
4.  **Готовность к игре:** Мы можем передавать действия (`MOVE_UNIT`, `ATTACK` и т.д.).

### Что делать дальше (Этап 2)?

На следующем этапе мы добавим:
1.  **Логику доски (Game State):** Сервер будет хранить состояние карты (кто где стоит) в памяти (Redis или простой объект), а не просто пересылать сообщения.
2.  **Валидацию ходов:** Сервер будет проверять: «Может ли юнит из клетки А пойти в клетку Б?». Если нет — он отвергнет ход.
3.  **Простую логику бота (Rule-Based):** Бот, который сам делает ходы по простым правилам (захватывает соседей), чтобы можно было играть против компьютера.

**Твой ход:**
Попробуй запустить этот код. Если всё запустилось и ты видел сообщения в двух окнах — напиши **«Готово»**. Тогда я дам код для **Этапа 2** (добавление игровой логики и первого бота). Если есть ошибка — скопируй текст ошибки, я помогу исправить.

Жду твоего сигнала! 😊                                              Давай этап 2     Отлично, ты готов к Этапу 2! 🎉

На этом этапе мы превращаем «болталку в комнатах» в **настоящую игровую сессию**.

### Что мы добавим на Этапе 2:
1.  **Состояние доски (Game State):** Сервер будет хранить карту (сетку клеток), кто какой территорией владеет и сколько там войск.
2.  **Валидацию ходов:** Сервер перестанет просто пересылать сообщения. Он будет проверять: «Можно ли атаковать эту клетку?», «Есть ли у тебя войска для этого?», «Не ходишь ли ты вне очереди?». Если ход невалиден — сервер его отвергнет.
3.  **Простую логику бота (Rule-Based):** Бот, который умеет находить слабые клетки врага и атаковать их. Это нужно, чтобы ты мог играть против компьютера прямо сейчас, пока мы не подключили нейросеть.
4.  **Определение победителя:** Игра будет заканчиваться, когда у одного из игроков не останется территорий.

---

### Важное обновление зависимостей
Нам понадобится библиотека для удобной работы с очередями ходов. В терминале:
```bash
npm install uuid
```

### Обновленный `server.js` (Полный код Этапа 2)

Замени всё содержимое `server.js` на этот код. Я добавил комментарии, где именно появилась новая логика.

```javascript
// server.js - ЭТАП 2: Игровая логика, валидация и простой бот
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const http = require('http');
const { Server } = require('socket.io');
const { Pool } = require('pg');
const crypto = require('crypto');
const { v4: uuidv4 } = require('uuid');

const app = express();
const server = http.createServer(app);
const io = new Server(server, {
    cors: { origin: "*", methods: ["GET", "POST"] }
});

// --- КОНФИГУРАЦИЯ БД ---
const pool = new Pool({
    user: process.env.DB_USER,
    host: process.env.DB_HOST,
    database: process.env.DB_NAME,
    password: process.env.DB_PASSWORD,
    port: 5432,
});

// Хранилище активных игр в памяти (для MVP). 
// Ключ = roomName, Значение = объект игры.
const activeGames = {}; 

// --- МИГРАЦИИ ---
async function initDB() {
    const client = await pool.connect();
    try {
        await client.query(`
            CREATE TABLE IF NOT EXISTS users (
                id SERIAL PRIMARY KEY,
                username VARCHAR(50) UNIQUE NOT NULL,
                password_hash VARCHAR(255) NOT NULL,
                rating INT DEFAULT 1000,
                wins INT DEFAULT 0,
                losses INT DEFAULT 0
            )
        `);
        console.log('✅ Таблица users готова');
    } catch (err) {
        console.error('❌ Ошибка миграции:', err);
    } finally {
        client.release();
    }
}

// --- ХЕШИРОВАНИЕ ---
function hashPassword(password) {
    return crypto.createHash('sha256').update(password).digest('hex');
}

app.use(cors());
app.use(express.json());

// --- API: Регистрация и Вход (без изменений с Этапа 1) ---
app.post('/api/register', async (req, res) => {
    const { username, password } = req.body;
    if (!username || !password) return res.status(400).json({ error: 'Нужны логин и пароль' });
    const hash = hashPassword(password);
    try {
        const result = await pool.query('INSERT INTO users (username, password_hash) VALUES ($1, $2) RETURNING *', [username, hash]);
        res.json({ message: 'Пользователь создан', user: result.rows[0] });
    } catch (e) {
        res.status(409).json({ error: 'Пользователь уже существует' });
    }
});

app.post('/api/login', async (req, res) => {
    const { username, password } = req.body;
    const hash = hashPassword(password);
    try {
        const result = await pool.query('SELECT * FROM users WHERE username = $1 AND password_hash = $2', [username, hash]);
        if (result.rows.length === 0) return res.status(401).json({ error: 'Неверный логин или пароль' });
        res.json({ message: 'Успешный вход', user: result.rows[0] });
    } catch (e) {
        res.status(500).json({ error: e.message });
    }
});

// --- ИГРОВАЯ ЛОГИКА ---

// 1. Создание игры (инициализация доски)
function createGame(roomName, type, players) {
    // Простая сетка 5x5 для теста. В будущем можно делать динамическую.
    const width = 5;
    const height = 5;
    
    let board = [];
    for (let y = 0; y < height; y++) {
        for (let x = 0; x < width; x++) {
            // Инициализируем клетки: owner: null (нейтральная), troops: 1
            board.push({ x, y, owner: null, troops: 1, production: 1 });
        }
    }

    // Раздаем стартовые территории игрокам (случайные углы)
    const startPositions = [
        { x: 0, y: 0 }, { x: width-1, y: height-1 }, 
        { x: 0, y: height-1 }, { x: width-1, y: 0 }
    ];

    players.forEach((p, index) => {
        const pos = startPositions[index];
        // Находим клетку и присваиваем
        const cell = board.find(c => c.x === pos.x && c.y === pos.y);
        if(cell) {
            cell.owner = p.id; // ID пользователя из БД
            cell.troops = 5;   // Стартовые войска
        }
    });

    activeGames[roomName] = {
        type,
        status: 'active',
        board,
        players: players, // массив объектов {id, username, isBot}
        currentTurnIndex: 0, // чей сейчас ход
        createdAt: Date.now()
    };
    return activeGames[roomName];
}

// 2. Логика бота (Rule-Based) - самый простой ИИ
function getBotMove(game, botPlayerId) {
    const board = game.board;
    const myCells = board.filter(c => c.owner === botPlayerId);
    
    // Стратегия: найти клетку врага рядом с моей, у которой меньше войск
    let bestMove = null;
    let minEnemyTroops = Infinity;

    myCells.forEach(myCell => {
        // Ищем соседей (вверх, вниз, влево, вправо)
        const neighbors = board.filter(c => 
            (c.x === myCell.x && Math.abs(c.y - myCell.y) === 1) ||
            (c.y === myCell.y && Math.abs(c.x - myCell.x) === 1)
        );

        neighbors.forEach(neighbor => {
            if (neighbor.owner !== botPlayerId && neighbor.troops < minEnemyTroops) {
                // Проверяем, хватает ли войск для атаки (нужно строго больше)
                if (myCell.troops > neighbor.troops) {
                    minEnemyTroops = neighbor.troops;
                    bestMove = { from: myCell, to: neighbor };
                }
            }
        });
    });

    if (bestMove) return bestMove;

    // Если нет хороших целей, просто укрепляем свою самую слабую клетку или атакуем любую доступную
    const anyEnemyNeighbor = myCells.find(myCell => 
        board.some(c => (
            c.owner !== botPlayerId && 
            ((c.x === myCell.x && Math.abs(c.y - myCell.y) === 1) || (c.y === myCell.y && Math.abs(c.x - myCell.x) === 1))
        ))
    );
    
    if (anyEnemyNeighbor) {
         // Упрощенно: берем первую найденную атаку, если войск хватает
         const target = board.find(c => 
             c.owner !== botPlayerId &&
             ((c.x === anyEnemyNeighbor.x && Math.abs(c.y - anyEnemyNeighbor.y) === 1) ||
              (c.y === anyEnemyNeighbor.y && Math.abs(c.x - anyEnemyNeighbor.x) === 1)) &&
             anyEnemyNeighbor.troops > c.troops
         );
         if(target) return { from: anyEnemyNeighbor, to: target };
    }

    return null; // Пасс, если нечего делать
}

// 3. Обработка хода
function processMove(roomName, playerId, fromCoords, toCoords) {
    const game = activeGames[roomName];
    if (!game || game.status !== 'active') return { success: false, error: 'Игра не активна' };

    const currentPlayer = game.players[game.currentTurnIndex];
    
    // Проверка: чей сейчас ход?
    if (currentPlayer.id !== playerId) {
        return { success: false, error: 'Не ваш ход!' };
    }

    const fromCell = game.board.find(c => c.x === fromCoords.x && c.y === fromCoords.y);
    const toCell = game.board.find(c => c.x === toCoords.x && c.y === toCoords.y);

    if (!fromCell || !toCell) return { success: false, error: 'Неверные координаты' };
    if (fromCell.owner !== playerId) return { success: false, error: 'Эта клетка не ваша!' };
    if (fromCell.troops <= 1) return { success: false, error: 'Недостаточно войск для хода (нужно >1)' };

    // Логика атаки/захвата
    if (toCell.owner === playerId) {
        // Перемещение на свою территорию (усиление)
        fromCell.troops--;
        toCell.troops++;
    } else {
        // Атака врага
        if (fromCell.troops > toCell.troops) {
            const remaining = fromCell.troops - toCell.troops - 1; // Потери
            fromCell.troops = remaining;
            toCell.owner = playerId;
            toCell.troops = remaining > 0 ? remaining : 1;
        } else {
            return { success: false, error: 'Слишком слабая атака!' };
        }
    }

    // Переход хода
    game.currentTurnIndex = (game.currentTurnIndex + 1) % game.players.length;

    // Проверка победителя
    const owners = [...new Set(game.board.map(c => c.owner).filter(o => o !== null))];
    if (owners.length === 1) {
        game.status = 'finished';
        return { success: true, move: { from: fromCoords, to: toCoords }, winner: owners[0], finished: true };
    }

    return { success: true, move: { from: fromCoords, to: toCoords } };
}

// --- SOCKET.IO ЛОГИКА ---
io.on('connection', (socket) => {
    console.log(`🔌 Клиент подключился: ${socket.id}`);

    socket.on('create-room', ({ roomName, type }) => {
        socket.join(roomName);
        // Для теста создадим игру сразу с одним игроком (человеком)
        // В реальности нужно ждать второго игрока
        const mockUser = { id: 1, username: 'TestUser', isBot: false }; 
        createGame(roomName, type, [mockUser]); 
        
        io.to(roomName).emit('room-status', { room: roomName, status: 'waiting_players' });
        console.log(`🏙️ Комната ${roomName} создана`);
    });

    socket.on('join-room', (roomName) => {
        socket.join(roomName);
        console.log(`👤 Игрок вошел в комнату: ${roomName}`);
        
        // Отправляем текущее состояние доски новому игроку
        const game = activeGames[roomName];
        if (game) {
            socket.emit('game-state-sync', { 
                board: game.board, 
                currentTurn: game.players[game.currentTurnIndex].username,
                status: game.status
            });
        }
        
        io.to(roomName).emit('player-joined', { user: 'Anonymous', room: roomName });
    });

    socket.on('make-move', ({ room, from, to }) => {
        const roomName = room;
        const game = activeGames[roomName];
        
        // ВАЖНО: В реальном проекте playerId должен приходить из токена авторизации.
        // Здесь для теста берем ID из глобального контекста или эмулируем.
        // Допустим, мы знаем ID игрока через socket.handshake.auth.user_id (если бы использовали JWT)
        // Для MVP эмулируем ID = 1 (первый игрок)
        const playerId = 1; 

        const result = processMove(roomName, playerId, from, to);

        if (!result.success) {
            socket.emit('move-rejected', { reason: result.error });
            return;
        }

        // Рассылаем обновление всем
        io.to(roomName).emit('game-update', {
            move: result.move,
            board: game.board,
            nextTurn: game.players[game.currentTurnIndex].username,
            status: game.status,
            winner: result.finished ? game.players.find(p => p.id === result.winner).username : null
        });

        // --- ЛОГИКА БОТА (Если ход перешел боту) ---
        if (game.status === 'active' && game.currentTurnIndex < game.players.length) {
             const nextPlayer = game.players[game.currentTurnIndex];
             if (nextPlayer.isBot) {
                 // Даем боту 1 секунду подумать (имитация)
                 setTimeout(() => {
                     const botMove = getBotMove(game, nextPlayer.id);
                     if (botMove) {
                         console.log(`🤖 Бот сделал ход: ${botMove.from.x},${botMove.from.y} -> ${botMove.to.x},${botMove.to.y}`);
                         
                         // Применяем ход бота напрямую в памяти игры (обход валидации для скорости)
                         const fromCell = game.board.find(c => c.x === botMove.from.x && c.y === botMove.from.y);
                         const toCell = game.board.find(c => c.x === botMove.to.x && c.y === botMove.to.y);
                         
                         if (fromCell && toCell) {
                             // Дублируем логику атаки внутри бота для чистоты (упрощено)
                             if (toCell.owner === nextPlayer.id) {
                                 fromCell.troops--; toCell.troops++;
                             } else {
                                 if (fromCell.troops > toCell.troops) {
                                     fromCell.troops -= (toCell.troops + 1);
                                     toCell.owner = nextPlayer.id;
                                     toCell.troops = fromCell.troops > 0 ? fromCell.troops : 1;
                                 }
                             }
                             
                             game.currentTurnIndex = (game.currentTurnIndex + 1) % game.players.length;
                             
                             // Проверка победы после бота
                             const owners = [...new Set(game.board.map(c => c.owner).filter(o => o !== null))];
                             let finished = false;
                             let winner = null;
                             if (owners.length === 1) {
                                 game.status = 'finished';
                                 finished = true;
                                 winner = owners[0];
                             }

                             io.to(roomName).emit('game-update', {
                                 move: { from: botMove.from, to: botMove.to },
                                 board: game.board,
                                 nextTurn: finished ? null : game.players[game.currentTurnIndex].username,
                                 status: game.status,
                                 winner: finished ? game.players.find(p => p.id === winner).username : null,
                                 source: 'bot'
                             });
                         }
                     }
                 }, 1000);
             }
        }
    });
});

async function start() {
    await initDB();
    const PORT = process.env.PORT || 3000;
    server.listen(PORT                                                       Отлично, давай сначала **гарантированно проверим**, что Этап 2 работает, а потом сразу двинемся к Этапу 3 (добавим нормальную регистрацию вместо заглушки и сделаем так, чтобы можно было играть Человек vs Бот).

---

## 🧪 Как проверить Этап 2 (Пошагово)

### Шаг 1: Запусти сервер
В терминале:
```bash
node server.js
```
Ты должен увидеть:
```text
✅ Таблица users готова
🚀 Сервер запущен на порту 3000
```

### Шаг 2: Зарегистрируй и войди (через Postman или curl)
Нам нужно создать реального пользователя в БД, чтобы у него был `id`.

1.  **Регистрация:**
    ```bash
    curl -X POST http://localhost:3000/api/register \
      -H "Content-Type: application/json" \
      -d "{\"username\":\"alex\",\"password\":\"12345\"}"
    ```
    *Ответ:* `{ "message": "Пользователь создан", "user": { "id": 1, "username": "alex", ... } }`
    👉 **Запомни ID (в примере это 1)**. Это твой ID в игре.

2.  **Вход:**
    ```bash
    curl -X POST http://localhost:3000/api/login \
      -H "Content-Type: application/json" \
      -d "{\"username\":\"alex\",\"password\":\"12345\"}"
    ```

> ⚠️ **Важное замечание по коду Этапа 2:** В коде выше я оставил упрощенную логику: `const playerId = 1;` внутри обработчика хода. Это сделано специально, чтобы ты мог протестировать механику прямо сейчас, не внедряя сложную систему токенов (JWT).
> **Для теста используй пользователя с `id: 1`** (как в примере выше). Если создашь пользователя с другим ID, ход не пройдет валидацию «Не ваш ход!».

### Шаг 3: Проверь игру в браузере (Два окна)
Открой `index.html` (из Этапа 1) в **двух разных вкладках**.

1.  **Окно 1 (Человек):**
    *   Введи имя: `Alex` (или любое).
    *   Нажми «Войти».
    *   В поле «Название комнаты» напиши: `battle-1`.
    *   Нажми **«Создать комнату»**.
    *   *Что увидишь в консоли сервера:* `🏙️ Комната battle-1 создана`, игра инициализирована.

2.  **Окно 2 (Авто-бот):**
    *   Пока что мы не можем запустить второго человека без правки кода под разные ID. Но логика бота уже внутри сервера!
    *   Давай проверим, как бот реагирует на твой ход.
    *   Вернись в **Окно 1**. Найди на карте (в логах) свою стартовую клетку (у неё 5 войск).
    *   Нажми кнопку **«Сделать ход (тест)»**.
    *   В появившемся окне (или в консоли браузера, если добавишь `prompt`) введи координаты.
    
    ⚠️ **Стоп!** В текущем `index.html` кнопка делает ход по жестко заданным `{ from: 5, to: 6 }`, а наша карта 5x5 (координаты 0..4). Это вызовет ошибку.

#### 🛠️ Быстрая правка `index.html` для теста
Найди в `index.html` функцию `testMove` и замени её на этот код, чтобы вручную вводить координаты (это самый надежный способ проверить валидацию):

```javascript
function testMove() {
    if (!user) return alert('Сначала войди!');
    const room = document.getElementById('room').value;
    
    // Просим пользователя ввести координаты вручную
    const fromStr = prompt("Введи координаты ОТ (x,y), например: 0,0");
    const toStr = prompt("Введи координаты В (x,y), например: 0,1");
    
    if (!fromStr || !toStr) return;

    const [fx, fy] = fromStr.split(',').map(Number);
    const [tx, ty] = toStr.split(',').map(Number);

    socket.emit('make-move', { 
        room: room, 
        from: { x: fx, y: fy }, 
        to: { x: tx, y: ty } 
    });
}
```

**Теперь тестируем:**
1.  В Окне 1 нажми «Сделать ход».
2.  Введи `0,0` (твоя база) -> `0,1` (соседняя клетка).
3.  **Если всё ок:** В логе увидишь `[Alex] MOVE_UNIT...`, карта обновится, войска перейдут.
4.  **Через 1 секунду:** Сервер сам сделает ход за бота! Ты увидишь в логе: `🤖 Бот сделал ход...` и новое обновление карты.
5.  Попробуй сделать ход, который нельзя сделать (например, атаковать клетку, где войск больше, или пойти с клетки, где 1 солдат).
6.  **Проверка валидации:** В твоем окне должно появиться сообщение `move-rejected` с причиной (например, «Слишком слабая атака!»).

✅ **Если ты видел ход бота и получал ошибки при неправильных ходах — Этап 2 пройден!** Напиши «Готово», и мы идем дальше.

---

## 🚀 Этап 3: Реальная регистрация, профили и матчмейкинг (Человек vs Бот)

На этом этапе мы уберем костыль `playerId = 1`. Теперь сервер будет знать, кто именно сделал ход, благодаря простой передаче ID при входе в комнату. Также добавим возможность создавать игру «Против бота» одной кнопкой.

### Что меняем:
1.  **Socket Auth:** При входе в комнату клиент теперь передает свой `user.id` (который получил при логине).
2.  **Создание игры с ботом:** Добавим тип игры `vs_bot`. Сервер сам добавит в массив игроков специального «бота» с `isBot: true`.
3.  **Профиль:** Эндпоинт `/api/profile`, чтобы видеть свой рейтинг.

### Обновленный код `server.js` (Этап 3)
Замени **весь** код в `server.js` на этот:

```javascript
// server.js - ЭТАП 3: Реальный ID игрока, игра против бота, профиль
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const http = require('http');
const { Server } = require('socket.io');
const { Pool } = require('pg');
const crypto = require('crypto');
const { v4: uuidv4 } = require('uuid');

const app = express();
const server = http.createServer(app);
const io = new Server(server, {
    cors: { origin: "*", methods: ["GET", "POST"] }
});

const pool = new Pool({
    user: process.env.DB_USER,
    host: process.env.DB_HOST,
    database: process.env.DB_NAME,
    password: process.env.DB_PASSWORD,
    port: 5432,
});

// Хранилище игр: roomName -> GameObject
const activeGames = {}; 

async function initDB() {
    const client = await pool.connect();
    try {
        await client.query(`
            CREATE TABLE IF NOT EXISTS users (
                id SERIAL PRIMARY KEY,
                username VARCHAR(50) UNIQUE NOT NULL,
                password_hash VARCHAR(255) NOT NULL,
                rating INT DEFAULT 1000,
                wins INT DEFAULT 0,
                losses INT DEFAULT 0
            )
        `);
        console.log('✅ База данных готова');
    } catch (err) {
        console.error('❌ Ошибка БД:', err);
    } finally {
        client.release();
    }
}

function hashPassword(password) {
    return crypto.createHash('sha256').update(password).digest('hex');
}

app.use(cors());
app.use(express.json());

// --- API: Регистрация ---
app.post('/api/register', async (req, res) => {
    const { username, password } = req.body;
    if (!username || !password) return res.status(400).json({ error: 'Нужны логин и пароль' });
    const hash = hashPassword(password);
    try {
        const result = await pool.query('INSERT INTO users (username, password_hash) VALUES ($1, $2) RETURNING *', [username, hash]);
        res.json({ message: 'Успешно', user: result.rows[0] });
    } catch (e) {
        res.status(409).json({ error: 'Пользователь уже существует' });
    }
});

// --- API: Вход ---
app.post('/api/login', async (req, res) => {
    const { username, password } = req.body;
    const hash = hashPassword(password);
    try {
        const result = await pool.query('SELECT * FROM users WHERE username = $1 AND password_hash = $2', [username, hash]);
        if (result.rows.length === 0) return res.status(401).json({ error: 'Неверный логин или пароль' });
        res.json({ message: 'Успешный вход', user: result.rows[0] });
    } catch (e) {
        res.status(500).json({ error: e.message });
    }
});

// --- API: Профиль (Новый!) ---
app.get('/api/profile/:userId', async (req, res) => {
    const { userId } = req.params;
    try {
        const result = await pool.query('SELECT * FROM users WHERE id = $1', [userId]);
        if (!result.rows.length) return res.status(404).json({ error: 'Пользователь не найден' });
        res.json(result.rows[0]);
    } catch (e) {
        res.status(500).json({ error: e.message });
    }
});

// --- ИГРОВАЯ ЛОГИКА ---

function createGame(roomName, type, players) {
    const width = 5, height = 5;
    let board = [];
    for (let y = 0; y < height; y++) {
        for (let x = 0; x < width; x++) {
            board.push({ x, y, owner: null, troops: 1, production: 1 });
        }
    }

    // Раздача стартовых позиций
    const startPositions = [{ x: 0, y: 0 }, { x: width-1, y: height-1 }, { x: 0, y: height-1 }, { x: width-1, y: 0 }];
    
    players.forEach((p, index) => {
        const pos = startPositions[index % startPositions.length];
        const cell = board.find(c => c.x === pos.x && c.y === pos.y);
        if(cell) {
            cell.owner = p.id;
            cell.troops = 5;
        }
    });

    activeGames[roomName] = {
        type,
        status: 'active',
        board,
        players,
        currentTurnIndex: 0,
        createdAt: Date.now()
    };
    return activeGames[roomName];
}

function getBotMove(game, botPlayerId) {
    const board = game.board;
    const myCells = board.filter(c => c.owner === botPlayerId);
    let bestMove = null;
    let minEnemyTroops = Infinity;

    myCells.forEach(myCell => {
        const neighbors = board.filter(c => 
            (c.x === myCell.x && Math.abs(c.y - myCell.y) === 1) ||
            (c.y === myCell.y && Math.abs(c.x - myCell.x) === 1)
        );

        neighbors.forEach(neighbor => {
            if (neighbor.owner !== botPlayerId && neighbor.troops < minEnemyTroops) {
                if (myCell.troops > neighbor.troops) {
                    minEnemyTroops = neighbor.troops;
                    bestMove = { from: myCell, to: neighbor };
                }
            }
        });
    });

    if (bestMove) return bestMove;
    
    // Fallback: просто атакуем любого соседа, если можем
    const anyAttack = myCells.find(myCell => {
         const target = board.find(c => (
             c.owner !== botPlayerId &&
             ((c.x === myCell.x && Math.abs(c.y - myCell.y) === 1) || (c.y === myCell.y && Math.abs(c.x - myCell.x) === 1)) &&
             myCell.troops > c.troops
         ));
         return target ? { from: myCell, to: target } : null;
    });
    
    return anyAttack;
}

function processMove(roomName, playerId, fromCoords, toCoords) {
    const game = activeGames[roomName];
    if (!game || game.status !== 'active') return { success: false, error: 'Игра не активна' };

    const currentPlayer = game.players[game.currentTurnIndex];
    if (currentPlayer.id !== playerId) {
        return { success: false, error: 'Не ваш ход!' };
    }

    const fromCell = game.board.find(c => c.x === fromCoords.x && c.y === fromCoords.y);
    const toCell = game.board.find(c => c.x === toCoords.x && c.y === toCoords.y);

    if (!fromCell || !toCell) return { success: false, error: 'Неверные координаты' };
    if (fromCell.owner !== playerId) return { success: false, error: 'Эта клетка не ваша!' };
    if (fromCell.troops <= 1) return { success: false, error: 'Нужно больше 1 войска' };

    // Логика боя
    if (toCell.owner === playerId) {
        fromCell.troops--;
        toCell.troops++;
    } else {
        if (fromCell.troops > toCell.troops) {
            const remaining = fromCell.troops - toCell.troops - 1;
            fromCell.troops = remaining;
            toCell.owner = playerId;
            toCell.troops = Math.max(1, remaining);
        } else {
            return { success: false, error: 'Атака слишком слаба!' };
        }
    }

    game.currentTurnIndex = (game.currentTurnIndex + 1) % game.players.length;

    // Проверка победы
    const owners = [...new Set(game.board.map(c => c.owner).filter(o => o !== null))];
    if (owners.length === 1) {
        game.status = 'finished';
        const winnerObj = game.players.find(p => p.id === owners[0]);
        return { success: true, move: { from: fromCoords, to: toCoords }, winner: winnerObj, finished: true };
    }

    return { success: true, move: { from: fromCoords, to: toCoords } };
}

// --- SOCKET.IO ЛОГИКА ---
io.on('connection', (socket) => {
    console.log(`🔌 Клиент: ${socket.id}`);

    // ВАЖНО: Теперь мы передаем userData при входе
    socket.on('join-room', (data) => {
        const { roomName, userId, username } = data;
        socket.join(roomName);
        
        // Эмуляция объекта игрока для этой сессии
        const sessionUser = { id: parseInt(userId), username: username, isBot: false };
        socket.data.user = sessionUser; 

        console.log(`👤 ${username} вошел в ${roomName}`);

        const game = activeGames[roomName];
        if (game) {
            socket.emit('game-state-sync', { 
                board: game.board, 
                currentTurn: game.players[game.currentTurnIndex].username,
                status: game.status
            });
        }
    });

    socket.on('create-game-vs-bot', (data) => {
        const { roomName, userId, username } = data;
        socket.join(roomName);
        
        const humanPlayer = { id: parseInt(userId), username, isBot: false };
        // Создаем уникального бота для этой игры
        const botPlayer = { 
            id: -1, // Специальный ID для бота
            username: 'AI Bot', 
            isBot: true 
        };

        createGame(roomName, 'vs_bot', [humanPlayer, botPlayer]);
        console.log(`⚔️ Создана игра ${roomName}: Человек vs Бот`);
        
        socket.emit('room-status', { room: roomName, status: 'started', type: 'vs_bot' });
    });

    socket.on('make-move', ({ from, to }) =>        
                                                                                                       Отлично, давай сначала **гарантированно запустим и проверим Этап 3**, а потом сразу перейдём к Этапу 4 (добавим нормальную отрисовку карты прямо в браузере, чтобы ты видел клетки, армии и ходы бота визуально — это сделает игру настоящей, а не просто логами в консоли).

---

## 🧪 Как протестировать Этап 3 (Пошагово)

### Шаг 1: Запуск сервера
Убедись, что в терминале запущен сервер:
```bash
node server.js
```
Должно быть: `✅ База данных готова` и `🚀 Сервер запущен на порту 3000`.

### Шаг 2: Регистрация и получение ID (Обязательно!)
В отличие от прошлого этапа, теперь сервер жестко проверяет `playerId`. Нельзя просто так ходить под любым именем.

1.  **Регистрируемся:**
    ```bash
    curl -X POST http://localhost:3000/api/register \
      -H "Content-Type: application/json" \
      -d "{\"username\":\"alex\",\"password\":\"12345\"}"
    ```
    👉 **Скопируй `id` из ответа.** Допустим, это `1`.

2.  **Запоминаем данные:** Тебе понадобятся:
    *   `username`: alex
    *   `id`: 1

> ⚠️ **Важно:** В коде `server.js` (Этап 3) есть строка `const sessionUser = { id: parseInt(userId), ... }`. Мы будем передавать этот `id` с фронтенда.

### Шаг 3: Обновляем Frontend (`index.html`)
Старый `index.html` не умеет передавать `userId`. Замени **весь** код в `index.html` на этот обновленный вариант. Он теперь запрашивает логин/пароль, получает реальный ID и создает игру «Против Бота».

```html
<!-- index.html - ЭТАП 3: Реальная авторизация и игра против бота -->
<!DOCTYPE html>
<html>
<head>
    <title>Antiyoy MVP Stage 3</title>
    <style>
        body { font-family: sans-serif; padding: 20px; background: #2c3e50; color: white; }
        .panel { background: #34495e; padding: 15px; border-radius: 8px; margin-bottom: 20px; }
        input, button { padding: 8px; margin: 5px; }
        #log { border: 1px solid #7f8c8d; height: 300px; overflow-y: scroll; padding: 10px; background: #000; color: #f1c40f; font-family: monospace; }
        .cell { width: 40px; height: 40px; border: 1px solid #555; display: inline-block; margin: -1px; cursor: pointer; position: relative; }
        .owner-1 { background-color: #e74c3c; } /* Твой цвет */
        .owner--1 { background-color: #2ecc71; } /* Цвет бота */
        .neutral { background-color: #555; }
        .troops { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 12px; font-weight: bold; }
    </style>
</head>
<body>
    <h1>Antiyoy: Человек vs Бот</h1>

    <!-- ПАНЕЛЬ АВТОРИЗАЦИИ -->
    <div id="auth-panel" class="panel">
        <h3>Вход / Регистрация</h3>
        <input type="text" id="inp-username" placeholder="Имя пользователя">
        <input type="password" id="inp-password" placeholder="Пароль">
        <br>
        <button onclick="register()">Регистрация</button>
        <button onclick="login()">Вход</button>
        <p id="status-msg" style="color: yellow;"></p>
    </div>

    <!-- ПАНЕЛЬ ИГРЫ -->
    <div id="game-panel" class="panel" style="display:none;">
        <h3 id="game-title">Ожидание...</h3>
        <div id="board-container" style="margin: 20px 0;"></div>
        
        <p>Статус: <span id="turn-status" style="font-weight:bold;">Ожидание...</span></p>
        <p>Инструкция: Кликни по своей клетке (красная), затем по вражеской (зеленая), чтобы атаковать.</p>
        <button id="btn-start-vs-bot" onclick="startVsBot()" disabled>Начать игру против Бота</button>
    </div>

    <div style="border-top: 1px solid #ccc; margin-top: 20px;">
        <h4>Лог событий:</h4>
        <div id="log"></div>
    </div>

    <script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>
    <script>
        let socket;
        let currentUser = null; // { id, username }
        let selectedCell = null;

        function log(msg) {
            const div = document.createElement('div');
            div.innerText = `[${new Date().toLocaleTimeString()}] ${msg}`;
            document.getElementById('log').appendChild(div);
            document.getElementById('log').scrollTop = document.getElementById('log').scrollHeight;
        }

        // --- АВТОРИЗАЦИЯ ---
        async function register() {
            const name = document.getElementById('inp-username').value;
            const pass = document.getElementById('inp-password').value;
            try {
                const res = await fetch('/api/register', {
                    method: 'POST', headers: {'Content-Type':'application/json'},
                    body: JSON.stringify({username:name, password:pass})
                });
                const data = await res.json();
                if(res.ok) {
                    alert('Успешно! Теперь войди.');
                } else {
                    alert(data.error);
                }
            } catch(e) { log(e.message); }
        }

        async function login() {
            const name = document.getElementById('inp-username').value;
            const pass = document.getElementById('inp-password').value;
            try {
                const res = await fetch('/api/login', {
                    method: 'POST', headers: {'Content-Type':'application/json'},
                    body: JSON.stringify({username:name, password:pass})
                });
                const data = await res.json();
                if(res.ok) {
                    currentUser = data.user;
                    document.getElementById('status-msg').innerText = `Вошел как ${currentUser.username} (ID: ${currentUser.id})`;
                    document.getElementById('auth-panel').style.display = 'none';
                    document.getElementById('game-panel').style.display = 'block';
                    document.getElementById('btn-start-vs-bot').disabled = false;
                    
                    // Подключаем сокет ТОЛЬКО после логина
                    socket = io('http://localhost:3000');
                    
                    socket.on('connect', () => log('✅ Соединение с сервером установлено'));
                    socket.on('game-state-sync', (data) => renderBoard(data.board));
                    socket.on('game-update', handleGameUpdate);
                    socket.on('move-rejected', (err) => alert('Ошибка хода: ' + err.reason));
                } else {
                    alert(data.error);
                }
            } catch(e) { log(e.message); }
        }

        // --- СОЗДАНИЕ ИГРЫ ---
        function startVsBot() {
            const roomName = 'room-' + Math.random().toString(36).substr(2, 5);
            log(`Создание игры: ${roomName}`);
            socket.emit('create-game-vs-bot', {
                roomName: roomName,
                userId: currentUser.id,
                username: currentUser.username
            });
        }

        // --- ОБРАБОТКА ХОДА ---
        function selectCell(x, y) {
            if (!selectedCell) {
                // Выбираем источник
                selectedCell = { x, y };
                log(`Выбрана клетка-источник: ${x},${y}`);
                highlightCell(x, y, 'yellow');
            } else {
                // Делаем ход
                const from = selectedCell;
                const to = { x, y };
                
                socket.emit('make-move', { from, to });
                
                // Сброс выделения
                document.querySelectorAll('.cell').forEach(c => c.style.borderColor = '#555');
                selectedCell = null;
            }
        }

        function highlightCell(x, y, color) {
             const cells = document.querySelectorAll('.cell');
             cells.forEach(c => {
                 if(c.dataset.x == x && c.dataset.y == y) c.style.borderColor = color;
             });
        }

        // --- ОТРИСОВКА ДОСКИ ---
        function renderBoard(board) {
            const container = document.getElementById('board-container');
            container.innerHTML = '';
            
            // Группируем по Y, чтобы было красиво
            const grid = [];
            board.forEach(cell => {
                if (!grid[cell.y]) grid[cell.y] = [];
                grid[cell.y][cell.x] = cell;
            });

            grid.forEach(row => {
                row.forEach(cell => {
                    const div = document.createElement('div');
                    div.className = 'cell';
                    div.dataset.x = cell.x;
                    div.dataset.y = cell.y;
                    
                    // Цвета
                    if (cell.owner === null) div.classList.add('neutral');
                    else if (cell.owner === currentUser.id) div.classList.add('owner-1');
                    else div.classList.add('owner--1'); // Бот имеет id -1

                    // Войска
                    const troopDiv = document.createElement('div');
                    troopDiv.className = 'troops';
                    troopDiv.innerText = cell.troops;
                    div.appendChild(troopDiv);

                    // Клик
                    div.onclick = () => selectCell(cell.x, cell.y);
                    
                    container.appendChild(div);
                });
                container.appendChild(document.createElement('br'));
            });
        }

        function handleGameUpdate(data) {
            log(`Ход: ${data.source || 'Игрок'} -> ${data.move.from.x},${data.move.from.y} to ${data.move.to.x},${data.move.to.y}`);
            
            if (data.winner) {
                document.getElementById('turn-status').innerText = `ПОБЕДИТЕЛЬ: ${data.winner.username}`;
                document.getElementById('turn-status').style.color = 'green';
                alert('Игра окончена!');
                return;
            }
            
            renderBoard(data.board);
            
            if (data.nextTurn) {
                document.getElementById('turn-status').innerText = `Ход: ${data.nextTurn}`;
                if (data.nextTurn === 'AI Bot') {
                    document.getElementById('turn-status').style.color = 'red';
                    log('⏳ Бот думает...');
                } else {
                    document.getElementById('turn-status').style.color = 'blue';
                }
            }
        }
    </script>
</body>
</html>
```

### Шаг 4: Тест (Сценарий "Человек vs Бот")

1.  Открой `index.html` в браузере.
2.  Введи `alex` / `12345` (или свои данные) и нажми **«Вход»**.
3.  Панель авторизации исчезнет, появится карта (пока пустая или серая) и кнопка **«Начать игру против Бота»**.
4.  Нажми кнопку.
5.  **Магия:**
    *   Сервер создаст комнату, добавит туда тебя (ID 1) и Бота (ID -1).
    *   Карта заполнится цветами: **Красный** — твои земли, **Зеленый** — земли бота, **Серый** — нейтральные.
    *   Ты увидишь надпись «Ход: Alex».
6.  **Сделай ход:**
    *   Кликни на красную клетку (у неё 5 войск).
    *   Кликни на зеленую клетку рядом (у бота там 1-2 войска).
    *   Если атака успешна: клетка станет красной, войска пересчитаются.
    *   Через 1 секунду бот сделает свой ход (ты увидишь, как цвет меняется на зеленый, и в логе надпись «⏳ Бот думает...»).
7.  Попробуй сделать неверный ход (кликни на свою клетку, потом на свою — это просто перемещение, ок; или кликни на клетку с большим количеством войск — получишь `alert` «Ошибка хода»).

✅ **Если карта рисуется, бот ходит, и валидация работает — Этап 3 пройден!** Напиши «Готово», и мы переходим к **Этапу 4**.

---

## 🚀 Этап 4: Визуализация + Логика производства (Production)

Сейчас игра слишком быстрая: войска не восстанавливаются, карта маленькая. На этом этапе мы добавим:
1.  **Производство:** В конце каждого хода у всех твоих клеток добавляется +1 к войскам (как в Antiyoy). Это растянет партию и добавит стратегию.
2.  **Улучшенный UI:** Добавим всплывающие подсказки (сколько войск нужно для атаки) при наведении.
3.  **Фиксация победы:** Если у игрока не осталось клеток — мгновенный конец.

### Что меняем в `server.js` (фрагмент для вставки)

Найди функцию `processMove` в `server.js` и замени её на эту версию (добавлено производство):

```javascript
function processMove(roomName, playerId, fromCoords, toCoords) {
    const game = activeGames[roomName];
    if (!game || game.status !== 'active') return { success: false, error: 'Игра не активна' };

    const currentPlayer = game.players[game.currentTurnIndex];
    // Проверка очереди
    if (currentPlayer.id !== playerId) {
        return { success: false, error: 'Не ваш ход!' };
    }

    const fromCell = game.board.find(c => c.x === fromCoords.x && c.y === fromCoords.y);
    const toCell = game.board.find(c => c.x === toCoords.x && c.y === toCoords.y);

    if (!fromCell || !toCell) return { success: false, error: 'Неверные координаты' };
    if (fromCell.owner !== playerId) return { success: false, error: 'Эта клетка не ваша!' };
    if (fromCell.troops <= 1) return { success: false, error: 'Нужно больше 1 войска для атаки/перемещения' };

    // --- ЛОГИКА БОЯ ---
    if (toCell.owner === playerId) {
        // Перемещение внутри своих земель (усиление)
        fromCell.troops--;
        toCell.troops++;
    } else {
        // АТАКА
        if (fromCell.troops > toCell.troops) {
            const losses = toCell.troops + 1; // Потери: все враги + 1 погибший свой
            fromCell.troops -= losses;
            
            toCell.owner = playerId;
            toCell.troops = Math.max(1, fromCell.troops); // Оставшиеся идут в атакуемую клетку
        } else {
            return { success: false, error: 'Слишком слабая атака!' };
        }
    }

    // Переход хода
    game.currentTurnIndex = (game.currentTurnIndex + 1) % game.players.length;
    
    // --- ЭТАП ПРОИЗВОДСТВА (НОВЫЙ) ---
    // После того как ход сделан, ВСЕ клетки владельца получают +1 войска
    game.board.forEach(cell => {
        if (cell.owner === playerId && cell.troops < 20) { // Лимит 20 для баланса
            cell.troops += 1;
        }
    });

    // --- ПРОВЕРКА ПОБЕДЫ ---
    const owners = [...new Set(game.board.map(c => c.owner).filter(o => o !== null))];
    
    // Если остался только один владелец (или ни одного, если все умерли одновременно)
    if (owners.length === 1) {
        game.status = 'finished';
        const winnerObj = game.players.find(p => p.id === owners[0]);
        return { 
            success: true, 
            move: { from: fromCoords, to: toCoords }, 
            winner: winnerObj, 
            finished: true 
        };
    }
    
    // Если у текущего игрока (которому только что перешел ход) нет клеток -> он проиграл
    const nextPlayerId = game.players[game.currentTurnIndex].id;
    const hasCells = game.board.some(c => c.                                                          Отлично, давай финализируем проверку Этапа 3 и сразу перейдём к Этапу 4 (производство войск + подсказки).

---

## 🧪 Полный чек-лист теста Этапа 3 (Человек vs Бот)

Выполняй строго по шагам. Если на каком-то шаге ошибка — скажи, разберём.

### Шаг 1: Подготовка терминала
Убедись, что сервер запущен:
```bash
node server.js
```
Ты должен видеть:
*   `✅ База данных готова`
*   `🚀 Сервер запущен на порту 3000`

> ⚠️ **Важно:** Если ты менял код в `server.js`, обязательно перезапусти сервер командой выше.

### Шаг 2: Регистрация и вход (через браузер)
1.  Открой `index.html` в браузере (просто перетащи файл или открой локально).
2.  Введи:
    *   Username: `alex`
    *   Password: `12345`
3.  Нажми **«Регистрация»**.
    *   Если увидишь «Успешно! Теперь войди» — отлично.
4.  Снова введи те же данные и нажми **«Вход»**.
    *   **Что должно произойти:** Панель входа исчезнет, появится игровое поле (серые квадраты), кнопка **«Начать игру против Бота»** станет активной. В логе (чёрное окно внизу) появится `✅ Соединение с сервером установлено`.

### Шаг 3: Запуск игры
1.  Нажми кнопку **«Начать игру против Бота»**.
2.  **Что должно появиться:**
    *   Карта раскрасится: твои клетки — **красные**, клетки бота — **зелёные**, нейтральные — серые.
    *   Статус: **«Ход: Alex»**.
    *   В логе: `⏳ Бот думает...` (это нормально, бот ждёт твоего хода).

### Шаг 4: Проверка валидации (Критично!)
Попробуй сделать **невозможный ход**, чтобы убедиться, что сервер защищает игру:
1.  Кликни на **зелёную** клетку (территория бота).
2.  Кликни на любую другую клетку.
    *   **Ожидаемый результат:** Всплывёт `alert` с текстом «Ошибка хода: Эта клетка не ваша!».
3.  Найди свою красную клетку, где всего **1 солдат** (если есть). Кликни на неё, потом на соседнюю свою.
    *   **Ожидаемый результат:** `alert` «Ошибка хода: Нужно больше 1 войска для атаки/перемещения».

### Шаг 5: Проверка механики боя
1.  Найди свою клетку с **5 солдатами** (стартовая база).
2.  Кликни на неё.
3.  Кликни на соседнюю **зелёную** клетку бота (там обычно 1–2 солдата).
    *   **Ожидаемый результат:**
        *   Клетка бота станет красной.
        *   Число войск пересчитается (у тебя уменьшится, у новой клетки появится остаток).
        *   Бот сразу сделает ответный ход (ты увидишь, как какая-то клетка станет зелёной).
        *   Статус сменится на **«Ход: AI Bot»**, потом снова на **«Ход: Alex»**.

✅ **Если ты видел смену цветов, получал ошибки при неправильных ходах и бот отвечал на твои атаки — Этап 3 полностью рабочий!** Напиши «Готово», и мы внедряем производство (Этап 4).

---

## 🚀 Этап 4: Производство войск (Production) + Подсказки

Сейчас игра слишком быстрая. Добавим механику, которая есть в Antiyoy: **в конце каждого хода на каждой твоей клетке появляется +1 солдат**. Это сделает партию стратегической.

Также добавим всплывающую подсказку при наведении: сколько войск нужно, чтобы захватить эту клетку.

### 1. Обновляем `server.js`

Найди функцию `processMove` и **полностью замени** её на этот код (добавлен блок «ПРОИЗВОДСТВО»):

```javascript
function processMove(roomName, playerId, fromCoords, toCoords) {
    const game = activeGames[roomName];
    if (!game || game.status !== 'active') return { success: false, error: 'Игра не активна' };

    const currentPlayer = game.players[game.currentTurnIndex];
    
    // Проверка очереди
    if (currentPlayer.id !== playerId) {
        return { success: false, error: 'Не ваш ход!' };
    }

    const fromCell = game.board.find(c => c.x === fromCoords.x && c.y === fromCoords.y);
    const toCell = game.board.find(c => c.x === toCoords.x && c.y === toCoords.y);

    if (!fromCell || !toCell) return { success: false, error: 'Неверные координаты' };
    if (fromCell.owner !== playerId) return { success: false, error: 'Эта клетка не ваша!' };
    if (fromCell.troops <= 1) return { success: false, error: 'Нужно больше 1 войска' };

    // --- ЛОГИКА БОЯ ---
    if (toCell.owner === playerId) {
        // Перемещение внутри своих земель
        fromCell.troops--;
        toCell.troops++;
    } else {
        // АТАКА
        if (fromCell.troops > toCell.troops) {
            const losses = toCell.troops + 1; // Потери: все враги + 1 свой погибший
            fromCell.troops -= losses;
            
            toCell.owner = playerId;
            toCell.troops = Math.max(1, fromCell.troops);
        } else {
            return { success: false, error: 'Слишком слабая атака!' };
        }
    }

    // Переход хода
    game.currentTurnIndex = (game.currentTurnIndex + 1) % game.players.length;
    
    // --- ЭТАП ПРОИЗВОДСТВА (НОВЫЙ) ---
    // После хода игрока, ВСЕ его клетки получают +1 войска (лимит 20)
    game.board.forEach(cell => {
        if (cell.owner === playerId && cell.troops < 20) {
            cell.troops += 1;
        }
    });

    // --- ПРОВЕРКА ПОБЕДЫ ---
    const owners = [...new Set(game.board.map(c => c.owner).filter(o => o !== null))];
    
    if (owners.length === 1) {
        game.status = 'finished';
        const winnerObj = game.players.find(p => p.id === owners[0]);
        return { 
            success: true, 
            move: { from: fromCoords, to: toCoords }, 
            winner: winnerObj, 
            finished: true 
        };
    }
    
    // Формируем данные для отправки клиенту
    const nextPlayer = game.players[game.currentTurnIndex];
    const isGameOver = owners.length === 0; // На случай ничьей (все умерли)

    return { 
        success: true, 
        move: { from: fromCoords, to: toCoords },
        nextTurn: nextPlayer.username,
        board: game.board,
        isFinished: isGameOver
    };
}
```

### 2. Обновляем `index.html` (Добавляем подсказки)

Замени функцию `renderBoard` в твоём `index.html` на эту версию. Она добавляет всплывающую подсказку: *«Нужно X войск для захвата»*.

```javascript
        function renderBoard(board) {
            const container = document.getElementById('board-container');
            container.innerHTML = '';
            
            const grid = [];
            board.forEach(cell => {
                if (!grid[cell.y]) grid[cell.y] = [];
                grid[cell.y][cell.x] = cell;
            });

            grid.forEach(row => {
                row.forEach(cell => {
                    const div = document.createElement('div');
                    div.className = 'cell';
                    div.dataset.x = cell.x;
                    div.dataset.y = cell.y;
                    
                    // Цвета
                    if (cell.owner === null) div.classList.add('neutral');
                    else if (cell.owner === currentUser.id) div.classList.add('owner-1');
                    else div.classList.add('owner--1');

                    // Войска
                    const troopDiv = document.createElement('div');
                    troopDiv.className = 'troops';
                    troopDiv.innerText = cell.troops;
                    div.appendChild(troopDiv);

                    // --- ПОДСКАЗКА (НОВЫЙ БЛОК) ---
                    let tooltipText = '';
                    if (cell.owner !== currentUser.id && cell.owner !== null) {
                        // Если клетка вражеская, считаем, сколько нужно для атаки
                        const needed = cell.troops + 1;
                        tooltipText = `Нужно ${needed} войск`;
                    } else if (cell.owner === null) {
                        tooltipText = 'Нейтральная (захвати!)';
                    }
                    
                    if (tooltipText) {
                        div.title = tooltipText; // Всплывающая подсказка браузера
                    }
                    // --------------------------------

                    // Клик
                    div.onclick = () => selectCell(cell.x, cell.y);
                    
                    container.appendChild(div);
                });
                container.appendChild(document.createElement('br'));
            });
        }
```

*(Остальные части `index.html` менять не нужно, они остаются как в Этапе 3).*

---

## 🧪 Как протестировать Этап 4

1.  **Перезапусти сервер:** `node server.js` (чтобы подхватил новую логику производства).
2.  Открой браузер, войди как `alex`.
3.  Начни игру против бота.
4.  Сделай один ход (атакуй бота).
5.  **Наблюдай магию:**
    *   После твоего хода и хода бота, посмотри на свои красные клетки.
    *   Наведи мышку на любую свою клетку.
    *   **Результат:** Ты увидишь всплывающее окошко. Если клетка вражеская — там будет написано «Нужно X войск».
    *   Посмотри на цифры войск: они должны расти после каждого твоего хода (даже если ты не двигался).

### Что проверить обязательно:
1.  **Лимит производства:** Попробуй накопить много войск. Они не должны расти выше 20 (защита от переполнения).
2.  **Подсказка:** Наведи на клетку бота с 5 солдатами. Подсказка должна сказать «Нужно 6 войск». Попробуй атаковать 5 солдатами — получишь ошибку. Атакуй 6 — победа.

---

### 🚀 Что будет дальше? (Этап 5)
Когда подтвердишь, что Этап 4 работает (производство и подсказки), мы сделаем:
1.  **Анимацию захвата:** Клетки будут плавно менять цвет, а не резко.
2.  **Историю ходов:** Внизу появится список: «Alex захватил клетку (1,1)», «Bot укрепил (3,3)».
3.  **Экран победы:** Красивое всплывающее окно вместо простого `alert`.

**Жду твой отчёт:** Напиши **«Готово»**, если видишь рост войск и подсказки работают, или **«Ошибка»** + описание проблемы, если что-то не так. И мы идём дальше! 😎                                        Ура! Значит, производство работает, подсказки всплывают, бот не спит — отлично. 🎉

Теперь делаем **Этап 5: Анимация, история ходов и красивый экран победы**. Сейчас игра ощущается как таблица Excel: цифры меняются, но нет ощущения «живой» битвы. Добавим плавность, чтобы клетки переливались, а после победы выскакивало красивое окно, а не скучный `alert`.

---

## 🚀 Этап 5: Визуальные эффекты + UX

### Что мы добавим:
1.  **Анимация захвата:** Когда клетка меняет владельца, она будет мигать и плавно перекрашиваться (CSS-анимация).
2.  **Лента событий (Log Feed):** Вместо чёрного окна с текстом сделаем аккуратную ленту внизу: «Alex захватил (0,1)», «Bot укрепил (4,4)».
3.  **Экран победы:** Модальное окно с большим заголовком «ПОБЕДА!» и кнопкой «Новая игра». Никаких `alert()`.
4.  **Подсветка доступных ходов:** При клике на свою клетку — подсвечиваются только те соседи, куда можно пойти (чтобы не тыкать в пустоту).

---

### 1. Обновляем `index.html` (Полностью заменяем весь файл)

Здесь вся магия: CSS для анимации, JS для ленты событий и модального окна.

```html
<!-- index.html - ЭТАП 5: Анимации, лог и экран победы -->
<!DOCTYPE html>
<html>
<head>
    <title>Antiyoy MVP Stage 5</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; padding: 20px; background: #2c3e50; color: white; margin: 0; }
        .panel { background: #34495e; padding: 15px; border-radius: 8px; margin-bottom: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.3); }
        input, button { padding: 8px 12px; margin: 5px; border: none; border-radius: 4px; cursor: pointer; }
        button { background: #e74c3c; color: white; font-weight: bold; }
        button:hover { background: #c0392b; }
        button.secondary { background: #95a5a6; }
        
        /* --- СТИЛИ ДОСКИ --- */
        #board-container { display: grid; gap: 2px; width: fit-content; }
        .cell { 
            width: 40px; height: 40px; 
            border: 1px solid #555; 
            cursor: pointer; position: relative;
            transition: background-color 0.4s ease, transform 0.2s;
            display: flex; align-items: center; justify-content: center;
            font-weight: bold; font-size: 14px;
        }
        .cell:hover { transform: scale(1.05); z-index: 10; }
        
        /* Цвета */
        .neutral { background-color: #555; }
        .owner-1 { background-color: #e74c3c; } /* Игрок */
        .owner--1 { background-color: #2ecc71; } /* Бот */
        
        /* Анимация захвата */
        .capture-flash {
            animation: flash-red 0.5s;
        }
        @keyframes flash-red {
            0% { box-shadow: 0 0 10px red; }
            50% { box-shadow: 0 0 20px red; }
            100% { box-shadow: none; }
        }

        /* Подсветка доступных целей */
        .valid-target { border-color: yellow; box-shadow: 0 0 8px yellow; }

        /* Тропы внутри клетки */
        .troops { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); }

        /* --- ЛЕНТА СОБЫТИЙ --- */
        #event-log {
            background: #000; color: #f1c40f; font-family: monospace;
            padding: 10px; border-radius: 5px; height: 200px; overflow-y: auto;
            border: 1px solid #7f8c8d;
        }
        .log-entry { margin-bottom: 5px; padding-bottom: 5px; border-bottom: 1px solid #333; }
        .player-move { color: #3498db; }
        .bot-move { color: #f39c12; }
        .win-msg { color: green; font-weight: bold; font-size: 1.2em; }

        /* --- ЭКРАН ПОБЕДЫ --- */
        #win-modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8); z-index: 100;
            justify-content: center; align-items: center; flex-direction: column;
        }
        .modal-content {
            background: #2c3e50; padding: 30px; border-radius: 10px; text-align: center;
            border: 3px solid white;
            animation: pop-in 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        @keyframes pop-in { from { transform: scale(0.5); opacity: 0; } to { transform: scale(1); opacity: 1; } }
        h2 { margin: 0; color: #f1c40f; }
        p { color: #bdc3c7; }
    </style>
</head>
<body>
    <h1>Antiyoy: Stage 5 🎮</h1>

    <!-- ПАНЕЛЬ АВТОРИЗАЦИИ -->
    <div id="auth-panel" class="panel">
        <h3>Вход / Регистрация</h3>
        <input type="text" id="inp-username" placeholder="Имя пользователя">
        <input type="password" id="inp-password" placeholder="Пароль">
        <br>
        <button onclick="register()">Регистрация</button>
        <button class="secondary" onclick="login()">Вход</button>
        <p id="status-msg" style="color: yellow; margin-top: 10px;"></p>
    </div>

    <!-- ПАНЕЛЬ ИГРЫ -->
    <div id="game-panel" class="panel" style="display:none;">
        <h3 id="game-title">Ожидание...</h3>
        <div style="display:flex; gap:10px; margin-bottom:10px;">
            <span>Ход: <b id="turn-status" style="color:#3498db;">...</b></span>
            <button onclick="restartGame()" style="background:#2ecc71;">Новая игра</button>
        </div>
        
        <div id="board-container"></div>
        
        <div style="margin-top:20px;">
            <h4>📜 Лента событий:</h4>
            <div id="event-log"></div>
        </div>
    </div>

    <!-- ЭКРАН ПОБЕДЫ -->
    <div id="win-modal">
        <div class="modal-content">
            <h2 id="win-title">🎉 ПОБЕДА! 🎉</h2>
            <p id="win-desc">Ты разгромил армию бота!</p>
            <br>
            <button onclick="location.reload()" style="padding:15px 30px; font-size:1.2em;">Играть снова</button>
        </div>
    </div>

    <script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>
    <script>
        let socket;
        let currentUser = null;
        let selectedCell = null; // {x, y}
        let validTargets = []; // Массив {x,y} доступных целей

        function logEvent(text, type = 'info') {
            const log = document.getElementById('event-log');
            const div = document.createElement('div');
            div.className = 'log-entry';
            
            if (type === 'player') div.classList.add('player-move');
            if (type === 'bot') div.classList.add('bot-move');
            if (type === 'win') div.classList.add('win-msg');

            div.innerText = text;
            log.appendChild(div);
            log.scrollTop = log.scrollHeight;
        }

        // --- АВТОРИЗАЦИЯ ---
        async function register() {
            const name = document.getElementById('inp-username').value;
            const pass = document.getElementById('inp-password').value;
            try {
                const res = await fetch('/api/register', {
                    method: 'POST', headers: {'Content-Type':'application/json'},
                    body: JSON.stringify({username:name, password:pass})
                });
                const data = await res.json();
                if(res.ok) alert('Успешно! Теперь войди.');
                else alert(data.error);
            } catch(e) { console.error(e); }
        }

        async function login() {
            const name = document.getElementById('inp-username').value;
            const pass = document.getElementById('inp-password').value;
            try {
                const res = await fetch('/api/login', {
                    method: 'POST', headers: {'Content-Type':'application/json'},
                    body: JSON.stringify({username:name, password:pass})
                });
                const data = await res.json();
                if(res.ok) {
                    currentUser = data.user;
                    document.getElementById('status-msg').innerText = `Вошел: ${currentUser.username} (ID: ${currentUser.id})`;
                    document.getElementById('auth-panel').style.display = 'none';
                    document.getElementById('game-panel').style.display = 'block';
                    
                    socket = io('http://localhost:3000');
                    socket.on('connect', () => logEvent('✅ Соединение установлено', 'info'));
                    socket.on('game-state-sync', (data) => renderBoard(data.board));
                    socket.on('game-update', handleGameUpdate);
                } else {
                    alert(data.error);
                }
            } catch(e) { console.error(e); }
        }

        // --- УПРАВЛЕНИЕ ИГРОЙ ---
        function startVsBot() {
            const roomName = 'room-' + Math.random().toString(36).substr(2, 5);
            socket.emit('create-game-vs-bot', {
                roomName: roomName,
                userId: currentUser.id,
                username: currentUser.username
            });
            logEvent('🗺️ Создана комната: ' + roomName, 'info');
        }

        function restartGame() {
            location.reload();
        }

        // --- ЛОГИКА ВЫБОРА КЛЕТКИ ---
        function selectCell(x, y) {
            if (!selectedCell) {
                // 1. Выбираем источник
                selectedCell = { x, y };
                logEvent(`🎯 Выбрана база: (${x},${y})`, 'player');
                renderBoard(null); // Перерисовать для подсветки
            } else {
                // 2. Пытаемся сделать ход
                const from = selectedCell;
                const to = { x, y };

                // Проверка: является ли эта клетка валидной целью?
                if (!validTargets.some(t => t.x === to.x && t.y === to.y)) {
                    alert('Нельзя пойти сюда! Выбери доступную клетку.');
                    selectedCell = null;
                    renderBoard(null);
                    return;
                }

                socket.emit('make-move', { from, to });
                
                // Сброс
                selectedCell = null;
                validTargets = [];
                renderBoard(null);
            }
        }

        // --- ОТРИСОВКА ---
        function renderBoard(boardData) {
            const container = document.getElementById('board-container');
            container.innerHTML = '';
            
            // Если boardData нет (просто хотим подсветить выбор), берем из глобальной игры? 
            // Нет, лучше хранить состояние в памяти или запрашивать. Для MVP: если нет данных, рисуем пустой 5x5
            const board = boardData || activeGamesBoard || []; 
            
            // Создаем сетку 5x5 если пусто
            if (board.length === 0) {
                for(let y=0; y<5; y++) for(let x=0; x<5; x++) {
                    board.push({x, y, owner: null, troops: 0});
                }
            }

            // Группируем в строки
            const grid = [];
            board.forEach(cell => {
                if (!grid[cell.y]) grid[cell.y] = [];
                grid[cell.y][cell.x] = cell;
            });

            grid.forEach(row => {
                row.forEach(cell => {
                    const div = document.createElement('div');
                    div.className = 'cell';
                    div.dataset.x = cell.x;
                    div.dataset.y = cell.y;
                    
                    // Цвета
                    if (cell.owner === null) div.classList.add('neutral');
                    else if (cell.owner === currentUser.id) div.classList.add('owner-1');
                    else div.classList.add('owner--1');

                    // Подсветка выбора
                    if (selectedCell && selectedCell.x === cell.x && selectedCell.y === cell.y) {
                        div.style.borderColor = 'white';
                        div.style.boxShadow = '0 0 15px rgba(255,255,255,0.5)';
                    }

                    // Подсветка валидных целей
                    if (validTargets.some(t => t.x === cell.x && t.y === cell.y)) {
                        div.classList.add('valid-target');
                    }

                    // Войска
                    const troopDiv = document.createElement('div');
                    troopDiv.className = 'troops';
                    troopDiv.innerText = cell.troops > 0 ? cell.troops : '';
                    div.appendChild(troopDiv);

                    // Клик
                    div.onclick = () => selectCell(cell.x, cell.y);
                    container.appendChild(div);
                });
                container.appendChild(document.createElement('br'));
            });
        }

        // Глобальная переменная для хранения доски между обновлениями (для подсветки)
        let activeGamesBoard = []; 

        function handleGameUpdate(data) {
            activeGamesBoard = data.board; // Сохраняем состояние
            
            if (data.winner) {
                document.getElementById('win-title').innerText = data.winner.username === currentUser.username ? '🎉 ПОБЕДА!' : '💀 ПОРАЖЕНИЕ';
                document.getElementById('win-desc').innerText = data.winner.username + ' выиграл эту битву.';
                document.getElementById('win-modal').style.display = 'flex';
                logEvent('ИГРА ОКОНЧЕНА', 'win');
                return;
            }

            // Логирование
            if (data.nextTurn === currentUser.username) {
                logEvent(`⏳ Твой ход!`, 'player');
                document.getElementById('turn-status').innerText = 'Твой ход';
                document.getElementById('turn-status').style.color = '#3498db';
            } else {
                logEvent(`🤖 Ход бота...`, 'bot');
                document.getElementById('turn-status').innerText = 'Ход бота';
                document.getElementById('turn-status').style.color = '#f39c12';
            }

            // Вычисляем валидные цели для игрока, если сейчас его ход
            validTargets = [];
            if (data.nextTurn === currentUser.username) {
                data.board.forEach(cell => {
                    if (cell.owner === currentUser.id && cell.troops > 1) {
                        // Ищем соседей
                        const neighbors = data.board.filter(c => 
                            (c.x === cell.x && Math.abs(c.y - cell.y) === 1) ||
                            (c.y === cell.y && Math.abs(c.x - cell.x) === 1)
                        );
                        neighbors.forEach(n => {
                            // Можно атаковать врага ИЛИ укреплять свою (если есть лишние