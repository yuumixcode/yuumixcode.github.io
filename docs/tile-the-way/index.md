---
title: "Tile the Way · 请在电脑上打开"
slug: tile-the-way
hide:
  - nav
---

<meta name="robots" content="noindex, nofollow, noarchive, nosnippet">

<style>
  .ttw-card{max-width:460px;margin:40px auto;background:var(--md-code-bg-color,#16213e);border-radius:20px;padding:40px 28px;text-align:center;box-shadow:0 20px 60px rgba(0,0,0,.25)}
  .ttw-card .logo{font-size:56px;line-height:1;margin-bottom:16px}
  .ttw-card h2{font-size:26px;letter-spacing:.5px;margin:0 0 6px}
  .ttw-card .sub{color:var(--md-default-faded-color,#9aa5b1);font-size:14px;margin-bottom:28px}
  .ttw-notice{background:rgba(233,69,96,.12);border:1px solid rgba(233,69,96,.4);border-radius:12px;padding:14px 16px;font-size:15px;line-height:1.6;margin-bottom:24px}
  .ttw-notice b{color:#e94560}
  a.ttw-play{display:block;background:#e94560;color:#fff;text-decoration:none;font-size:18px;font-weight:600;padding:16px 20px;border-radius:12px;margin-bottom:14px}
  a.ttw-play:hover{color:#fff;filter:brightness(1.1)}
  .ttw-urlbox{display:flex;gap:8px;margin-bottom:18px}
  .ttw-urlbox code{flex:1;background:rgba(0,0,0,.25);border-radius:10px;padding:10px 12px;font-size:12px;color:#7dd3fc;word-break:break-all;text-align:left}
  .ttw-copy{background:#0f3460;color:#eaeaea;border:none;border-radius:10px;padding:10px 14px;font-size:14px;cursor:pointer}
  .ttw-copy.done{background:#2e7d32}
  .ttw-tip{color:var(--md-default-faded-color,#9aa5b1);font-size:13px;line-height:1.7}
</style>

<div class="ttw-card">
  <div class="logo">🧩</div>
  <h2>Tile the Way</h2>
  <p class="sub">by yuumix · itch.io 网页 Demo</p>
  <div class="ttw-notice">⚠️ 这是一个<b>电脑端网页游戏</b>，<br>手机浏览器无法正常运行，请换到电脑上打开。</div>
  <a class="ttw-play" href="https://yuumixcode.itch.io/tile-the-way" rel="noopener">🖥️ 在电脑上打开此链接游玩</a>
  <div class="ttw-urlbox">
    <code id="ttw-u">https://yuumixcode.itch.io/tile-the-way</code>
    <button class="ttw-copy" id="ttw-c" onclick="ttwCp()">复制</button>
  </div>
  <p class="ttw-tip">手机上可先「复制链接」，再通过微信 / QQ 发送到电脑，<br>在电脑浏览器（Chrome / Edge）中打开即可直接游玩，无需下载。</p>
</div>

<script>
function ttwCp(){
  var t=document.getElementById("ttw-u").textContent.trim();
  var done=function(){var b=document.getElementById("ttw-c");b.textContent="已复制 ✓";b.classList.add("done");setTimeout(function(){b.textContent="复制";b.classList.remove("done");},2000);};
  if(navigator.clipboard&&window.isSecureContext){navigator.clipboard.writeText(t).then(done);}
  else{var i=document.createElement("textarea");i.value=t;document.body.appendChild(i);i.select();document.execCommand("copy");document.body.removeChild(i);done();}
}
</script>
