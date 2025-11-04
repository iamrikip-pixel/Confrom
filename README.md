from flask import Flask, render_template, request, redirect, url_for, flash, session
import sqlite3, os, datetime

app = Flask(__name__)
app.secret_key = "rikip_secret_key"

DB_NAME = "local_service.db"

# ---------- Database setup ----------
def init_db():
    if not os.path.exists(DB_NAME):
        conn = sqlite3.connect(DB_NAME)
        c = conn.cursor()
        c.execute('''CREATE TABLE providers (
                        id INTEGER PRIMARY KEY AUTOINCREMENT,
                        name TEXT, service TEXT, location TEXT,
                        phone TEXT, price INTEGER, rating REAL,
                        description TEXT, image_url TEXT)''')

        c.execute('''CREATE TABLE bookings (
                        id INTEGER PRIMARY KEY AUTOINCREMENT,
                        name TEXT, phone TEXT, message TEXT,
                        provider_id INTEGER, created_at TEXT)''')

        c.execute('''CREATE TABLE comments (
                        id INTEGER PRIMARY KEY AUTOINCREMENT,
                        name TEXT, comment TEXT, created_at TEXT)''')

        demo_data = [
            ("Nisha Kapoor", "Beautician", "Jalpaiguri", "9876543210", 900, 4.7, "Salon-quality services at home.", "https://i.ibb.co/bv8YYsF/avatar1.png"),
            ("Ravi Das", "Electrician", "Cooch Behar", "9811223344", 500, 4.6, "Expert home wiring and repair.", "https://i.ibb.co/kGvHd4m/avatar2.png"),
            ("Anita Roy", "Tutor", "Siliguri", "9998844221", 600, 4.9, "English & Maths tutor for school students.", "https://i.ibb.co/y8RXbDv/avatar3.png")
        ]
        c.executemany("INSERT INTO providers (name, service, location, phone, price, rating, description, image_url) VALUES (?, ?, ?, ?, ?, ?, ?, ?)", demo_data)
        conn.commit()
        conn.close()

init_db()

# ---------- Routes ----------
@app.route("/")
def home():
    q = request.args.get("q", "")
    conn = sqlite3.connect(DB_NAME)
    c = conn.cursor()
    if q:
        c.execute("SELECT * FROM providers WHERE name LIKE ? OR service LIKE ? OR location LIKE ?", 
                  ('%' + q + '%', '%' + q + '%', '%' + q + '%'))
    else:
        c.execute("SELECT * FROM providers")
    data = c.fetchall()
    conn.close()
    return render_template("index.html", providers=data, q=q)

@app.route("/book/<int:pid>", methods=["POST"])
def book(pid):
    name = request.form["name"]
    phone = request.form["phone"]
    msg = request.form["message"]
    conn = sqlite3.connect(DB_NAME)
    c = conn.cursor()
    c.execute("INSERT INTO bookings (name, phone, message, provider_id, created_at) VALUES (?, ?, ?, ?, ?)",
              (name, phone, msg, pid, datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")))
    conn.commit()
    conn.close()
    flash("Booking submitted successfully ✅")
    return redirect(url_for("home"))

# ---------- Admin ----------
@app.route("/admin", methods=["GET", "POST"])
def admin_login():
    if request.method == "POST":
        if request.form["user"] == "admin" and request.form["pass"] == "rikip123":
            session["admin"] = True
            return redirect(url_for("admin_panel"))
        else:
            flash("Wrong ID or password ❌")
    return render_template("login.html")

@app.route("/panel")
def admin_panel():
    if "admin" not in session:
        return redirect(url_for("admin_login"))
    conn = sqlite3.connect(DB_NAME)
    c = conn.cursor()
    c.execute("SELECT * FROM comments ORDER BY id DESC")
    comments = c.fetchall()
    conn.close()
    return render_template("admin.html", comments=comments)

@app.route("/comment", methods=["POST"])
def add_comment():
    name = request.form["name"]
    comment = request.form["comment"]
    conn = sqlite3.connect(DB_NAME)
    c = conn.cursor()
    c.execute("INSERT INTO comments (name, comment, created_at) VALUES (?, ?, ?)",
              (name, comment, datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")))
    conn.commit()
    conn.close()
    flash("Your comment was sent successfully 💬")
    return redirect(url_for("home"))

@app.route("/logout")
def logout():
    session.pop("admin", None)
    return redirect(url_for("home"))

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
