<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>بوابة مذاكرة الثانوية العامة</title>
  <style>
    body { font-family: Tahoma, Arial, sans-serif; background: #f4f6f8; margin: 0; padding: 20px; text-align: center; }
    h1 { color: #1f2937; margin-bottom: 8px; }
    p { color: #4b5563; margin-top: 0; margin-bottom: 16px; }
    .box { max-width: 720px; margin: 0 auto 12px; display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; }
    input { flex: 1; min-width: 220px; padding: 12px; border: 1px solid #cbd5e1; border-radius: 10px; font-size: 15px; }
    button { padding: 12px 20px; border: 0; border-radius: 10px; background: #2563eb; color: #fff; font-size: 16px; cursor: pointer; }
    .msg { color: #b91c1c; font-size: 14px; margin-bottom: 12px; min-height: 20px; }
    .player { max-width: 720px; margin: 0 auto 20px; aspect-ratio: 16 / 9; background: #000; border-radius: 12px; overflow: hidden; display: none; }
    iframe { width: 100%; height: 100%; border: 0; }
    .grid { max-width: 500px; margin: auto; display: grid; gap: 12px; }
    a { display: block; padding: 14px; border-radius: 10px; background: #0f766e; color: #fff; text-decoration: none; font-size: 17px; }
  </style>
</head>
<body>
  <h1>بوابة مذاكرة الثانوية العامة</h1>
  <p>الصق رابط درس أو قائمة تشغيل من يوتيوب وشغّله هنا</p>

  <div class="box">
    <input id="ytUrl" type="text" placeholder="الصق رابط يوتيوب هنا">
    <button onclick="playVideo()">تشغيل الدرس</button>
  </div>
  <div id="msg" class="msg"></div>

  <div id="playerBox" class="player">
    <iframe id="player" title="مشغل دروس يوتيوب"
      referrerpolicy="strict-origin-when-cross-origin"
      allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen></iframe>
  </div>

  <div class="grid">
    <a href="https://ekb.eg" target="_blank" rel="noopener noreferrer">بنك المعرفة المصري</a>
    <a href="https://moe.gov.eg" target="_blank" rel="noopener noreferrer">موقع وزارة التربية والتعليم</a>
  </div>

  <script>
    function playVideo() {
      var raw = document.getElementById('ytUrl').value.trim();
      var msg = document.getElementById('msg');
      var box = document.getElementById('playerBox');
      var frame = document.getElementById('player');
      var base = ['https:/', 'https://youtube-nocookie.com', 'embed', ''].join('/');
      msg.textContent = '';

      try {
        var u = new URL(raw);
        var listId = u.searchParams.get('list');
        var videoId = u.searchParams.get('v');
        if (!videoId && u.hostname.includes('youtu.be')) {
          videoId = u.pathname.replace(/^\/+/, '').split('/')[0];
        }
        if (!videoId && u.pathname.startsWith('/shorts/')) {
          videoId = u.pathname.split('/')[2];
        }
        if (!videoId && u.pathname.startsWith('/live/')) {
          videoId = u.pathname.split('/')[2];
        }

        if (listId && !videoId) {
          frame.src = base + 'videoseries?list=' + encodeURIComponent(listId) + '&rel=0';
        } else if (videoId) {
          var extra = listId ? '&list=' + encodeURIComponent(listId) : '';
          frame.src = base + encodeURIComponent(videoId) + '?rel=0' + extra;
        } else {
          msg.textContent = 'اكتب رابط فيديو أو قائمة تشغيل يوتيوب صحيح.';
          return;
        }
        box.style.display = 'block';
      } catch (e) {
        msg.textContent = 'اكتب رابط يوتيوب كامل يبدأ بـ https://';
      }
    }
  </script>
</body>
</html>
