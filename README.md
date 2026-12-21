# Yappy video
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>YAPPY VIDEO</title>
<style>
:root{--bg:#f5f6fa;--panel:#fff;--text:#171923;--muted:#697080;--line:#e4e7ef;--accent:#6c5ce7;--chip:#ecebff}
[data-theme=dark]{--bg:#101116;--panel:#191b24;--text:#f4f5fa;--muted:#a4a8b5;--line:#2b2e3a;--accent:#9a8cff;--chip:#292541}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:15px/1.45 system-ui,sans-serif}button,input,textarea{font:inherit}button{cursor:pointer;border:0}
header{height:66px;display:flex;align-items:center;gap:14px;padding:0 20px;background:var(--panel);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:3}
.brand{font-size:22px;font-weight:900;white-space:nowrap}.brand b{color:var(--accent)}.search{display:flex;flex:1;max-width:650px}.search input{flex:1;min-width:0;border:1px solid var(--line);background:var(--bg);color:var(--text);padding:10px 14px;border-radius:22px 0 0 22px}.search button,.primary{background:var(--accent);color:#fff;padding:10px 16px;border-radius:0 22px 22px 0}
.actions{margin-left:auto;display:flex;gap:8px}.soft{background:var(--bg);color:var(--text);border:1px solid var(--line);padding:9px 13px;border-radius:22px}
.layout{display:grid;grid-template-columns:190px 1fr;max-width:1500px;margin:auto}.side{padding:18px 12px;border-right:1px solid var(--line);min-height:calc(100vh - 66px)}.nav{display:block;width:100%;text-align:left;background:transparent;color:var(--text);padding:11px;border-radius:11px;margin-bottom:4px}.nav:hover,.nav.active{background:var(--chip)}
main{padding:22px;min-width:0}.bar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px}.chip{padding:8px 13px;border-radius:20px;background:var(--chip);color:var(--text)}
.grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:20px}.card{min-width:0;cursor:pointer}.thumb{aspect-ratio:16/9;background:#25283a;border-radius:13px;overflow:hidden;display:grid;place-items:center;color:white}.thumb video{width:100%;height:100%;object-fit:cover}.meta{display:flex;gap:10px;padding-top:10px}.avatar{width:38px;height:38px;border-radius:50%;background:var(--chip);display:grid;place-items:center;font-weight:800;flex:none}.title{font-weight:700;margin:0 0 4px}.muted{color:var(--muted);font-size:13px}.empty{grid-column:1/-1;text-align:center;padding:36px;border:1px dashed var(--line);border-radius:14px;color:var(--muted)}
.modal{display:none;position:fixed;inset:0;background:#0009;z-index:8;align-items:center;justify-content:center;padding:16px}.modal.open{display:flex}.dialog{background:var(--panel);color:var(--text);padding:22px;border-radius:18px;width:min(600px,100%);max-height:90vh;overflow:auto}.dialog input,.dialog textarea{width:100%;margin:6px 0 13px;padding:11px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--text)}.dialog textarea{min-height:80px}.dialog .primary{border-radius:22px}.row{display:flex;gap:8px;flex-wrap:wrap}.row>*{flex:1}.status{font-size:13px;color:var(--muted);margin-top:10px;white-space:pre-wrap}.watch{width:min(900px,100%)}.watch video{width:100%;max-height:55vh;background:#000;border-radius:12px}.watch input{width:100%}.watch .soft{margin:4px 5px 4px 0}
@media(max-width:1000px){.grid{grid-template-columns:repeat(2,minmax(0,1fr))}}@media(max-width:680px){header{padding:0 10px}.brand{font-size:18px}.search{display:none}.layout{display:block}.side{display:flex;min-height:0;overflow:auto;padding:7px;border:0;border-bottom:1px solid var(--line)}.nav{white-space:nowrap;width:auto;margin:0 3px;padding:8px}.grid{grid-template-columns:1fr}main{padding:14px}.actions .soft:first-child{display:none}}
</style>
</head>
<body>
<header>
 <div class="brand">YAPPY <b>VIDEO</b></div>
 <form class="search" id="searchForm"><input id="search" placeholder="Поиск видео"><button>Найти</button></form>
 <div class="actions"><button class="soft" id="theme">☀️ / 🌙</button><button class="soft" id="account">Войти</button><button class="primary" id="upload" style="border-radius:22px">＋ Видео</button></div>
</header>
<div class="layout">
 <aside class="side"><button class="nav active" data-cat="Все">⌂ Главная</button><button class="nav" data-cat="Музыка">♫ Музыка</button><button class="nav" data-cat="Игры">🎮 Игры</button><button class="nav" data-cat="Развлечения">▶ Развлечения</button><button class="nav" data-cat="Обучение">📚 Обучение</button></aside>
 <main><div class="bar"><button class="chip" data-cat="Все">Все</button><button class="chip" data-cat="Музыка">Музыка</button><button class="chip" data-cat="Игры">Игры</button><button class="chip" data-cat="Развлечения">Развлечения</button><button class="chip" data-cat="Обучение">Обучение</button></div><section class="grid" id="grid"><div class="empty">Загружаем видео…</div></section></main>
</div>

<div class="modal" id="profileModal"><div class="dialog">
 <h2>Мой профиль</h2>
 <p class="muted">Аккаунт YAPPY VIDEO</p>
 <label>Email</label><p id="profileEmail">—</p>
 <label>Канал</label><p id="profileChannel">Загрузка…</p>
 <label>Ссылка / имя канала</label><p id="profileHandle">—</p>
 <div class="row"><button class="soft" id="profileClose">Закрыть</button><button class="primary" id="profileLogout">Выйти из аккаунта</button></div>
 <div class="status" id="profileStatus"></div>
</div></div>

<div class="modal" id="authModal"><div class="dialog">
 <h2 id="authTitle">Вход в YAPPY VIDEO</h2><p class="muted">Используй email и пароль. При регистрации может потребоваться подтверждение почты.</p>
 <label>Email</label><input id="email" type="email" autocomplete="email" placeholder="you@example.com">
 <label>Пароль</label><input id="password" type="password" autocomplete="current-password" minlength="8" placeholder="Минимум 8 символов">
 <label id="nameLabel" hidden>Имя канала</label><input id="channelName" hidden placeholder="Например, YAPPY">
 <div class="row"><button class="primary" id="authSubmit">Войти</button><button class="soft" id="switchAuth">Создать аккаунт</button><button class="soft" id="authClose">Закрыть</button></div><div class="status" id="authStatus"></div>
</div></div>

<div class="modal" id="uploadModal"><div class="dialog">
 <h2>Опубликовать видео</h2><label>Название</label><input id="videoTitle" maxlength="160" placeholder="Название ролика">
 <label>Описание</label><textarea id="videoDesc" placeholder="О чём это видео?"></textarea>
 <label>Категория</label><select id="category" style="width:100%;padding:10px;border-radius:9px;margin:6px 0 14px;background:var(--bg);color:var(--text);border:1px solid var(--line)"><option>Развлечения</option><option>Игры</option><option>Музыка</option><option>Обучение</option><option>Другое</option></select>
 <label>Видео (MP4, WebM или MOV; до 100 МБ)</label><input id="videoFile" type="file" accept="video/mp4,video/webm,video/quicktime">
 <div class="row"><button class="primary" id="publish">Загрузить и опубликовать</button><button class="soft" id="uploadClose">Отмена</button></div><div class="status" id="uploadStatus"></div>
</div></div>

<div class="modal" id="watchModal"><div class="dialog watch">
 <button class="soft" id="watchClose">← Назад</button><h2 id="watchTitle"></h2><video id="player" controls playsinline preload="metadata"></video>
 <p class="muted" id="watchOwner"></p><p id="watchDescription"></p>
 <div class="row"><button class="soft" id="likeBtn">♡ Нравится</button><button class="soft" id="subscribeBtn">Подписаться</button></div>
 <h3>Комментарии</h3><div id="comments"></div><input id="commentInput" placeholder="Написать комментарий…"><button class="primary" id="commentSend">Отправить</button><div class="status" id="watchStatus"></div>
</div></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.58.0/dist/umd/supabase.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/tus-js-client@4.3.1/dist/tus.min.js"></script>
<script>
const SUPABASE_URL='https://islmdzhhtpzcqnzjkwoq.supabase.co';
const SUPABASE_PUBLISHABLE_KEY='sb_publishable_ZPuouY8MDmJ9xLmOcJal9w_P9MG4El5';
const {createClient}=supabase;
const db=createClient(SUPABASE_URL,SUPABASE_PUBLISHABLE_KEY);
const $=id=>document.getElementById(id);
let currentUser=null,currentVideo=null,authMode='login',videos=[],category='Все';
const say=(id,msg)=>$(id).textContent=msg;
function modal(id,open=true){$(id).classList.toggle('open',open)}
function theme(t){document.documentElement.dataset.theme=t;localStorage.setItem('yappy-theme',t)}
theme(localStorage.getItem('yappy-theme')||'dark');
$('theme').onclick=()=>theme(document.documentElement.dataset.theme==='dark'?'light':'dark');

async function refreshUser(){
 // Read the locally stored session; cap waiting in Android WebView.
 const {data,error}=await withTimeout(db.auth.getSession(),8000,'Не удалось проверить вход за 8 секунд. Проверь интернет и повтори попытку.');
 if(error) throw error;
 currentUser=data.session?.user||null;
 $('account').textContent=currentUser?(currentUser.email?.split('@')[0]||'Аккаунт'):'Войти';
 return currentUser;
}
function withTimeout(promise,ms,label){
 let timer;
 return Promise.race([promise,new Promise((_,reject)=>{timer=setTimeout(()=>reject(new Error(label)),ms)})]).finally(()=>clearTimeout(timer));
}
async function ensureChannel(){
 if(!currentUser)return null;
 say('uploadStatus','Проверяем канал…');
 let {data,error}=await withTimeout(db.from('channels').select('*').eq('owner_id',currentUser.id).maybeSingle(),12000,'Сервер долго не отвечает при проверке канала.');
 if(error)throw error;if(data)return data;
 const display=$('channelName').value.trim()||(currentUser.email||'user').split('@')[0];
 const handle='user_'+currentUser.id.replaceAll('-','').slice(0,16);
 say('uploadStatus','Создаём канал…');
 const result=await withTimeout(db.from('channels').insert({owner_id:currentUser.id,name:display,handle,description:''}).select().single(),12000,'Не удалось создать канал: сервер не ответил.');
 if(result.error)throw result.error;return result.data;
}
function authOpen(){authMode='login';$('authTitle').textContent='Вход в YAPPY VIDEO';$('authSubmit').textContent='Войти';$('switchAuth').textContent='Создать аккаунт';$('nameLabel').hidden=true;$('channelName').hidden=true;say('authStatus','');modal('authModal')}
async function openProfile(){
 if(!currentUser){authOpen();return}
 $('profileEmail').textContent=currentUser.email||'—';
 $('profileChannel').textContent='Загрузка…';$('profileHandle').textContent='—';say('profileStatus','');modal('profileModal');
 try{
  const {data,error}=await db.from('channels').select('name,handle').eq('owner_id',currentUser.id).maybeSingle();
  if(error)throw error;
  $('profileChannel').textContent=data?.name||'Канал ещё не создан';
  $('profileHandle').textContent=data?.handle||'—';
 }catch(e){$('profileChannel').textContent='Не удалось загрузить канал';say('profileStatus',e.message||'Ошибка загрузки профиля')}
}
$('account').onclick=openProfile;
$('profileClose').onclick=()=>modal('profileModal',false);
$('profileLogout').onclick=async()=>{say('profileStatus','Выходим…');try{const {error}=await db.auth.signOut();if(error)throw error;currentUser=null;await refreshUser();modal('profileModal',false)}catch(e){say('profileStatus',e.message||'Не удалось выйти')}};
$('switchAuth').onclick=()=>{authMode=authMode==='login'?'signup':'login';$('authTitle').textContent=authMode==='login'?'Вход в YAPPY VIDEO':'Регистрация';$('authSubmit').textContent=authMode==='login'?'Войти':'Зарегистрироваться';$('switchAuth').textContent=authMode==='login'?'Создать аккаунт':'У меня уже есть аккаунт';$('nameLabel').hidden=authMode!=='signup';$('channelName').hidden=authMode!=='signup';say('authStatus','')};
$('authClose').onclick=()=>modal('authModal',false);
$('authSubmit').onclick=async()=>{
 const email=$('email').value.trim(),password=$('password').value;
 if(!email||password.length<8){say('authStatus','Введи email и пароль минимум из 8 символов.');return}
 $('authSubmit').disabled=true;say('authStatus','Подключаемся…');
 try{
  if(authMode==='signup'){
   const {data,error}=await db.auth.signUp({email,password,options:{data:{display_name:$('channelName').value.trim()||email.split('@')[0]}}});
   if(error)throw error;
   if(data.session){currentUser=data.user;await ensureChannel();say('authStatus','Аккаунт создан!');}
   else say('authStatus','Письмо для подтверждения отправлено на почту. Подтверди email, затем войди.');
  }else{
   const {error}=await db.auth.signInWithPassword({email,password});if(error)throw error;
   await refreshUser();await ensureChannel();say('authStatus','Ты вошёл в аккаунт!');
  }
  await refreshUser();await loadVideos();
  if(currentUser)setTimeout(()=>modal('authModal',false),900);
 }catch(e){say('authStatus',e.message||'Не удалось выполнить действие')}
 finally{$('authSubmit').disabled=false}
};
db.auth.onAuthStateChange((_event,session)=>{
 // Supabase already supplies the updated session; don't start another auth request here.
 currentUser=session?.user||null;
 $('account').textContent=currentUser?(currentUser.email?.split('@')[0]||'Аккаунт'):'Войти';
});

async function signedVideoUrl(path){
 const {data,error}=await db.storage.from('video-files').createSignedUrl(path,3600);
 if(error)throw error;return data.signedUrl;
}
async function loadVideos(){
 const {data,error}=await db.from('videos').select('id,title,description,category,storage_path,created_at,channel_id,channels(name,handle)').eq('visibility','public').eq('status','ready').order('created_at',{ascending:false}).limit(60);
 if(error){$('grid').innerHTML='<div class="empty">Не удалось загрузить ленту: '+escapeHtml(error.message)+'</div>';return}
 videos=data||[];renderVideos();
}
function escapeHtml(s=''){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function renderVideos(){
 const q=$('search').value.toLowerCase();
 const filtered=videos.filter(v=>(category==='Все'||v.category===category)&&(`${v.title} ${v.channels?.name||''}`).toLowerCase().includes(q));
 $('grid').innerHTML='';
 if(!filtered.length){$('grid').innerHTML='<div class="empty">Пока нет опубликованных видео. Войди и загрузи первое!</div>';return}
 filtered.forEach(v=>{
  const el=document.createElement('article');el.className='card';
  el.innerHTML=`<div class="thumb">▶</div><div class="meta"><div class="avatar">Y</div><div><p class="title">${escapeHtml(v.title)}</p><div class="muted">${escapeHtml(v.channels?.name||'Канал')}</div><div class="muted">${new Date(v.created_at).toLocaleDateString('ru-RU')}</div></div></div>`;
  el.onclick=()=>openVideo(v);$('grid').appendChild(el);
 });
}
document.querySelectorAll('[data-cat]').forEach(b=>b.onclick=()=>{category=b.dataset.cat;document.querySelectorAll('.nav').forEach(n=>n.classList.toggle('active',n.dataset.cat===category));renderVideos()});
$('searchForm').onsubmit=e=>{e.preventDefault();renderVideos()};$('search').oninput=renderVideos;

$('upload').onclick=()=>{if(!currentUser){authOpen();say('authStatus','Сначала войди или создай аккаунт, чтобы публиковать видео.');return}say('uploadStatus','');modal('uploadModal')};
$('uploadClose').onclick=()=>modal('uploadModal',false);
function makeUploadId(){
 // Android WebView может не поддерживать crypto.randomUUID().
 if(window.crypto && typeof window.crypto.randomUUID==='function')return window.crypto.randomUUID();
 const bytes=new Uint8Array(16);
 if(window.crypto && typeof window.crypto.getRandomValues==='function')window.crypto.getRandomValues(bytes);
 else for(let i=0;i<bytes.length;i++)bytes[i]=Math.floor(Math.random()*256);
 bytes[6]=(bytes[6]&0x0f)|0x40;bytes[8]=(bytes[8]&0x3f)|0x80;
 const h=Array.from(bytes,b=>b.toString(16).padStart(2,'0')).join('');
 return `${h.slice(0,8)}-${h.slice(8,12)}-${h.slice(12,16)}-${h.slice(16,20)}-${h.slice(20)}`;
}
function getVideoMime(file){
 if(file.type)return file.type;
 const ext=(file.name.split('.').pop()||'').toLowerCase();
 return ({mp4:'video/mp4',m4v:'video/mp4',webm:'video/webm',mov:'video/quicktime'})[ext]||'';
}
$('publish').onclick=async()=>{
 const file=$('videoFile').files && $('videoFile').files[0],title=$('videoTitle').value.trim();
 if(!file||!title){say('uploadStatus','Добавь название и выбери видеофайл.');return}
 const mime=getVideoMime(file);
 if(!['video/mp4','video/webm','video/quicktime'].includes(mime)){say('uploadStatus','Не удалось определить формат. Выбери MP4, WebM или MOV.');return}
 if(file.size>100*1024*1024){say('uploadStatus','Файл больше лимита 100 МБ.');return}
 $('publish').disabled=true;
 try{
  say('uploadStatus','Проверяем вход…');
  await refreshUser();if(!currentUser)throw new Error('Сессия завершилась. Войди снова.');
  const channel=await ensureChannel();
  const ext=file.name.split('.').pop().toLowerCase().replace(/[^a-z0-9]/g,'')||'mp4';
  const path=`${currentUser.id}/${makeUploadId()}.${ext}`;
  const {data:{session}}=await withTimeout(db.auth.getSession(),8000,'Не удалось получить сессию. Войди снова.');if(!session)throw new Error('Нужно войти снова.');
  say('uploadStatus','Загружаем: 0%');
  // Для роликов до 10 МБ используем обычный Storage upload — он проще и
  // обычно надёжнее в Android WebView. Для больших оставляем TUS.
  if(file.size<=10*1024*1024){
   say('uploadStatus','Загружаем видео…');
   const {error}=await withTimeout(db.storage.from('video-files').upload(path,file,{contentType:mime,cacheControl:'3600',upsert:false}),60000,'Загрузка не получила ответ от Storage за 60 секунд. Проверь интернет и настройки Supabase.');
   if(error)throw error;
   say('uploadStatus','Файл загружен: 100%');
  }else{
   if(!window.tus || !window.tus.Upload)throw new Error('Не загрузился модуль передачи больших файлов. Проверь интернет и обнови страницу.');
   await new Promise((resolve,reject)=>{
    const upload=new tus.Upload(file,{
     endpoint:'https://islmdzhhtpzcqnzjkwoq.supabase.co/storage/v1/upload/resumable',
     retryDelays:[0,3000,5000,10000,20000],
     headers:{authorization:`Bearer ${session.access_token}`,apikey:SUPABASE_PUBLISHABLE_KEY,'x-upsert':'false'},
     uploadDataDuringCreation:true,removeFingerprintOnSuccess:true,chunkSize:6*1024*1024,
     metadata:{bucketName:'video-files',objectName:path,contentType:mime,cacheControl:'3600'},
     onError:reject,onProgress:(sent,total)=>say('uploadStatus',`Загружаем: ${Math.floor(sent/total*100)}%`),onSuccess:resolve
    });
    upload.findPreviousUploads().then(previous=>{if(previous.length)upload.resumeFromPreviousUpload(previous[0]);upload.start()}).catch(reject);
   });
  }
  say('uploadStatus','Сохраняем публикацию…');
  const {error}=await withTimeout(db.from('videos').insert({channel_id:channel.id,title,description:$('videoDesc').value.trim(),category:$('category').value,storage_path:path,mime_type:mime,file_size_bytes:file.size,visibility:'public',status:'ready'}),12000,'Файл загружен, но сервер не ответил при сохранении публикации.');
  if(error){await db.storage.from('video-files').remove([path]);throw error}
  say('uploadStatus','Готово! Видео опубликовано.');
  await loadVideos();setTimeout(()=>modal('uploadModal',false),1000);
 }catch(e){
  const message=e && (e.message||e.error_description||e.statusText);
  say('uploadStatus','Не удалось опубликовать видео: '+(message||'неизвестная ошибка')+'\nПроверь интернет, вход в аккаунт и права Storage в Supabase.');
 }
 finally{$('publish').disabled=false}
};

async function openVideo(v){
 currentVideo=v;$('watchTitle').textContent=v.title;$('watchDescription').textContent=v.description||'';
 $('watchOwner').textContent=v.channels?.name||'YAPPY VIDEO';say('watchStatus','Получаем ссылку на видео…');
 $('player').pause();$('player').removeAttribute('src');
 try{$('player').src=await signedVideoUrl(v.storage_path);$('player').load();say('watchStatus','')}
 catch(e){say('watchStatus','Не удалось открыть видео: '+e.message)}
 await loadComments();modal('watchModal');
}
$('watchClose').onclick=()=>{modal('watchModal',false);$('player').pause()};
async function loadComments(){
 const {data,error}=await db.from('comments').select('id,body,created_at,author_id').eq('video_id',currentVideo.id).order('created_at',{ascending:true}).limit(50);
 $('comments').innerHTML='';
 if(error){$('comments').textContent='Комментарии временно недоступны.';return}
 (data||[]).forEach(c=>{const p=document.createElement('p');p.innerHTML=`<b>${escapeHtml(c.author_id.slice(0,8))}</b> <span class="muted">${new Date(c.created_at).toLocaleString('ru-RU')}</span><br>${escapeHtml(c.body)}`;$('comments').appendChild(p)});
 if(!data?.length)$('comments').textContent='Пока нет комментариев.';
}
$('commentSend').onclick=async()=>{
 if(!currentUser){say('watchStatus','Войди, чтобы комментировать.');return}
 const body=$('commentInput').value.trim();if(!body||!currentVideo)return;
 const {error}=await db.from('comments').insert({video_id:currentVideo.id,author_id:currentUser.id,body});
 if(error){say('watchStatus',error.message);return}$('commentInput').value='';await loadComments();
};
$('likeBtn').onclick=async()=>{
 if(!currentUser){say('watchStatus','Войди, чтобы ставить отметки «Нравится».');return}
 const {data}=await db.from('video_likes').select('video_id').eq('video_id',currentVideo.id).eq('user_id',currentUser.id).maybeSingle();
 const result=data?await db.from('video_likes').delete().eq('video_id',currentVideo.id).eq('user_id',currentUser.id):await db.from('video_likes').insert({video_id:currentVideo.id,user_id:currentUser.id});
 say('watchStatus',result.error?result.error.message:(data?'Отметка убрана.':'Тебе понравилось видео!'));
};
$('subscribeBtn').onclick=async()=>{
 if(!currentUser){say('watchStatus','Войди, чтобы подписываться.');return}
 const {data:channel}=await db.from('channels').select('id').eq('id',currentVideo.channel_id).single();
 if(!channel){say('watchStatus','Канал не найден.');return}
 const {data}=await db.from('subscriptions').select('channel_id').eq('channel_id',channel.id).eq('subscriber_id',currentUser.id).maybeSingle();
 const r=data?await db.from('subscriptions').delete().eq('channel_id',channel.id).eq('subscriber_id',currentUser.id):await db.from('subscriptions').insert({channel_id:channel.id,subscriber_id:currentUser.id});
 say('watchStatus',r.error?r.error.message:(data?'Подписка отменена.':'Ты подписался на канал!'));
};
(async()=>{
 $('grid').innerHTML='<div class="empty">Загружаем YAPPY VIDEO…</div>';
 try{await withTimeout(refreshUser(),10000,'Не удалось проверить вход за 10 секунд. Проверь интернет и повтори попытку.');}
 catch(e){currentUser=null;$('account').textContent='Войти';$('grid').innerHTML='<div class="empty">'+escapeHtml(e.message)+'</div>'; }
 // Feed loads independently from the profile/auth check.
 try{await withTimeout(loadVideos(),15000,'Сервер долго не отвечает. Проверь подключение и обнови приложение.');}
 catch(e){$('grid').innerHTML='<div class="empty">'+escapeHtml(e.message)+'</div>';}
})();
</script>
</body></html>
