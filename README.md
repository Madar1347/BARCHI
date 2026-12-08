
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071a35">
<meta name="description" content="BARCHI؛ بازار ملی خرید و فروش عمده کالا و سامانه اعلام بار و حمل‌ونقل ایران">
<title>BARCHI | بازار ملی بار و کالا</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap');

:root {
  --navy:#071a35;
  --navy2:#102c50;
  --gold:#f4bd45;
  --gold2:#ffda83;
  --white:#fff;
  --bg:#f3f6fb;
  --text:#172b46;
  --muted:#718096;
  --border:#e5eaf1;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 margin:0;background:var(--bg);color:var(--text);
 font-family:'Vazirmatn',Tahoma,sans-serif;
}
a{text-decoration:none;color:inherit}
button,input,select{font:inherit}
button{cursor:pointer}
.container{width:min(1180px,92%);margin:auto}

/* HEADER */
header{
 background:var(--navy);color:white;
 position:sticky;top:0;z-index:100;
 box-shadow:0 5px 25px #071a3520;
}
.nav{
 min-height:82px;display:flex;align-items:center;
 justify-content:space-between;gap:20px;
}
.brand{display:flex;align-items:center;gap:10px}
.logo-icon{font-size:42px;color:var(--gold)}
.logo-text{
 font-size:31px;font-weight:900;
 color:var(--gold);letter-spacing:1px;
}
nav{display:flex;align-items:center;gap:27px}
nav a{font-size:14px;color:#e5ebf5;transition:.2s}
nav a:hover{color:var(--gold)}
.nav-actions{display:flex;align-items:center;gap:10px}
.btn{
 border:0;border-radius:10px;padding:12px 19px;
 font-weight:700;transition:.2s;
}
.btn:hover{transform:translateY(-2px)}
.btn-gold{background:var(--gold);color:var(--navy)}
.btn-outline{border:1px solid #ffffff50;color:white;background:transparent}
.menu-btn{display:none;background:none;border:0;color:white;font-size:25px}

/* HERO */
.hero{
 background:
 linear-gradient(90deg,#071a35 0%,#071a35ed 42%,#071a3540 100%),
 url('https://images.unsplash.com/photo-1519003722824-194d4455a60c?auto=format&fit=crop&w=2000&q=85') center/cover;
 min-height:510px;color:white;display:flex;align-items:center;
 position:relative;overflow:hidden;
}
.hero-content{max-width:670px;padding:75px 0}
.eyebrow{
 color:var(--gold);font-size:14px;font-weight:800;
 letter-spacing:1px;
}
.hero h1{font-size:clamp(34px,5vw,58px);line-height:1.5;margin:15px 0}
.hero h1 span{color:var(--gold)}
.hero p{font-size:17px;color:#d7e0ed;line-height:2.2;max-width:600px}
.hero-buttons{display:flex;gap:12px;flex-wrap:wrap;margin-top:28px}
.hero-buttons .btn{padding:15px 25px}
.hero-stats{
 display:flex;gap:35px;flex-wrap:wrap;margin-top:40px;
 border-top:1px solid #ffffff30;padding-top:22px;
}
.stat strong{display:block;font-size:23px;color:var(--gold)}
.stat small{color:#cbd5e1}

/* SEARCH */
.search-wrap{margin-top:-35px;position:relative;z-index:5}
.search-box{
 background:white;border-radius:17px;padding:23px;
 box-shadow:0 15px 45px #102c501c;
}
.search-tabs{display:flex;gap:10px;margin-bottom:20px;flex-wrap:wrap}
.search-tab{
 background:#f1f4f8;border:0;padding:11px 20px;
 border-radius:9px;color:var(--text);font-weight:700;
}
.search-tab.active{background:var(--navy);color:var(--gold)}
.search-fields{
 display:grid;grid-template-columns:2fr 1fr 1fr auto;gap:12px;
}
.field label{display:block;font-size:12px;color:var(--muted);margin-bottom:7px}
.field input,.field select{
 width:100%;padding:13px;border:1px solid var(--border);
 border-radius:9px;background:white;outline:none;color:var(--text);
}
.field input:focus,.field select:focus{border-color:var(--gold)}
.search-submit{align-self:end;padding:14px 25px}

/* SECTION */
section.content-section{padding:75px 0 15px}
.section-head{
 display:flex;align-items:end;justify-content:space-between;
 gap:15px;margin-bottom:27px;flex-wrap:wrap;
}
.section-head h2{font-size:27px;margin:0;color:var(--navy)}
.section-head p{color:var(--muted);margin:7px 0 0;font-size:14px}
.more{color:#a87614;font-weight:700;font-size:13px}

/* MARKET CARDS */
.market-grid{
 display:grid;grid-template-columns:1fr 1fr;gap:22px;
}
.market-card{
 border-radius:18px;padding:30px;color:white;
 min-height:245px;position:relative;overflow:hidden;
 display:flex;flex-direction:column;justify-content:space-between;
}
.market-card.freight{background:linear-gradient(120deg,#0a2547,#174c79)}
.market-card.wholesale{background:linear-gradient(120deg,#182d4b,#45516b)}
.market-card .big-icon{
 position:absolute;left:25px;top:20px;
 font-size:90px;opacity:.17;
}
.market-card h3{font-size:25px;margin:10px 0}
.market-card p{color:#dce5f1;line-height:2;max-width:400px;font-size:14px}
.market-card .btn{align-self:flex-start;margin-top:15px}

/* CATEGORIES */
.category-grid{
 display:grid;grid-template-columns:repeat(4,1fr);gap:15px;
}
.category{
 background:white;border:1px solid var(--border);
 border-radius:14px;padding:22px 12px;text-align:center;
 transition:.2s;
}
.category:hover{
 transform:translateY(-5px);border-color:var(--gold);
 box-shadow:0 10px 25px #102c5010;
}
.category .icon{font-size:34px}
.category h3{font-size:14px;margin:10px 0 4px}
.category small{color:var(--muted);font-size:11px}

/* LISTINGS */
.listing-grid{
 display:grid;grid-template-columns:repeat(3,1fr);gap:17px;
}
.listing{
 background:white;border:1px solid var(--border);
 border-radius:15px;padding:20px;
}
.listing-top{display:flex;justify-content:space-between;gap:10px}
.tag{
 background:#fff5df;color:#9c6c0c;
 padding:5px 10px;border-radius:6px;font-size:11px;
 font-weight:700;
}
.listing h3{font-size:17px;margin:17px 0 10px}
.listing p{font-size:13px;color:var(--muted);line-height:2}
.listing-bottom{
 display:flex;justify-content:space-between;align-items:center;
 border-top:1px solid var(--border);padding-top:13px;margin-top:15px;
}
.price{font-weight:800;color:var(--navy)}
.sample{font-size:10px;color:#9a6c15}

/* BENEFITS */
.benefits{
 display:grid;grid-template-columns:repeat(3,1fr);gap:20px;
}
.benefit{
 text-align:center;background:white;border-radius:15px;
 padding:28px 20px;border:1px solid var(--border);
}
.benefit .icon{font-size:37px}
.benefit h3{font-size:16px}
.benefit p{font-size:13px;color:var(--muted);line-height:2}

/* CTA */
.cta{
 background:linear-gradient(110deg,#071a35,#173b63);
 border-radius:20px;padding:40px;color:white;
 display:flex;justify-content:space-between;align-items:center;
 gap:20px;flex-wrap:wrap;
}
.cta h2{font-size:25px;margin:0 0 10px}
.cta p{color:#c9d5e5;margin:0}

/* FOOTER */
footer{background:#06152c;color:white;margin-top:75px;padding:48px 0 20px}
.footer-grid{
 display:grid;grid-template-columns:2fr 1fr 1fr;gap:35px;
}
footer h3{color:var(--gold)}
footer p,footer a{font-size:13px;color:#c5d0df;line-height:2.2}
.footer-links{display:flex;flex-direction:column;gap:5px}
.copyright{
 text-align:center;border-top:1px solid #ffffff20;
 padding-top:20px;margin-top:35px;color:#94a3b8;font-size:12px;
}

.notice{
 background:#fff7e6;border:1px solid #f4d58d;
 border-radius:10px;padding:12px 16px;color:#77540d;
 font-size:12px;margin-top:20px;line-height:2;
}

@media(max-width:850px){
 nav{display:none;position:absolute;top:82px;right:0;left:0;
 background:var(--navy);padding:20px;flex-direction:column;align-items:stretch}
 nav.open{display:flex}
 .menu-btn{display:block}
 .nav-actions .btn-outline{display:none}
 .search-fields{grid-template-columns:1fr 1fr}
 .search-submit{grid-column:1/-1}
 .category-grid{grid-template-columns:repeat(2,1fr)}
 .listing-grid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:550px){
 .nav{min-height:70px}
 .logo-text{font-size:25px}
 .logo-icon{font-size:32px}
 .hero{min-height:470px}
 .hero-content{padding:55px 0}
 .hero p{font-size:14px}
 .hero-stats{gap:20px}
 .search-fields{grid-template-columns:1fr}
 .market-grid,.listing-grid,.benefits,.footer-grid{grid-template-columns:1fr}
 .market-card{min-height:220px}
 .section-head h2{font-size:22px}
 .cta{padding:27px}
}
</style>
</head>

<body>

<header>
 <div class="container nav">
  <a href="#" class="brand">
   <span class="logo-icon">🚚</span>
   <span class="logo-text">BARCHI</span>
  </a>

  <nav id="nav">
   <a href="#freight">بازار بار</a>
   <a href="#wholesale">بازار عمده</a>
   <a href="#categories">دسته‌بندی کالاها</a>
   <a href="#services">خدمات</a>
  </nav>

  <div class="nav-actions">
   <button class="btn btn-outline" onclick="demo('ورود کاربران')">ورود / ثبت‌نام</button>
   <button class="btn btn-gold" onclick="demo('ثبت آگهی')">+ ثبت آگهی</button>
  </div>
  <button class="menu-btn" onclick="toggleMenu()">☰</button>
 </div>
</header>

<section class="hero">
 <div class="container">
  <div class="hero-content">
   <div class="eyebrow">بازار ملی تجارت و حمل‌ونقل ایران</div>
   <h1>بازار ملی <span>بار و کالا</span></h1>
   <p>
    بار پیدا کن، کالا معامله کن، راننده پیدا کن.
    تمام فرصت‌های تجارت و حمل‌ونقل ایران در یک پلتفرم.
   </p>
   <div class="hero-buttons">
    <button class="btn btn-gold" onclick="demo('ثبت آگهی رایگان')">ثبت آگهی رایگان ←</button>
    <a class="btn btn-outline" href="#markets">مشاهده بازار</a>
   </div>
   <div class="hero-stats">
    <div class="stat"><strong>۳۱</strong><small>استان ایران</small></div>
    <div class="stat"><strong>۲۴/۷</strong><small>دسترسی به بازار</small></div>
    <div class="stat"><strong>یک پلتفرم</strong><small>بار و تجارت</small></div>
   </div>
  </div>
 </div>
</section>

<div class="container search-wrap">
 <div class="search-box">
  <div class="search-tabs">
   <button class="search-tab active" id="tab-freight" onclick="setTab('freight')">🚚 جست‌وجوی بار</button>
   <button class="search-tab" id="tab-goods" onclick="setTab('goods')">📦 جست‌وجوی کالا</button>
  </div>
  <form id="searchForm" class="search-fields">
   <div class="field">
    <label id="searchLabel">نام بار یا مسیر موردنظر</label>
    <input id="keyword" placeholder="مثلاً بار خرما، بوشهر به تهران">
   </div>
   <div class="field">
    <label>استان</label>
    <select id="province">
     <option value="">همه استان‌ها</option>
     <option>بوشهر</option><option>تهران</option>
     <option>اصفهان</option><option>فارس</option>
     <option>خوزستان</option><option>هرمزگان</option>
     <option>خراسان رضوی</option><option>آذربایجان شرقی</option>
    </select>
   </div>
   <div class="field">
    <label>نوع فعالیت</label>
    <select id="activity">
     <option value="">همه موارد</option>
     <option>خرید</option><option>فروش</option><option>حمل</option>
    </select>
   </div>
   <button class="btn btn-gold search-submit">جست‌وجو 🔍</button>
  </form>
 </div>
</div>

<main class="container">

<section class="content-section" id="markets">
 <div class="section-head">
  <div>
   <h2>دو بازار، یک پلتفرم</h2>
   <p>تمام نیازهای تجارت و حمل‌ونقل در BARCHI</p>
  </div>
 </div>
 <div class="market-grid">
  <div class="market-card freight" id="freight">
   <div class="big-icon">🚛</div>
   <div>
    <span class="eyebrow">BARCHI FREIGHT</span>
    <h3>بازار بار و حمل‌ونقل</h3>
    <p>ثبت بار، جست‌وجوی بار، پیدا کردن راننده و ارتباط صاحبان بار با ناوگان حمل‌ونقل.</p>
   </div>
   <button class="btn btn-gold" onclick="demo('بازار بار')">ورود به بازار بار ←</button>
  </div>
  <div class="market-card wholesale" id="wholesale">
   <div class="big-icon">📦</div>
   <div>
    <span class="eyebrow">BARCHI WHOLESALE</span>
    <h3>بازار خرید و فروش عمده</h3>
    <p>ارتباط مستقیم تولیدکنندگان، تأمین‌کنندگان، فروشندگان و خریداران عمده در سراسر ایران.</p>
   </div>
   <button class="btn btn-gold" onclick="demo('بازار عمده')">ورود به بازار عمده ←</button>
  </div>
 </div>
</section>

<section class="content-section" id="categories">
 <div class="section-head">
  <div>
   <h2>دسته‌بندی معاملات عمده</h2>
   <p>کالای موردنظرت را سریع‌تر پیدا کن</p>
  </div>
  <a class="more" href="#wholesale">مشاهده همه ←</a>
 </div>
 <div class="category-grid">
  <div class="category"><div class="icon">🌴</div><h3>محصولات کشاورزی</h3><small>خرما، گندم، برنج و...</small></div>
  <div class="category"><div class="icon">🍎</div><h3>میوه و تره‌بار</h3><small>میوه، سبزی و صیفی‌جات</small></div>
  <div class="category"><div class="icon">🏗️</div><h3>مصالح ساختمانی</h3><small>سیمان، آجر و سنگ</small></div>
  <div class="category"><div class="icon">⚙️</div><h3>صنعت و ماشین‌آلات</h3><small>تجهیزات و مواد اولیه</small></div>
  <div class="category"><div class="icon">🐄</div><h3>دام و طیور</h3><small>محصولات دامی</small></div>
  <div class="category"><div class="icon">🥫</div><h3>مواد غذایی</h3><small>مواد غذایی و پروتئینی</small></div>
  <div class="category"><div class="icon">🔩</div><h3>آهن و فلزات</h3><small>فولاد و فلزات صنعتی</small></div>
  <div class="category"><div class="icon">📦</div><h3>سایر کالاها</h3><small>انواع معاملات عمده</small></div>
 </div>
</section>

<section class="content-section">
 <div class="section-head">
  <div>
   <h2>نمونه آگهی‌های بازار</h2>
   <p>نمایش آزمایشی طراحی کارت‌های آگهی</p>
  </div>
 </div>
 <div class="listing-grid" id="listings">
  <article class="listing">
   <div class="listing-top"><span class="tag">فروش عمده</span><span class="sample">نمونه نمایشی</span></div>
   <h3>خرمای کبکاب بوشهر</h3>
   <p>📍 بوشهر<br>📦 مقدار: ۲۰ تن<br>💰 قیمت: توافقی</p>
   <div class="listing-bottom"><span class="price">فروشنده عمده</span><button class="btn btn-gold" onclick="demo('جزئیات آگهی')">جزئیات</button></div>
  </article>
  <article class="listing">
   <div class="listing-top"><span class="tag">درخواست خرید</span><span class="sample">نمونه نمایشی</span></div>
   <h3>خرید سیمان عمده</h3>
   <p>📍 تهران<br>📦 مقدار: ۵۰۰ تن<br>💰 قیمت: توافقی</p>
   <div class="listing-bottom"><span class="price">خریدار عمده</span><button class="btn btn-gold" onclick="demo('جزئیات آگهی')">جزئیات</button></div>
  </article>
  <article class="listing">
   <div class="listing-top"><span class="tag">اعلام بار</span><span class="sample">نمونه نمایشی</span></div>
   <h3>بار تجاری به مقصد تهران</h3>
   <p>📍 بوشهر به تهران<br>🚛 نوع خودرو: تریلی<br>💰 کرایه: توافقی</p>
   <div class="listing-bottom"><span class="price">صاحب بار</span><button class="btn btn-gold" onclick="demo('جزئیات آگهی')">جزئیات</button></div>
  </article>
 </div>
 <div class="notice">توجه: آگهی‌های بالا صرفاً نمونه طراحی هستند و معامله یا فروش واقعی را نشان نمی‌دهند.</div>
</section>

<section class="content-section" id="services">
 <div class="section-head">
  <div>
   <h2>چرا BARCHI؟</h2>
   <p>تجارت و حمل‌ونقل ساده‌تر، سریع‌تر و یکپارچه‌تر</p>
  </div>
 </div>
 <div class="benefits">
  <div class="benefit"><div class="icon">🌐</div><h3>بازار سراسری ایران</h3><p>امکان ثبت و جست‌وجوی آگهی در تمام استان‌های کشور.</p></div>
  <div class="benefit"><div class="icon">🤝</div><h3>ارتباط مستقیم</h3><p>ارتباط خریدار، فروشنده، صاحب بار و راننده در یک محیط.</p></div>
  <div class="benefit"><div class="icon">🚚</div><h3>تجارت همراه با حمل</h3><p>امکان اتصال معاملات کالا به خدمات حمل‌ونقل.</p></div>
 </div>
</section>

<section class="content-section">
 <div class="cta">
  <div>
   <h2>تجارتت را با BARCHI شروع کن</h2>
   <p>به بازار ملی کالا و حمل‌ونقل ایران بپیوند.</p>
  </div>
  <button class="btn btn-gold" onclick="demo('عضویت در BARCHI')">شروع فعالیت رایگان ←</button>
 </div>
</section>

</main>

<footer>
 <div class="container">
  <div class="footer-grid">
   <div>
    <div class="brand"><span class="logo-icon">🚚</span><span class="logo-text">BARCHI</span></div>
    <p>بازار ملی کالا و حمل‌ونقل ایران؛ بستری برای ارتباط مستقیم فعالان تجارت و ناوگان حمل‌ونقل.</p>
   </div>
   <div>
    <h3>دسترسی سریع</h3>
    <div class="footer-links">
     <a href="#freight">بازار بار</a>
     <a href="#wholesale">بازار عمده</a>
     <a href="#categories">دسته‌بندی کالاها</a>
    </div>
   </div>
   <div>
    <h3>خدمات BARCHI</h3>
    <div class="footer-links">
     <a href="#services">معرفی خدمات</a>
     <a href="#" onclick="demo('ارتباط با ما')">ارتباط با ما</a>
     <a href="#" onclick="demo('قوانین')">قوانین و مقررات</a>
    </div>
   </div>
  </div>
  <div class="copyright">© 2026 BARCHI - تمامی حقوق محفوظ است.</div>
 </div>
</footer>

<script>
let currentTab='freight';

function demo(name){
 alert(name+' در مرحله بعدی توسعه BARCHI فعال خواهد شد.');
}

function toggleMenu(){
 document.getElementById('nav').classList.toggle('open');
}

function setTab(tab){
 currentTab=tab;
 document.getElementById('tab-freight').classList.toggle('active',tab==='freight');
 document.getElementById('tab-goods').classList.toggle('active',tab==='goods');
 document.getElementById('searchLabel').textContent=
 tab==='freight'?'نام بار یا مسیر موردنظر':'نام کالا یا محصول عمده';
 document.getElementById('keyword').placeholder=
 tab==='freight'?'مثلاً بار خرما، بوشهر به تهران':'مثلاً خرما، سیمان، آهن‌آلات';
}

document.getElementById('searchForm').addEventListener('submit',function(e){
 e.preventDefault();
 const keyword=document.getElementById('keyword').value.trim();
 const province=document.getElementById('province').value;
 const activity=document.getElementById('activity').value;
 if(!keyword&&!province&&!activity){
  alert('لطفاً حداقل یک مشخصه برای جست‌وجو وارد کن.');
  return;
 }
 alert('جست‌وجوی '+(currentTab==='freight'?'بار':'کالا')+
 '\nعبارت: '+keyword+'\nاستان: '+(province||'همه استان‌ها')+
 '\nنوع فعالیت: '+(activity||'همه موارد')+
 '\n\nسامانه جست‌وجوی واقعی در مرحله توسعه بعدی فعال می‌شود.');
});
</script>

</body>
</html>
BARCHI - Version 2 - December 2026
