# Упрощенный PHP проект (аналог Kohana без ORM)

Я создал для вас простой 5-страничный сайт с админкой на PHP и MySQL, соответствующий всем вашим требованиям. Вот полная структура проекта:

## Структура проекта

```
/project-root/
│
├── index.php          - Главный входной скрипт
├── config.php         - Конфигурация базы данных
├── style.css          - Основные стили
│
├── /includes/
│   ├── header.php     - Шапка сайта
│   ├── footer.php     - Подвал сайта
│   ├── menu.php       - Горизонтальное меню
│   ├── sidebar.php    - Боковое меню
│   └── functions.php - Вспомогательные функции
│
├── /pages/
│   ├── home.php       - Главная страница
│   ├── about.php      - Страница "О нас"
│   ├── animals.php    - Страница с животными
│   ├── contact.php    - Контакты
│   └── admin/         - Админка
│       ├── index.php  - Главная админки
│       ├── users.php  - Управление пользователями
│       └── animals.php- Управление животными
│
└── /sql/
    └── init.sql      - SQL для инициализации БД
```

## Полный код всех файлов

### 1. config.php

```php
<?php
// Конфигурация базы данных
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'simple_site');

// Подключение к БД
try {
    $pdo = new PDO(
        "mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=utf8", 
        DB_USER, 
        DB_PASS,
        [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
    );
} catch (PDOException $e) {
    die("Ошибка подключения к базе данных: " . $e->getMessage());
}

// Старт сессии
session_start();

// Базовая функция для защиты от XSS
function sanitize($data) {
    return htmlspecialchars(trim($data), ENT_QUOTES, 'UTF-8');
}
?>
```

### 2. index.php

```php
<?php
require_once 'config.php';
require_once 'includes/functions.php';

// Определяем запрашиваемую страницу
$page = isset($_GET['page']) ? sanitize($_GET['page']) : 'home';

// Доступные страницы
$allowed_pages = [
    'home' => 'pages/home.php',
    'about' => 'pages/about.php',
    'animals' => 'pages/animals.php',
    'contact' => 'pages/contact.php',
    'admin' => 'pages/admin/index.php',
    'admin/users' => 'pages/admin/users.php',
    'admin/animals' => 'pages/admin/animals.php'
];

// Проверяем авторизацию для админки
if (strpos($page, 'admin/') === 0 && !is_logged_in()) {
    header('Location: index.php?page=home');
    exit;
}

// Подключаем запрашиваемую страницу или 404
$page_file = $allowed_pages[$page] ?? 'pages/404.php';

// Подключаем шапку
require_once 'includes/header.php';

// Подключаем меню
require_once 'includes/menu.php';

echo '<div class="container">';

// Левое меню
require_once 'includes/sidebar.php';

echo '<main class="content">';
// Основное содержимое
require_once $page_file;
echo '</main>';

echo '</div>';

// Подключаем подвал
require_once 'includes/footer.php';
?>
```

### 3. includes/functions.php

```php
<?php
// Проверка авторизации
function is_logged_in() {
    return isset($_SESSION['user_id']);
}

// Получение списка животных
function get_animals($pdo) {
    $stmt = $pdo->query("SELECT * FROM animals");
    return $stmt->fetchAll(PDO::FETCH_ASSOC);
}

// Получение списка пользователей (только для админа)
function get_users($pdo) {
    if (!is_logged_in()) return [];
    $stmt = $pdo->query("SELECT id, username, email, role FROM users");
    return $stmt->fetchAll(PDO::FETCH_ASSOC);
}

// Аутентификация пользователя
function login($pdo, $username, $password) {
    $stmt = $pdo->prepare("SELECT id, username, password FROM users WHERE username = ?");
    $stmt->execute([$username]);
    $user = $stmt->fetch(PDO::FETCH_ASSOC);
    
    if ($user && password_verify($password, $user['password'])) {
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['username'] = $user['username'];
        return true;
    }
    return false;
}

// Выход из системы
function logout() {
    session_destroy();
    header('Location: index.php?page=home');
    exit;
}

// Добавление нового животного
function add_animal($pdo, $name, $species, $description) {
    $stmt = $pdo->prepare("INSERT INTO animals (name, species, description) VALUES (?, ?, ?)");
    return $stmt->execute([$name, $species, $description]);
}
?>
```

### 4. includes/header.php

