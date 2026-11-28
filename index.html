<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>YO VISTO ASI | Indumentaria</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:white;font-family:Arial,sans-serif}
header{padding:22px 6%;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #292929}
.logo{font-size:25px;font-weight:900;letter-spacing:2px}
.logo span{color:#75AADB}
button{cursor:pointer;border:0;padding:12px 18px;font-weight:bold}
.lima{background:#75AADB;color:#111}
.hero{padding:75px 7%;background:linear-gradient(120deg,#171717,#303030);text-align:center}
.hero h1{font-size:clamp(38px,7vw,75px);margin:0}
.hero h1 span{color:#75AADB}
.hero p{color:#bbb;font-size:17px}
section{padding:40px 6%}
h2{font-size:27px}
.productos{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:22px}
.producto{background:#;border-radius:10px;overflow:hidden}
.producto img{width:100%;height:260px;object-fit:cover;background:#333}
.detalle{padding:15px}
.detalle p{color:#aaa}
.precio{font-size:21px;color:#75AADB;font-weight:bold}
input,select{width:100%;padding:12px;margin:7px 0;background:#222;color:white;border:1px solid #555;border-radius:5px}
#admin{display:none;background:#202020;padding:25px;margin:20px 6%;border:1px solid #75AADB;border-radius:10px}
#carrito{padding:20px 6%;background:#}
footer{text-align:center;padding:30px;color:#888}
</style>
</head>
<body>

<header>
<div class="logo">YO VISTO <span>ASI.</span></div>
<button class="lima" onclick="verCarrito()">🛒 CARRITO (<span id="cantidad">0</span>)</button>
</header>

<div class="hero">
<h1>VESTÍ COMO <span>QUERÉS.</span></h1>
<p>Tu estilo. Tus reglas. Tu identidad.</p>
<button class="lima" onclick="document.getElementById('catalogo').scrollIntoView()">VER COLECCIÓN</button>
</div>

<section id="catalogo">
<h2>ÚLTIMOS INGRESOS <span style="color:#75AADB">.</span></h2>
<div class="productos" id="productos"></div>
</section>

<div id="carrito">
<h2>MI CARRITO</h2>
<div id="listaCarrito">Todavía no agregaste productos.</div>
<h3 id="total">Total: $0</h3>
<button class="lima" onclick="alert('Próximamente habilitaremos los pagos con Mercado Pago.')">CONTINUAR COMPRA</button>
</div>

<section>
<button onclick="accesoAdmin()">⚙ ADMINISTRACIÓN</button>
<div id="admin">
<h2>PANEL ADMINISTRADOR</h2>
<p>Agregar un producto a tu tienda</p>
<input id="nombre" placeholder="Nombre del producto">
<input id="precio" type="number" placeholder="Precio">
<input id="foto" placeholder="URL de la foto del producto">
<input id="talles" placeholder="Talles (S, M, L, XL)">
<input id="colores" placeholder="Colores disponibles">
<button class="lima" onclick="agregarProducto()">PUBLICAR PRODUCTO</button>
<button onclick="cerrarAdmin()">CERRAR</button>
</div>
</section>

<footer>YO VISTO ASI © 2026 | TU ESTILO, TU IDENTIDAD.</footer>

<script>
let productos=JSON.parse(localStorage.getItem('productosYVA'))||[
{nombre:'Remera Oversize',precio:25000,foto:'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600',talles:'S, M, L, XL',colores:'Negro, Blanco'},
{nombre:'Buzo Urbano',precio:45000,foto:'https://images.unsplash.com/photo-1556821840-3a63f95609a7?w=600',talles:'M, L, XL',colores:'Negro, Gris'}
];
let carrito=[];

function guardar(){
localStorage.setItem('productosYVA',JSON.stringify(productos));
mostrarProductos();
}

function mostrarProductos(){
document.getElementById('productos').innerHTML=productos.map((p,i)=>`
<div class="producto">
<img src="${p.foto}" alt="${p.nombre}">
<div class="detalle">
<h3>${p.nombre}</h3>
<p>Talles: ${p.talles}</p>
<p>Colores: ${p.colores}</p>
<div class="precio">$${Number(p.precio).toLocaleString('es-AR')}</div>
<button class="lima" onclick="agregarCarrito(${i})">AGREGAR AL CARRITO</button>
</div></div>`).join('');
}

function agregarCarrito(i){
carrito.push(productos[i]);
document.getElementById('cantidad').textContent=carrito.length;
actualizarCarrito();
alert('¡Producto agregado!');
}

function actualizarCarrito(){
let total=carrito.reduce((s,p)=>s+Number(p.precio),0);
document.getElementById('listaCarrito').innerHTML=carrito.length?
carrito.map(p=>`<p>${p.nombre} - $${Number(p.precio).toLocaleString('es-AR')}</p>`).join(''):'Todavía no agregaste productos.';
document.getElementById('total').textContent='Total: $'+total.toLocaleString('es-AR');
}

function verCarrito(){
document.getElementById('carrito').scrollIntoView({behavior:'smooth'});
}

function accesoAdmin(){
let clave=prompt('Ingresá la contraseña de administrador:');
if(clave==='YVA2026'){
document.getElementById('admin').style.display='block';
}else if(clave!==null){alert('Contraseña incorrecta');}
}

function cerrarAdmin(){
document.getElementById('admin').style.display='none';
}

function agregarProducto(){
let nombre=document.getElementById('nombre').value;
let precio=document.getElementById('precio').value;
let foto=document.getElementById('foto').value;
let talles=document.getElementById('talles').value;
let colores=document.getElementById('colores').value;

if(!nombre||!precio||!foto){alert('Completá nombre, precio y foto');return;}

productos.push({nombre,precio,foto,talles,colores});
guardar();
alert('¡Producto agregado!');
['nombre','precio','foto','talles','colores'].forEach(id=>document.getElementById(id).value='');
}

mostrarProductos();
</script>
</body>
</html>
