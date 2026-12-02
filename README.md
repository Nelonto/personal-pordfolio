<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mostak Tahmid Ayon</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: #2b2b2b;
      color: #d9d9d9;
      font-family: "Poppins", "Segoe UI", Arial, sans-serif;
      line-height: 1.5;
    }

    .page {
      max-width: 520px;
      margin: 0 auto;
      padding: 24px 28px 60px;
    }

    h1 {
      font-size: 28px;
      font-weight: 400;
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 20px;
    }

    img { display: block; max-width: 100%; }

    .profile-pics {
      display: flex;
      gap: 14px;
      margin-bottom: 40px;
    }
    .profile-pics img {
      width: 48%;
      aspect-ratio: 1 / 1.1;
      object-fit: cover;
    }

    .info { font-size: 17px; color: #cfcfcf; margin-bottom: 28px; }

    .small-text { font-size: 14px; margin-bottom: 18px; }

    .gallery img {
      width: 74%;
      height: auto;
      object-fit: cover;
      margin-bottom: 20px;
    }

    h2 {
      font-size: 20px;
      font-weight: 400;
      margin: 36px 0 10px;
    }

    .interests p { font-size: 18px; }

    .band {
      display: flex;
      align-items: flex-end;
      gap: 20px;
      margin-top: 14px;
    }
    .band img { object-fit: cover; }
    .band .band-photo { width: 90px; height: 100px; }
    .band .album { width: 80px; height: 80px; }
    .band-name { font-size: 13px; margin-top: 6px; }
    .album-name { font-size: 15px; margin-top: 6px; }

    .game-title { font-size: 11px; margin-bottom: 12px; }
    .game-cover { width: 48%; height: auto; object-fit: cover; }

    .favorites { margin-top: 56px; }
    .favorites h2 { margin: 0 0 14px; }
    .favorites table {
      width: 100%;
      border-collapse: collapse;
      font-size: 15px;
      background: #1c1c1c;
    }
    .favorites th, .favorites td {
      text-align: left;
      padding: 12px 14px;
    }
    .favorites th {
      color: #fff;
      font-weight: 600;
      text-transform: uppercase;
      font-size: 13px;
      letter-spacing: 1px;
    }
    .favorites td:first-child { color: #aaa; width: 35%; }
    .favorites td:last-child { color: #fff; font-weight: 600; }

    .contacts { margin-top: 56px; font-size: 14px; }
    .contacts a { color: inherit; text-decoration: none; }

    .thanks {
      text-align: center;
      font-size: 14px;
      margin-top: 56px;
    }
  </style>
</head>
<body>
  <div class="page">

    <h1>Mostak Tahmid Ayon</h1>

    <div class="profile-pics">
      <img src="Profile%201.jpg" alt="Mostak Tahmid Ayon">
      <img src="WhatsApp%20Image%202026-12-02%20at%2011.19.44%20PM.jpeg" alt="Mostak Tahmid Ayon, second photo">
    </div>

    <div class="info">
      Student<br>
      Rajshahi<br>
      Cantonment Public School and College<br>
      XI<br>
      KADAM
    </div>

    <p class="small-text">I do photography when I have the chance here are some of my works</p>

    <div class="gallery">
      <img src="Gallay%201.jpg" alt="Photograph 1">
      <img src="Gallary%202.jpg" alt="Photograph 2">
      <img src="gallery%203.jpg" alt="Photograph 3">
    </div>

    <h2>My interests are:</h2>
    <div class="interests">
      <p>Military history</p>
      <p>Geopolitics</p>
      <p>Fine Art</p>
    </div>

    <h2 style="font-size:16px;">My favorite Band and their album</h2>
    <div class="band">
      <div>
        <img class="band-photo" src="Nirvana%20band.jpg" alt="Nirvana">
        <div class="band-name">NIRVANA</div>
      </div>
      <div>
        <img class="album" src="in%20uteoro.jpg" alt="In Utero album cover">
        <div class="album-name">In utero</div>
      </div>
    </div>

    <h2 style="font-size:16px;">My favorite game:</h2>
    <div class="game-title">OUTLAST: WHISTLEBLOWER</div>
    <img class="game-cover" src="game%20poster.jpg" alt="Outlast: Whistleblower cover">

    <div class="favorites">
      <h2>My favorites</h2>
      <table>
        <thead>
          <tr><th>Category</th><th>Favorite</th></tr>
        </thead>
        <tbody>
          <tr><td>Sport</td><td>Taekwondo</td></tr>
          <tr><td>Movie</td><td>The Grand Budapest Hotel</td></tr>
          <tr><td>Artist</td><td>Leonardo da Vinci</td></tr>
        </tbody>
      </table>
    </div>

    <div class="contacts">
      Contacts:<br>
      phone:01862411988<br>
      email:<a href="mailto:mostaktahmidayon@gmail.com">mostaktahmidayon@gmail.com</a>
    </div>

    <p class="thanks">Thank you for your patience</p>

  </div>
</body>
</html>





