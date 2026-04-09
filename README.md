# dipenoli-portfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dipen Oli | Portfolio</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r134/three.min.js"></script>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
scroll-behavior:smooth;
}

body{
background:black;
color:white;
overflow-x:hidden;
}

/* 3D BACKGROUND */

#bg{
position:fixed;
top:0;
left:0;
z-index:-1;
}

/* NAVBAR */

nav{
display:flex;
justify-content:space-between;
padding:20px 10%;
position:fixed;
width:100%;
background:rgba(0,0,0,0.5);
backdrop-filter:blur(10px);
}

nav h2{
color:#00e5ff;
}

nav ul{
display:flex;
list-style:none;
gap:30px;
}

nav a{
text-decoration:none;
color:white;
}

nav a:hover{
color:#00e5ff;
}

/* HERO */

.hero{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
animation:fadeIn 2s ease;
}

.hero h1{
font-size:60px;
}

.hero span{
color:#00e5ff;
}

.hero p{
width:60%;
margin-top:20px;
opacity:0.8;
}

.btn{
margin-top:30px;
padding:12px 30px;
border:none;
border-radius:30px;
background:#00e5ff;
cursor:pointer;
font-weight:bold;
transition:0.3s;
}

.btn:hover{
transform:scale(1.1);
}

/* SECTIONS */

section{
padding:100px 10%;
text-align:center;
}

.title{
font-size:40px;
margin-bottom:40px;
}

/* SKILLS */

.skills{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
}

.skill{
background:rgba(255,255,255,0.05);
padding:25px;
border-radius:10px;
transition:0.4s;
}

.skill:hover{
transform:translateY(-10px) scale(1.05);
background:rgba(0,229,255,0.1);
}

/* EXPERIENCE */

.projects{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
padding:30px;
background:rgba(255,255,255,0.05);
border-radius:10px;
transition:0.4s;
}

.card:hover{
transform:translateY(-10px);
background:rgba(0,229,255,0.1);
}

/* CONTACT */

input,textarea{
width:100%;
padding:12px;
margin:10px 0;
border:none;
border-radius:5px;
}

footer{
text-align:center;
padding:20px;
background:rgba(0,0,0,0.7);
}

/* ANIMATION */

@keyframes fadeIn{
from{opacity:0; transform:translateY(20px);}
to{opacity:1; transform:translateY(0);}
}

</style>
</head>

<body>

<canvas id="bg"></canvas>

<nav>

<h2>Dipen</h2>

<ul>
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#experience">Experience</a></li>
<li><a href="#education">Education</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</nav>

<div class="hero">

<h1>Hello I'm <span>Dipen Oli</span></h1>

<p>
Hotel Manager at Hotel Delight Family Restaurant and Bar, Surunga, Jhapa,
Nepal. Passionate hospitality professional focused on excellent guest
service, team leadership and efficient hotel operations.
</p>

<button class="btn" onclick="document.getElementById('about').scrollIntoView()">Explore</button>

</div>

<section id="about">

<h2 class="title">About Me</h2>

<p>
I am a hospitality professional with a Diploma in Hotel Management from
Good Shepherd Institute of Hospitality Management, Kalimpong, India.
I completed my Industrial Exposure Training at Hyatt Regency Gurgaon,
India where I gained experience in Culinary, Food & Beverage Service,
Front Office and Housekeeping.

Currently I work as Hotel Manager at Hotel Delight Family Restaurant
and Bar where I supervise hotel operations, manage staff teams,
maintain service quality and ensure excellent guest satisfaction.
</p>

</section>

<section id="skills">

<h2 class="title">Professional Skills</h2>

<div class="skills">

<div class="skill">Hotel Operations Management</div>
<div class="skill">Team Leadership</div>
<div class="skill">Customer Service Excellence</div>
<div class="skill">Inventory Management</div>
<div class="skill">Food & Beverage Service</div>
<div class="skill">Kitchen Coordination</div>
<div class="skill">Menu Development</div>
<div class="skill">Communication Skills</div>

</div>

</section>

<section id="experience">

<h2 class="title">Work Experience</h2>

<div class="projects">

<div class="card">
<h3>Hotel Manager</h3>
<p>
Hotel Delight Family Restaurant and Bar  
Surunga, Jhapa, Nepal  
April 2023 – Present

Managing overall hotel operations including restaurant service,
kitchen coordination, staff supervision and guest relations.
Ensuring high service standards, handling customer concerns,
overseeing inventory management and improving guest satisfaction.
</p>
</div>

<div class="card">
<h3>Industrial Exposure Training</h3>
<p>
Hyatt Regency, Gurgaon, Haryana, India

Completed 6 months Industrial Exposure Training gaining
experience in Culinary Department, Food & Beverage Service,
Front Office and Housekeeping operations.
</p>
</div>

<div class="card">
<h3>Leadership & Social Activities</h3>
<p>
President of Rotaract Club of Surunga (2021–2022).
Actively supervised Food & Beverage service in college
food festivals and organized high-profile outdoor
catering events during hospitality training.
</p>
</div>

</div>

</section>

<section id="education">

<h2 class="title">Education</h2>

<div class="projects">

<div class="card">
<h3>Diploma in Hotel Management</h3>
<p>
Good Shepherd Institute of Hospitality Management  
Kalimpong, West Bengal, India
</p>
</div>

<div class="card">
<h3>SLC – Class 10</h3>
<p>
Paragon Academy Boarding School  
Kankai Municipality-3, Jhapa, Nepal
</p>
</div>

<div class="card">
<h3>Diploma in Computer Accounting</h3>
<p>
Rising British Language and IT College
</p>
</div>

</div>

</section>

<section id="contact">

<h2 class="title">Contact</h2>

<p>📞 Phone: +977-9826922926</p>
<p>📧 Email: dipenoli123@gmail.com</p>
<p>📍 Location: Kankai Municipality-3, Jhapa, Nepal</p>

</section>

<footer>

<p>© 2026 Dipen Oli</p>

</footer>

<script>

/* THREE JS BACKGROUND */

const scene = new THREE.Scene()

const camera = new THREE.PerspectiveCamera(
75,
window.innerWidth / window.innerHeight,
0.1,
1000
)

const renderer = new THREE.WebGLRenderer({
canvas: document.querySelector('#bg')
})

renderer.setPixelRatio(window.devicePixelRatio)
renderer.setSize(window.innerWidth, window.innerHeight)

camera.position.setZ(30)

const geometry = new THREE.BufferGeometry()
const vertices = []

for (let i = 0; i < 5000; i++) {

vertices.push(
THREE.MathUtils.randFloatSpread(200)
)

}

geometry.setAttribute(
'position',
new THREE.Float32BufferAttribute(vertices, 3)
)

const material = new THREE.PointsMaterial({
color:0x00e5ff
})

const stars = new THREE.Points(geometry, material)

scene.add(stars)

function animate(){

requestAnimationFrame(animate)

stars.rotation.x += 0.0005
stars.rotation.y += 0.0005

renderer.render(scene,camera)

}

animate()

</script>

</body>
</html>
