<!doctype html>
<html lang="uz"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@900&display=swap" rel="stylesheet"><title>Shahriyor OS — Portfolio</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui,"Segoe UI",Arial,sans-serif;height:100vh;height:100dvh;overflow:hidden;color:#111827;background:linear-gradient(145deg,#0f2a4a,#1d6a86 55%,#e7a46a)}
body.b{background:linear-gradient(145deg,#12081f,#4b1d6b 55%,#d1496b)}
body.c{background:linear-gradient(145deg,#04140f,#0f4d3a 55%,#9ccf6a)}
button{font:inherit;cursor:pointer;border:0;background:none;color:inherit}
a{color:#1d4ed8}
#icons{position:absolute;inset:12px 12px 64px;display:flex;flex-direction:column;flex-wrap:wrap;align-content:flex-start;gap:8px}
.ic{width:88px;color:#fff;text-align:center;font-size:.8rem;padding:8px 2px;border-radius:8px;text-shadow:0 1px 3px #000}
.ic span{display:block;font-size:2.4rem}
.ic:hover,.ic:focus-visible{background:rgba(255,255,255,.18)}
.win{position:absolute;display:none;flex-direction:column;width:min(480px,calc(100vw - 20px));max-height:calc(100dvh - 76px);background:#f8fafc;border-radius:10px;box-shadow:0 18px 50px rgba(0,0,0,.45);overflow:hidden}
.win.open{display:flex}
.bar{display:flex;justify-content:space-between;align-items:center;padding:6px 6px 6px 14px;background:#1f2937;color:#fff;font-weight:600;cursor:move;touch-action:none;user-select:none}
.bar button{width:32px;height:28px;border-radius:6px}
.bar button:hover{background:#dc2626}
.body{padding:18px;overflow:auto;line-height:1.6}
.body h3{margin:0 0 8px}.body p{margin-bottom:10px}
.item{display:flex;gap:12px;align-items:center;padding:12px;border:1px solid #e2e8f0;border-radius:8px;margin-bottom:8px;background:#fff;text-decoration:none;color:inherit;overflow-wrap:anywhere}
a.item:hover{border-color:#2563eb}
.item i{font-size:1.8rem;font-style:normal}
.item small{display:block;color:#64748b}
.sw{display:flex;gap:10px}.sw button{padding:10px 16px;border-radius:8px;color:#fff}
#task{position:absolute;left:0;right:0;bottom:0;height:52px;display:flex;align-items:center;gap:6px;padding:0 8px;background:rgba(15,23,42,.88);color:#fff;z-index:9999}
#start{background:#2563eb;padding:7px 14px;border-radius:8px;font-weight:700}
#tabs{flex:1;display:flex;gap:4px;overflow:auto}
#tabs button{padding:6px 10px;border-radius:6px;background:rgba(255,255,255,.12);white-space:nowrap;font-size:.85rem}
#clock{font-size:.85rem;padding:0 4px}
#menu{position:absolute;left:8px;bottom:60px;width:230px;background:#0f172a;color:#fff;border-radius:10px;padding:8px;display:none;z-index:9999}
#menu.open{display:block}
#menu button{display:block;width:100%;text-align:left;padding:10px;border-radius:6px}
#menu button:hover{background:#1e293b}
.ic img{display:block;width:52px;height:52px;margin:0 auto 4px;filter:drop-shadow(0 3px 5px rgba(0,0,0,.4))}
.mi{width:18px;height:18px;vertical-align:-4px}.pi{width:40px;height:40px}
.ic{width:84px}#menu{max-height:calc(100dvh - 76px);overflow:auto}
.act{background:#2563eb;color:#fff;padding:6px 12px;border-radius:6px}
.body input:not([type=color]),textarea{width:100%;font:inherit;padding:8px;border:1px solid #cbd5e1;border-radius:6px}
textarea{height:220px;resize:vertical}
canvas{display:block;max-width:100%;margin:auto;border:1px solid #cbd5e1;border-radius:6px;background:#fff;touch-action:none}
#out{height:200px;overflow:auto;background:#030712;color:#4ade80;font:14px monospace;padding:10px;white-space:pre-wrap;border-radius:6px;margin-bottom:8px}
#keys,#days{display:grid;gap:6px;margin-top:8px;text-align:center}#keys{grid-template-columns:repeat(4,1fr)}#keys button{padding:12px;background:#e2e8f0;border-radius:6px}
#days{grid-template-columns:repeat(7,1fr)}.today{background:#2563eb;color:#fff;border-radius:6px}
#board{display:grid;grid-template-columns:repeat(3,72px);gap:6px;justify-content:center}#board button{height:72px;font-size:2rem;background:#e2e8f0;border-radius:8px}
#dpad{text-align:center;margin-top:8px}#dpad button{min-width:52px;margin:2px}
#tray{display:flex;align-items:center}#tray button{padding:5px 6px;border-radius:6px;min-height:36px;font-size:.75rem}#tray button:hover{background:rgba(255,255,255,.15)}
#clock{white-space:pre;line-height:1.3;text-align:center}#tabs{min-width:0}
#pop{position:absolute;right:8px;bottom:60px;width:250px;max-height:60dvh;overflow:auto;padding:14px;background:#0f172a;color:#fff;border-radius:10px;display:none;z-index:9999;white-space:pre-line;font-size:.9rem}#pop.open{display:block}#pop input{width:100%}
#nav{display:flex;gap:6px}#nav input{flex:1;min-width:0}#marks{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0}#frame{width:100%;height:min(380px,50dvh);border:1px solid #cbd5e1;background:#fff;border-radius:6px}
.win.wide{width:min(760px,calc(100vw - 20px))}
@media(max-width:560px){#tabs button{font-size:0}#tabs .mi{width:22px;height:22px}#start{padding:7px 8px}#tray button{padding:4px 3px}}
#code{height:150px;font:13px monospace}#preview{width:100%;height:150px;border:1px solid #cbd5e1;border-radius:6px;background:#fff}
#mplay iframe{width:100%;aspect-ratio:16/9;border:0;border-radius:8px}#audio{width:100%}#ytform{display:flex;gap:6px;margin-bottom:12px}
.line{display:flex;gap:8px;align-items:center;justify-content:space-between;padding:8px 10px;margin-bottom:6px;background:#fff;border:1px solid #e2e8f0;border-radius:8px;text-align:left;width:100%;color:inherit;text-decoration:none}
#title{position:absolute;right:24px;left:24px;bottom:84px;text-align:right;color:#fff;font-size:clamp(1.6rem,5vw,3.6rem);font-weight:800;line-height:1.1;text-shadow:0 3px 14px rgba(0,0,0,.45);pointer-events:none}
#icons{overflow:auto}
@media(max-width:560px){#title{text-align:center;bottom:68px;font-size:1.5rem}#icons{bottom:112px}}
.sub{display:block}.big{display:none}
body.m{background:#000}
body.m #title{top:0;bottom:52px;display:flex;flex-direction:column;justify-content:center;align-items:center;text-shadow:none;text-align:left}
body.m .big{display:block;font:900 clamp(4rem,13vw,10rem)/.92 Montserrat,"Arial Black",Inter,sans-serif;letter-spacing:-.02em}
body.m .sub{font-size:clamp(.8rem,1.6vw,1.1rem);letter-spacing:.3em;text-transform:uppercase;margin-top:22px;font-weight:600;color:#a3a3a3}
@media(max-width:560px){body.m #title{top:auto;bottom:68px}body.m .big{font-size:2.6rem}body.m .sub{margin-top:8px;font-size:.7rem}body.m #icons{bottom:200px}}
#video{width:100%;aspect-ratio:4/3;background:#000;border-radius:8px;transform:scaleX(-1)}
#photos{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}#photos img{width:100%;border-radius:6px;display:block}#photos a{font-size:.8rem;text-align:center}
#player{width:100%;max-height:45dvh;background:#000;border-radius:8px;margin-bottom:8px}
#vframe iframe{width:100%;aspect-ratio:16/9;border:0;border-radius:8px;margin-top:10px}
.body h3:not(:first-child){margin-top:14px}
</style></head><body class="m">
<h1 id="title"><span class="big">DO<br>MORE.</span><span class="sub">Baxtiyorov Portfoliosi</span></h1>
<div id="icons"></div>

<template data-id="about" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiM2MGE1ZmEiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMxZDRlZDgiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjMyIiBjeT0iMjMiIHI9IjkiLz48cGF0aCBkPSJNMTYgNTBjMi0yMCAzMC0yMCAzMiAwIi8+PC9nPjwvc3ZnPg==" data-title="Men haqimda"><h3>Salom! Men Baxtiyorov Shahriyor</h3><p>Veb-saytlar, Telegram botlar, sun'iy intellekt va dizayn bilan shug'ullanaman. Bu portfolio ham shunchaki sahifa emas: uni kompyuter ish stoli ko'rinishida qildim, ilovalarni ochib ko'ring.</p><h3>Nima qilaman</h3><p><b>Veb-sayt:</b> HTML, CSS va JavaScript yordamida kompyuter va telefonga mos sahifalar.</p><p><b>Telegram bot:</b> menyu, tugmalar va avtomatik javoblar.</p><p><b>Dizayn:</b> ranglar, shriftlar va joylashuvni tanlash.</p><p><b>AI:</b> sun'iy intellekt vositalaridan ishda foydalanish.</p><h3>Loyihalarim</h3><p>Vemo Market, Erty Play va birinchi portfolio saytim. Hammasi "Loyihalar" ilovasida.</p><h3>Maqsadim</h3><p>Bilimimni oshirib, odamlarga foydali va qulay mahsulotlar yaratish.</p><h3>Qanday ishlayman</h3><p>Avval g'oyani aniqlayman, keyin dizayn qilaman, kod yozaman, tekshiraman va xatolarini tuzataman.</p><h3>Bog'lanish</h3><p>Telegram: @baxtiyorov_lvl<br>Instagram: baxtiyorov.1v1</p></template>

<template data-id="works" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmYmJmMjQiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiNkOTc3MDYiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xMyAyMGgxNGw1IDZoMTl2MjNIMTN6Ii8+PC9nPjwvc3ZnPg==" data-title="Loyihalar">
<a class="item" href="https://vemo-market7.vercel.app" target="_blank" rel="noopener"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmYmJmMjQiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiNkOTc3MDYiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xMyAyMGgxNGw1IDZoMTl2MjNIMTN6Ii8+PC9nPjwvc3ZnPg==" alt=""><div><b>Vemo Market</b><small>vemo-market7.vercel.app</small></div></a>
<a class="item" href="https://erty-play.vercel.app" target="_blank" rel="noopener"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNhM2U2MzUiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMzZjYyMTIiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xNCA0NmgyMFYzMkgyMlYxOGgyNyIvPjxjaXJjbGUgY3g9IjQ5IiBjeT0iMTgiIHI9IjMiLz48L2c+PC9zdmc+" alt=""><div><b>Erty Play</b><small>erty-play.vercel.app</small></div></a>
<a class="item" href="https://baxtiyorov-portfolia.vercel.app" target="_blank" rel="noopener"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiM2MGE1ZmEiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMxZDRlZDgiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjMyIiBjeT0iMjMiIHI9IjkiLz48cGF0aCBkPSJNMTYgNTBjMi0yMCAzMC0yMCAzMiAwIi8+PC9nPjwvc3ZnPg==" alt=""><div><b>Birinchi portfolio</b><small>baxtiyorov-portfolia.vercel.app</small></div></a></template>

<template data-id="skills" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNhNzhiZmEiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiM2ZDI4ZDkiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yMyAyMCAxMSAzMmwxMiAxMk00MSAyMGwxMiAxMi0xMiAxMk0zNiAxNmwtOCAzMiIvPjwvZz48L3N2Zz4=" data-title="Ko'nikmalar">
<div class="item"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNhNzhiZmEiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiM2ZDI4ZDkiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yMyAyMCAxMSAzMmwxMiAxMk00MSAyMGwxMiAxMi0xMiAxMk0zNiAxNmwtOCAzMiIvPjwvZz48L3N2Zz4=" alt=""><div><b>HTML, CSS, JavaScript</b><small>Moslashuvchan veb-saytlar</small></div></div>
<div class="item"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiMzNGQzOTkiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMwNDc4NTciLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjEyIiB5PSIxOCIgd2lkdGg9IjQwIiBoZWlnaHQ9IjI4IiByeD0iNCIvPjxwYXRoIGQ9Im0xNCAyMSAxOCAxNSAxOC0xNSIvPjwvZz48L3N2Zz4=" alt=""><div><b>Telegram bot</b><small>Menyu va avtomatik javoblar</small></div></div>
<div class="item"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiMzNzQxNTEiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMwMzA3MTIiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Im0xNSAyMSAxMSAxMS0xMSAxMU0zMiA0NWgxNyIvPjwvZz48L3N2Zz4=" alt=""><div><b>AI</b><small>Sun'iy intellekt vositalari</small></div></div>
<div class="item"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmNDcyYjYiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiM3YzNhZWQiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik01MCAxMyAyOCAzNk0yNiAzN2MtOSAwLTYgMTEtMTQgMTMgOCA1IDIyIDIgMTktOCIvPjwvZz48L3N2Zz4=" alt=""><div><b>Dizayn</b><small>Rang, shrift va joylashuv</small></div></div></template>

<template data-id="contact" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiMzNGQzOTkiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMwNDc4NTciLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjEyIiB5PSIxOCIgd2lkdGg9IjQwIiBoZWlnaHQ9IjI4IiByeD0iNCIvPjxwYXRoIGQ9Im0xNCAyMSAxOCAxNSAxOC0xNSIvPjwvZz48L3N2Zz4=" data-title="Aloqa">
<a class="item" href="https://t.me/baxtiyorov_lvl" target="_blank" rel="noopener"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiMzNGQzOTkiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMwNDc4NTciLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjEyIiB5PSIxOCIgd2lkdGg9IjQwIiBoZWlnaHQ9IjI4IiByeD0iNCIvPjxwYXRoIGQ9Im0xNCAyMSAxOCAxNSAxOC0xNSIvPjwvZz48L3N2Zz4=" alt=""><div><b>Telegram</b><small>@baxtiyorov_lvl</small></div></a>
<a class="item" href="https://instagram.com/baxtiyorov.1v1" target="_blank" rel="noopener"><img class="pi" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmNDcyYjYiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiM3YzNhZWQiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik01MCAxMyAyOCAzNk0yNiAzN2MtOSAwLTYgMTEtMTQgMTMgOCA1IDIyIDIgMTktOCIvPjwvZz48L3N2Zz4=" alt=""><div><b>Instagram</b><small>baxtiyorov.1v1</small></div></a></template>

<template data-id="set" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiM5NGEzYjgiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiM0NzU1NjkiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xNCAyMWgzNk0xNCAzMmgzNk0xNCA0M2gzNiIvPjxjaXJjbGUgY3g9IjI0IiBjeT0iMjEiIHI9IjQiIGZpbGw9IiM0NzU1NjkiLz48Y2lyY2xlIGN4PSI0MiIgY3k9IjMyIiByPSI0IiBmaWxsPSIjNDc1NTY5Ii8+PGNpcmNsZSBjeD0iMjkiIGN5PSI0MyIgcj0iNCIgZmlsbD0iIzQ3NTU2OSIvPjwvZz48L3N2Zz4=" data-title="Sozlamalar">
<p>Fon rangini tanlang:</p>
<div class="sw" style="flex-wrap:wrap"><button style="background:#000" data-bg="m">DO MORE</button><button style="background:#1d6a86" data-bg="">Okean</button><button style="background:#4b1d6b" data-bg="b">Tun</button><button style="background:#0f4d3a" data-bg="c">O'rmon</button></div></template>

<template data-id="term" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiMzNzQxNTEiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMwMzA3MTIiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Im0xNSAyMSAxMSAxMS0xMSAxMU0zMiA0NWgxNyIvPjwvZz48L3N2Zz4=" data-title="Terminal"><div id="out">Buyruq yozing: help</div><input id="cmd" aria-label="Buyruq" autocomplete="off" autocapitalize="off"></template>
<template data-id="calc" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmYjcxODUiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiNiZTEyM2MiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjE2IiB5PSIxMSIgd2lkdGg9IjMyIiBoZWlnaHQ9IjQyIiByeD0iNSIvPjxwYXRoIGQ9Ik0yMyAyMWgxOE0yNCAzM2guMU0zMiAzM2guMU00MCAzM2guMU0yNCA0M2guMU0zMiA0M2guMU00MCA0M2guMSIvPjwvZz48L3N2Zz4=" data-title="Kalkulyator"><input id="scr" readonly value="0" aria-label="Natija"><div id="keys"></div></template>
<template data-id="notes" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmZGUwNDciLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiNjYThhMDQiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjE2IiB5PSIxMSIgd2lkdGg9IjMyIiBoZWlnaHQ9IjQyIiByeD0iNCIvPjxwYXRoIGQ9Ik0yMyAyM2gxOE0yMyAzMmgxOE0yMyA0MWgxMSIvPjwvZz48L3N2Zz4=" data-title="Bloknot"><textarea id="note" aria-label="Eslatma" placeholder="Eslatma yozing..."></textarea><p><button class="act" id="savenote">Fayl qilib saqlash</button></p></template>
<template data-id="paint" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmNDcyYjYiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiM3YzNhZWQiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik01MCAxMyAyOCAzNk0yNiAzN2MtOSAwLTYgMTEtMTQgMTMgOCA1IDIyIDIgMTktOCIvPjwvZz48L3N2Zz4=" data-title="Rasm chizish"><p><input type="color" id="col" value="#2563eb" aria-label="Rang"> <button class="act" id="wipe">Tozalash</button></p><canvas id="pad" width="440" height="280"></canvas></template>
<template data-id="snake" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNhM2U2MzUiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMzZjYyMTIiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xNCA0NmgyMFYzMkgyMlYxOGgyNyIvPjxjaXJjbGUgY3g9IjQ5IiBjeT0iMTgiIHI9IjMiLz48L2c+PC9zdmc+" data-title="Ilon o'yini"><p>Ochko: <b id="score">0</b> <button class="act" id="go">Boshlash</button></p><canvas id="sn" width="300" height="300"></canvas><div id="dpad"><button class="act" data-d="0,-1">▲</button><div><button class="act" data-d="-1,0">◀</button><button class="act" data-d="0,1">▼</button><button class="act" data-d="1,0">▶</button></div></div></template>
<template data-id="xo" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiMyMmQzZWUiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiMwZTc0OTAiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Im0xMiAyMiAxNiAyME0yOCAyMiAxMiA0MiIvPjxjaXJjbGUgY3g9IjQzIiBjeT0iMzIiIHI9IjEwIi8+PC9nPjwvc3ZnPg==" data-title="X va O"><p id="st">Navbat: X</p><div id="board"></div><p><button class="act" id="again">Qaytadan</button></p></template>
<template data-id="cal" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJnIiB4Mj0iMCIgeTI9IjEiPjxzdG9wIHN0b3AtY29sb3I9IiNmODcxNzEiLz48c3RvcCBvZmZzZXQ9IjEiIHN0b3AtY29sb3I9IiNiOTFjMWMiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHJ4PSIxNSIgZmlsbD0idXJsKCNnKSIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjEzIiB5PSIxNiIgd2lkdGg9IjM4IiBoZWlnaHQ9IjM1IiByeD0iNSIvPjxwYXRoIGQ9Ik0xMyAyN2gzOE0yMyAxMXYxME00MSAxMXYxME0yMyAzN2guMU0zMiAzN2guMU00MSAzN2guMSIvPjwvZz48L3N2Zz4=" data-title="Taqvim"><h3 id="mon"></h3><div id="days"></div></template>
<template data-id="web" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiMwMjg0YzciLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCI+PGNpcmNsZSBjeD0iMzIiIGN5PSIzMiIgcj0iMjAiLz48ZWxsaXBzZSBjeD0iMzIiIGN5PSIzMiIgcng9IjkiIHJ5PSIyMCIvPjxwYXRoIGQ9Ik0xMiAzMmg0MCIvPjwvZz48L3N2Zz4=" data-title="Brauzer"><form id="nav"><button type="button" class="act" id="back" aria-label="Orqaga">←</button><input id="url" aria-label="Manzil yoki qidiruv" placeholder="Manzil yoki qidiruv"><button class="act">O'tish</button></form>
<p id="marks"></p><p><small>Sayt bo'sh ko'rinsa, u ichki oynada ochilishni taqiqlagan. <a id="ext" target="_blank" rel="noopener">Yangi varaqda ochish ↗</a></small></p><iframe id="frame" title="Brauzer oynasi" sandbox="allow-scripts allow-same-origin allow-forms allow-popups"></iframe></template>
<template data-id="bin" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiM2NDc0OGIiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTYgMjBoMzJNMjYgMjB2LTZoMTJ2Nk0yMCAyMGwzIDMyaDE4bDMtMzJNMjggMjh2MTZNMzYgMjh2MTYiLz48L2c+PC9zdmc+" data-title="Savatcha"><div id="trash"></div><p><button class="act" id="empty">Savatchani tozalash</button></p></template>
<template data-id="files" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiMwZDk0ODgiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTggMTBoMjBsMTAgMTB2MzRIMTh6TTM3IDExdjExaDExTTI1IDM0aDE2TTI1IDQzaDE2Ii8+PC9nPjwvc3ZnPg==" data-title="Fayllar"><div id="list"></div></template>
<template data-id="dev" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiM0MzM4Y2EiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIxMCIgeT0iMTQiIHdpZHRoPSI0NCIgaGVpZ2h0PSIzNiIgcng9IjUiLz48cGF0aCBkPSJtMjIgMjYtNiA2IDYgNk00MiAyNmw2IDYtNiA2TTM2IDI0bC04IDE2Ii8+PC9nPjwvc3ZnPg==" data-title="Dasturlovchi"><textarea id="code" spellcheck="false" aria-label="Kod"></textarea><p><button class="act" id="runcode">Ishga tushirish</button> <button class="act" id="savecode">Saqlash</button></p><iframe id="preview" title="Natija" sandbox="allow-scripts"></iframe></template>
<template data-id="music" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiNkYjI3NzciLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMjYgNDZWMThsMjItNXYyOCIvPjxjaXJjbGUgY3g9IjIwIiBjeT0iNDYiIHI9IjYiLz48Y2lyY2xlIGN4PSI0MiIgY3k9IjQxIiByPSI2Ii8+PC9nPjwvc3ZnPg==" data-title="Musiqa"><div id="mplay"></div><h3>O'zbek qo'shiqlari</h3><div id="songs"></div><h3>Jahon qo'shiqlari</h3><div id="gsongs"></div><p><b>O'z qurilmangizdagi musiqa:</b><br><input type="file" id="mfile" accept="audio/*" multiple></p><audio id="audio" controls hidden></audio></template>
<template data-id="yt" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiNkYzI2MjYiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIxMCIgeT0iMTciIHdpZHRoPSI0NCIgaGVpZ2h0PSIzMCIgcng9IjkiLz48cGF0aCBkPSJtMjggMjUgMTIgNy0xMiA3eiIgZmlsbD0iI2ZmZiIvPjwvZz48L3N2Zz4=" data-title="YouTube"><form id="ytform"><input id="ytq" aria-label="YouTube qidiruv" placeholder="YouTube'dan qidirish"><button class="act">Qidirish</button></form><h3>Jahon seriallari</h3><div id="gserials"></div><h3>O'zbek seriallari</h3><p><small>Bosilsa, YouTube qidiruvi yangi varaqda ochiladi.</small></p><div id="serials"></div></template>
<template data-id="world" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiNlYTU4MGMiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIj48Y2lyY2xlIGN4PSIzMiIgY3k9IjMyIiByPSIyMCIvPjxwYXRoIGQ9Ik0zMiAxOXYxM2w5IDYiLz48L2c+PC9zdmc+" data-title="Dunyo soati"><div id="zones"></div></template>
<template data-id="camera" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiM1MjUyNWIiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PHBhdGggZD0iTTExIDIyaDExbDUtN2gxMGw1IDdoMTF2MjdIMTF6Ii8+PGNpcmNsZSBjeD0iMzIiIGN5PSIzNSIgcj0iOCIvPjwvZz48L3N2Zz4=" data-title="Kamera"><video id="video" autoplay playsinline muted></video>
<p><button class="act" id="camon">Kamerani yoqish</button> <button class="act" id="shot">Rasmga olish</button> <button class="act" id="camoff">O'chirish</button></p>
<p id="camst"><small>Rasmlar faqat qurilmangizda qoladi, hech qayerga yuborilmaydi.</small></p><div id="photos"></div></template>
<template data-id="video" data-icon="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+PHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTUiIGZpbGw9IiM3YzNhZWQiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PHJlY3QgeD0iMTEiIHk9IjE0IiB3aWR0aD0iNDIiIGhlaWdodD0iMzYiIHJ4PSI1Ii8+PHBhdGggZD0ibTI3IDI0IDEzIDgtMTMgOHoiIGZpbGw9IiNmZmYiLz48L2c+PC9zdmc+" data-title="Video"><p><b>Qurilmangizdagi videoni tanlang:</b><br><input type="file" id="vfile" accept="video/*" multiple></p>
<div id="vlist"></div><video id="player" controls playsinline hidden></video><p id="vst"></p>
<p><b>Yoki YouTube havolasini qo'ying:</b></p><form id="vform" style="display:flex;gap:6px"><input id="vurl" aria-label="YouTube havolasi" placeholder="https://youtu.be/..."><button class="act">Ochish</button></form><div id="vframe"></div></template>
<div id="menu"></div>
<div id="task"><button id="start">Start</button><div id="tabs"></div><div id="tray"><button id="eye" aria-label="Ikonkalarni yashirish"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d='M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z'/><circle cx='12' cy='12' r='3'/></svg></button><button id="net" aria-label="Internet"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x='3' y='4' width='18' height='12' rx='1'/><path d='M8 21h8M12 16v5'/></svg></button><button id="vol" aria-label="Ovoz"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d='M4 9v6h4l5 4V5L8 9zM16 9a4 4 0 0 1 0 6M19 6a8 8 0 0 1 0 12'/></svg></button><button id="lang" aria-label="Til">ENG</button><button id="clock" aria-label="Taqvim"></button><button id="bell" aria-label="Bildirishnomalar"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d='M4 4h16v12H11l-5 4v-4H4z'/></svg></button></div><div id="pop" role="status"></div></div>
<script>
const $=s=>document.querySelector(s), wins={}; let z=1, n=0;
const el=(tag,cls,html)=>{const e=document.createElement(tag);e.className=cls;e.innerHTML=html;return e};
document.querySelectorAll('template').forEach(t=>{
  const {id,icon,title}=t.dataset;
  const w=el('div','win',`<div class="bar"><span><img class="mi" src="${icon}" alt=""> ${title}</span><button aria-label="Yopish">✕</button></div><div class="body">${t.innerHTML}</div>`);
  document.body.append(w); wins[id]={w,title,icon};
  w.addEventListener('pointerdown',()=>w.style.zIndex=++z);
  w.querySelector('.bar button').onclick=()=>{w.classList.remove('open');tabs()};
  const bar=w.querySelector('.bar');
  bar.onpointerdown=e=>{
    if(e.target.tagName==='BUTTON')return;
    const dx=e.clientX-w.offsetLeft, dy=e.clientY-w.offsetTop;
    bar.setPointerCapture(e.pointerId);
    bar.onpointermove=m=>{
      w.style.left=Math.min(Math.max(m.clientX-dx,60-w.offsetWidth),innerWidth-60)+'px';
      w.style.top=Math.min(Math.max(m.clientY-dy,0),innerHeight-92)+'px';
    };
    bar.onpointerup=bar.onpointercancel=()=>bar.onpointermove=null;
  };
  const ic=el('button','ic',`<img src="${icon}" alt="">${title}`); ic.onclick=()=>open(id); $('#icons').append(ic);
  const m=el('button','',`<img class="mi" src="${icon}" alt=""> ${title}`); m.onclick=()=>open(id); $('#menu').append(m);
});
function open(id){
  const {w}=wins[id];
  if(!w.classList.contains('open')){
    w.classList.add('open');
    const o=(n++%5)*24;
    w.style.left=Math.max(10,Math.min((innerWidth-w.offsetWidth)/2+o-48,innerWidth-w.offsetWidth-10))+'px';
    w.style.top=Math.max(10,Math.min(40+o,innerHeight-w.offsetHeight-62))+'px';
  }
  w.style.zIndex=++z; $('#menu').classList.remove('open'); tabs();
}
function tabs(){
  $('#tabs').innerHTML='';
  for(const id in wins) if(wins[id].w.classList.contains('open')){
    const b=el('button','',`<img class="mi" src="${wins[id].icon}" alt=""> ${wins[id].title}`); b.onclick=()=>open(id); $('#tabs').append(b);
  }
}
$('#start').onclick=()=>$('#menu').classList.toggle('open');
document.querySelectorAll('[data-bg]').forEach(b=>b.onclick=()=>document.body.className=b.dataset.bg);
const tick=()=>$('#clock').textContent=new Date().toLocaleTimeString('en-GB',{hour:'2-digit',minute:'2-digit'})+'\n'+new Date().toLocaleDateString('ru-RU');
tick(); setInterval(tick,1000);
// Terminal
const cmds={help:'help, about, skills, projects, contact, date, clear',about:'Baxtiyorov Shahriyor',skills:'HTML, CSS, JavaScript, Telegram bot, AI, dizayn',projects:'vemo-market7.vercel.app\nerty-play.vercel.app\nbaxtiyorov-portfolia.vercel.app',contact:'Telegram: @baxtiyorov_lvl\nInstagram: baxtiyorov.1v1'};
$('#cmd').onkeydown=e=>{if(e.key!=='Enter')return;const c=e.target.value.trim().toLowerCase();e.target.value='';const o=$('#out');
 if(c==='clear'){o.textContent='';return}o.textContent+='\n> '+c+'\n'+(c==='date'?new Date().toLocaleDateString('en-GB'):Object.hasOwn(cmds,c)?cmds[c]:"Noma'lum buyruq. help yozing");o.scrollTop=o.scrollHeight};
// Calculator
let ex='';for(const k of ['C','(',')','/','7','8','9','*','4','5','6','-','1','2','3','+','0','.','⌫','=']){const b=el('button','',k);$('#keys').append(b);b.onclick=()=>{
 if(k==='C')ex='';else if(k==='⌫')ex=ex.slice(0,-1);else if(k==='='){try{const r=Function('return '+ex)();ex=Number.isFinite(r)?String(+r.toFixed(10)):''}catch{$('#scr').value='Xato';ex='';return}}else ex+=k;$('#scr').value=ex||'0'}}
// Notes
try{$('#note').value=localStorage.getItem('note')||''}catch{}
$('#note').oninput=e=>{try{localStorage.setItem('note',e.target.value)}catch{}};
// Paint
const pad=$('#pad'),p=pad.getContext('2d');let draw=false;
const pos=e=>{const r=pad.getBoundingClientRect();return[(e.clientX-r.left)*pad.width/r.width,(e.clientY-r.top)*pad.height/r.height]};
pad.onpointerdown=e=>{draw=true;pad.setPointerCapture(e.pointerId);p.beginPath();p.moveTo(...pos(e))};
pad.onpointermove=e=>{if(!draw)return;p.strokeStyle=$('#col').value;p.lineWidth=4;p.lineCap='round';p.lineTo(...pos(e));p.stroke()};
pad.onpointerup=pad.onpointercancel=()=>draw=false;$('#wipe').onclick=()=>p.clearRect(0,0,pad.width,pad.height);
// Snake
const g=$('#sn').getContext('2d');let body,dir,next,food,timer;
const spot=()=>{let f;do f=[Math.random()*15|0,Math.random()*15|0];while(body.some(b=>b+''===f+''));return f};
function paintSnake(){g.clearRect(0,0,300,300);g.fillStyle='#dc2626';g.fillRect(food[0]*20+2,food[1]*20+2,16,16);g.fillStyle='#16a34a';body.forEach(b=>g.fillRect(b[0]*20+1,b[1]*20+1,18,18))}
function step(){if(!wins.snake.w.classList.contains('open'))return clearInterval(timer);dir=next;const h=[body[0][0]+dir[0],body[0][1]+dir[1]];
 if(h[0]<0||h[1]<0||h[0]>14||h[1]>14||body.slice(0,-1).some(b=>b+''===h+'')){clearInterval(timer);$('#go').textContent='Qayta o\'ynash';return}
 body.unshift(h);if(h+''===food+''){food=spot();$('#score').textContent=body.length-3}else body.pop();paintSnake()}
$('#go').onclick=()=>{clearInterval(timer);body=[[7,7],[6,7],[5,7]];dir=next=[1,0];food=spot();$('#score').textContent=0;paintSnake();timer=setInterval(step,170)};
const turn=(x,y)=>{if(dir&&!(x===-dir[0]&&y===-dir[1]))next=[x,y]};
document.querySelectorAll('[data-d]').forEach(b=>b.onclick=()=>turn(...b.dataset.d.split(',').map(Number)));
addEventListener('keydown',e=>{const d={ArrowUp:[0,-1],ArrowDown:[0,1],ArrowLeft:[-1,0],ArrowRight:[1,0]}[e.key];if(d&&wins.snake.w.classList.contains('open')&&!e.target.matches('input,textarea')){e.preventDefault();turn(...d)}});
// XO
let turnX,over;const cells=[...Array(9)].map(()=>{const b=el('button','','');$('#board').append(b);b.onclick=()=>{if(over||b.textContent)return;b.textContent=turnX?'X':'O';
 const w=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]].some(l=>l.every(i=>cells[i].textContent===b.textContent));
 over=w||cells.every(c=>c.textContent);if(!over)turnX=!turnX;$('#st').textContent=w?'G\'olib: '+b.textContent:over?'Durang':'Navbat: '+(turnX?'X':'O')};return b});
$('#again').onclick=()=>{turnX=true;over=false;cells.forEach(c=>c.textContent='');$('#st').textContent='Navbat: X'};$('#again').onclick();
// Calendar
const now=new Date(),y=now.getFullYear(),m=now.getMonth();
$('#mon').textContent=['Yanvar','Fevral','Mart','Aprel','May','Iyun','Iyul','Avgust','Sentabr','Oktabr','Noyabr','Dekabr'][m]+' '+y;
['Du','Se','Ch','Pa','Ju','Sh','Ya'].forEach(d=>$('#days').append(el('b','',d)));
for(let i=0;i<(new Date(y,m,1).getDay()+6)%7;i++)$('#days').append(el('span','',''));
for(let d=1;d<=new Date(y,m+1,0).getDate();d++)$('#days').append(el('span',d===now.getDate()?'today':'',d));

// Tray
const logs=['Xush kelibsiz! Shahriyor OS ishga tushdi.'];let volume=.4,ac,lang='uz',shown='';
function beep(f=520){if(!volume)return;try{ac=ac||new AudioContext();const o=ac.createOscillator(),a=ac.createGain();o.frequency.value=f;a.gain.value=volume*.15;o.connect(a).connect(ac.destination);o.start();o.stop(ac.currentTime+.08)}catch{}}
function pop(kind,build){const q=$('#pop');if(shown===kind){q.classList.remove('open');shown='';return}shown=kind;q.textContent='';build(q);q.classList.add('open');$('#menu').classList.remove('open')}
function say(t){logs.unshift(t)}
$('#eye').onclick=()=>{const h=$('#icons').style.visibility!=='hidden';$('#icons').style.visibility=h?'hidden':'';$('#eye').style.opacity=h?.45:1;say(h?'Ikonkalar yashirildi':"Ikonkalar ko'rsatildi")};
const netText=()=>navigator.onLine?'Internet: ulangan':"Internet: ulanmagan";
$('#net').onclick=()=>pop('net',q=>q.textContent=netText());
addEventListener('online',()=>say(netText()));addEventListener('offline',()=>say(netText()));
$('#vol').onclick=()=>pop('vol',q=>{const t=el('div','','Ovoz: '+Math.round(volume*100)+'%'),r=el('input','','');r.type='range';r.min=0;r.max=100;r.value=volume*100;r.setAttribute('aria-label','Ovoz balandligi');r.oninput=()=>{volume=r.value/100;t.textContent='Ovoz: '+r.value+'%';$('#vol').style.opacity=volume?1:.45};r.onchange=()=>beep();q.append(t,r)});
const EN={about:'About me',works:'Projects',skills:'Skills',contact:'Contact',set:'Settings',term:'Terminal',calc:'Calculator',notes:'Notepad',paint:'Paint',snake:'Snake',xo:'Tic-tac-toe',cal:'Calendar',web:'Browser',bin:'Recycle bin',files:'Files',dev:'Developer',music:'Music',yt:'YouTube',world:'World clock',camera:'Camera',video:'Video'};
const UZ=Object.fromEntries(Object.entries(wins).map(([k,v])=>[k,v.title])),aboutUz=wins.about.w.querySelector('.body').innerHTML;
function setLang(l){lang=l;Object.keys(wins).forEach((id,i)=>{const t=l==='en'?EN[id]:UZ[id];wins[id].title=t;[wins[id].w.querySelector('.bar span'),$('#icons').children[i],$('#menu').children[i]].forEach(n=>n.lastChild.textContent=(n.tagName==='BUTTON'&&n.classList.contains('ic')?'':' ')+t)});
 wins.about.w.querySelector('.body').innerHTML=l==='en'?"<h3>Hi! I'm Baxtiyorov Shahriyor</h3><p>I work with websites, Telegram bots, AI and design. This portfolio is built as a computer desktop, so open the apps and explore.</p><h3>What I do</h3><p><b>Websites:</b> pages for desktop and phone with HTML, CSS and JavaScript.</p><p><b>Telegram bots:</b> menus, buttons and automatic replies.</p><p><b>Design:</b> colors, fonts and layout.</p><p><b>AI:</b> using AI tools in my work.</p><h3>My projects</h3><p>Vemo Market, Erty Play and my first portfolio site. Find them in the Projects app.</p><h3>My goal</h3><p>To keep learning and build products that are useful and easy to use.</p><h3>How I work</h3><p>I define the idea, design it, write the code, test it and fix the bugs.</p><h3>Contact</h3><p>Telegram: @baxtiyorov_lvl<br>Instagram: baxtiyorov.1v1</p>":aboutUz;
 $('#lang').textContent=l==='en'?'ENG':'UZB';tabs()}
$('#lang').onclick=()=>{setLang(lang==='uz'?'en':'uz');say(lang==='en'?'Language: English':"Til: o'zbekcha")};$('#lang').textContent='UZB';
$('#clock').onclick=()=>open('cal');
$('#bell').onclick=()=>pop('bell',q=>q.textContent=logs.slice(0,8).join('\n\n'));
addEventListener('pointerdown',e=>{if(!e.target.closest('#pop,#tray')){$('#pop').classList.remove('open');shown=''}});
document.addEventListener('click',e=>{if(e.target.closest('button'))beep()});
// Browser
wins.web.w.classList.add('wide');const hist=[];
const sites=[['Vemo Market','https://vemo-market7.vercel.app'],['Erty Play','https://erty-play.vercel.app'],['Portfolio','https://baxtiyorov-portfolia.vercel.app'],['Wikipedia','https://uz.wikipedia.org']];
function load(u,keep){if(!keep&&$('#frame').src)hist.push($('#frame').src);$('#frame').src=u;$('#url').value=u;$('#ext').href=u}
function go(text){const t=text.trim();if(!t)return;
 if(/^https?:\/\//i.test(t))return load(t);
 if(/^[\w-]+(\.[\w-]+)+(\/\S*)?$/.test(t))return load('https://'+t);
 const u='https://www.google.com/search?q='+encodeURIComponent(t);$('#ext').href=u;window.open(u,'_blank','noopener');say('Qidiruv yangi varaqda ochildi: '+t)}
$('#nav').onsubmit=e=>{e.preventDefault();go($('#url').value)};
$('#back').onclick=()=>{if(hist.length)load(hist.pop(),true)};
sites.forEach(([n,u])=>{const b=el('button','act',n);b.onclick=()=>load(u);$('#marks').append(b)});
// Terminal
const out=$('#out'),past=[];let pi=0;
const apps={about:'about',projects:'works',skills:'skills',contact:'contact',settings:'set',calc:'calc',notes:'notes',paint:'paint',snake:'snake',xo:'xo',calendar:'cal',browser:'web',terminal:'term'};
const info={help:"Buyruqlar ro'yxati",about:'Men haqimda',whoami:'Foydalanuvchi',skills:"Ko'nikmalar",projects:'Loyihalar',contact:'Aloqa',ls:'Ilovalar',open:'open snake - ilovani ochish',close:'close snake yoki close all',web:'web sayt.uz - brauzerda ochish',search:'search soz - qidirish',echo:'Matnni chiqarish',calc:'calc 5*8 - hisoblash',date:'Sana',time:'Vaqt',theme:'theme black|ocean|night|forest',lang:'lang uz|en',volume:'volume 0-100',beep:'Ovoz chiqarish',random:'random 100 - tasodifiy son',coin:'Tanga tashlash',dice:'Kubik tashlash',history:'Oldingi buyruqlar',online:'Internet holati',ver:'Versiya',clear:'Tozalash'};
function run(line){const [c,...r]=line.split(/\s+/),a=r.join(' '),k=c.toLowerCase(),al=a.toLowerCase();
 switch(k){
 case 'help':return Object.entries(info).map(([n,d])=>n.padEnd(9)+d).join('\n');
 case 'about':case 'skills':case 'projects':case 'contact':return cmds[k];
 case 'whoami':return 'shahriyor';
 case 'ls':return Object.keys(apps).join('  ');
 case 'open':if(!Object.hasOwn(apps,al))return 'Ilova topilmadi. ls yozing';open(apps[al]);return al+' ochildi';
 case 'close':if(al==='all'){Object.values(wins).forEach(v=>v.w.classList.remove('open'));tabs();return 'Hammasi yopildi'}if(!Object.hasOwn(apps,al))return 'close <ilova> yoki close all';wins[apps[al]].w.classList.remove('open');tabs();return al+' yopildi';
 case 'web':if(!a)return 'web sayt.uz';open('web');go(a);return 'Ochilmoqda: '+a;
 case 'search':if(!a)return 'search <soz>';window.open('https://www.google.com/search?q='+encodeURIComponent(a),'_blank','noopener');return 'Qidirilmoqda: '+a;
 case 'echo':return a;
 case 'calc':if(!/^[\d+\-*/(). ]+$/.test(a))return 'Misol: calc 5*8';try{return String(Function('return '+a)())}catch{return 'Xato'}
 case 'date':return new Date().toLocaleDateString('ru-RU');
 case 'time':return new Date().toLocaleTimeString('en-GB');
 case 'theme':{const t={black:'m',ocean:'',night:'b',forest:'c'};if(!Object.hasOwn(t,al))return 'theme black|ocean|night|forest';document.body.className=t[al];return 'Fon almashdi'}
 case 'lang':if(al!=='uz'&&al!=='en')return 'lang uz|en';setLang(al);return 'OK';
 case 'volume':{const v=Number(a);if(!a||!(v>=0&&v<=100))return 'volume 0-100';volume=v/100;return 'Ovoz: '+v+'%'}
 case 'beep':beep(880);return 'bip';
 case 'random':return String(1+Math.floor(Math.random()*(Number(a)>0?Number(a):100)));
 case 'coin':return Math.random()<.5?'Gerb':'Raqam';
 case 'dice':return String(1+Math.floor(Math.random()*6));
 case 'history':return past.join('\n');
 case 'online':return netText();
 case 'ver':return 'Shahriyor OS 3.0';
 default:return "Noma'lum buyruq. help yozing"}}
$('#cmd').onkeydown=e=>{const i=e.target;
 if(e.key==='ArrowUp'||e.key==='ArrowDown'){e.preventDefault();pi=Math.max(0,Math.min(past.length,pi+(e.key==='ArrowUp'?-1:1)));i.value=past[pi]||'';return}
 if(e.key!=='Enter')return;const line=i.value.trim();i.value='';if(!line)return;past.push(line);pi=past.length;
 if(line.toLowerCase()==='clear'){out.textContent='';return}
 const res=run(line);out.textContent+='\n> '+line+'\n'+res;out.scrollTop=out.scrollHeight};

// Files and recycle bin
let store={files:[{n:'salom.txt',t:'Salom! Bu namuna fayl.'}],trash:[]};
try{const v=JSON.parse(localStorage.getItem('fs'));if(v&&v.files&&v.trash)store=v}catch{}
const act=(label,fn)=>{const b=el('button','act',label);b.type='button';b.onclick=fn;return b};
const line=(text,...btns)=>{const d=el('div','line',''),n=el('span','','');n.textContent=text;const r=el('span','','');r.append(...btns);d.append(n,r);return d};
function drawFs(){try{localStorage.setItem('fs',JSON.stringify(store))}catch{}
 const L=$('#list'),T=$('#trash');L.textContent='';T.textContent='';
 store.files.forEach((f,i)=>L.append(line(f.n,act('Ochish',()=>{const dev=f.n.endsWith('.html');$(dev?'#code':'#note').value=f.t;open(dev?'dev':'notes')}),' ',act("O'chirish",()=>{store.trash.push(...store.files.splice(i,1));say(f.n+' savatchaga tashlandi');drawFs()}))));
 store.trash.forEach((f,i)=>T.append(line(f.n,act('Tiklash',()=>{store.files.push(...store.trash.splice(i,1));drawFs()}))));
 if(!store.files.length)L.textContent="Fayl yo'q";if(!store.trash.length)T.textContent="Savatcha bo'sh"}
function save(ext,text){let i=1,n;do n='fayl'+(i++)+ext;while([...store.files,...store.trash].some(f=>f.n===n));store.files.push({n,t:text});say(n+' saqlandi');drawFs();open('files')}
$('#empty').onclick=()=>{if(store.trash.length&&confirm("Savatchadagi fayllar butunlay o'chirilsinmi?")){store.trash=[];drawFs()}};
$('#savenote').onclick=()=>save('.txt',$('#note').value);drawFs();
// Developer
$('#code').value='<h2>Salom!</h2>\n<button onclick="this.textContent=\'Ishladi\'">Bos</button>';
$('#runcode').onclick=()=>$('#preview').srcdoc=$('#code').value;
$('#savecode').onclick=()=>save('.html',$('#code').value);
// Music
const songs=[['Jaloliddin Ahmadaliyev',"Bo'ydoqlik",'9TckOLmtHyU'],['Jaloliddin Ahmadaliyev','Janonim','57024WWvNxU'],['Jaloliddin Ahmadaliyev','Yaxshi qiz','LFZRKkt3aVU'],['Jaloliddin Ahmadaliyev','Yetmasmidi','dDIuu6otnQU'],["Ulug'bek Rahmatullayev",'Ketdi bevafo','y145XUm0DRM'],["Ulug'bek Rahmatullayev",'Telba','pOFTJUZKM8k'],["Ulug'bek Rahmatullayev",'Hayot','fO1VL7c6N3o'],['Shahzoda',"Yomg'ir",'Ek6L9fKE-Xw'],['Shahzoda',"To'kilib",'SMPaTfmdTA8'],['Ozodbek Nazarbekov','Inson qasidasi','7B1I0ctLTqU'],['Ozodbek Nazarbekov','Kimlar','6a9FNfGXVi8'],['Ozodbek Nazarbekov',"Pariro'y",'IcN0K-v_0yY']];
function play([a,n,id]){$('#audio').pause();const f=document.createElement('iframe');f.title=n;f.allow='autoplay; encrypted-media; fullscreen';f.referrerPolicy='strict-origin-when-cross-origin';f.src='https://www.youtube-nocookie.com/embed/'+id+'?autoplay=1';
 const l=el('a','','YouTube\'da ochish ↗');l.href='https://www.youtube.com/watch?v='+id;l.target='_blank';l.rel='noopener';$('#mplay').textContent='';$('#mplay').append(f,el('p','',''),l);wins.music.w.querySelector('.body').scrollTop=0}
songs.forEach((x,i)=>{const b=el('button','line','');b.textContent=(i+1)+'. '+x[0]+' - '+x[1];b.onclick=()=>play(x);$('#songs').append(b)});
$('#mfile').onchange=e=>{const a=$('#audio'),list=[...e.target.files];let i=0;if(!list.length)return;const next=()=>{if(i>=list.length)return;a.src=URL.createObjectURL(list[i++]);a.hidden=false;a.volume=volume;a.play().catch(()=>{})};a.onended=next;$('#mplay').textContent='';next()};
new MutationObserver(()=>{if(!wins.music.w.classList.contains('open')){$('#mplay').textContent='';$('#audio').pause()}}).observe(wins.music.w,{attributes:true,attributeFilter:['class']});
// YouTube
const yt=q=>'https://www.youtube.com/results?search_query='+encodeURIComponent(q);
$('#ytform').onsubmit=e=>{e.preventDefault();const q=$('#ytq').value.trim();if(q)window.open(yt(q),'_blank','noopener')};
['Qaytar dunyo',"Umidingni so'ndirma",'Mehmonjonlardan aylanay','Tutash taqdirlar','Opa-singillar','Maktab','Hello, oyijon'].forEach(n=>{const a=el('a','line','');a.textContent=n;a.href=yt(n+" o'zbek seriali");a.target='_blank';a.rel='noopener';$('#serials').append(a)});
Object.assign(apps,{trash:'bin',files:'files',dev:'dev',music:'music',youtube:'yt'});cmds.help='';

// Global
[['Luis Fonsi','Despacito','kJQP7kiw5Fk'],['Ed Sheeran','Shape of You','JGwWNGJdvx8'],['Wiz Khalifa','See You Again','RgKAFK5djSk'],['Mark Ronson','Uptown Funk','OPf0YbXqDm0'],['PSY','Gangnam Style','9bZkp7q19f0'],['Imagine Dragons','Believer','7wtfhZwyrcc'],['OneRepublic','Counting Stars','hT_nvWreIhg'],['Alan Walker','Faded','60ItHLz5WEA'],['Shakira','Waka Waka','pRpeEdMmmQ0'],['Queen','Bohemian Rhapsody','fJ9rUzIMcZQ']].forEach((x,i)=>{const b=el('button','line','');b.textContent=(i+1)+'. '+x[0]+' - '+x[1];b.onclick=()=>play(x);$('#gsongs').append(b)});
['Wednesday','Stranger Things','Squid Game','Breaking Bad','Money Heist','Sherlock','The Witcher','Game of Thrones'].forEach(n=>{const a=el('a','line','');a.textContent=n;a.href=yt(n+' official trailer');a.target='_blank';a.rel='noopener';$('#gserials').append(a)});
[['GitHub','https://github.com'],['MDN','https://developer.mozilla.org'],['BBC','https://www.bbc.com'],['Google','https://www.google.com']].forEach(([n,u])=>$('#marks').append(act(n+' ↗',()=>window.open(u,'_blank','noopener'))));
const zones=[['Toshkent','Asia/Tashkent'],['Dubay','Asia/Dubai'],['London','Europe/London'],['Nyu-York','America/New_York'],['Tokio','Asia/Tokyo'],['Sidney','Australia/Sydney']];
function world(){$('#zones').textContent='';zones.forEach(([n,z])=>$('#zones').append(line(n,el('b','',new Date().toLocaleTimeString('en-GB',{timeZone:z,hour:'2-digit',minute:'2-digit'})))))}
world();setInterval(world,1000);apps.world='world';

// Camera
let stream=null,asking=false;const cam=$('#video'),st=t=>$('#camst').textContent=t;
const isOpen=()=>wins.camera.w.classList.contains('open');
function camStop(){if(stream)stream.getTracks().forEach(t=>t.stop());stream=null;cam.srcObject=null}
$('#camon').onclick=async()=>{if(stream||asking)return;asking=true;
 try{const m=await navigator.mediaDevices.getUserMedia({video:true,audio:false});
  if(!isOpen())m.getTracks().forEach(t=>t.stop());else{stream=m;cam.srcObject=m;st('Kamera yoqildi')}}
 catch{st("Kamera ochilmadi. Brauzerda ruxsat bering va qurilmada kamera borligini tekshiring.")}
 asking=false};
$('#camoff').onclick=()=>{camStop();st("Kamera o'chirildi")};
$('#shot').onclick=()=>{if(!stream||!cam.videoWidth){st('Avval kamerani yoqing');return}
 const c=document.createElement('canvas');c.width=cam.videoWidth;c.height=cam.videoHeight;const x=c.getContext('2d');x.translate(c.width,0);x.scale(-1,1);x.drawImage(cam,0,0);
 const url=c.toDataURL('image/jpeg',.9),a=el('a','','<img alt="Olingan rasm">Yuklab olish');a.href=url;a.download='rasm-'+Date.now()+'.jpg';a.querySelector('img').src=url;$('#photos').prepend(a);st('Rasm olindi')};
new MutationObserver(()=>{if(!isOpen())camStop()}).observe(wins.camera.w,{attributes:true,attributeFilter:['class']});
apps.camera='camera';

// Video
const pl=$('#player'),vst=t=>$('#vst').textContent=t;let vsrc='';
function vplay(file){$('#vframe').textContent='';$('#audio').pause();$('#mplay').textContent='';if(vsrc)URL.revokeObjectURL(vsrc);vsrc=URL.createObjectURL(file);pl.src=vsrc;pl.hidden=false;pl.volume=volume;vst(file.name);pl.play().catch(()=>{})}
pl.onerror=()=>vst("Bu video formatini brauzer ocha olmadi. MP4 faylni sinab ko'ring.");
$('#vfile').onchange=e=>{const list=[...e.target.files];if(!list.length)return;$('#vlist').textContent='';list.forEach(f=>{const b=el('button','line','');b.type='button';b.textContent=f.name;b.onclick=()=>vplay(f);$('#vlist').append(b)});vplay(list[0])};
$('#vform').onsubmit=e=>{e.preventDefault();const m=$('#vurl').value.trim().match(/(?:youtu\.be\/|youtube\.com\/(?:watch\?(?:.*&)?v=|shorts\/|embed\/|live\/))([\w-]{11})/);
 if(!m){vst("YouTube video havolasi noto'g'ri");return}pl.pause();pl.hidden=true;vst('');
 const f=document.createElement('iframe');f.title='YouTube video';f.allow='autoplay; encrypted-media; fullscreen';f.allowFullscreen=true;f.referrerPolicy='strict-origin-when-cross-origin';f.src='https://www.youtube-nocookie.com/embed/'+m[1];
 const l=el('a','',"YouTube'da ochish ↗");l.href='https://www.youtube.com/watch?v='+m[1];l.target='_blank';l.rel='noopener';$('#vframe').textContent='';$('#vframe').append(f,l)};
new MutationObserver(()=>{if(!wins.video.w.classList.contains('open')){pl.pause();$('#vframe').textContent=''}}).observe(wins.video.w,{attributes:true,attributeFilter:['class']});
apps.video='video';
</script></body></html>
