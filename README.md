<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>

<title>DJ Phillips Vogue Rec</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Poppins',sans-serif;
    background:#050505;
    color:white;
    overflow-x:hidden;
}

/* VIDEO BACKGROUND */

video{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    object-fit:cover;
    z-index:-3;
    opacity:0.25;
}

.overlay{
    position:fixed;
    width:100%;
    height:100%;
    background:linear-gradient(to bottom,
    rgba(0,0,0,0.5),
    rgba(0,0,0,0.85));
    z-index:-2;
}

/* GLOW EFFECT */

.glow1,
.glow2{
    position:fixed;
    border-radius:50%;
    filter:blur(120px);
    z-index:-1;
}

.glow1{
    width:350px;
    height:350px;
    background:#6f00ff;
    top:-80px;
    left:-80px;
    opacity:0.4;
}

.glow2{
    width:300px;
    height:300px;
    background:#ff0099;
    bottom:-80px;
    right:-80px;
    opacity:0.3;
}

/* MAIN */

.container{
    width:100%;
    max-width:450px;
    margin:auto;
    padding:30px 20px 50px;
    text-align:center;
}

/* PROFILE */

.profile-img{
    width:150px;
    height:150px;
    border-radius:50%;
    object-fit:cover;
    border:4px solid #ff00cc;
    box-shadow:
    0 0 15px #ff00cc,
    0 0 40px #6f00ff;
    animation:pulse 2s infinite;
}

@keyframes pulse{
    0%{transform:scale(1);}
    50%{transform:scale(1.03);}
    100%{transform:scale(1);}
}

h1{
    margin-top:22px;
    font-size:34px;
    font-family:'Orbitron',sans-serif;
    letter-spacing:2px;
}

.subtitle{
    margin-top:12px;
    color:#cfcfcf;
    line-height:1.7;
    font-size:14px;
}

/* MUSIC VISUALIZER */

.visualizer{
    margin-top:30px;
    height:45px;
    display:flex;
    justify-content:center;
    align-items:flex-end;
    gap:6px;
}

.visualizer span{
    width:7px;
    background:linear-gradient(to top,#ff00cc,#6f00ff);
    border-radius:20px;
    animation:beat 1s infinite ease-in-out;
}

.visualizer span:nth-child(1){height:10px;animation-delay:0s;}
.visualizer span:nth-child(2){height:25px;animation-delay:0.2s;}
.visualizer span:nth-child(3){height:40px;animation-delay:0.4s;}
.visualizer span:nth-child(4){height:22px;animation-delay:0.6s;}
.visualizer span:nth-child(5){height:35px;animation-delay:0.8s;}

@keyframes beat{
    0%,100%{
        transform:scaleY(0.5);
    }
    50%{
        transform:scaleY(1.2);
    }
}

/* LINKS */

.links{
    margin-top:35px;
}

.link{
    display:flex;
    align-items:center;
    justify-content:center;
    gap:12px;
    text-decoration:none;
    color:white;
    margin-bottom:18px;
    padding:17px;
    border-radius:22px;
    font-weight:600;
    font-size:16px;
    backdrop-filter:blur(12px);
    background:rgba(255,255,255,0.08);
    border:1px solid rgba(255,255,255,0.1);
    transition:0.3s;
}

.link:hover{
    transform:translateY(-5px);
    background:linear-gradient(90deg,#6f00ff,#ff00cc);
    box-shadow:0 0 30px rgba(255,0,204,0.6);
}

.booking{
    background:linear-gradient(90deg,#ff00cc,#6f00ff);
}

/* EVENT SECTION */

.section-title{
    margin-top:45px;
    margin-bottom:18px;
    font-size:20px;
    font-family:'Orbitron',sans-serif;
}

.event-box{
    background:rgba(255,255,255,0.07);
    border:1px solid rgba(255,255,255,0.1);
    padding:18px;
    border-radius:22px;
    margin-bottom:15px;
    text-align:left;
    backdrop-filter:blur(10px);
}

.event-date{
    font-size:13px;
    color:#ff80df;
    margin-bottom:8px;
}

.event-name{
    font-size:18px;
    font-weight:600;
}

.event-location{
    margin-top:5px;
    color:#bfbfbf;
    font-size:14px;
}

/* SPOTIFY */

.spotify{
    margin-top:40px;
}

iframe{
    border-radius:20px;
    width:100%;
    height:152px;
    border:none;
}

/* FOOTER */

.footer{
    margin-top:40px;
    color:#8a8a8a;
    font-size:12px;
}

/* MOBILE */

@media(max-width:480px){

    h1{
        font-size:28px;
    }

    .link{
        font-size:15px;
    }
}

</style>
</head>
<body>

<!-- VIDEO BACKGROUND -->
<video autoplay muted loop playsinline>
    <source src="https://cdn.coverr.co/videos/coverr-dj-mixing-1560085145597?download=1080p" type="video/mp4">
</video>

<div class="overlay"></div>

<div class="glow1"></div>
<div class="glow2"></div>

<div class="container">

    <!-- PROFILE -->
    <img class="profile-img"
    src="https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?q=80&w=600&auto=format&fit=crop"
    alt="DJ">

    <h1>DJ Phillips Vogue Rec</h1>

    <div class="subtitle">
        Multi Genre DJ • Producer • Live Performance <br>
        Resident Club • Event • Festival • Private Party
    </div>

    <!-- MUSIC VISUALIZER -->
    <div class="visualizer">
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
    </div>

    <!-- LINKS -->
    <div class="links">

        <a class="link"
        href="https://spotify.com"
        target="_blank">
            🎵 Spotify Music
        </a>

        <a class="link"
        href="https://instagram.com"
        target="_blank">
            📸 Instagram
        </a>

        <a class="link"
        href="https://youtube.com"
        target="_blank">
            ▶ YouTube Live Set
        </a>

        <a class="link"
        href="https://wa.me/6281234567890"
        target="_blank">
            💬 WhatsApp
        </a>

        <a class="link booking"
        href="mailto:booking@djphillips.com">
            🚀 BOOKING PERFORMANCE
        </a>

    </div>

    <!-- EVENTS -->
    <div class="section-title">
        UPCOMING EVENTS
    </div>

    <div class="event-box">
        <div class="event-date">
            25 MAY 2026
        </div>

        <div class="event-name">
            Neon Future Party
        </div>

        <div class="event-location">
            Bandung, Indonesia
        </div>
    </div>

    <div class="event-box">
        <div class="event-date">
            14 JUNE 2026
        </div>

        <div class="event-name">
            Sunset EDM Festival
        </div>

        <div class="event-location">
            Bali, Indonesia
        </div>
    </div>

    <!-- SPOTIFY PLAYER -->
    <div class="spotify">

        <iframe
        src="https://open.spotify.com/embed/playlist/37i9dQZF1DX4dyzvuaRJ0n"
        allowfullscreen=""
        allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">
        </iframe>

    </div>

    <!-- FOOTER -->
    <div class="footer">
        © 2026 DJ Phillips Vogue Rec
    </div>

</div>

</body>
</html>
