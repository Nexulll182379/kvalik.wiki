## import pymysql
## import sys
## from PyQt6 import uic
## from PyQt6.QtWidgets import *

## DB = {"host":"localhost","user":"root","password":"","database":"shop_app"}

## class Login(QMainWindow):
##     def __init__(self):
##         super().__init__()
##         uic.loadUi("login.ui", self)
##         self.user = None
##         self.pushButton.clicked.connect(self.login)
##         self.pushButton_2.clicked.connect(self.guest)

##     def db(self,q,p=(),one=False):
##         conn = pymysql.connect(**DB)
##         cur = conn.cursor()
##         cur.execute(q,p)
##         res = cur.fetchone() if one else cur.fetchall()
##         conn.close()
##         return res

##     def login(self):
##         u = self.lineEdit.text()
##         p = self.lineEdit_2.text()
##         res = self.db("SELECT id,username FROM users WHERE username=%s AND password=%s",(u,p), one=True)
##         if res:self.user = res; self.open_main()
##         else:QMessageBox.warning(self,"Ошибка","Неверный логин или пароль")

##     def guest(self):
##         self.user = (None,"Гость")
##         self.open_main()

##     def open_main(self):
##         from main1 import App
##         self.main = App()
##         self.main.set_user(self.user)
##         self.main.show()
##         self.close()

## if __name__=="__main__":
##     app = QApplication(sys.argv)
##     w = Login()
##     w.show()
##     sys.exit(app.exec())