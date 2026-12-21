# Apologise-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>I'm Sorry ❤️</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{
    background:#07050b;color:#fff;font-family:Georgia,"Times New Roman",serif;
    overflow-x:hidden;
  }
  section{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:70px 22px}
  .hero{
    text-align:center;
    background:
      radial-gradient(circle at 50% 35%,rgba(193,71,145,.22),transparent 35%),
      linear-gradient(#07050b,#100713);
  }
  .hero h1{font-size:clamp(3rem,12vw,7rem);font-weight:400;letter-spacing:2px}
  .hero p{margin-top:24px;color:#cdb9ca;font-family:Arial,sans-serif;font-size:1rem}
  .heart{font-size:2rem;animation:pulse 1.7s infinite;margin-top:25px}
  @keyframes pulse{50%{transform:scale(1.22);opacity:.7}}

  .card{
    max-width:800px;text-align:center;line-height:1.8;
    background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.08);
    border-radius:28px;padding:45px 30px;box-shadow:0 0 80px rgba(190,65,150,.08)
  }
  .card h2{font-size:2.3rem;font-weight:400;margin-bottom:22px}
  .card p{color:#d7cbd5;font-family:Arial,sans-serif;font-size:1.02rem}
  .signature{margin-top:30px;font-size:1.25rem;color:#f1c4df}

  .scroll{position:absolute;bottom:25px;font:12px Arial;color:#8e788c;letter-spacing:3px}

  /* Animated ending */
  #ending{
    position:relative;min-height:100vh;overflow:hidden;
    background:radial-gradient(circle at 50% 80%,#24102a 0%,#09060d 48%,#030206 100%);
    flex-direction:column;
  }
  .code{
    position:absolute;top:7%;left:5%;right:5%;height:44%;
    color:#9b7c9b;font:13px/1.65 "Courier New",monospace;
    opacity:.6;white-space:pre-wrap;pointer-events:none;
    mask-image:linear-gradient(to bottom,transparent,#000 15%,#000 85%,transparent);
  }
  .tree-wrap{position:relative;width:min(520px,95vw);height:390px;margin-top:70px}
  .trunk{
    position:absolute;left:50%;bottom:0;width:10px;height:0;
    background:linear-gradient(90deg,#432b39,#a96b83,#432b39);
    transform:translateX(-50%);border-radius:10px;
    animation:grow 4s ease-out forwards;
  }
  @keyframes grow{to{height:245px}}
  .branch{
    position:absolute;width:5px;height:0;background:#8b536b;border-radius:8px;
    transform-origin:bottom;animation:branch 2s ease-out forwards;
    animation-delay:2.4s
  }
  .b1{left:43%;bottom:105px;transform:rotate(-42deg)}
  .b2{left:53%;bottom:145px;transform:rotate(42deg)}
  .b3{left:45%;bottom:175px;transform:rotate(-55deg)}
  .b4{left:52%;bottom:205px;transform:rotate(52deg)}
  @keyframes branch{to{height:90px}}

  .blossom{
    position:absolute;width:11px;height:11px;border-radius:50%;
    background:#ff9ed4;box-shadow:0 0 13px #ff75bf;
    opacity:0;animation:bloom 1s forwards;
  }
  @keyframes bloom{to{opacity:1;transform:scale(1.15)}}

  .final{
    position:absolute;bottom:6%;text-align:center;opacity:0;
    animation:fadein 2.5s 6s forwards;padding:0 20px
  }
  .final h2{font-size:clamp(2rem,7vw,4rem);font-weight:400}
  .final p{margin-top:12px;color:#bca9b9;font:14px Arial}
  @keyframes fadein{to{opacity:1}}

  .petal{
    position:absolute;top:-30px;width:8px;height:13px;background:#ef83bd;
    border-radius:100% 0 100% 0;opacity:.7;animation:fall linear infinite;
  }
  @keyframes fall{
    0%{transform:translateY(-30px) rotate(0deg)}
    100%{transform:translateY(110vh) translateX(120px) rotate(540deg)}
  }

  .btn{
    display:inline-block;margin-top:28px;padding:13px 24px;border:1px solid #b86b9c;
    border-radius:999px;color:#f2c7df;text-decoration:none;font-family:Arial,sans-serif;
    transition:.3s
  }
  .btn:hover{background:#b86b9c;color:#120812;box-shadow:0 0 25px #b86b9c}
</style>
</head>
<body>

<section class="hero">
  <div>
    <div class="heart">♡</div>
    <h1>I'm Sorry.</h1>
    <p>There are things I wish I could take back.</p>
  </div>
  <div class="scroll">SCROLL ↓</div>
</section>

<section>
  <div class="card">
    <h2>I won't make excuses.</h2>
    <p>
      I hurt you, and I know that saying “sorry” doesn't erase what happened.
      What I did was my choice, and you deserved honesty, loyalty and respect
      from me. I am genuinely sorry for breaking your trust and for the pain
      I caused you.
    </p>
    <div class="signature">I take responsibility for it.</div>
  </div>
</section>

<section>
  <div class="card">
    <h2>You deserved better.</h2>
    <p>
      You deserved someone who protected your trust instead of breaking it.
      I understand that an apology doesn't mean you have to forgive me,
      come back to me, or even reply. I only wanted to say what I should
      have said a long time ago.
    </p>
    <div class="signature">Thank you for the memories we had. ❤️</div>
  </div>
</section>

<section id="ending">
  <div class="code" id="code"></div>
  <div class="tree-wrap" id="tree">
    <div class="trunk"></div>
    <div class="branch b1"></div><div class="branch b2"></div>
    <div class="branch b3"></div><div class="branch b4"></div>
  </div>

  <div class="final">
    <h2>I can't change the past.</h2>
    <p>But I can learn from it, grow from it, and become better.</p>
    <p style="margin-top:18px;color:#f0bddc">I'm truly sorry.</p>
  </div>
</section>

<script>
const codeLines = [
  "const trust = precious;",
  "const memories = forever;",
  "let mistakes = 1;",
  "let excuses = 0;",
  "",
  "function takeResponsibility(){",
  "    ownTheMistake();",
  "    learnFromIt();",
  "    becomeBetter();",
  "}",
  "",
  "if (I_could_restart) {",
  "    choose_honesty();",
  "    protect_your_trust();",
  "}",
  "",
  "// Some things cannot be undone.",
  "// But people can choose to grow."
];

const code = document.getElementById("code");
let i=0;
function typeCode(){
  if(i < codeLines.length){
    code.textContent += codeLines[i] + "\n";
    i++;
    setTimeout(typeCode, 170);
  }
}
const observer = new IntersectionObserver(entries=>{
  if(entries[0].isIntersecting){
    typeCode();
    observer.disconnect();
  }
},{threshold:.25});
observer.observe(document.getElementById("ending"));

const tree=document.getElementById("tree");
const positions=[
  [39,57],[48,43],[58,52],[34,43],[65,39],[43,31],
  [54,27],[70,29],[30,60],[61,61],[51,17],[76,47]
];
positions.forEach(([x,y],n)=>{
  const b=document.createElement("div");
  b.className="blossom";
  b.style.left=x+"%"; b.style.bottom=y+"%";
  b.style.animationDelay=(3.7+n*.18)+"s";
  tree.appendChild(b);
});

for(let i=0;i<24;i++){
  const p=document.createElement("div");
  p.className="petal";
  p.style.left=Math.random()*100+"%";
  p.style.animationDuration=(5+Math.random()*7)+"s";
  p.style.animationDelay=(Math.random()*7)+"s";
  document.getElementById("ending").appendChild(p);
}
</script>
</body>
</html>