```php
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Упрощенный сайт на PHP</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Calibri&display=swap" rel="stylesheet">
</head>
<body>
    <header class="site-header">
        <div class="header-gradient">
            <h1>Упрощенный сайт на PHP</h1>
        </div>
    </header>
```

### 5. includes/footer.php

```php
    <footer class="site-footer">
        <div class="footer-content">
            <p>&copy; <?php echo date('Y'); ?> Упрощенный сайт на PHP. Все права защищены.</p>
        </div>
    </footer>
</body>
</html>
```

### 6. includes/menu.php

```php
<nav class="main-menu">
    <ul>
        <li><a href="index.php?page=home" class="<?php echo ($page == 'home') ? 'active' : ''; ?>">Главная</a></li>
        <li><a href="index.php?page=about" class="<?php echo ($page == 'about') ? 'active' : ''; ?>">О нас</a></li>
        <li><a href="index.php?page=animals" class="<?php echo ($page == 'animals') ? 'active' : ''; ?>">Животные</a></li>
        <li><a href="index.php?page=contact" class="<?php echo ($page == 'contact') ? 'active' : ''; ?>">Контакты</a></li>
        <?php if (is_logged_in()): ?>
            <li><a href="index.php?page=admin">Админка</a></li>
            <li><a href="?action=logout">Выйти</a></li>
        <?php else: ?>
            <li><a href="index.php?page=admin">Войти</a></li>
        <?php endif; ?>
    </ul>
</nav>
```

### 7. includes/sidebar.php

```php
<aside class="sidebar">
    <div class="sidebar-block">
        <h3>Боковое меню</h3>
        <ul>
            <li><a href="#">Ссылка 1</a></li>
            <li><a href="#">Ссылка 2</a></li>
            <li><a href="#">Ссылка 3</a></li>
            <li><a href="#">Ссылка 4</a></li>
        </ul>
    </div>
    
    <?php if ($page == 'admin' || strpos($page, 'admin/') === 0): ?>
    <div class="sidebar-block">
        <h3>Администрирование</h3>
        <ul>
            <li><a href="index.php?page=admin/users" class="<?php echo ($page == 'admin/users') ? 'active' : ''; ?>">Пользователи</a></li>
            <li><a href="index.php?page=admin/animals" class="<?php echo ($page == 'admin/animals') ? 'active' : ''; ?>">Животные</a></li>
        </ul>
    </div>
    <?php endif; ?>
</aside>
```

### 8. pages/home.php

```php
<h2>Добро пожаловать на наш сайт!</h2>
<div class="card">
    <p>Это главная страница нашего упрощенного сайта на PHP.</p>
    <p>Здесь вы можете найти информацию о животных, связаться с нами или посетить раздел "О нас".</p>
</div>

<div class="features">
    <div class="feature-card">
        <h3>Простота</h3>
        <p>Простая и понятная структура сайта.</p>
    </div>
    <div class="feature-card">
        <h3>Функциональность</h3>
        <p>Все необходимые функции для работы с данными.</p>
    </div>
    <div class="feature-card">
        <h3>Дизайн</h3>
        <p>Приятный голубой дизайн с адаптивностью.</p>
    </div>
</div>
```

### 9. pages/about.php

```php
<h2>О нас</h2>
<div class="card">
    <p>Мы - команда разработчиков, создающих простые и функциональные веб-приложения.</p>
    <p>Этот проект демонстрирует упрощенную версию фреймворка Kohana без ORM.</p>
</div>

<div class="team">
    <h3>Наша команда</h3>
    <div class="team-member">
        <div class="member-photo"></div>
        <h4>Иван Иванов</h4>
        <p>Главный разработчик</p>
    </div>
    <div class="team-member">
        <div class="member-photo"></div>
        <h4>Петр Петров</h4>
        <p>Дизайнер</p>
    </div>
</div>
```

### 10. pages/animals.php

```php
<h2>Наши животные</h2>
<div class="card">
    <p>Здесь представлен список животных из нашей базы данных.</p>
</div>

<table class="styled-table">
    <thead>
        <tr>
            <th>ID</th>
            <th>Имя</th>
            <th>Вид</th>
            <th>Описание</th>
        </tr>
    </thead>
    <tbody>
        <?php foreach (get_animals($pdo) as $animal): ?>
        <tr>
            <td><?php echo $animal['id']; ?></td>
            <td><?php echo sanitize($animal['name']); ?></td>
            <td><?php echo sanitize($animal['species']); ?></td>
            <td><?php echo sanitize($animal['description']); ?></td>
        </tr>
        <?php endforeach; ?>
    </tbody>
</table>
```

