<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lead Score Card</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#f5f5f5;
    display:flex;
    justify-content:center;
    padding:20px;
}

.card{
    width:580px;
    background:#fff;
    border-radius:18px;
    overflow:hidden;
    border:1px solid #eee;
}

/* top tabs */

.tabs{
    display:flex;
    gap:35px;
    padding:22px 28px 12px;
    border-bottom:1px solid #eee;
}

.tab{
    font-size:16px;
    color:#909090;
    position:relative;
    font-weight:500;
}

.tab.active{
    color:#000;
    font-weight:600;
}

.tab.active::after{
    content:"";
    width:52px;
    height:3px;
    border-radius:10px;
    background:#ff2f71;
    position:absolute;
    bottom:-13px;
    left:0;
}

/* score section */

.score-section{
    display:flex;
    gap:25px;
    padding:28px;
}

.progress{
    width:95px;
    height:95px;
    border-radius:50%;
    background:
      conic-gradient(#acd96f 0 255deg,#ddd 255deg 360deg);
    position:relative;
}

.progress::before{
    content:"";
    position:absolute;
    width:75px;
    height:75px;
    background:#fff;
    border-radius:50%;
    top:10px;
    left:10px;
}

.score{
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    font-size:32px;
    font-weight:600;
    z-index:2;
}

.content{
    flex:1;
}

.heading{
    font-size:35px;
    font-weight:700;
    margin-bottom:8px;
}

.tag{
    display:inline-block;
    background:#eff5df;
    color:#555;
    padding:6px 12px;
    border-radius:6px;
    font-size:14px;
    margin-bottom:18px;
}

.desc{
    font-size:16px;
    line-height:1.6;
    color:#222;
    margin-bottom:18px;
}

.btn{
    border:none;
    background:#23252b;
    color:#fff;
    padding:14px 24px;
    border-radius:30px;
    font-size:15px;
    cursor:pointer;
    font-weight:500;
}

/* sections */

.section{
    padding:0 28px 25px;
}

.divider{
    border-top:1px solid #eee;
    margin-bottom:25px;
}

.section-title{
    display:flex;
    align-items:center;
    gap:10px;
    font-size:18px;
    font-weight:700;
    margin-bottom:20px;
}

.icon{
    font-size:22px;
}

ul{
    padding-left:25px;
}

li{
    margin-bottom:18px;
    color:#333;
    font-size:16px;
}

.highlight{
    color:#3d7fe8;
    font-weight:500;
}
</style>
</head>

<body>

<div class="card">

<div class="tabs">
<div class="tab active">Lead Score</div>
</div>

<div class="score-section">

<div class="progress">
<div class="score">80</div>
</div>

<div class="content">

<div class="heading">
Lead Score
</div>

<div class="tag">
Value has been changed from 71.00 to 80.00
</div>

<div class="desc">
Lead score looks good. High Priority lead.
Set up an appointment to convert lead.
</div>

<button class="btn">
Set an appointment
</button>

</div>
</div>

<div class="section">

<div class="divider"></div>

<div class="section-title">
<span class="icon">👍</span>
Supporting factors
</div>

<ul>
<li>Age: <span class="highlight">30 Years</span></li>
<li>Annual income is ₹8,50,000</li>
<li>Customer belongs to salaried segment</li>
<li>KYC documents are available and verified</li>
<li>Mobile number and email are verified</li>
<li>Lead source identified as high-conversion channel</li>
<li>Customer completed application form successfully</li>
</ul>

<div class="divider" style="margin-top:25px;"></div>

<div class="section-title">
<span class="icon">👎</span>
Negative factors
</div>

</div>

</div>

</body>
</html>
