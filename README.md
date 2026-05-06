<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Памятки и буклеты</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      color: #333;
    }

    header {
      background: #ff6f00;
      color: white;
      padding: 20px;
      text-align: center;
      font-size: 28px;
      font-weight: bold;
    }

    .container {
      max-width: 1100px;
      margin: 30px auto;
      padding: 0 20px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      overflow: hidden;
      transition: 0.3s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    .card-header {
      background: #616161;
      color: white;
      padding: 12px;
      font-weight: bold;
    }

    .card-content {
      padding: 15px;
      text-align: center;
    }

    iframe {
      width: 100%;
      height: 250px;
      border: none;
    }

    .btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 15px;
      background: #ff6f00;
      color: white;
      text-decoration: none;
      border-radius: 6px;
    }

    .btn:hover {
      background: #e65100;
    }
  </style>
</head>
<body>

<header>
  Памятки и буклеты
</header>

<div class="container">
  <div class="grid">

    <!-- 1 -->
    <div class="card">
      <div class="card-header">Евробуклет</div>
      <div class="card-content">
        <iframe src="EVROBUKLET_LA.pdf"></iframe>
        <a class="btn" href="EVROBUKLET_LA.pdf" target="_blank">Открыть</a>
      </div>
    </div>

    <!-- 2 -->
    <div class="card">
      <div class="card-header">Памятка (город)</div>
      <div class="card-content">
        <iframe src="GOROD_PAMYaTKA_A4.pdf"></iframe>
        <a class="btn" href="GOROD_PAMYaTKA_A4.pdf" target="_blank">Открыть</a>
      </div>
    </div>

    <!-- 3 -->
    <div class="card">
      <div class="card-header">Памятка (лес)</div>
      <div class="card-content">
        <iframe src="LES_PAMYaTKA.pdf"></iframe>
        <a class="btn" href="LES_PAMYaTKA.pdf" target="_blank">Открыть</a>
      </div>
    </div>

    <!-- 4 -->
    <div class="card">
      <div class="card-header">Памятка лес (горизонт)</div>
      <div class="card-content">
        <iframe src="Pamyatka_les_gorizont_A4.pdf"></iframe>
        <a class="btn" href="Pamyatka_les_gorizont_A4.pdf" target="_blank">Открыть</a>
      </div>
    </div>

    <!-- 5 -->
    <div class="card">
      <div class="card-header">Плакат А3</div>
      <div class="card-content">
        <iframe src="ShLA_plakat_A3_na_stenu.pdf"></iframe>
        <a class="btn" href="ShLA_plakat_A3_na_stenu.pdf" target="_blank">Открыть</a>
      </div>
    </div>

  </div>
</div>

</body>
</html>