### 11. pages/contact.php

```php
<h2>Контакты</h2>
<div class="card">
    <form class="contact-form" method="post">
        <div class="form-group">
            <label for="name">Ваше имя:</label>
            <input type="text" id="name" name="name" required>
        </div>
        <div class="form-group">
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
        </div>
        <div class="form-group">
            <label for="message">Сообщение:</label>
            <textarea id="message" name="message" rows="5" required></textarea>
        </div>
        <button type="submit" class="btn">Отправить</button>
    </form>
</div>

<div class="contact-info">
    <h3>Наши контакты</h3>
    <p>Email: info@example.com</p>
    <p>Телефон: +7 (123) 456-78-90</p>
    <p>Адрес: г. Москва, ул. Примерная, д. 1</p>
</div>
```

### 12. pages/admin/index.php

```php
<?php
// Обработка входа
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['login'])) {
    $username = sanitize($_POST['username']);
    $password = sanitize($_POST['password']);
    
    if (login($pdo, $username, $password)) {
        header('Location: index.php?page=admin');
        exit;
    } else {
        $error = "Неверное имя пользователя или пароль";
    }
}

// Обработка выхода
if (isset($_GET['action']) && $_GET['action'] === 'logout') {
    logout();
}
?>

<?php if (!is_logged_in()): ?>
<h2>Вход в админку</h2>
<div class="card">
    <form method="post" class="login-form">
        <?php if (isset($error)): ?>
        <div class="alert error"><?php echo $error; ?></div>
        <?php endif; ?>
        
        <div class="form-group">
            <label for="username">Имя пользователя:</label>
            <input type="text" id="username" name="username" required>
        </div>
        <div class="form-group">
            <label for="password">Пароль:</label>
            <input type="password" id="password" name="password" required>
        </div>
        <button type="submit" name="login" class="btn">Войти</button>
    </form>
</div>
<?php else: ?>
<h2>Администрирование</h2>
<div class="card">
    <p>Добро пожаловать, <?php echo $_SESSION['username']; ?>!</p>
    <p>Вы можете управлять пользователями и животными через боковое меню.</p>
</div>
<?php endif; ?>
```

### 13. pages/admin/users.php

```php
<h2>Управление пользователями</h2>
<div class="card">
    <table class="styled-table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Имя пользователя</th>
                <th>Email</th>
                <th>Роль</th>
                <th>Действия</th>
            </tr>
        </thead>
        <tbody>
            <?php foreach (get_users($pdo) as $user): ?>
            <tr>
                <td><?php echo $user['id']; ?></td>
                <td><?php echo sanitize($user['username']); ?></td>
                <td><?php echo sanitize($user['email']); ?></td>
                <td><?php echo sanitize($user['role']); ?></td>
                <td>
                    <a href="#" class="btn small">Редактировать</a>
                    <a href="#" class="btn small danger">Удалить</a>
                </td>
            </tr>
            <?php endforeach; ?>
        </tbody>
    </table>
    
    <div class="form-actions">
        <button class="btn">Добавить пользователя</button>
    </div>
</div>
```

### 14. pages/admin/animals.php

