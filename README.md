<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PromoConnect</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI', sans-serif;
}

body{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background: linear-gradient(135deg, #0b1a2e, #071426);
    color:white;
    padding:20px;
}

.container{
    width:90%;
    max-width:380px;
    padding:25px;
    border-radius:20px;
    background: rgba(255,255,255,0.06);
    backdrop-filter: blur(12px);
    box-shadow: 0 15px 35px rgba(0,0,0,0.5);
    text-align:center;
    max-height:92vh;
    overflow-y:auto;
    border:1px solid rgba(255,255,255,0.1);
}

/* LOGO */
.logo{
    width:95px;
    height:95px;
    object-fit:cover;
    border-radius:22px;
    box-shadow: 0 10px 20px rgba(0,0,0,0.4);
    margin-bottom:15px;
    border:2px solid rgba(255,255,255,0.2);
}

/* TEXT */
h1{
    color:#4fc3f7;
    font-size:24px;
    margin-bottom:6px;
}

h2{
    font-size:15px;
    color:#81d4fa;
    margin:14px 0 6px;
    text-align:left;
}

.subtitle{
    font-size:14px;
    color:#81d4fa;
    margin-bottom:10px;
}

p{
    font-size:13px;
    color:#d7e3e8;
    line-height:1.6;
    margin-bottom:12px;
    text-align:justify;
}

.list{
    text-align:left;
    font-size:13px;
    color:#d7e3e8;
    line-height:1.7;
    margin-bottom:12px;
    background: rgba(255,255,255,0.04);
    padding:12px;
    border-radius:10px;
}

/* BUTTONS */
.button-group{
    display:flex;
    gap:10px;
    margin-top:15px;
}

button{
    flex:1;
    padding:11px;
    border:none;
    border-radius:10px;
    background:#4fc3f7;
    color:#002b36;
    font-weight:bold;
    cursor:pointer;
    transition:0.3s ease;
    font-size:14px;
}

button:hover{
    background:#81d4fa;
    transform:translateY(-2px);
}

.secondary{
    background:transparent;
    border:1px solid #4fc3f7;
    color:#4fc3f7;
}

.secondary:hover{
    background:#4fc3f7;
    color:#002b36;
}

/* SCREENS */
.screen{
    display:none;
    animation:fade 0.4s ease;
}

.active{
    display:block;
}

@keyframes fade{
    from{
        opacity:0;
        transform:translateY(10px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

/* SCROLLBAR */
.container::-webkit-scrollbar{
    width:6px;
}

.container::-webkit-scrollbar-thumb{
    background:#4fc3f7;
    border-radius:10px;
}
</style>
</head>

<body>

<div class="container">

    <!-- SCREEN 1 -->
    <div class="screen active" id="screen1">

        <!-- Replace logo.png with your actual logo file -->
        <img src="logo.png" alt="PromoConnect Logo" class="logo">

        <h1>PromoConnect</h1>
        <div class="subtitle">Mobile Application</div>

        <p style="text-align:center;">
            Helping Small Businesses Connect, Promote, and Grow
        </p>

        <div class="button-group">
            <button onclick="show('screen2')">Next</button>
        </div>
    </div>

    <!-- SCREEN 2 -->
    <div class="screen" id="screen2">

        <h1>Group Information</h1>

        <p style="text-align:center;">
            <strong>Group 2</strong>
        </p>

        <div class="list">
            • Caranay, John Reinier P.<br>
            • Chico, Ronianne Kim V.<br>
            • Dela Cruz, Janelle Anne R.<br>
            • Regalado, Wendel Mark G.<br>
            • Lopez, Khenji T.
        </div>

        <div class="button-group">
            <button class="secondary" onclick="show('screen1')">Back</button>
            <button onclick="show('screen3')">Next</button>
        </div>
    </div>

    <!-- SCREEN 3 -->
    <div class="screen" id="screen3">

        <h1>About the App</h1>

        <h2>What It Does</h2>
        <p>
            PromoConnect is a mobile and web application that helps users discover nearby promotions,
            discounts, rewards, and special deals from local small businesses. It also allows customers
            to claim promos, earn loyalty points, and communicate directly with businesses through the platform.
        </p>

        <h2>Target Users</h2>
        <div class="list">
            • Students<br>
            • Young professionals<br>
            • Working adults<br>
            • Budget-conscious consumers<br>
            • Small business owners such as cafés, food stalls, retail shops, salons, and online sellers
        </div>

        <h2>Business Problem Solved</h2>
        <p>
            Many small businesses struggle to attract customers, promote their products effectively,
            and compete with larger brands because of limited marketing budgets. At the same time,
            customers often find it difficult to discover affordable deals and trusted local promotions.
            PromoConnect solves this by connecting businesses with potential customers in one digital platform.
        </p>

        <h2>Why It Is Useful</h2>
        <p>
            PromoConnect helps customers save money while discovering nearby businesses and rewards.
            For businesses, it provides an affordable way to promote offers, increase visibility,
            attract repeat customers, and monitor campaign performance through analytics.
        </p>

        <div class="button-group">
            <button class="secondary" onclick="show('screen2')">Back</button>
            <button onclick="continueLogin()">Continue</button>
        </div>
    </div>

</div>

<script>
function show(id){
    document.querySelectorAll('.screen').forEach(screen => {
        screen.classList.remove('active');
    });

    document.getElementById(id).classList.add('active');
}

function continueLogin(){
    alert("Proceeding to Login Page...");
}
</script>

</body>
</html>
[InternetShortcut]
URL=https://johnreinier6-alt.github.io/PromoConnect./?fbclid=IwZXh0bgNhZW0CMTAAYnJpZBExVjVmb0lMYTViWkpjdXdwRHNydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR4oxfDgm41Y26Au1KrOp0w1Opir0FuJPOqg9Se3Unk1a1tBEuzl1y1KIPRJ5A_aem_jD9yo3T8PVqKpIHSZojrpw
