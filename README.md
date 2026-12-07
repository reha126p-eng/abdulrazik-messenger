
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#176b58">
  <title>ABDULRAZIK Messenger</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Tahoma, Arial, sans-serif;
      background: #edf3f1;
      color: #172b26;
    }
    .header {
      background: #176b58;
      color: white;
      padding: 28px 20px;
      text-align: center;
    }
    .logo {
      font-size: 35px;
      font-weight: bold;
      letter-spacing: 2px;
    }
    .subtitle { margin-top: 10px; color: #d7eee6; }
    .container {
      max-width: 430px;
      margin: 35px auto;
      padding: 25px;
    }
    .card {
      background: white;
      border-radius: 20px;
      padding: 25px;
      box-shadow: 0 8px 30px #173c3020;
    }
    h2 { text-align: center; margin-top: 5px; }
    p { text-align: center; color: #71817b; }
    input {
      width: 100%;
      padding: 15px;
      margin: 9px 0;
      border: 1px solid #dce5e1;
      border-radius: 11px;
      font-size: 15px;
      direction: rtl;
    }
    button {
      width: 100%;
      padding: 15px;
      margin-top: 12px;
      border: none;
      border-radius: 11px;
      background: #176b58;
      color: white;
      font-size: 16px;
      font-weight: bold;
    }
    .secondary {
      background: #e8f2ee;
      color: #176b58;
    }
    .footer {
      text-align: center;
      color: #81918b;
      font-size: 12px;
      margin-top: 25px;
    }
  </style>
</head>
<body>
  <header class="header">
    <div class="logo">ABDULRAZIK</div>
    <div class="subtitle">پیام‌رسان جهانی شما</div>
  </header>

  <main class="container">
    <section class="card">
      <h2>به ABDULRAZIK خوش آمدید</h2>
      <p>با دوستان و خانواده خود ارتباط برقرار کنید.</p>

      <input type="text" placeholder="نام کامل">
      <input type="email" placeholder="ایمیل">
      <input type="password" placeholder="رمز عبور">

      <button onclick="alert('ثبت‌نام در مرحله بعد فعال می‌شود')">
        ایجاد حساب کاربری
      </button>

      <button class="secondary"
        onclick="alert('ورود در مرحله بعد فعال می‌شود')">
        ورود به حساب
      </button>
    </section>

    <div class="footer">
      ABDULRAZIK Messenger © 2026
    </div>
  </main>
</body>
</html>
