
### Login(Окно авторизации)
import pymysql
import sys
from PyQt6 import uic
from PyQt6.QtWidgets import *

DB = {"host":"localhost","user":"root","password":"","database":"shop_app"}

class Login(QMainWindow):
    def __init__(self):
        super().__init__()
        uic.loadUi("login.ui", self)
        self.user = None
        self.pushButton.clicked.connect(self.login)
        self.pushButton_2.clicked.connect(self.guest)

    def db(self,q,p=(),one=False):
        conn = pymysql.connect(**DB)
        cur = conn.cursor()
        cur.execute(q,p)
        res = cur.fetchone() if one else cur.fetchall()
        conn.close()
        return res

    def login(self):
        u = self.lineEdit.text()
        p = self.lineEdit_2.text()
        res = self.db("SELECT id,username FROM users WHERE username=%s AND password=%s",(u,p), one=True)
        if res:self.user = res; self.open_main()
        else:QMessageBox.warning(self,"Ошибка","Неверный логин или пароль")

    def guest(self):
        self.user = (None,"Гость")
        self.open_main()

    def open_main(self):
        from main1 import App
        self.main = App()
        self.main.set_user(self.user)
        self.main.show()
        self.close()

if __name__=="__main__":
    app = QApplication(sys.argv)
    w = Login()
    w.show()
    sys.exit(app.exec())

### shop_app(База данных)
CREATE DATABASE shop_app;
USE shop_app;

-- drop DATABASE shop_app;
CREATE DATABASE IF NOT EXISTS shop_app;
USE shop_app;

-- 👤 Пользователи
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(50) NOT NULL
);

-- 📂 Категории
CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL
);

-- 🛍️ Товары
CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category_id INT,
    price DECIMAL(10,2),
    discount INT DEFAULT 0,
    date DATE,
    image VARCHAR(255),
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

-- 🛒 Корзина
CREATE TABLE cart (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    product_id INT,
    quantity INT DEFAULT 1,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

-- Пользователь
INSERT INTO users (username, password) VALUES
('admin', '123'),
('user', '123');

-- Категории
INSERT INTO categories (name) VALUES
('Телефоны'),
('Ноутбуки'),
('Аксессуары');

-- Товары
INSERT INTO products (name, category_id, price, discount, date, image) VALUES
('iPhone 13', 1, 80000, 10, '2024-01-01', ''),
('Samsung Galaxy S21', 1, 60000, 0, '2024-02-01', ''),
('MacBook Air', 2, 120000, 15, '2024-03-01', ''),
('Наушники', 3, 5000, 5, '2024-04-01', '');