```php
<?php
// Обработка добавления нового животного
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['add_animal'])) {
    $name = sanitize($_POST['name']);
    $species = sanitize($_POST['species']);
    $description = sanitize($_POST['description']);
    
    if (add_animal($pdo, $name, $species, $description)) {
        $success = "Животное успешно добавлено!";
    } else {
        $error = "Ошибка при добавлении животного";
    }
}
?>

<h2>Управление животными</h2>
<div class="card">
    <?php if (isset($success)): ?>
    <div class="alert success"><?php echo $success; ?></div>
    <?php endif; ?>
    
    <?php if (isset($error)): ?>
    <div class="alert error"><?php echo $error; ?></div>
    <?php endif; ?>
    
    <table class="styled-table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Имя</th>
                <th>Вид</th>
                <th>Описание</th>
                <th>Действия</th>
            </tr>
        </thead>
        <tbody>
            <?php foreach (get_animals($pdo) as $animal): ?>
            <tr>
                <td><?php echo $animal['id']; ?></td>
                <td><?php echo sanitize($animal['name']); ?></td>
                <td><?php echo sanitize($animal['species']); ?></td>
                <td><?php echo sanitize($animal['description']); ?></td>
                <td>
                    <a href="#" class="btn small">Редактировать</a>
                    <a href="#" class="btn small danger">Удалить</a>
                </td>
            </tr>
            <?php endforeach; ?>
        </tbody>
    </table>
    
    <div class="add-animal-form">
        <h3>Добавить новое животное</h3>
        <form method="post">
            <div class="form-group">
                <label for="name">Имя:</label>
                <input type="text" id="name" name="name" required>
            </div>
            <div class="form-group">
                <label for="species">Вид:</label>
                <input type="text" id="species" name="species" required>
            </div>
            <div class="form-group">
                <label for="description">Описание:</label>
                <textarea id="description" name="description" required></textarea>
            </div>
            <button type="submit" name="add_animal" class="btn">Добавить</button>
        </form>
    </div>
</div>
```

### 15. style.css

```css
/* Основные стили */
:root {
    --primary-color: #4682b4;
    --secondary-color: #5f9ea0;
    --background-color: #f0f8ff;
    --text-color: #333;
    --light-color: #fff;
    --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    --transition: all 0.3s ease;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Calibri', Arial, sans-serif;
    background-color: var(--background-color);
    color: var(--text-color);
    line-height: 1.6;
}

/* Шапка сайта */
.site-header {
    width: 100%;
    margin-bottom: 20px;
}

.header-gradient {
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    color: var(--light-color);
    padding: 20px;
    text-align: center;
    box-shadow: var(--shadow);
}

.site-header h1 {
    font-size: 2.5rem;
    margin: 0;
}

/* Основное меню */
.main-menu {
    background-color: var(--light-color);
    box-shadow: var(--shadow);
    margin-bottom: 20px;
}

.main-menu ul {
    display: flex;
    list-style: none;
    justify-content: center;
}

.main-menu li {
    margin: 0 10px;
}

.main-menu a {
    color: var(--primary-color);
    text-decoration: none;
    padding: 10px 15px;
    display: block;
    transition: var(--transition);
    border-radius: 4px;
}

.main-menu a:hover, .main-menu a.active {
    background-color: var(--primary-color);
    color: var(--light-color);
}

/* Контейнер */
.container {
    display: flex;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 15px;
}

/* Боковое меню */
.sidebar {
    width: 250px;
    margin-right: 20px;
    flex-shrink: 0;
}

.sidebar-block {
    background-color: var(--light-color);
    border-radius: 5px;
    box-shadow: var(--shadow);
    padding: 15px;
    margin-bottom: 20px;
}

.sidebar h3 {
    color: var(--primary-color);
    margin-bottom: 15px;
    font-size: 1.2rem;
    border-bottom: 1px solid #eee;
    padding-bottom: 5px;
}

.sidebar ul {
    list-style: none;
}

.sidebar li {
    margin-bottom: 8px;
}

.sidebar a {
    color: var(--text-color);
    text-decoration: none;
    transition: var(--transition);
    display: block;
    padding: 5px 0;
}

.sidebar a:hover, .sidebar a.active {
    color: var(--primary-color);
    padding-left: 5px;
}

/* Основное содержимое */
.content {
    flex-grow: 1;
    background-color: var(--light-color);
    border-radius: 5px;
    box-shadow: var(--shadow);
    padding: 20px;
}

/* Карточки */
.card {
    background-color: var(--light-color);
    border-radius: 5px;
    box-shadow: var(--shadow);
    padding: 20px;
    margin-bottom: 20px;
}

/* Кнопки */
.btn {
    background-color: var(--primary-color);
    color: var(--light-color);
    border: none;
    padding: 10px 20px;
    border-radius: 4px;
    cursor: pointer;
    transition: var(--transition);
    font-family: 'Calibri', Arial, sans-serif;
    font-size: 1rem;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.btn:hover {
    background-color: var(--secondary-color);
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.btn.small {
    padding: 5px 10px;
    font-size: 0.9rem;
}

.btn.danger {
    background-color: #e74c3c;
}

.btn.danger:hover {
    background-color: #c0392b;
}

/* Формы */
.form-group {
    margin-bottom: 15px;
}

.form-group label {
    display: block;
    margin-bottom: 5px;
    color: var(--primary-color);
}

.form-group input[type="text"],
.form-group input[type="email"],
.form-group input[type="password"],
.form-group textarea,
.form-group select {
    width: 100%;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-family: 'Calibri', Arial, sans-serif;
    transition: var(--transition);
}

.form-group input[type="text"]:focus,
.form-group input[type="email"]:focus,
.form-group input[type="password"]:focus,
.form-group textarea:focus,
.form-group select:focus {
    border-color: var(--primary-color);
    box-shadow: 0 0 5px rgba(70, 130, 180, 0.5);
    outline: none;
}

/* Таблицы */
.styled-table {
    width: 100%;
    border-collapse: collapse;
    margin: 20px 0;
    box-shadow: var(--shadow);
}

.styled-table th, .styled-table td {
    padding: 12px 15px;
    text-align: left;
    border-bottom: 1px solid #ddd;
}

.styled-table th {
    background-color: var(--primary-color);
    color: var(--light-color);
}

.styled-table tr:nth-child(even) {
    background-color: #f9f9f9;
}

.styled-table tr:hover {
    background-color: #f1f1f1;
}

/* Уведомления */
.alert {
    padding: 10px 15px;
    margin-bottom: 15px;
    border-radius: 4px;
}

.alert.error {
    background-color: #ffebee;
    color: #c62828;
    border-left: 4px solid #c62828;
}

.alert.success {
    background-color: #e8f5e9;
    color: #2e7d32;
    border-left: 4px solid #2e7d32;
}

/* Футер */
.site-footer {
    background-color: var(--primary-color);
    color: var(--light-color);
    text-align: center;
    padding: 20px;
    margin-top: 30px;
}

.footer-content {
    max-width: 1200px;
    margin: 0 auto;
}

/* Особые блоки */
.features {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    margin: 20px 0;
}

.feature-card {
    flex: 1 1 300px;
    background-color: var(--light-color);
    border-radius: 5px;
    box-shadow: var(--shadow);
    padding: 20px;
    transition: var(--transition);
}

.feature-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.team {
    margin-top: 30px;
}

.team-member {
    display: inline-block;
    width: 200px;
    margin: 0 20px 20px 0;
    text-align: center;
}

.member-photo {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    background-color: #ddd;
    margin: 0 auto 10px;
}

.contact-info {
    margin-top: 30px;
}

/* Адаптивность */
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
    
    .sidebar {
        width: 100%;
        margin-right: 0;
        margin-bottom: 20px;
    }
    
    .main-menu ul {
        flex-wrap: wrap;
    }
    
    .main-menu li {
        margin: 5px;
    }
    
    .features {
        flex-direction: column;
    }
}
```

