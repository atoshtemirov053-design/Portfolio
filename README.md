<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Abror Toshtemirov | Shaxsiy Portfolio</title>

    <style>
        body{
            margin:0;
            font-family: Arial, sans-serif;
            background:#121212;
            color:white;
            scroll-behavior:smooth;
        }

        header{
            background:#1f1f1f;
            padding:20px;
            text-align:center;
            position:fixed;
            top:0;
            width:100%;
            z-index:1000;
            box-shadow:0 0 10px black;
        }

        header h1{
            margin:0;
            font-size:26px;
            animation: neon 2s infinite alternate;
        }

        @keyframes neon{
            from{ text-shadow:0 0 10px #00eaff; }
            to{ text-shadow:0 0 20px #00aaff; }
        }

        nav{
            margin-top:10px;
        }

        nav a{
            color:#00eaff;
            text-decoration:none;
            margin:0 15px;
            font-size:18px;
            transition:0.3s;
        }

        nav a:hover{
            color:white;
        }

        section{
            padding:100px 20px;
            max-width:900px;
            margin:auto;
        }

        .card{
            background:#1e1e1e;
            padding:20px;
            margin:20px 0;
            border-radius:12px;
            border:1px solid #00eaff;
            transition:0.3s;
        }

        .card:hover{
            transform:scale(1.03);
            box-shadow:0 0 15px #00eaff;
        }

        /* Pastki qism */
        footer{
            background:#1f1f1f;
            text-align:center;
            padding:20px;
            margin-top:40px;
        }
    </style>
</head>
<body>

<header>
    <h1>Abror Toshtemirov</h1>
    <nav>
        <a href="#men-haqimda">Men haqimda</a>
        <a href="#kop-skills">Ko‘nikmalar</a>
        <a href="#loyihalar">Loyihalar</a>
        <a href="#kontakt">Aloqa</a>
    </nav>
</header>

<section id="men-haqimda">
    <h2>👋 Men haqimda</h2>
    <div class="card">
        <p>Salom! Men <b>Abror Toshtemirov</b>, Qashqadaryo viloyati, Chiroqchi tumanida joylashgan 
        <b>31-maktab 11-B sinf o‘quvchisiman</b>.</p>

        <p>Dasturlash va kiberxavfsizlikni boshlang‘ich darajada o‘rganmoqdaman. Kelajakda professional dasturchi va kiberxavfsizlik mutaxassisi bo‘lishni maqsad qilganman.</p>
    </div>
</section>

<section id="kop-skills">
    <h2>💻 Mening ko‘nikmalarim</h2>

    <div class="card">HTML — boshlang‘ich daraja</div>
    <div class="card">CSS — boshlang‘ich daraja</div>
    <div class="card">Python — o‘rganish jarayonida</div>
    <div class="card">Kiberxavfsizlik asoslari — boshlang‘ich daraja</div>
</section>

<section id="loyihalar">
    <h2>📌 Loyihalar</h2>

    <div class="card">
        <h3>Portfolio Sayt</h3>
        <p>Ushbu ko‘rib turgan saytingiz — mening shaxsiy portfoliom. HTML va CSS yordamida yaratilgan.</p>
    </div>

    <div class="card">
        <h3>Kichik dasturlar</h3>
        <p>Python’da turli kichik amaliy dasturlar yaratishni o‘rganmoqdaman.</p>
    </div>
</section>

<section id="kontakt">
    <h2>📞 Aloqa ma’lumotlari</h2>

    <div class="card">
        <p>📱 Telefon: <b>+998 99 039 09 40</b></p>
        <p>📧 Email: <b>atoshtemirov053@gmail.com</b></p>
    </div>
</section>

<footer>
    © 2025 | Abror Toshtemirov — Shaxsiy Portfolio
</footer>

</body>
</html># Portfolio