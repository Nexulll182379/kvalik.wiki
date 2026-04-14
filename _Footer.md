### Main1(Главное окно)
import sys
import pymysql
from datetime import datetime
from PyQt6 import uic
from PyQt6.QtWidgets import *
from PyQt6.QtGui import *
from PyQt6.QtCore import *

DB = {"host": "localhost","user": "root","password": "","database": "shop_app"}


class App(QMainWindow):
    def __init__(self):
        super().__init__()
        uic.loadUi("une1.ui", self)

        self.user = None
        self._count = 0

        self.model = QStandardItemModel(0, 7)
        self.model.setHorizontalHeaderLabels(["ID", "Фото", "Название", "Категория", "Цена", "Скидка", "Дата"])
        self.tableView.setModel(self.model)
        self.tableView.doubleClicked.connect(self.add_to_cart)
        self.tableView.clicked.connect(self.show_image)
        self.pushButton.clicked.connect(self.open_cart)
        self.pushButton_5.clicked.connect(self.save_product)
        self.pushButton_6.clicked.connect(lambda: self.save_product(self.get_id()))
        self.pushButton_7.clicked.connect(lambda: self.db("DELETE FROM products WHERE id=%s", (self.get_id(),), reload=True))
        self.pushButton_9.clicked.connect(self.reset_filters)
        self.lineEdit_2.textChanged.connect(self.search)
        self.comboBox.currentTextChanged.connect(self.search)
        for rb in [self.radioButton, self.radioButton_2, self.radioButton_3]:
            rb.toggled.connect(self.search)
        self.load_all()

    def db(self, q, p=(), one=False, reload=False):
        conn = pymysql.connect(**DB)
        cur = conn.cursor()
        cur.execute(q, p)
        res = (cur.fetchone() if one else cur.fetchall() if q.strip().upper().startswith("SELECT") else None)
        if not q.strip().upper().startswith("SELECT"):
            conn.commit()
        cur.close()
        conn.close()
        if reload: self.load_all()
        return res

    def load_all(self):
        self.load_products()
        self.comboBox.clear()
        self.comboBox.addItem("Все")
        for c in self.db("SELECT name FROM categories"):
            self.comboBox.addItem(c[0])
        self.update_user()

    def load_products(self, where="", p=()):
        self.model.setRowCount(0)
        query = """
        SELECT p.id,p.image,p.name,c.name,p.price,p.discount,p.date
        FROM products p
        JOIN categories c ON p.category_id=c.id
        """ + where + " ORDER BY p.id"
        for r in self.db(query, p):
            row = [QStandardItem(str(r[0]))]
            img_item = QStandardItem()
            if r[1]:
                pix = QPixmap(r[1]).scaled(60,60, Qt.AspectRatioMode.KeepAspectRatio)
                img_item.setData(pix, Qt.ItemDataRole.DecorationRole)
            row.append(img_item)
            row += [QStandardItem(str(r[2])),QStandardItem(str(r[3])),QStandardItem(f"{r[4]:,.2f}"),QStandardItem(str(r[5])),QStandardItem(str(r[6])),]
            self.model.appendRow(row)

    def get_id(self):
        i = self.tableView.currentIndex()
        return int(self.model.item(i.row(), 0).text()) if i.isValid() else None

    def cat_id(self, name):
        res = self.db("SELECT id FROM categories WHERE name=%s", (name,), one=True)
        if res:return res[0]
        self.db("INSERT INTO categories(name) VALUES(%s)", (name,))
        return self.db("SELECT id FROM categories WHERE name=%s", (name,), one=True)[0]

    def search(self):
        where, p = "", []
        if self.lineEdit_2.text():where += "LOWER(p.name) LIKE %s";p.append("%" + self.lineEdit_2.text() + "%")
        if self.comboBox.currentText() != "Все":where += (" AND " if where else "") + "LOWER(c.name)=%s";p.append(self.comboBox.currentText())
        for rb, val in zip([self.radioButton, self.radioButton_2, self.radioButton_3],[0, 10, 35],):
            if rb.isChecked():where += (" AND " if where else "") + f"p.discount={val}"
        if where:where = "WHERE " + where
        self.load_products(where, tuple(p))

    def reset_filters(self):
        self.lineEdit_2.clear()
        self.comboBox.setCurrentIndex(0)
        for rb in [self.radioButton, self.radioButton_2, self.radioButton_3]:rb.setChecked(False)
        self.load_products()

    def set_user(self, u):self.user = u;self.update_user()

    def update_user(self):
        if self.user:
            self.lineEdit.setText(self.user[1])
            res = self.db("select sum(quantity) from cart where user_id=%s",(self.user[0],),one=True)
            count = res[0] if res[0] else 0
        else:self.lineEdit.setText("Гость");count= 0
        self.lineEdit_3.setText(str(count))

    def save_product(self, pid=None):
        dlg = QDialog(self)
        f = QFormLayout(dlg)
        name = QLineEdit()
        cat = QLineEdit()
        price = QDoubleSpinBox();
        price.setMaximum(1e6)
        disc = QSpinBox();
        disc.setMaximum(99)
        date = QLineEdit(datetime.now().strftime("%Y-%m-%d"))
        img = QLineEdit()
        btn_img = QPushButton("Выбрать фото")
        btn_img.clicked.connect(
            lambda: img.setText(QFileDialog.getOpenFileName(self, "", "", "*.png *.jpg")[0]))
        if pid:
            p = self.db("SELECT * FROM products WHERE id=%s", (pid,), one=True)
            name.setText(p[1])
            cat.setText(self.db("SELECT name FROM categories WHERE id=%s", (p[2],), one=True)[0])
            price.setValue(p[3])
            disc.setValue(p[4])
            date.setText(str(p[5]))
            img.setText(p[6])
        fields = [("Название", name),("Категория", cat),("Цена", price),("Скидка", disc),("Дата", date),("Фото", img),]
        for label, widget in fields:
            f.addRow(label, widget)
        f.addRow(btn_img)
        btns = QDialogButtonBox( QDialogButtonBox.StandardButton.Ok | QDialogButtonBox.StandardButton.Cancel)
        f.addWidget(btns)
        btns.accepted.connect(dlg.accept)
        btns.rejected.connect(dlg.reject)

        if dlg.exec():
            data = (name.text(),self.cat_id(cat.text()),price.value(),disc.value(),date.text(),img.text())
            query = (
                "UPDATE products SET name=%s,category_id=%s,price=%s,discount=%s,date=%s,image=%s WHERE id=%s"
                if pid else
                "INSERT INTO products(name,category_id,price,discount,date,image) VALUES(%s,%s,%s,%s,%s,%s)")
            self.db(query, data + (pid,) if pid else data, reload=True)
        self.load_all()

    def add_to_cart(self):
        if not self.user or not self.user[0]:
            return
        pid = self.get_id()
        row = self.db("SELECT id,quantity FROM cart WHERE user_id=%s AND product_id=%s", (self.user[0], pid), one=True)
        if row:self.db("UPDATE cart SET quantity=%s WHERE id=%s", (row[1] + 1, row[0]))
        else:self.db("INSERT INTO cart(user_id,product_id) VALUES(%s,%s)", (self.user[0], pid))
        self.update_user()

    def open_cart(self):
        if not self.user or not self.user[0]:return
        dlg = QDialog(self);l = QVBoxLayout(dlg)
        t = QTableWidget(0, 4);t.setHorizontalHeaderLabels(["Товар", "Цена", "Кол-во", "Сумма"])
        data = self.db("SELECT p.name,p.price,c.quantity,p.price*c.quantity*(1-p.discount/100) FROM cart c JOIN products p ON c.product_id=p.id WHERE c.user_id=%s",(self.user[0],))
        t.setRowCount(len(data));total = 0
        for i, r in enumerate(data):
            for j, v in enumerate(r): t.setItem(i, j, QTableWidgetItem(str(v)))
            total += r[3]
        l.addWidget(t);l.addWidget(QLabel(f"Итого: {total:,.2f} ₽"))
        btn = QPushButton("Купить");btn.clicked.connect(lambda: (self.db("DELETE FROM cart WHERE user_id=%s", (self.user[0],)), dlg.accept(), self.update_user()))
        l.addWidget(btn);dlg.exec()

    def show_image(self, index):
        if index.column() != 1:
            return
        pid = self.get_id()
        img = self.db("SELECT image FROM products WHERE id=%s", (pid,), one=True)[0]
        if not img:return
        dlg = QDialog(self)
        l = QVBoxLayout(dlg)
        label = QLabel()
        label.setPixmap(QPixmap(img).scaled(500, 500, Qt.AspectRatioMode.KeepAspectRatio))
        l.addWidget(label);dlg.exec()

if __name__ == "__main__":
    app = QApplication(sys.argv)
    w = App()
    w.show()
    sys.exit(app.exec())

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