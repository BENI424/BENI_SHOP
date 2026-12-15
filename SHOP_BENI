<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>BENI SHOP</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
background:#101010;
color:white;
font-family:Tahoma,Arial;
}
header{
background:#1b1b1b;
padding:25px 15px;
text-align:center;
border-bottom:2px solid #e32636;
}
header h1{color:#ff3344;font-size:32px}
header p{color:#ccc}
nav{
display:flex;
justify-content:center;
gap:12px;
padding:15px;
flex-wrap:wrap;
}
button{
background:#e32636;
border:0;
padding:12px 20px;
color:white;
border-radius:9px;
cursor:pointer;
}
.hero{
text-align:center;
padding:55px 15px;
background:linear-gradient(135deg,#252525,#111);
}
.hero h2{font-size:27px}
.hero span{color:#ff3344}
.container{padding:20px;max-width:1000px;margin:auto}
.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:18px;
}
.card{
background:#202020;
border:1px solid #383838;
border-radius:15px;
padding:20px;
text-align:center;
}
.card .icon{font-size:48px}
.card h3{color:#ff4455}
.price{color:#00dc91;font-weight:bold}
.card button{width:100%;margin-top:12px}
footer{
background:#1b1b1b;
text-align:center;
padding:25px;
margin-top:40px;
color:#aaa;
}
</style>
</head>
<body>

<header>
<h1>BENI SHOP</h1>
<p>فروشگاه گیمینگ بنی</p>
</header>

<nav>
<button onclick="show('all')">همه محصولات</button>
<button onclick="show('cod')">کالاف دیوتی</button>
<button onclick="show('clash')">کلش آف کلنز</button>
</nav>

<section class="hero">
<h2>به <span>BENI SHOP</span> خوش آمدید</h2>
<p>فروشگاه محصولات گیمینگ</p>
</section>

<div class="container">
<h2 style="text-align:center">محصولات فروشگاه</h2>

<div class="products">

<div class="card cod">
<div class="icon">🎮</div>
<h3>سی پی کالاف</h3>
<p>خرید سی پی کالاف دیوتی موبایل</p>
<p class="price">قیمت: تماس بگیرید</p>
<button onclick="alert('برای سفارش با پشتیبانی تماس بگیرید')">ثبت سفارش</button>
</div>

<div class="card cod">
<div class="icon">🔫</div>
<h3>اکانت کالاف</h3>
<p>انواع اکانت کالاف دیوتی موبایل</p>
<p class="price">قیمت: تماس بگیرید</p>
<button onclick="alert('برای سفارش با پشتیبانی تماس بگیرید')">ثبت سفارش</button>
</div>

<div class="card clash">
<div class="icon">⚔️</div>
<h3>اکانت کلش</h3>
<p>انواع اکانت کلش آف کلنز</p>
<p class="price">قیمت: تماس بگیرید</p>
<button onclick="alert('برای سفارش با پشتیبانی تماس بگیرید')">ثبت سفارش</button>
</div>

</div>
</div>

<footer>
<h3>BENI SHOP</h3>
<p>فروشگاه گیمینگ بنی</p>
<p>تمام حقوق محفوظ است.</p>
</footer>

<script>
function show(type){
document.querySelectorAll('.card').forEach(card=>{
card.style.display =
type==='all'||card.classList.contains(type)
?'block':'none';
});
}
</script>

</body>
</html>
