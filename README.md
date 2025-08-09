# DINO
DINO
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>Ni buat si cantik ku </title>
  <link rel="stylesheet" href="style.css">
</head>
<body onmouseover="fullLayar()">
  <audio src="lagu/lagu.mp3" id="lagu" ></audio>
  <div class="bg">
    <div class="pesan">
      <img src="img/pesan.png" alt="" class="pesan" onclick="pesanHilang()">
      <span>klik</span>
    </div>
    <div class="content">
      <img src="img/kaku.webp" alt="" class="kado">
      <p class="kata"></p>
      <button class="iya" onclick="clik(this)">Iya 🤗</button>
      <button class="enggak" onclick="clik(this)">Enggak 🤪</button>
    </div>
  </div>
  <script src="script.js"></script>
</body>
</html>

const img = document.querySelector(".content .kado")
const kata = document.querySelector(".content .kata")
const button = document.querySelectorAll(".content button")
const ctn = document.querySelector(".content")

function clik (btn){
  btn.textContent == "Iya 🤗" ? img.src = "img/malu.gif" : img.src = "img/patahHati.gif" 
  button[0].style.display = "none"
  button[1].style.display = "none"
  ctn.style.height = "250px"
  ctn.style.width = "270px"
  return btn.textContent == "Iya 🤗" ? kata.textContent = "😍 ni buat si comel 🍊" : kata.textContent = "😭😭😭😭😭😭"
  
}
function content(){
  ctn.style.width = "300px"
  ctn.style.height = "400px"
  ctn.style.borderRadius = "5px"
  kata.textContent = "Hay, cuma mau ucapin, semangat ya 😊"
}
function pesanHilang(){
  const divpesan = document.querySelector("div.pesan")
  divpesan.style.display = "none"
  content()
  fullLayar()
  musik()
}

function fullLayar() {
			var elem = document.documentElement;

			if (elem.requestFullscreen) {
				elem.requestFullscreen();
			} else if (elem.webkitRequestFullscreen) {
				/* Safari */
				elem.webkitRequestFullscreen();
			} else if (elem.msRequestFullscreen) {
				/* IE11 */
				elem.msRequestFullscreen();
			}

		}

setTimeout(()=>{
  const span = document.querySelector("div.pesan span")
  span.style.opacity = ".2"
  musik()
}, 1000)

function musik(){
  const msk = document.getElementById("lagu")
  msk.play()
  msk.loop = true
}
setInterval(musik, 147000)



@import url('https://fonts.googleapis.com/css2?family=Righteous&display=swap');
*{
  padding: 0;
  margin: 0;
  transition: .5s;
}
.bg{
  width: 100%;
  height: 100vh;
  background-color: #ECCDB4;
  display: flex;
  justify-content: center;
  align-items: center;
}
div.pesan{
  width: 80px;
  background-color: transparent ;
  position: absolute;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  
}
div.pesan img.pesan{
  width: 100%;
  animation: imgPesan 1s infinite ease-in-out ;
}
div.pesan span{
  font-weight: bold;
  letter-spacing: 2px;
  font-size: 14px;
  user-select: none;
}
.content{
  width: 0;
  height: 0;
  padding: 5px;
  background-color: rgba(255,255,255, .5);
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  border-radius: 50%;
  box-shadow: 0 0 12px rgba(0,0,0, .1);
  overflow: hidden;
}
.content > *, div.pesan span{
  font-family: 'Righteous', cursive;
  color: black;
}
.content .kado{
  width: 150px;
  height: 170px;
  border: 2px solid rgba(0,0,0, .2);
}
.content .kata{
  width: 100%;
  margin: 20px 0;
  text-align: center;
  font-size: 25px;
}
.content button{
  width: 40%;
  margin: 0 10px;
  height: 60px;
  font-weight: bold;
  font-size: 16px;
  border: none;
  border-radius: 10px;
  margin-top: 40px;
  margin-bottom: 30px;
  background-color: #FFE5CA;
  letter-spacing: 2px;
}


@keyframes imgPesan {
  0%,100%{
    transform: rotate(10deg);
  }
  50%{
    transform: rotate(-10deg);
  }
}