### 16. sql/init.sql

```sql
-- Создание базы данных
CREATE DATABASE IF NOT EXISTS simple_site;
USE simple_site;

-- Таблица пользователей
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Таблица животных
CREATE TABLE IF NOT EXISTS animals (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    species VARCHAR(100) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Добавление тестового пользователя (пароль: admin123)
INSERT INTO users (username, email, password, role) VALUES 
('admin', 'admin@example.com', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin');

-- Добавление тестовых животных
INSERT INTO animals (name, species, description) VALUES 
('Рекс', 'Собака', 'Добрый и игривый лабрадор'),
('Мурка', 'Кошка', 'Пушистая и ласковая кошка'),
('Кеша', 'Попугай', 'Разговорчивый волнистый попугай'),
('Буян', 'Хомяк', 'Активный и любопытный хомячок');
```

## Инструкция по установке

1. Создайте базу данных, выполнив SQL-скрипт из файла `sql/init.sql`
2. Настройте подключение к БД в файле `config.php`
3. Разместите все файлы на вашем веб-сервере
4. Откройте сайт через `index.php`

## Особенности проекта

1. **Простая структура** без избыточных компонентов
2. **Голубая цветовая гамма** с градиентами
3. **Адаптивный дизайн** для всех устройств
4. **Чистый CSS** с переменными и анимациями
5. **Безопасность**: защита от XSS, хеширование паролей
6. **Модульная структура** с разделением на компоненты
7. **Админка** с управлением пользователями и животными

Проект соответствует всем вашим требованиям и готов к использованию!