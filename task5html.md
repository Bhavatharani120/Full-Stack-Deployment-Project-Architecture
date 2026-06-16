<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>E-Commerce Product Catalog</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f4f4f4;
}

header{
    background:#007bff;
    color:white;
    text-align:center;
    padding:20px;
}

.container{
    width:90%;
    margin:auto;
    padding:20px;
}

.search-box{
    width:100%;
    padding:12px;
    margin-bottom:20px;
    border:1px solid #ccc;
    border-radius:5px;
}

.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card img{
    width:100%;
    height:200px;
    object-fit:cover;
}

.card-content{
    padding:15px;
}

.price{
    color:green;
    font-size:20px;
    font-weight:bold;
    margin:10px 0;
}

button{
    width:100%;
    padding:10px;
    border:none;
    background:#007bff;
    color:white;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#0056b3;
}

footer{
    text-align:center;
    background:#222;
    color:white;
    padding:15px;
    margin-top:30px;
}
</style>
</head>

<body>

<header>
    <h1>E-Commerce Product Catalog</h1>
    <p>Final Capstone Project</p>
</header>

<div class="container">

    <input type="text" id="search" class="search-box"
    placeholder="Search Products...">

    <div class="products" id="productContainer"></div>

</div>

<footer>
    © 2026 E-Commerce Catalog | Developed by Bhavatharani
</footer>

<script>

const products = [

{
name:"Laptop",
price:"₹50,000",
image:"https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=600"
},

{
name:"Smartphone",
price:"₹25,000",
image:"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=600"
},

{
name:"Headphones",
price:"₹3,000",
image:"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600"
},

{
name:"Smart Watch",
price:"₹5,000",
image:"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600"
},

{
name:"Camera",
price:"₹40,000",
image:"https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=600"
},

{
name:"Gaming Mouse",
price:"₹1,500",
image:"https://images.unsplash.com/photo-1527814050087-3793815479db?w=600"
}

];

const container =
document.getElementById("productContainer");

function displayProducts(items){

container.innerHTML="";

items.forEach(product=>{

container.innerHTML += `

<div class="card">
<img src="${product.image}">
<div class="card-content">
<h3>${product.name}</h3>
<p class="price">${product.price}</p>
<button>Add To Cart</button>
</div>
</div>

`;

});

}

displayProducts(products);

document.getElementById("search")
.addEventListener("keyup",function(){

const value =
this.value.toLowerCase();

const filtered =
products.filter(product =>
product.name.toLowerCase()
.includes(value)
);

displayProducts(filtered);

});

</script>

</body>
</html>
