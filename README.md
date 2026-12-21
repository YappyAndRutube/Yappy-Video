
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>YAPPY VIDEO</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="https://cdn.jsdelivr.net/npm/livekit-client@2.15.6/dist/livekit-client.umd.min.js"></script>
<style>
:root{--bg:#101116;--panel:#191b24;--text:#f4f5fa;--muted:#a4a8b5;--line:#2b2e3a;--accent:#8875ff}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:15px system-ui}
button,input,textarea,select{font:inherit}
button{cursor:pointer;border:0;border-radius:20px;padding:10px 15px}
.primary{background:var(--accent);color:white}
.soft{background:var(--panel);color:var(--text);border:1px solid var(--line)}
header{display:flex;align-items:center;gap:12px;padding:14px 18px;background:var(--panel);position:sticky;top:0;z-index:3}
.brand{font-size:22px;font-weight:900}
.brand b{color:var(--accent)}
.search{display:flex;flex:1}
.search input{flex:1;min-width:0}
input,textarea,select{padding:11px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--text)}
.layout{display:grid;grid-template-columns:190px 1fr}
.side{padding:14px;border-right:1px solid var(--line);min-height:90vh}
.nav{display:block;width:100%;text-align:left;margin:4px 0;background:transparent;color:var(--text)}
.nav:hover{background:var(--panel)}
main{padding:20px;min-width:0}
.grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px}
.card{cursor:pointer;min-width:0}
.thumb{aspect-ratio:16/9;background:#25283a;border-radius:12px;display:grid;place-items:center;overflow:hidden}
.meta{padding:9px}
.muted{color:var(--muted);font-size:13px}
.avatar{width:42px;height:42px;border-radius:50%;object-fit:cover;background:var(--panel)}
.modal{display:none;position:fixed;inset:0;background:#000b;z-index:10;align-items:center;justify-content:center;padding:12px}
.modal.open{display:flex}
.dialog{background:var(--panel);padding:22px;border-radius:18px;width:min(650px,100%);max-height:92vh;overflow:auto}
.dialog input,.dialog textarea,.dialog select{display:block;width:100%;margin:8px 0 14px}
.dialog textarea{min-height:90px}
.row{display:flex;gap:8px;flex-wrap:wrap}
.row>*{flex:1}
.status{white-space:pre-wrap;color:var(--muted);font-size:13px;margin-top:10px}
.watch{width:min(950px,100%)}
.watch video{width:100%;max-height:55vh;background:#000}
.profile{text-align:center;padding:15px}
.profile img{width:110px;height:110px;border-radius:50%;object-fit:cover}
.stage{background:#050505;min-height:230px;border-radius:12px;padding:8px}
.stage video{width:100%;max-height:55vh}
.stage audio{display:none}
@media(max-width:950px){.grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:650px){.layout{display:block}.side{display:flex;overflow:auto;min-height:0}.nav{white-space:nowrap;width:auto}.grid{grid-template-columns:1fr}.search{display:none}}
</style>
</head>
<body>

<header>
 <div class="brand">YAPPY <b>VIDEO</b></div>
 <form class="search" id="searchForm">
  <input id="search" placeholder="Поиск видео">
  <button class="primary">Найти</button>
 </form>
 <button class="soft" id="account">Войти</button>
 <button class="primary" id="upload">＋ Видео</button>
</header>

<div class="layout">
 <aside class="side">
  <button class="nav" data-cat="Все">⌂ Главная</button>
  <button class="nav" data-cat="Музыка">♫ Музыка</button>
  <button class="nav" data-cat="Игры">🎮 Игры</button>
  <button class="nav" data-cat="Развлечения">▶ Развлечения</button>
  <button class="nav" data-cat="Обучение">📚 Обучение</button>
  <button class="nav" id="liveNav">🔴 Прямые эфиры</button>
 </aside>
 <main>
  <h2>Рекомендации</h2>
  <div id="grid" class="grid">
   <p>Загрузка видео…</p>
  </div>
 </main>
</div>

<!-- Авторизация -->
<div class="modal" id="authModal">
 <div class="dialog">
  <h2 id="authTitle">Вход</h2>
  <input id="email" type="email" placeholder="Email">
  <input id="password" type="password" placeholder="Пароль">
  <input id="channelName" placeholder="Имя канала (для регистрации)" hidden>
  <div class="row">
   <button class="primary" id="authSubmit">Войти</button>
   <button class="soft" id="switchAuth">Регистрация</button>
   <button class="soft" onclick="closeModal('authModal')">Закрыть</button>
  </div>
  <div class="status" id="authStatus"></div>
 </div>
</div>

<!-- Мой профиль -->
<div class="modal" id="profileModal">
 <div class="dialog">
  <h2>Мой профиль</h2>
  <div class="profile">
   <img id="myAvatar" alt="Аватар">
   <h3 id="myName">Мой канал</h3>
   <p id="myHandle" class="muted"></p>
  </div>
  <button class="primary" id="editProfile">Редактировать профиль</button>
  <button class="soft" id="logout">Выйти</button>
  <button class="soft" onclick="closeModal('profileModal')">Закрыть</button>
  <div class="status" id="profileStatus"></div>
 </div>
</div>

<!-- Редактирование -->
<div class="modal" id="editModal">
 <div class="dialog">
  <h2>Редактирование профиля</h2>
  <label>Аватарка</label>
  <input type="file" id="avatarFile" accept="image/*">
  <label>Имя канала</label>
  <input id="editName" maxlength="50">
  <label>Описание</label>
  <textarea id="editDescription" maxlength="500"></textarea>
  <button class="primary" id="saveProfile">Сохранить</button>
  <button class="soft" onclick="closeModal('editModal')">Отмена</button>
  <div class="status" id="editStatus"></div>
 </div>
</div>

<!-- Публичный профиль -->
<div class="modal" id="publicModal">
 <div class="dialog">
  <button class="soft" onclick="closeModal('publicModal')">← Назад</button>
  <div class="profile">
   <img id="publicAvatar" alt="Аватар">
   <h2 id="publicName"></h2>
   <p id="publicHandle" class="muted"></p>
   <p id="publicDescription"></p>
   <button class="primary" id="followButton">Подписаться</button>
  </div>
  <h3>Видео канала</h3>
  <div id="publicVideos"></div>
  <div class="status" id="publicStatus"></div>
 </div>
</div>

<!-- Загрузка видео -->
<div class="modal" id="uploadModal">
 <div class="dialog">
  <h2>Опубликовать видео</h2>
  <input id="videoTitle" placeholder="Название видео">
  <textarea id="videoDescription" placeholder="Описание"></textarea>
  <select id="videoCategory">
   <option>Развлечения</option>
   <option>Игры</option>
   <option>Музыка</option>
   <option>Обучение</option>
   <option>Другое</option>
  </select>
  <input type="file" id="videoFile" accept="video/*">
  <button class="primary" id="publish">Опубликовать</button>
  <button class="soft" onclick="closeModal('uploadModal')">Отмена</button>
  <div class="status" id="uploadStatus"></div>
 </div>
</div>

<!-- Просмотр видео -->
<div class="modal" id="watchModal">
 <div class="dialog watch">
  <button class="soft" onclick="closeWatch()">← Назад</button>
  <h2 id="watchTitle"></h2>
  <video id="player" controls playsinline></video>
  <p id="watchOwner" class="muted"></p>
  <p id="watchDescription"></p>
  <div class="row">
   <button class="soft" id="likeButton">♡ Нравится</button>
   <button class="soft" id="subscribeButton">Подписаться</button>
   <button class="soft" id="deleteVideo">Удалить видео</button>
  </div>
  <h3>Комментарии</h3>
  <div id="comments"></div>
  <input id="commentInput" placeholder="Написать комментарий">
  <button class="primary" id="sendComment">Отправить</button>
  <div class="status" id="watchStatus"></div>
 </div>
</div>

<!-- Прямые эфиры -->
<div class="modal" id="liveModal">
 <div class="dialog">
  <h2>🔴 YAPPY LIVE</h2>
  <div id="liveStage" class="stage">Трансляция появится здесь</div>
  <div class="row">
   <button class="primary" id="startLive">Начать эфир</button>
   <button class="soft" id="shareScreen">Показать экран</button>
   <button class="soft" id="stopScreen">Остановить показ</button>
   <button class="soft" id="endLive">Завершить эфир</button>
  </div>
  <h3>Активные эфиры</h3>
  <div id="liveList"></div>
  <div class="status" id="liveStatus"></div>
  <button class="soft" onclick="closeModal('liveModal')">Закрыть</button>
 </div>
</div>

<script>
const SUPABASE_URL='https://islmdzhhtpzcqnzjkwoq.supabase.co';
const SUPABASE_KEY='sb_publishable_ZPuouY8MDmJ9xLmOcJal9w_P9MG4El5';
const db=supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
const $=id=>document.getElementById(id);
let currentUser=null;
let myChannel=null;
let currentVideo=null;
let videos=[];
let authMode='login';
let room=null;
let streamId=null;
let category='Все';

function closeModal(id){$(id).classList.remove('open')}
function openModal(id){$(id).classList.add('open')}
function status(id,text){$(id).textContent=text||''}
function esc(s=''){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}

async function refreshUser(){
 const {data,error}=await db.auth.getSession();
 if(error)throw error;
 currentUser=data.session?.user||null;
 $('account').textContent=currentUser?'Аккаунт':'Войти';
 if(currentUser)await loadMyChannel();
 return currentUser;
}

async function loadMyChannel(){
 if(!currentUser)return null;
 const {data,error}=await db.from('channels')
  .select('*').eq('owner_id',currentUser.id).maybeSingle();
 if(error)throw error;
 myChannel=data;
 return data;
}

async function ensureChannel(){
 if(myChannel)return myChannel;
 if(!currentUser)throw Error('Сначала войди.');
 const handle='user_'+currentUser.id.replaceAll('-','').slice(0,16);
 const {data,error}=await db.from('channels').insert({
  owner_id:currentUser.id,
  name:currentUser.email?.split('@')[0]||'YAPPY',
  handle,
  description:''
 }).select().single();
 if(error)throw error;
 myChannel=data;
 return data;
}

async function imageUrl(path){
 if(!path)return '';
 const {data,error}=await db.storage.from('video-files').createSignedUrl(path,3600);
 return error?'':data.signedUrl;
}

$('account').onclick=async()=>{
 if(!currentUser){openModal('authModal');return}
 await showMyProfile();
};

async function showMyProfile(){
 try{
  await loadMyChannel();
  if(!myChannel)await ensureChannel();
  $('myName').textContent=myChannel.name;
  $('myHandle').textContent=myChannel.handle?'@'+myChannel.handle:'';
  $('myAvatar').src=await imageUrl(myChannel.avatar_path);
  openModal('profileModal');
 }catch(e){status('profileStatus',e.message)}
}

$('editProfile').onclick=async()=>{
 if(!myChannel)await loadMyChannel();
 $('editName').value=myChannel?.name||'';
 $('editDescription').value=myChannel?.description||'';
 openModal('editModal');
};

$('saveProfile').onclick=async()=>{
 try{
  const name=$('editName').value.trim();
  if(!name)throw Error('Укажи имя канала.');
  let avatar_path=myChannel.avatar_path||null;
  const file=$('avatarFile').files[0];

  if(file){
   if(!file.type.startsWith('image/'))throw Error('Нужно выбрать изображение.');
   if(file.size>5*1024*1024)throw Error('Аватарка должна быть до 5 МБ.');
   const ext=file.name.split('.').pop().replace(/[^a-z0-9]/gi,'')||'jpg';
   avatar_path=currentUser.id+'/avatar-'+Date.now()+'.'+ext;
   const {error}=await db.storage.from('video-files').upload(avatar_path,file,{
    contentType:file.type,upsert:false
   });
   if(error)throw error;
  }

  const {data,error}=await db.from('channels').update({
   name,
   description:$('editDescription').value.trim(),
   avatar_path
  }).eq('id',myChannel.id).select().single();

  if(error)throw error;
  myChannel=data;
  status('editStatus','Профиль сохранён!');
  await showMyProfile();
  setTimeout(()=>closeModal('editModal'),600);
 }catch(e){status('editStatus',e.message)}
};

$('logout').onclick=async()=>{
 const {error}=await db.auth.signOut();
 if(error){status('profileStatus',error.message);return}
 currentUser=null;myChannel=null;
 closeModal('profileModal');
 $('account').textContent='Войти';
};

$('switchAuth').onclick=()=>{
 authMode=authMode==='login'?'signup':'login';
 $('authTitle').textContent=authMode==='login'?'Вход':'Регистрация';
 $('authSubmit').textContent=authMode==='login'?'Войти':'Создать аккаунт';
 $('channelName').hidden=authMode!=='signup';
};

$('authSubmit').onclick=async()=>{
 const email=$('email').value.trim();
 const password=$('password').value;
 if(!email||password.length<8){status('authStatus','Проверь email и пароль.');return}
 try{
  status('authStatus','Подключаемся…');
  if(authMode==='signup'){
   const {data,error}=await db.auth.signUp({email,password});
   if(error)throw error;
   if(!data.session){status('authStatus','Проверь почту и подтверди регистрацию.');return}
  }else{
   const {error}=await db.auth.signInWithPassword({email,password});
   if(error)throw error;
  }
  await refreshUser();
  await ensureChannel();
  closeModal('authModal');
  await loadVideos();
 }catch(e){status('authStatus',e.message)}
};

db.auth.onAuthStateChange((_event,session)=>{
 currentUser=session?.user||null;
 $('account').textContent=currentUser?'Аккаунт':'Войти';
});

async function loadVideos(){
 const {data,error}=await db.from('videos')
  .select('id,title,description,category,storage_path,created_at,channel_id,channels(id,name,handle)')
  .eq('visibility','public').eq('status','ready')
  .order('created_at',{ascending:false}).limit(80);
 if(error){$('grid').textContent=error.message;return}
 videos=data||[];
 renderVideos();
}

function renderVideos(){
 const q=$('search').value.toLowerCase();
 const found=videos.filter(v=>
  (category==='Все'||v.category===category)&&
  (v.title+' '+(v.channels?.name||'')).toLowerCase().includes(q)
 );
 $('grid').replaceChildren();
 if(!found.length){$('grid').textContent='Пока нет видео.';return}
 found.forEach(v=>{
  const card=document.createElement('article');
  card.className='card';
  card.innerHTML=`
   <div class="thumb">▶</div>
   <div class="meta">
    <b>${esc(v.title)}</b>
    <div class="muted">${esc(v.channels?.name||'Канал')}</div>
    <button class="soft profileLink">Профиль автора</button>
   </div>`;
  card.onclick=()=>openVideo(v);
  card.querySelector('.profileLink').onclick=e=>{
   e.stopPropagation();
   openPublicProfile(v.channel_id);
  };
  $('grid').appendChild(card);
 });
}

$('searchForm').onsubmit=e=>{e.preventDefault();renderVideos()};
$('search').oninput=renderVideos;
document.querySelectorAll('[data-cat]').forEach(b=>{
 b.onclick=()=>{category=b.dataset.cat;renderVideos()};
});

async function openPublicProfile(id){
 try{
  const {data:ch,error}=await db.from('channels').select('*').eq('id',id).single();
  if(error)throw error;
  $('publicName').textContent=ch.name||'Канал';
  $('publicHandle').textContent=ch.handle?'@'+ch.handle:'';
  $('publicDescription').textContent=ch.description||'';
  $('publicAvatar').src=await imageUrl(ch.avatar_path);

  const {data,error:videoError}=await db.from('videos')
   .select('*').eq('channel_id',id).eq('visibility','public').eq('status','ready')
   .order('created_at',{ascending:false});
  if(videoError)throw videoError;

  $('publicVideos').replaceChildren();
  (data||[]).forEach(v=>{
   const b=document.createElement('button');
   b.className='soft';
   b.textContent=v.title;
   b.onclick=()=>{closeModal('publicModal');openVideo(v)};
   $('publicVideos').appendChild(b);
  });

  $('followButton').onclick=()=>toggleFollow(id);
  $('followButton').textContent='Подписаться';

  if(currentUser){
   const {data:sub}=await db.from('subscriptions').select('channel_id')
    .eq('channel_id',id).eq('subscriber_id',currentUser.id).maybeSingle();
   $('followButton').textContent=sub?'Вы подписаны':'Подписаться';
  }
  openModal('publicModal');
 }catch(e){status('publicStatus',e.message);openModal('publicModal')}
}

async function toggleFollow(id){
 try{
  if(!currentUser){openModal('authModal');return}
  if(myChannel?.id===id)throw Error('Нельзя подписаться на свой канал.');
  const {data,error}=await db.from('subscriptions').select('channel_id')
   .eq('channel_id',id).eq('subscriber_id',currentUser.id).maybeSingle();
  if(error)throw error;
  const result=data
   ?await db.from('subscriptions').delete().eq('channel_id',id).eq('subscriber_id',currentUser.id)
   :await db.from('subscriptions').insert({channel_id:id,subscriber_id:currentUser.id});
  if(result.error)throw result.error;
  $('followButton').textContent=data?'Подписаться':'Вы подписаны';
 }catch(e){status('publicStatus',e.message)}
}

$('upload').onclick=()=>{
 if(!currentUser){openModal('authModal');return}
 openModal('uploadModal');
};

$('publish').onclick=async()=>{
 try{
  const file=$('videoFile').files[0];
  const title=$('videoTitle').value.trim();
  if(!file||!title)throw Error('Укажи название и выбери видео.');
  if(file.size>100*1024*1024)throw Error('Максимальный размер файла — 100 МБ.');
  await refreshUser();
  const channel=await ensureChannel();
  const ext=file.name.split('.').pop().replace(/[^a-z0-9]/gi,'')||'mp4';
  const path=currentUser.id+'/'+crypto.randomUUID()+'.'+ext;
  status('uploadStatus','Загружаем видео…');
  const {error:uploadError}=await db.storage.from('video-files').upload(path,file,{
   contentType:file.type,upsert:false
  });
  if(uploadError)throw uploadError;
  const {error}=await db.from('videos').insert({
   channel_id:channel.id,
   title,
   description:$('videoDescription').value.trim(),
   category:$('videoCategory').value,
   storage_path:path,
   mime_type:file.type,
   file_size_bytes:file.size,
   visibility:'public',
   status:'ready'
  });
  if(error){
   await db.storage.from('video-files').remove([path]);
   throw error;
  }
  status('uploadStatus','Видео опубликовано!');
  await loadVideos();
 }catch(e){status('uploadStatus',e.message)}
};

async function openVideo(v){
 currentVideo=v;
 $('watchTitle').textContent=v.title;
 $('watchDescription').textContent=v.description||'';
 $('watchOwner').textContent=v.channels?.name||'YAPPY VIDEO';
 $('player').pause();
 try{
  const {data,error}=await db.storage.from('video-files').createSignedUrl(v.storage_path,3600);
  if(error)throw error;
  $('player').src=data.signedUrl;
  $('player').load();
  await loadComments();
  openModal('watchModal');
 }catch(e){status('watchStatus',e.message)}
}

function closeWatch(){
 $('player').pause();
 closeModal('watchModal');
}

async function loadComments(){
 const {data,error}=await db.from('comments').select('*')
  .eq('video_id',currentVideo.id).order('created_at',{ascending:true}).limit(50);
 $('comments').replaceChildren();
 if(error){$('comments').textContent=error.message;return}
 (data||[]).forEach(c=>{
  const p=document.createElement('p');
  p.textContent=c.body;
  $('comments').appendChild(p);
 });
}

$('sendComment').onclick=async()=>{
 try{
  if(!currentUser)throw Error('Войди, чтобы комментировать.');
  const body=$('commentInput').value.trim();
  if(!body)return;
  const {error}=await db.from('comments').insert({
   video_id:currentVideo.id,
   author_id:currentUser.id,
   body
  });
  if(error)throw error;
  $('commentInput').value='';
  await loadComments();
 }catch(e){status('watchStatus',e.message)}
};

$('likeButton').onclick=async()=>{
 try{
  if(!currentUser)throw Error('Войди, чтобы поставить отметку.');
  const {data,error}=await db.from('video_likes').select('*')
   .eq('video_id',currentVideo.id).eq('user_id',currentUser.id).maybeSingle();
  if(error)throw error;
  const result=data
   ?await db.from('video_likes').delete().eq('video_id',currentVideo.id).eq('user_id',currentUser.id)
   :await db.from('video_likes').insert({video_id:currentVideo.id,user_id:currentUser.id});
  if(result.error)throw result.error;
  status('watchStatus',data?'Отметка удалена.':'Понравилось!');
 }catch(e){status('watchStatus',e.message)}
};

$('subscribeButton').onclick=async()=>{
 if(!currentUser){openModal('authModal');return}
 if(currentVideo?.channel_id)await toggleFollow(currentVideo.channel_id);
};

$('deleteVideo').onclick=async()=>{
 try{
  if(!currentUser)throw Error('Сначала войди.');
  const {data,error}=await db.from('videos').select('id,storage_path,channel_id')
   .eq('id',currentVideo.id).single();
  if(error)throw error;
  if(data.channel_id!==myChannel?.id)throw Error('Можно удалять только свои видео.');
  if(!confirm('Удалить это видео?'))return;
  const {error:deleteError}=await db.from('videos').delete().eq('id',data.id);
  if(deleteError)throw deleteError;
  await db.storage.from('video-files').remove([data.storage_path]);
  closeWatch();
  await loadVideos();
 }catch(e){status('watchStatus',e.message)}
};

/* LIVEKIT */
async function liveApi(action,extra={}){
 const {data,error}=await db.functions.invoke('livekit-streams',{
  body:{action,...extra}
 });
 if(error)throw error;
 if(!data||data.error)throw Error(data?.error||'Ошибка сервера эфиров.');
 return data;
}

async function connectLive(data){
 if(!window.LivekitClient)throw Error('LiveKit SDK не загрузился.');
 const url=data.serverUrl||data.livekitUrl||data.url;
 if(!data.token||!url)throw Error('Сервер не вернул адрес и токен эфира.');
 room=new LivekitClient.Room();
 room.on(LivekitClient.RoomEvent.TrackSubscribed,track=>{
  const el=track.attach();
  el.autoplay=true;
  el.playsInline=true;
  $('liveStage').appendChild(el);
 });
 room.on(LivekitClient.RoomEvent.TrackUnsubscribed,track=>{
  track.detach().forEach(el=>el.remove());
 });
 await room.connect(url,data.token);
}

async function refreshLiveList(){
 try{
  const data=await liveApi('list');
  const streams=data.streams||data.data||[];
  $('liveList').replaceChildren();
  if(!streams.length){$('liveList').textContent='Активных эфиров нет.';return}
  streams.forEach(s=>{
   const id=s.id||s.streamId||s.stream_id;
   if(!id)return;
   const b=document.createElement('button');
   b.className='soft';
   b.textContent='🔴 '+(s.title||s.name||'Прямой эфир');
   b.onclick=()=>joinLive(id);
   $('liveList').appendChild(b);
  });
 }catch(e){status('liveStatus',e.message)}
}

async function joinLive(id){
 try{
  if(room){await room.disconnect();room=null}
  $('liveStage').replaceChildren();
  status('liveStatus','Подключаемся к эфиру…');
  const data=await liveApi('join',{streamId:id});
  await connectLive(data);
  streamId=id;
  status('liveStatus','Ты подключился к эфиру.');
 }catch(e){status('liveStatus',e.message)}
}

$('liveNav').onclick=()=>{
 openModal('liveModal');
 refreshLiveList();
};

$('startLive').onclick=async()=>{
 try{
  if(!currentUser)throw Error('Войди, чтобы начать эфир.');
  status('liveStatus','Создаём эфир…');
  const data=await liveApi('start');
  streamId=data.streamId||data.stream_id||data.id;
  if(!streamId)throw Error('Сервер не вернул ID эфира.');
  await connectLive(data);
  await room.localParticipant.setCameraEnabled(true);
  await room.localParticipant.setMicrophoneEnabled(true);
  status('liveStatus','Эфир начался!');
  refreshLiveList();
 }catch(e){status('liveStatus',e.message)}
};

$('shareScreen').onclick=async()=>{
 try{
  if(!room)throw Error('Сначала начни эфир.');
  await room.localParticipant.setScreenShareEnabled(true,{audio:true});
  status('liveStatus','Экран транслируется.');
 }catch(e){status('liveStatus','Не удалось показать экран: '+e.message)}
};

$('stopScreen').onclick=async()=>{
 try{
  if(!room)return;
  await room.localParticipant.setScreenShareEnabled(false);
  status('liveStatus','Показ экрана остановлен.');
 }catch(e){status('liveStatus',e.message)}
};

$('endLive').onclick=async()=>{
 try{
  if(room){await room.disconnect();room=null}
  if(streamId)await liveApi('end',{streamId});
  streamId=null;
  $('liveStage').textContent='Эфир завершён.';
  status('liveStatus','Эфир завершён.');
  refreshLiveList();
 }catch(e){status('liveStatus',e.message)}
};

(async()=>{
 try{
  await refreshUser();
  await loadVideos();
 }catch(e){
  $('grid').textContent='Ошибка загрузки: '+e.message;
 }
})();
</script>
</body>
</html>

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
