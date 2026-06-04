from flask import Flask, render_template_string

app = Flask(__name__)

HTML = """
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>خزنتي</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#0f172a;
    color:white;
    padding:20px;
}

.header{
    text-align:center;
    margin-bottom:20px;
}

.card{
    background:#1e293b;
    padding:20px;
    border-radius:20px;
    margin-bottom:20px;
}

.balance{
    font-size:35px;
    color:#22c55e;
    margin-top:10px;
}

.grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:10px;
}

.btn{
    background:#334155;
    color:white;
    text-decoration:none;
    padding:15px;
    border-radius:15px;
    text-align:center;
    display:block;
}

.transactions{
    margin-top:15px;
}

.item{
    background:#334155;
    padding:12px;
    border-radius:10px;
    margin-bottom:10px;
}

.footer{
    text-align:center;
    margin-top:20px;
    opacity:.7;
}
</style>
</head>

<body>

<div class="header">
<h1>💰 خزنتي</h1>
<p>منصة مالية تجريبية</p>
</div>

<div class="card">
<h2>👤 محمد</h2>
<p>رقم الحساب: KHZ-2026-001</p>

<div class="balance">
150,000 أوقية
</div>
</div>

<div class="grid">

<a class="btn" href="#">
💸 تحويل
</a>

<a class="btn" href="#">
💰 إيداع
</a>

<a class="btn" href="#">
💵 سحب
</a>

<a class="btn" href="#">
📱 تعبئة الهاتف
</a>

<a class="btn" href="#">
🧾 الفواتير
</a>

<a class="btn" href="#">
👤 الملف الشخصي
</a>

</div>

<div class="card transactions">

<h2>📊 آخر المعاملات</h2>

<div class="item">
+ 5000 أوقية (إيداع)
</div>

<div class="item">
- 2000 أوقية (تحويل)
</div>

<div class="item">
- 1000 أوقية (سحب)
</div>

</div>

<div class="footer">
خزنتي © 2026
</div>

</body>
</html>
"""

@app.route("/")
def home():
    return render_template_string(HTML)

if __name__ == "__main__":
    app.run(debug=True)
