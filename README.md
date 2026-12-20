<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HITSTER — Custom QR Card Generator & Hidden Player</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <style>
    :root {
      --bg: #0f1014;
      --surface: #181a21;
      --surface-2: #222530;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --accent: #f43f5e;
      --accent-2: #8b5cf6;
      --border: #2c303d;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }
    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 24px;
      border-bottom: 1px solid var(--border);
      background: var(--surface);
      position: sticky;
      top: 0;
      z-index: 20;
    }
    .brand {
      font-weight: 800;
      letter-spacing: 0.14em;
      font-size: 1.1rem;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    nav { display: flex; gap: 8px; flex-wrap: wrap; }
    nav button {
      background: transparent;
      color: var(--muted);
      border: 1px solid transparent;
      padding: 8px 14px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
    }
    nav button.active {
      color: var(--text);
      background: var(--surface-2);
      border-color: var(--border);
    }
    main { max-width: 1120px; margin: 0 auto; padding: 24px; }
    .view { display: none; }
    .view.active { display: block; }

    /* Player View */
    .player-card {
      max-width: 440px;
      margin: 24px auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 32px 24px;
      text-align: center;
      box-shadow: 0 20px 50px rgba(0,0,0,0.45);
    }
    .vinyl {
      width: 190px;
      height: 190px;
      margin: 12px auto 24px;
      border-radius: 50%;
      background: radial-gradient(circle at center,
        var(--accent) 0 18%,
        #111 19% 22%,
        #222 23% 45%,
        #141414 46% 68%,
        #252525 69% 100%);
      border: 4px solid #2b2d38;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 1.5rem;
      color: #fff;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    }
    .vinyl.spinning { animation: spin 4s linear infinite; }
    @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      border: none;
      border-radius: 10px;
      padding: 12px 20px;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      transition: opacity .15s;
    }
    .btn:hover { opacity: .9; }
    .btn-primary { background: var(--accent); color: #fff; width: 100%; margin-top: 8px; }
    .btn-secondary { background: var(--surface-2); color: var(--text); border: 1px solid var(--border); }
    .btn-small { padding: 6px 12px; font-size: 0.82rem; border-radius: 8px; }
    .status { color: var(--muted); font-size: 0.88rem; margin: 10px 0 16px; min-height: 20px; }
    .answer-box {
      display: none;
      margin-top: 20px;
      padding: 20px;
      border-radius: 14px;
      background: var(--surface-2);
      border: 1px solid var(--border);
    }
    .answer-box.revealed { display: block; }
    .answer-year { font-size: 2.6rem; font-weight: 900; color: var(--accent); line-height: 1; }
    .answer-title { font-size: 1.25rem; font-weight: 700; margin-top: 10px; }
    .answer-artist { color: var(--muted); margin-top: 4px; font-size: 1rem; }
    #scanner-reader { width: 100%; max-width: 360px; margin: 16px auto 0; border-radius: 12px; overflow: hidden; }

    /* Controls / Cards View */
    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      background: var(--surface);
      padding: 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin-bottom: 20px;
      align-items: end;
    }
    .field { display: flex; flex-direction: column; gap: 6px; }
    .field label { font-size: 0.78rem; color: var(--muted); font-weight: 600; }
    input[type="text"], input[type="number"], input[type="search"] {
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 0.9rem;
    }
    .sheet-title {
      font-size: 0.9rem;
      color: var(--muted);
      margin: 18px 0 8px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
    }
    .cards-grid {
      display: grid;
      grid-template-columns: repeat(3, 63mm);
      gap: 4mm;
      margin-bottom: 12mm;
    }
    .card {
      width: 63mm;
      height: 63mm;
      background: #fff;
      color: #111;
      border: 1px dashed #9ca3af;
      border-radius: 6px;
      padding: 6mm;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      page-break-inside: avoid;
    }
    .card.back {
      background: #111;
      color: #fff;
      border: 1px solid #333;
    }
    .card-num { font-size: 10px; color: #6b7280; margin-top: 6px; font-weight: 700; letter-spacing: 0.1em; }
    .card.back .card-year { font-size: 28px; font-weight: 900; color: #f43f5e; margin-bottom: 6px; }
    .card.back .card-title { font-size: 12px; font-weight: 700; line-height: 1.25; }
    .card.back .card-artist { font-size: 10px; color: #d1d5db; margin-top: 4px; }
    .qr-box img, .qr-box canvas { width: 38mm !important; height: 38mm !important; }

    /* Library View */
    table { width: 100%; border-collapse: collapse; background: var(--surface); border-radius: 12px; overflow: hidden; }
    th, td { padding: 10px 12px; text-align: left; border-bottom: 1px solid var(--border); font-size: 0.9rem; }
    th { background: var(--surface-2); color: var(--muted); font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:hover td { background: rgba(255,255,255,0.02); }

    @media print {
      header, .controls, .no-print, #view-player, #view-library { display: none !important; }
      body { background: #fff !important; color: #000 !important; }
      main { padding: 0; max-width: none; }
      #view-cards { display: block !important; }
      .sheet-title { display: none; }
      .cards-grid {
        page-break-after: always;
        justify-content: center;
        margin: 0 auto;
        padding-top: 10mm;
      }
    }
  </style>
</head>
<body>
  <header class="no-print">
    <div class="brand">HITSTER DECK</div>
    <nav>
      <button id="tab-player" class="active" onclick="showView('player')">Player</button>
      <button id="tab-cards" onclick="showView('cards')">Cards (Print)</button>
      <button id="tab-library" onclick="showView('library')">Library (350)</button>
    </nav>
  </header>

  <main>
    <!-- PLAYER VIEW -->
    <section id="view-player" class="view active">
      <div class="player-card">
        <div style="font-size:0.8rem;color:var(--muted);letter-spacing:0.12em;font-weight:700;" id="player-badge">MYSTERY TRACK</div>
        <div class="vinyl" id="vinyl">?</div>
        <div class="status" id="player-status">Scan a card QR code or pick a track from the Library.</div>
        <audio id="audio-player" preload="none"></audio>
        <button class="btn btn-primary" id="btn-play" onclick="togglePlay()">Tap to Play Preview</button>
        <button class="btn btn-secondary" style="width:100%;margin-top:10px;" onclick="toggleReveal()">Reveal Answer</button>
        <div class="answer-box" id="answer-box">
          <div class="answer-year" id="ans-year">—</div>
          <div class="answer-title" id="ans-title">—</div>
          <div class="answer-artist" id="ans-artist">—</div>
        </div>
        <hr style="border:none;border-top:1px solid var(--border);margin:24px 0 16px;" />
        <button class="btn btn-secondary" onclick="toggleScanner()" id="btn-scan">Open Camera QR Scanner</button>
        <div id="scanner-reader"></div>
      </div>
    </section>

    <!-- CARDS VIEW -->
    <section id="view-cards" class="view">
      <div class="controls no-print">
        <div class="field" style="flex:1;min-width:240px;">
          <label for="base-url">Base URL (where this index.html is hosted)</label>
          <input type="text" id="base-url" placeholder="https://username.github.io/hitster-cards/" />
        </div>
        <div class="field">
          <label for="range-start">From #</label>
          <input type="number" id="range-start" value="1" min="1" max="350" style="width:80px;" />
        </div>
        <div class="field">
          <label for="range-end">To #</label>
          <input type="number" id="range-end" value="18" min="1" max="350" style="width:80px;" />
        </div>
        <button class="btn btn-secondary" onclick="renderCards()">Generate Sheets</button>
        <button class="btn btn-primary" style="width:auto;margin-top:0;" onclick="window.print()">Print Cards</button>
      </div>
      <p class="no-print" style="color:var(--muted);font-size:0.85rem;margin-bottom:12px;">
        Print <strong>double-sided (flip on long edge)</strong>. Each 9-card front sheet is followed by a horizontally mirrored back sheet so the Year, Title, and Artist align behind each QR code.
      </p>
      <div id="cards-output"></div>
    </section>

    <!-- LIBRARY VIEW -->
    <section id="view-library" class="view">
      <div class="controls no-print">
        <div class="field" style="flex:1;min-width:220px;">
          <label for="search-input">Search songs, artists, or year</label>
          <input type="search" id="search-input" placeholder="e.g. ABBA, 1984, Bowie..." oninput="renderLibrary()" />
        </div>
        <button class="btn btn-secondary" onclick="exportCSV()">Export CSV</button>
        <button class="btn btn-secondary" onclick="exportJSON()">Export JSON</button>
      </div>
      <table>
        <thead>
          <tr><th>#</th><th>Title</th><th>Artist</th><th>Year</th><th>Action</th></tr>
        </thead>
        <tbody id="library-body"></tbody>
      </table>
    </section>
  </main>

  <script>
    const SONGS = [{"id": 1, "title": "Dancing Queen", "artist": "ABBA", "year": 1976}, {"id": 2, "title": "Mamma Mia", "artist": "ABBA", "year": 1975}, {"id": 3, "title": "Gimme! Gimme! Gimme! (A Man After Midnight)", "artist": "ABBA", "year": 1979}, {"id": 4, "title": "Waterloo", "artist": "ABBA", "year": 1974}, {"id": 5, "title": "The Winner Takes It All", "artist": "ABBA", "year": 1980}, {"id": 6, "title": "Take A Chance On Me", "artist": "ABBA", "year": 1978}, {"id": 7, "title": "Lay All Your Love On Me", "artist": "ABBA", "year": 1980}, {"id": 8, "title": "Heart Of Glass", "artist": "Blondie", "year": 1979}, {"id": 9, "title": "Call Me", "artist": "Blondie", "year": 1980}, {"id": 10, "title": "One Way Or Another", "artist": "Blondie", "year": 1978}, {"id": 11, "title": "Rapture", "artist": "Blondie", "year": 1981}, {"id": 12, "title": "Atomic", "artist": "Blondie", "year": 1979}, {"id": 13, "title": "Maria", "artist": "Blondie", "year": 1999}, {"id": 14, "title": "Dreaming", "artist": "Blondie", "year": 1979}, {"id": 15, "title": "Heroes", "artist": "David Bowie", "year": 1977}, {"id": 16, "title": "Space Oddity", "artist": "David Bowie", "year": 1969}, {"id": 17, "title": "Starman", "artist": "David Bowie", "year": 1972}, {"id": 18, "title": "Life on Mars?", "artist": "David Bowie", "year": 1971}, {"id": 19, "title": "Let's Dance", "artist": "David Bowie", "year": 1983}, {"id": 20, "title": "Rebel Rebel", "artist": "David Bowie", "year": 1974}, {"id": 21, "title": "Moonage Daydream", "artist": "David Bowie", "year": 1972}, {"id": 22, "title": "Bohemian Rhapsody", "artist": "Queen", "year": 1975}, {"id": 23, "title": "Don't Stop Me Now", "artist": "Queen", "year": 1979}, {"id": 24, "title": "Another One Bites The Dust", "artist": "Queen", "year": 1980}, {"id": 25, "title": "Under Pressure", "artist": "Queen", "year": 1981}, {"id": 26, "title": "Somebody To Love", "artist": "Queen", "year": 1976}, {"id": 27, "title": "I Want To Break Free", "artist": "Queen", "year": 1984}, {"id": 28, "title": "We Will Rock You", "artist": "Queen", "year": 1977}, {"id": 29, "title": "Sole spento", "artist": "Caterina Caselli", "year": 1967}, {"id": 30, "title": "American Pie", "artist": "Don McLean", "year": 1971}, {"id": 31, "title": "Holding Out for a Hero", "artist": "Bonnie Tyler", "year": 1984}, {"id": 32, "title": "Homeward Bound", "artist": "Simon & Garfunkel", "year": 1966}, {"id": 33, "title": "Parklife", "artist": "Blur", "year": 1994}, {"id": 34, "title": "Wannabe", "artist": "Spice Girls", "year": 1996}, {"id": 35, "title": "Rocket Man", "artist": "Elton John", "year": 1972}, {"id": 36, "title": "Friday I'm In Love", "artist": "The Cure", "year": 1992}, {"id": 37, "title": "Infinity Repeating (2013 Demo)", "artist": "Daft Punk, Julian Casablancas", "year": 2023}, {"id": 38, "title": "Don't Panic", "artist": "Coldplay", "year": 2000}, {"id": 39, "title": "What Once Was", "artist": "Her's", "year": 2017}, {"id": 40, "title": "Everybody's Gotta Learn Sometime", "artist": "Beck", "year": 2004}, {"id": 41, "title": "La lune", "artist": "L'Impératrice", "year": 2015}, {"id": 42, "title": "Dine N'Dash", "artist": "The Strokes", "year": 2006}, {"id": 43, "title": "No One There", "artist": "Exhibition, Julian Casablancas", "year": 2017}, {"id": 44, "title": "Wishes", "artist": "Beach House", "year": 2012}, {"id": 45, "title": "I'll Try Anything Once", "artist": "Julian Casablancas", "year": 2009}, {"id": 46, "title": "Lazuli", "artist": "Beach House", "year": 2012}, {"id": 47, "title": "Present Tense", "artist": "Radiohead", "year": 2016}, {"id": 48, "title": "Veridis Quo", "artist": "Daft Punk", "year": 2001}, {"id": 49, "title": "I Might Be Wrong", "artist": "Radiohead", "year": 2001}, {"id": 50, "title": "Look On Down From The Bridge", "artist": "Mazzy Star", "year": 1996}, {"id": 51, "title": "I'm So Tired", "artist": "Fugazi", "year": 1999}, {"id": 52, "title": "Dinosaur vs. Early Man", "artist": "Common Loon", "year": 2021}, {"id": 53, "title": "Ladies and gentlemen we are floating in space", "artist": "Spiritualized", "year": 1997}, {"id": 54, "title": "Baby Where You Are", "artist": "Ted Lucas", "year": 1975}, {"id": 55, "title": "cigarette smoke", "artist": "Olivia Rodrigo", "year": 2023}, {"id": 56, "title": "Maysilee's Necklace", "artist": "James Newton Howard", "year": 2023}, {"id": 57, "title": "Haymitch Meets Snow", "artist": "James Newton Howard", "year": 2023}, {"id": 58, "title": "10 Mile Stereo", "artist": "Beach House", "year": 2010}, {"id": 59, "title": "Did My Best", "artist": "The Voidz", "year": 2019}, {"id": 60, "title": "Out of the Blue", "artist": "Julian Casablancas", "year": 2009}, {"id": 61, "title": "Sea Calls Me Home", "artist": "Julia Holter", "year": 2015}, {"id": 62, "title": "Keys to Your Heart", "artist": "The 101ers, Joe Strummer", "year": 1976}, {"id": 63, "title": "Öyle Bir Yerdeyim ki", "artist": "Selda Bağcan, Ahmet Kaya", "year": 1986}, {"id": 64, "title": "Sivastopal Marşı", "artist": "Ahmet Kaya", "year": 1987}, {"id": 65, "title": "Bir sigara iç oğlan", "artist": "Altin Gün", "year": 2019}, {"id": 66, "title": "Waltz #2 (XO)", "artist": "Elliott Smith", "year": 1998}, {"id": 67, "title": "Nobody's Baby Now", "artist": "Nick Cave & The Bad Seeds", "year": 1994}, {"id": 68, "title": "Soul Impressions", "artist": "Janko Nilovic", "year": 1975}, {"id": 69, "title": "Danger", "artist": "The Lijadu Sisters", "year": 1976}, {"id": 70, "title": "Losing Haringey", "artist": "The Clientele", "year": 2003}, {"id": 71, "title": "When I Came Home from the Party", "artist": "The Clientele", "year": 2005}, {"id": 72, "title": "Oceans in the Hall", "artist": "The Ladybug Transistor", "year": 1999}, {"id": 73, "title": "When Company Comes", "artist": "The Feelies", "year": 1986}, {"id": 74, "title": "The World is as Soft as Lace", "artist": "Felt", "year": 1984}, {"id": 75, "title": "Seven Words", "artist": "Weyes Blood", "year": 2016}, {"id": 76, "title": "Human Sadness", "artist": "The Voidz", "year": 2014}, {"id": 77, "title": "If I Could Shine", "artist": "The Sweetest Ache", "year": 1990}, {"id": 78, "title": "I've Lived on a Dirt Road All My Life", "artist": "Caribou", "year": 2005}, {"id": 79, "title": "Serpents", "artist": "Sharon Van Etten", "year": 2012}, {"id": 80, "title": "I Travel", "artist": "Simple Minds", "year": 1980}, {"id": 81, "title": "Lola", "artist": "The Raincoats", "year": 1979}, {"id": 82, "title": "Sister Europe", "artist": "The Psychedelic Furs", "year": 1980}, {"id": 83, "title": "In Particular", "artist": "Blonde Redhead", "year": 2000}, {"id": 84, "title": "Reckoner", "artist": "Radiohead", "year": 2007}, {"id": 85, "title": "Falling Man", "artist": "Blonde Redhead", "year": 2004}, {"id": 86, "title": "Writer In The Dark", "artist": "Lorde", "year": 2017}, {"id": 87, "title": "You're So Cool", "artist": "Jonathan Bree", "year": 2018}, {"id": 88, "title": "Jerry", "artist": "Boy Azooga", "year": 2018}, {"id": 89, "title": "The Magnificent Moon", "artist": "Mildlife", "year": 2018}, {"id": 90, "title": "Do You Realize??", "artist": "The Flaming Lips", "year": 2002}, {"id": 91, "title": "Symphony No. 4 in E Minor: I. Allegro", "artist": "Johannes Brahms, VPO", "year": 1885}, {"id": 92, "title": "Symphony No. 4 in E Minor: II. Andante", "artist": "Johannes Brahms, VPO", "year": 1885}, {"id": 93, "title": "Symphony No. 4 in E Minor: III. Allegro giocoso", "artist": "Johannes Brahms, VPO", "year": 1885}, {"id": 94, "title": "Symphony No. 4 in E Minor: IV. Allegro energico", "artist": "Johannes Brahms, VPO", "year": 1885}, {"id": 95, "title": "Symphony No. 8 in C Minor: I. Allegro", "artist": "Anton Bruckner, VPO", "year": 1892}, {"id": 96, "title": "Symphony No. 8 in C Minor: II. Scherzo", "artist": "Anton Bruckner, VPO", "year": 1892}, {"id": 97, "title": "Symphony No. 8 in C Minor: III. Adagio", "artist": "Anton Bruckner, VPO", "year": 1892}, {"id": 98, "title": "Symphony No. 8 in C Minor: IV. Finale", "artist": "Anton Bruckner, VPO", "year": 1892}, {"id": 99, "title": "My Life's All Right", "artist": "Shira Small", "year": 1974}, {"id": 100, "title": "Felicita Lale", "artist": "Anadol", "year": 2019}, {"id": 101, "title": "Descripcion", "artist": "Elia y Elizabeth", "year": 1972}, {"id": 102, "title": "What It Takes to Make You Love Me", "artist": "Art Lown", "year": 1973}, {"id": 103, "title": "Senses Working Overtime", "artist": "XTC", "year": 1982}, {"id": 104, "title": "Tomorrow Is Gone", "artist": "Jode", "year": 1971}, {"id": 105, "title": "You Could Be More As You Are", "artist": "Saâda Bonaire", "year": 1982}, {"id": 106, "title": "Hurry up Tomorrow", "artist": "The Nu'Rons", "year": 1969}, {"id": 107, "title": "If They Left Us Alone Now", "artist": "Wool", "year": 1969}, {"id": 108, "title": "Do You Feel About the Same?", "artist": "R. Stevie Moore", "year": 1979}, {"id": 109, "title": "Next to You", "artist": "Gene Washington, The Ironsides", "year": 2018}, {"id": 110, "title": "Got This Happy Feeling", "artist": "Ghetto Brothers", "year": 1972}, {"id": 111, "title": "La femme d'argent", "artist": "Air", "year": 1998}, {"id": 112, "title": "Fire By The River", "artist": "Harumi", "year": 1968}, {"id": 113, "title": "In the Garden", "artist": "Triste Janero", "year": 1969}, {"id": 114, "title": "Girl where are you?", "artist": "Ronald Langestraat", "year": 1984}, {"id": 115, "title": "Video Life", "artist": "Chris Spedding", "year": 1981}, {"id": 116, "title": "I'm with You", "artist": "Love", "year": 1966}, {"id": 117, "title": "Fullgás", "artist": "Marina Lima", "year": 1984}, {"id": 118, "title": "Cento giorni", "artist": "Caterina Caselli", "year": 1966}, {"id": 119, "title": "Mother Nature's Bitch", "artist": "Okay Kaya", "year": 2018}, {"id": 120, "title": "Music When The Lights Go Out", "artist": "The Libertines", "year": 2004}, {"id": 121, "title": "Life's A Gas", "artist": "T. Rex", "year": 1971}, {"id": 122, "title": "We Travel the Spaceways", "artist": "Sun Ra", "year": 1967}, {"id": 123, "title": "I Want You", "artist": "Pulp", "year": 1991}, {"id": 124, "title": "No Rule", "artist": "Anton Louis Jr", "year": 2020}, {"id": 125, "title": "Runaway", "artist": "Beach House", "year": 2010}, {"id": 126, "title": "Five Years", "artist": "David Bowie", "year": 1972}, {"id": 127, "title": "Rhapsody in Blue", "artist": "André Previn", "year": 1924}, {"id": 128, "title": "The Planets: Jupiter", "artist": "André Previn", "year": 1916}, {"id": 129, "title": "An American in Paris", "artist": "André Previn", "year": 1928}, {"id": 130, "title": "Swan Lake, Op. 20: Scene", "artist": "André Previn", "year": 1877}, {"id": 131, "title": "West Side Story: Symphonic Dances", "artist": "André Previn", "year": 1961}, {"id": 132, "title": "Symphony No. 9 \"Choral\"", "artist": "Sir Simon Rattle", "year": 1824}, {"id": 133, "title": "The Rite of Spring", "artist": "Sir Simon Rattle", "year": 1913}, {"id": 134, "title": "Carmina Burana: O Fortuna", "artist": "Sir Simon Rattle", "year": 1937}, {"id": 135, "title": "Symphony No. 5: IV. Adagietto", "artist": "Sir Simon Rattle", "year": 1902}, {"id": 136, "title": "Boléro", "artist": "Sir Simon Rattle", "year": 1928}, {"id": 137, "title": "Symphony No. 5 in C Minor", "artist": "Berlin Philharmonic", "year": 1808}, {"id": 138, "title": "The Four Seasons: Spring", "artist": "Berlin Philharmonic", "year": 1725}, {"id": 139, "title": "Adagio for Strings", "artist": "Berlin Philharmonic", "year": 1936}, {"id": 140, "title": "Symphony No. 9 \"From the New World\"", "artist": "Berlin Philharmonic", "year": 1893}, {"id": 141, "title": "Eine kleine Nachtmusik", "artist": "Berlin Philharmonic", "year": 1787}, {"id": 142, "title": "Lullaby of Birdland", "artist": "George Shearing", "year": 1952}, {"id": 143, "title": "September in the Rain", "artist": "George Shearing", "year": 1949}, {"id": 144, "title": "Conception", "artist": "George Shearing", "year": 1950}, {"id": 145, "title": "Laura", "artist": "George Shearing", "year": 1945}, {"id": 146, "title": "Pick Yourself Up", "artist": "George Shearing", "year": 1936}, {"id": 147, "title": "It's Raining Men", "artist": "The Weather Girls", "year": 1982}, {"id": 148, "title": "Dear Santa (Bring Me a Man This Christmas)", "artist": "The Weather Girls", "year": 1983}, {"id": 149, "title": "Well-A-Wiggy", "artist": "The Weather Girls", "year": 1985}, {"id": 150, "title": "Success", "artist": "The Weather Girls", "year": 1983}, {"id": 151, "title": "No One Can Love You More Than Me", "artist": "The Weather Girls", "year": 1983}, {"id": 152, "title": "Last Train to London", "artist": "Electric Light Orchestra", "year": 1979}, {"id": 153, "title": "Mr. Blue Sky", "artist": "Electric Light Orchestra", "year": 1978}, {"id": 154, "title": "Don't Bring Me Down", "artist": "Electric Light Orchestra", "year": 1979}, {"id": 155, "title": "Evil Woman", "artist": "Electric Light Orchestra", "year": 1975}, {"id": 156, "title": "Telephone Line", "artist": "Electric Light Orchestra", "year": 1977}, {"id": 157, "title": "Livin' Thing", "artist": "Electric Light Orchestra", "year": 1976}, {"id": 158, "title": "Glory Days", "artist": "Bruce Springsteen", "year": 1985}, {"id": 159, "title": "Born in the U.S.A.", "artist": "Bruce Springsteen", "year": 1984}, {"id": 160, "title": "Born to Run", "artist": "Bruce Springsteen", "year": 1975}, {"id": 161, "title": "Dancing In the Dark", "artist": "Bruce Springsteen", "year": 1984}, {"id": 162, "title": "I'm On Fire", "artist": "Bruce Springsteen", "year": 1985}, {"id": 163, "title": "Thunder Road", "artist": "Bruce Springsteen", "year": 1975}, {"id": 164, "title": "Hungry Heart", "artist": "Bruce Springsteen", "year": 1980}, {"id": 165, "title": "Down Under", "artist": "Men At Work", "year": 1981}, {"id": 166, "title": "Who Can It Be Now?", "artist": "Men At Work", "year": 1981}, {"id": 167, "title": "Overkill", "artist": "Men At Work", "year": 1983}, {"id": 168, "title": "Be Good Johnny", "artist": "Men At Work", "year": 1981}, {"id": 169, "title": "It's a Mistake", "artist": "Men At Work", "year": 1983}, {"id": 170, "title": "This Charming Man", "artist": "The Smiths", "year": 1983}, {"id": 171, "title": "There Is a Light That Never Goes Out", "artist": "The Smiths", "year": 1986}, {"id": 172, "title": "Heaven Knows I'm Miserable Now", "artist": "The Smiths", "year": 1984}, {"id": 173, "title": "How Soon Is Now?", "artist": "The Smiths", "year": 1985}, {"id": 174, "title": "Bigmouth Strikes Again", "artist": "The Smiths", "year": 1986}, {"id": 175, "title": "Please, Please, Please, Let Me Get What I Want", "artist": "The Smiths", "year": 1984}, {"id": 176, "title": "Give A Little Bit", "artist": "Supertramp", "year": 1977}, {"id": 177, "title": "The Logical Song", "artist": "Supertramp", "year": 1979}, {"id": 178, "title": "Breakfast in America", "artist": "Supertramp", "year": 1979}, {"id": 179, "title": "Goodbye Stranger", "artist": "Supertramp", "year": 1979}, {"id": 180, "title": "Take The Long Way Home", "artist": "Supertramp", "year": 1979}, {"id": 181, "title": "Slide Away", "artist": "Oasis", "year": 1994}, {"id": 182, "title": "Wonderwall", "artist": "Oasis", "year": 1995}, {"id": 183, "title": "Don't Look Back in Anger", "artist": "Oasis", "year": 1996}, {"id": 184, "title": "Champagne Supernova", "artist": "Oasis", "year": 1996}, {"id": 185, "title": "Live Forever", "artist": "Oasis", "year": 1994}, {"id": 186, "title": "Supersonic", "artist": "Oasis", "year": 1994}, {"id": 187, "title": "Like a Prayer", "artist": "Madonna", "year": 1989}, {"id": 188, "title": "Like a Virgin", "artist": "Madonna", "year": 1984}, {"id": 189, "title": "Material Girl", "artist": "Madonna", "year": 1984}, {"id": 190, "title": "Hung Up", "artist": "Madonna", "year": 2005}, {"id": 191, "title": "Vogue", "artist": "Madonna", "year": 1990}, {"id": 192, "title": "La Isla Bonita", "artist": "Madonna", "year": 1987}, {"id": 193, "title": "First of the Gang to Die", "artist": "Morrissey", "year": 2004}, {"id": 194, "title": "Suedehead", "artist": "Morrissey", "year": 1988}, {"id": 195, "title": "Everyday Is Like Sunday", "artist": "Morrissey", "year": 1988}, {"id": 196, "title": "Irish Blood, English Heart", "artist": "Morrissey", "year": 2004}, {"id": 197, "title": "The More You Ignore Me, the Closer I Get", "artist": "Morrissey", "year": 1994}, {"id": 198, "title": "I'm a Believer", "artist": "The Monkees", "year": 1966}, {"id": 199, "title": "Daydream Believer", "artist": "The Monkees", "year": 1967}, {"id": 200, "title": "Last Train to Clarksville", "artist": "The Monkees", "year": 1966}, {"id": 201, "title": "Pleasant Valley Sunday", "artist": "The Monkees", "year": 1967}, {"id": 202, "title": "(I'm Not Your) Steppin' Stone", "artist": "The Monkees", "year": 1966}, {"id": 203, "title": "Maneater", "artist": "Daryl Hall & John Oates", "year": 1982}, {"id": 204, "title": "You Make My Dreams (Come True)", "artist": "Daryl Hall & John Oates", "year": 1981}, {"id": 205, "title": "Rich Girl", "artist": "Daryl Hall & John Oates", "year": 1977}, {"id": 206, "title": "Out of Touch", "artist": "Daryl Hall & John Oates", "year": 1984}, {"id": 207, "title": "Private Eyes", "artist": "Daryl Hall & John Oates", "year": 1981}, {"id": 208, "title": "Girls Just Want to Have Fun", "artist": "Cyndi Lauper", "year": 1983}, {"id": 209, "title": "Time After Time", "artist": "Cyndi Lauper", "year": 1984}, {"id": 210, "title": "True Colors", "artist": "Cyndi Lauper", "year": 1986}, {"id": 211, "title": "She Bop", "artist": "Cyndi Lauper", "year": 1984}, {"id": 212, "title": "I Drove All Night", "artist": "Cyndi Lauper", "year": 1989}, {"id": 213, "title": "Take Me Out", "artist": "Franz Ferdinand", "year": 2004}, {"id": 214, "title": "Do You Want To", "artist": "Franz Ferdinand", "year": 2005}, {"id": 215, "title": "No You Girls", "artist": "Franz Ferdinand", "year": 2009}, {"id": 216, "title": "Walk Away", "artist": "Franz Ferdinand", "year": 2005}, {"id": 217, "title": "The Dark of the Matinée", "artist": "Franz Ferdinand", "year": 2004}, {"id": 218, "title": "California Dreamin'", "artist": "The Mamas & The Papas", "year": 1965}, {"id": 219, "title": "Monday, Monday", "artist": "The Mamas & The Papas", "year": 1966}, {"id": 220, "title": "Dream a Little Dream of Me", "artist": "The Mamas & The Papas", "year": 1968}, {"id": 221, "title": "Creeque Alley", "artist": "The Mamas & The Papas", "year": 1967}, {"id": 222, "title": "Dedicated to the One I Love", "artist": "The Mamas & The Papas", "year": 1967}, {"id": 223, "title": "I Wanna Be Sedated", "artist": "Ramones", "year": 1978}, {"id": 224, "title": "Blitzkrieg Bop", "artist": "Ramones", "year": 1976}, {"id": 225, "title": "Pet Sematary", "artist": "Ramones", "year": 1989}, {"id": 226, "title": "Sheena Is a Punk Rocker", "artist": "Ramones", "year": 1977}, {"id": 227, "title": "Rockaway Beach", "artist": "Ramones", "year": 1977}, {"id": 228, "title": "Sweet Caroline", "artist": "Neil Diamond", "year": 1969}, {"id": 229, "title": "Cracklin' Rosie", "artist": "Neil Diamond", "year": 1970}, {"id": 230, "title": "Forever In Blue Jeans", "artist": "Neil Diamond", "year": 1979}, {"id": 231, "title": "Red, Red Wine", "artist": "Neil Diamond", "year": 1968}, {"id": 232, "title": "Song Sung Blue", "artist": "Neil Diamond", "year": 1972}, {"id": 233, "title": "Help!", "artist": "The Beatles", "year": 1965}, {"id": 234, "title": "Here Comes The Sun", "artist": "The Beatles", "year": 1969}, {"id": 235, "title": "Come Together", "artist": "The Beatles", "year": 1969}, {"id": 236, "title": "Let It Be", "artist": "The Beatles", "year": 1970}, {"id": 237, "title": "Yesterday", "artist": "The Beatles", "year": 1965}, {"id": 238, "title": "Hey Jude", "artist": "The Beatles", "year": 1968}, {"id": 239, "title": "Karma Chameleon", "artist": "Culture Club", "year": 1983}, {"id": 240, "title": "Do You Really Want To Hurt Me", "artist": "Culture Club", "year": 1982}, {"id": 241, "title": "Miss Me Blind", "artist": "Culture Club", "year": 1984}, {"id": 242, "title": "I'll Tumble 4 Ya", "artist": "Culture Club", "year": 1983}, {"id": 243, "title": "Church of the Poison Mind", "artist": "Culture Club", "year": 1983}, {"id": 244, "title": "I Can't Help Myself (Sugar Pie, Honey Bunch)", "artist": "Four Tops", "year": 1965}, {"id": 245, "title": "Reach Out I'll Be There", "artist": "Four Tops", "year": 1966}, {"id": 246, "title": "Baby I Need Your Loving", "artist": "Four Tops", "year": 1964}, {"id": 247, "title": "It's The Same Old Song", "artist": "Four Tops", "year": 1965}, {"id": 248, "title": "Ain't No Woman (Like the One I've Got)", "artist": "Four Tops", "year": 1973}, {"id": 249, "title": "Baby Got Back", "artist": "Sir Mix-A-Lot", "year": 1992}, {"id": 250, "title": "Posse on Broadway", "artist": "Sir Mix-A-Lot", "year": 1988}, {"id": 251, "title": "Jump on It", "artist": "Sir Mix-A-Lot", "year": 1996}, {"id": 252, "title": "My Hooptie", "artist": "Sir Mix-A-Lot", "year": 1989}, {"id": 253, "title": "I Like Big Butts", "artist": "Sir Mix-A-Lot", "year": 1992}, {"id": 254, "title": "Fly Me To The Moon", "artist": "Frank Sinatra", "year": 1964}, {"id": 255, "title": "My Way", "artist": "Frank Sinatra", "year": 1969}, {"id": 256, "title": "That's Life", "artist": "Frank Sinatra", "year": 1966}, {"id": 257, "title": "New York, New York", "artist": "Frank Sinatra", "year": 1980}, {"id": 258, "title": "Come Fly With Me", "artist": "Frank Sinatra", "year": 1958}, {"id": 259, "title": "Blue Monday", "artist": "New Order", "year": 1983}, {"id": 260, "title": "Bizarre Love Triangle", "artist": "New Order", "year": 1986}, {"id": 261, "title": "Age of Consent", "artist": "New Order", "year": 1983}, {"id": 262, "title": "True Faith", "artist": "New Order", "year": 1987}, {"id": 263, "title": "Temptation", "artist": "New Order", "year": 1982}, {"id": 264, "title": "Zombie", "artist": "The Cranberries", "year": 1994}, {"id": 265, "title": "Linger", "artist": "The Cranberries", "year": 1993}, {"id": 266, "title": "Dreams", "artist": "The Cranberries", "year": 1992}, {"id": 267, "title": "Ode To My Family", "artist": "The Cranberries", "year": 1994}, {"id": 268, "title": "Just My Imagination", "artist": "The Cranberries", "year": 1999}, {"id": 269, "title": "Johnny B. Goode", "artist": "Chuck Berry", "year": 1958}, {"id": 270, "title": "You Never Can Tell", "artist": "Chuck Berry", "year": 1964}, {"id": 271, "title": "Run Rudolph Run", "artist": "Chuck Berry", "year": 1958}, {"id": 272, "title": "Roll Over Beethoven", "artist": "Chuck Berry", "year": 1956}, {"id": 273, "title": "Maybellene", "artist": "Chuck Berry", "year": 1955}, {"id": 274, "title": "Mirrors", "artist": "Justin Timberlake", "year": 2013}, {"id": 275, "title": "CAN'T STOP THE FEELING!", "artist": "Justin Timberlake", "year": 2016}, {"id": 276, "title": "Rock Your Body", "artist": "Justin Timberlake", "year": 2003}, {"id": 277, "title": "SexyBack", "artist": "Justin Timberlake", "year": 2006}, {"id": 278, "title": "Cry Me a River", "artist": "Justin Timberlake", "year": 2002}, {"id": 279, "title": "The Whole of the Moon", "artist": "The Waterboys", "year": 1985}, {"id": 280, "title": "Fisherman's Blues", "artist": "The Waterboys", "year": 1988}, {"id": 281, "title": "A Girl Called Johnny", "artist": "The Waterboys", "year": 1983}, {"id": 282, "title": "This Is the Sea", "artist": "The Waterboys", "year": 1985}, {"id": 283, "title": "Glastonbury Song", "artist": "The Waterboys", "year": 1993}, {"id": 284, "title": "Walk Like an Egyptian", "artist": "The Bangles", "year": 1986}, {"id": 285, "title": "Eternal Flame", "artist": "The Bangles", "year": 1989}, {"id": 286, "title": "Manic Monday", "artist": "The Bangles", "year": 1986}, {"id": 287, "title": "Hazy Shade of Winter", "artist": "The Bangles", "year": 1987}, {"id": 288, "title": "In Your Room", "artist": "The Bangles", "year": 1988}, {"id": 289, "title": "All About You", "artist": "McFly", "year": 2005}, {"id": 290, "title": "Obviously", "artist": "McFly", "year": 2004}, {"id": 291, "title": "5 Colours In Her Hair", "artist": "McFly", "year": 2004}, {"id": 292, "title": "Star Girl", "artist": "McFly", "year": 2006}, {"id": 293, "title": "It's All About You", "artist": "McFly", "year": 2005}, {"id": 294, "title": "1979", "artist": "The Smashing Pumpkins", "year": 1996}, {"id": 295, "title": "Bullet With Butterfly Wings", "artist": "The Smashing Pumpkins", "year": 1995}, {"id": 296, "title": "Tonight, Tonight", "artist": "The Smashing Pumpkins", "year": 1996}, {"id": 297, "title": "Today", "artist": "The Smashing Pumpkins", "year": 1993}, {"id": 298, "title": "Zero", "artist": "The Smashing Pumpkins", "year": 1996}, {"id": 299, "title": "Psycho Killer", "artist": "Talking Heads", "year": 1977}, {"id": 300, "title": "This Must Be the Place (Naive Melody)", "artist": "Talking Heads", "year": 1983}, {"id": 301, "title": "Once in a Lifetime", "artist": "Talking Heads", "year": 1981}, {"id": 302, "title": "Burning Down the House", "artist": "Talking Heads", "year": 1983}, {"id": 303, "title": "Road to Nowhere", "artist": "Talking Heads", "year": 1985}, {"id": 304, "title": "Rock Around The Clock", "artist": "Bill Haley & His Comets", "year": 1954}, {"id": 305, "title": "Shake, Rattle and Roll", "artist": "Bill Haley & His Comets", "year": 1954}, {"id": 306, "title": "See You Later, Alligator", "artist": "Bill Haley & His Comets", "year": 1955}, {"id": 307, "title": "Crazy Man, Crazy", "artist": "Bill Haley & His Comets", "year": 1953}, {"id": 308, "title": "Sweet Home Alabama", "artist": "Lynyrd Skynyrd", "year": 1974}, {"id": 309, "title": "Free Bird", "artist": "Lynyrd Skynyrd", "year": 1974}, {"id": 310, "title": "Simple Man", "artist": "Lynyrd Skynyrd", "year": 1973}, {"id": 311, "title": "Gimme Three Steps", "artist": "Lynyrd Skynyrd", "year": 1973}, {"id": 312, "title": "Tuesday's Gone", "artist": "Lynyrd Skynyrd", "year": 1973}, {"id": 313, "title": "Everybody Wants To Rule The World", "artist": "Tears For Fears", "year": 1985}, {"id": 314, "title": "Shout", "artist": "Tears For Fears", "year": 1984}, {"id": 315, "title": "Head Over Heels", "artist": "Tears For Fears", "year": 1985}, {"id": 316, "title": "Mad World", "artist": "Tears For Fears", "year": 1982}, {"id": 317, "title": "Pale Shelter", "artist": "Tears For Fears", "year": 1982}, {"id": 318, "title": "Yeah!", "artist": "USHER", "year": 2004}, {"id": 319, "title": "DJ Got Us Fallin' In Love", "artist": "USHER", "year": 2010}, {"id": 320, "title": "My Boo", "artist": "USHER", "year": 2004}, {"id": 321, "title": "Burn", "artist": "USHER", "year": 2004}, {"id": 322, "title": "Confessions Part II", "artist": "USHER", "year": 2004}, {"id": 323, "title": "Cruel Summer", "artist": "Taylor Swift", "year": 2019}, {"id": 324, "title": "Blank Space", "artist": "Taylor Swift", "year": 2014}, {"id": 325, "title": "Anti-Hero", "artist": "Taylor Swift", "year": 2022}, {"id": 326, "title": "Shake It Off", "artist": "Taylor Swift", "year": 2014}, {"id": 327, "title": "Love Story", "artist": "Taylor Swift", "year": 2008}, {"id": 328, "title": "Kiss from a Rose", "artist": "Seal", "year": 1994}, {"id": 329, "title": "Crazy", "artist": "Seal", "year": 1990}, {"id": 330, "title": "Fly Like an Eagle", "artist": "Seal", "year": 1996}, {"id": 331, "title": "Killer", "artist": "Seal", "year": 1990}, {"id": 332, "title": "Prayer for the Dying", "artist": "Seal", "year": 1994}, {"id": 333, "title": "Stayin' Alive", "artist": "Bee Gees", "year": 1977}, {"id": 334, "title": "Go Your Own Way", "artist": "Fleetwood Mac", "year": 1976}, {"id": 335, "title": "Billie Jean", "artist": "Michael Jackson", "year": 1983}, {"id": 336, "title": "September", "artist": "Earth, Wind & Fire", "year": 1978}, {"id": 337, "title": "I Will Survive", "artist": "Gloria Gaynor", "year": 1978}, {"id": 338, "title": "Running Up That Hill (A Deal with God)", "artist": "Kate Bush", "year": 1985}, {"id": 339, "title": "Love Will Tear Us Apart", "artist": "Joy Division", "year": 1980}, {"id": 340, "title": "I Wanna Dance with Somebody (Who Loves Me)", "artist": "Whitney Houston", "year": 1987}, {"id": 341, "title": "Take On Me", "artist": "a-ha", "year": 1984}, {"id": 342, "title": "Africa", "artist": "Toto", "year": 1982}, {"id": 343, "title": "Feel Good Inc.", "artist": "Gorillaz", "year": 2005}, {"id": 344, "title": "Kids", "artist": "MGMT", "year": 2008}, {"id": 345, "title": "The Less I Know The Better", "artist": "Tame Impala", "year": 2015}, {"id": 346, "title": "I Feel Love", "artist": "Donna Summer", "year": 1977}, {"id": 347, "title": "Paint It, Black", "artist": "The Rolling Stones", "year": 1966}, {"id": 348, "title": "Purple Rain", "artist": "Prince", "year": 1984}, {"id": 349, "title": "Enjoy the Silence", "artist": "Depeche Mode", "year": 1990}, {"id": 350, "title": "Buddy Holly", "artist": "Weezer", "year": 1994}];

    let currentSong = null;
    let html5QrCode = null;
    let scanning = false;

    const audio = document.getElementById('audio-player');
    const vinyl = document.getElementById('vinyl');
    const statusEl = document.getElementById('player-status');
    const btnPlay = document.getElementById('btn-play');
    const answerBox = document.getElementById('answer-box');

    function showView(name) {
      document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
      document.querySelectorAll('nav button').forEach(b => b.classList.remove('active'));
      document.getElementById('view-' + name).classList.add('active');
      document.getElementById('tab-' + name).classList.add('active');
      if (name === 'cards' && !document.getElementById('cards-output').innerHTML) renderCards();
      if (name === 'library') renderLibrary();
    }

    function loadSongById(id) {
      const song = SONGS.find(s => s.id === Number(id));
      if (!song) {
        statusEl.textContent = 'Song #' + id + ' not found.';
        return;
      }
      currentSong = song;
      audio.pause();
      audio.src = '';
      vinyl.classList.remove('spinning');
      vinyl.textContent = '#' + song.id;
      document.getElementById('player-badge').textContent = 'MYSTERY TRACK #' + song.id;
      btnPlay.textContent = 'Tap to Play Preview';
      answerBox.classList.remove('revealed');
      document.getElementById('ans-year').textContent = song.year;
      document.getElementById('ans-title').textContent = song.title;
      document.getElementById('ans-artist').textContent = song.artist;
      statusEl.textContent = 'Searching for 30s audio preview...';
      showView('player');
      fetchPreview(song);
    }

    async function fetchPreview(song) {
      try {
        const q = encodeURIComponent(song.title + ' ' + song.artist);
        const res = await fetch(`https://itunes.apple.com/search?term=${q}&entity=song&limit=1`);
        const data = await res.json();
        if (data.results && data.results.length && data.results[0].previewUrl) {
          audio.src = data.results[0].previewUrl;
          statusEl.textContent = 'Preview ready! Tap Play to start.';
        } else {
          statusEl.textContent = 'No preview found on iTunes for this track.';
        }
      } catch (e) {
        statusEl.textContent = 'Could not load preview (check internet connection).';
      }
    }

    function togglePlay() {
      if (!audio.src) {
        statusEl.textContent = currentSong ? 'Preview not available for this track.' : 'Scan a card or pick a song first.';
        return;
      }
      if (audio.paused) {
        audio.play().then(() => {
          vinyl.classList.add('spinning');
          btnPlay.textContent = 'Pause Preview';
        }).catch(() => {
          statusEl.textContent = 'Tap again to allow audio playback.';
        });
      } else {
        audio.pause();
        vinyl.classList.remove('spinning');
        btnPlay.textContent = 'Resume Preview';
      }
    }

    audio.addEventListener('ended', () => {
      vinyl.classList.remove('spinning');
      btnPlay.textContent = 'Replay Preview';
    });

    function toggleReveal() {
      if (!currentSong) return;
      answerBox.classList.toggle('revealed');
    }

    function toggleScanner() {
      const btn = document.getElementById('btn-scan');
      if (scanning) {
        html5QrCode.stop().then(() => {
          scanning = false;
          btn.textContent = 'Open Camera QR Scanner';
        });
        return;
      }
      html5QrCode = new Html5Qrcode("scanner-reader");
      html5QrCode.start(
        { facingMode: "environment" },
        { fps: 10, qrbox: 220 },
        (decodedText) => {
          let id = null;
          try {
            const u = new URL(decodedText);
            id = u.searchParams.get('play');
          } catch (_) {}
          if (id) {
            html5QrCode.stop().then(() => {
              scanning = false;
              btn.textContent = 'Open Camera QR Scanner';
              loadSongById(id);
            });
          }
        }
      ).then(() => {
        scanning = true;
        btn.textContent = 'Close Scanner';
      }).catch(() => {
        statusEl.textContent = 'Camera access denied or unavailable.';
      });
    }

    function renderCards() {
      const baseInput = document.getElementById('base-url');
      let baseUrl = baseInput.value.trim();
      if (!baseUrl) {
        baseUrl = window.location.origin + window.location.pathname;
        baseInput.value = baseUrl;
      }
      const start = Math.max(1, Number(document.getElementById('range-start').value) || 1);
      const end = Math.min(SONGS.length, Number(document.getElementById('range-end').value) || 18);
      const slice = SONGS.filter(s => s.id >= start && s.id <= end);
      const out = document.getElementById('cards-output');
      out.innerHTML = '';

      for (let i = 0; i < slice.length; i += 9) {
        const chunk = slice.slice(i, i + 9);
        const pageNum = Math.floor(i / 9) + 1;

        const frontTitle = document.createElement('div');
        frontTitle.className = 'sheet-title';
        frontTitle.textContent = `Sheet ${pageNum} — Front (QR Codes)`;
        out.appendChild(frontTitle);

        const frontGrid = document.createElement('div');
        frontGrid.className = 'cards-grid';
        chunk.forEach(song => {
          const card = document.createElement('div');
          card.className = 'card';
          const qrDiv = document.createElement('div');
          qrDiv.className = 'qr-box';
          card.appendChild(qrDiv);
          const num = document.createElement('div');
          num.className = 'card-num';
          num.textContent = '#' + song.id;
          card.appendChild(num);
          frontGrid.appendChild(card);

          const sep = baseUrl.includes('?') ? '&' : '?';
          new QRCode(qrDiv, {
            text: `${baseUrl}${sep}play=${song.id}`,
            width: 144,
            height: 144,
            correctLevel: QRCode.CorrectLevel.M
          });
        });
        out.appendChild(frontGrid);

        const backTitle = document.createElement('div');
        backTitle.className = 'sheet-title';
        backTitle.textContent = `Sheet ${pageNum} — Back (Mirrored for Double-Sided Print)`;
        out.appendChild(backTitle);

        const backGrid = document.createElement('div');
        backGrid.className = 'cards-grid';
        for (let r = 0; r < 3; r++) {
          const row = chunk.slice(r * 3, r * 3 + 3);
          if (!row.length) continue;
          while (row.length < 3) row.push(null);
          row.reverse().forEach(song => {
            const card = document.createElement('div');
            card.className = 'card back';
            if (song) {
              card.innerHTML = `<div class="card-year">${song.year}</div><div class="card-title">${song.title}</div><div class="card-artist">${song.artist}</div>`;
            } else {
              card.style.visibility = 'hidden';
            }
            backGrid.appendChild(card);
          });
        }
        out.appendChild(backGrid);
      }
    }

    function renderLibrary() {
      const q = document.getElementById('search-input').value.trim().toLowerCase();
      const body = document.getElementById('library-body');
      const filtered = SONGS.filter(s =>
        !q ||
        s.title.toLowerCase().includes(q) ||
        s.artist.toLowerCase().includes(q) ||
        String(s.year).includes(q) ||
        String(s.id) === q
      );
      body.innerHTML = filtered.map(s => `
        <tr>
          <td>${s.id}</td>
          <td><strong>${s.title}</strong></td>
          <td>${s.artist}</td>
          <td>${s.year}</td>
          <td><button class="btn btn-secondary btn-small" onclick="loadSongById(${s.id})">Play</button></td>
        </tr>
      `).join('');
    }

    function exportJSON() {
      downloadFile('hitster-songs-350.json', JSON.stringify(SONGS, null, 2), 'application/json');
    }

    function exportCSV() {
      const rows = [['id','title','artist','year'], ...SONGS.map(s => [s.id, `"${s.title.replace(/"/g,'""')}"`, `"${s.artist.replace(/"/g,'""')}"`, s.year])];
      downloadFile('hitster-songs-350.csv', rows.map(r => r.join(',')).join('\n'), 'text/csv');
    }

    function downloadFile(name, content, type) {
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([content], { type }));
      a.download = name;
      a.click();
    }

    // Auto-load song if ?play=ID is in URL
    const params = new URLSearchParams(window.location.search);
    if (params.has('play')) {
      loadSongById(params.get('play'));
    }
  </script>
</body>
</html>
