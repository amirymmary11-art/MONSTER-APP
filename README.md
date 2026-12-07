<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>MONSTER MINES PREDICTOR</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:#050b08;
    color:white;
    font-family:Arial,sans-serif;
    text-align:center;
    padding:20px;
}

.container{
    max-width:430px;
    margin:auto;
    background:#0b1510;
    border:1px solid #00ff77;
    border-radius:18px;
    padding:20px;
    box-shadow:0 0 25px #00ff7730;
}

.logo{
    color:#00ff77;
    font-size:27px;
    font-weight:bold;
    margin:15px 0;
    text-shadow:0 0 12px #00ff77;
}

.subtitle{
    color:#aaa;
    font-size:12px;
    margin-bottom:25px;
}

.status{
    background:#10251a;
    padding:12px;
    border-radius:10px;
    color:#00ff77;
    margin-bottom:20px;
    font-size:13px;
}

label{
    display:block;
    margin:15px;
    color:#00ff77;
}

select{
    width:100%;
    padding:13px;
    background:#07100b;
    color:white;
    border:1px solid #00ff77;
    border-radius:8px;
    font-size:16px;
}

.grid{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:9px;
    margin:25px 0;
}

.cell{
    aspect-ratio:1/1;
    background:#15251b;
    border:1px solid #245c3b;
    border-radius:9px;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:25px;
    color:#555;
    transition:0.3s;
}

.cell.safe{
    background:#003c22;
    border:1px solid #00ff77;
    color:#00ff77;
    box-shadow:0 0 12px #00ff7750;
}

button{
    width:100%;
    padding:16px;
    border:none;
    border-radius:9px;
    background:#00ff77;
    color:#001b0b;
    font-size:16px;
    font-weight:bold;
    cursor:pointer;
    margin-top:10px;
}

button:active{
    transform:scale(.97);
}

.reset{
    background:#17251c;
    color:#00ff77;
    border:1px solid #00ff77;
}

.result{
    margin:20px 0;
    padding:15px;
    background:#10251a;
    border-radius:10px;
    color:#00ff77;
    min-height:50px;
}

.footer{
    margin-top:25px;
    color:#666;
    font-size:11px;
}

.warning{
    font-size:11px;
    color:#aaa;
    line-height:1.6;
    margin-top:15px;
}

</style>
</head>

<body>

<div class="container">

<div class="logo">
MONSTER MINES
</div>

<div class="subtitle">
⚡ ADVANCED SIGNAL GENERATOR ⚡
</div>

<div class="status">
● SYSTEM ONLINE
</div>

<label>SELECT NUMBER OF MINES</label>

<select id="mines">
<option value="3">3 MINES</option>
<option value="5">5 MINES</option>
<option value="7">7 MINES</option>
<option value="10">10 MINES</option>
<option value="15">15 MINES</option>
<option value="20">20 MINES</option>
</select>

<div class="grid" id="grid"></div>

<div class="result" id="result">
WAITING FOR SIGNAL...
</div>

<button onclick="generateSignal()">
⚡ GENERATE SIGNAL
</button>

<button class="reset" onclick="resetGrid()">
↻ RESET GRID
</button>

<div class="warning">
DEMO MODE: Signals are randomly generated.
They cannot predict actual casino Mines results.
</div>

<div class="footer">
POWERED BY MONSTER TECH<br>
MONSTER MINES PREDICTOR V1.0
</div>

</div>

<script>

const grid = document.getElementById("grid");

function createGrid(){

    grid.innerHTML = "";

    for(let i=0;i<25;i++){

        let cell = document.createElement("div");

        cell.className = "cell";

        cell.innerHTML = "◆";

        cell.id = "cell"+i;

        grid.appendChild(cell);

    }

}

function generateSignal(){

    resetGrid();

    let mines = parseInt(
        document.getElementById("mines").value
    );

    let safeCount = 25 - mines;

    // Random demo suggestions
    let signalCount = 4;

    let positions = [];

    while(positions.length < signalCount){

        let random = Math.floor(Math.random()*25);

        if(!positions.includes(random)){
            positions.push(random);
        }

    }

    positions.forEach((position,index)=>{

        setTimeout(()=>{

            let cell = document.getElementById(
                "cell"+position
            );

            cell.classList.add("safe");

            cell.innerHTML = "💎";

        },index*350);

    });

    document.getElementById("result").innerHTML =
    "⚡ SIGNAL GENERATED!<br><br>" +
    "💎 Suggested Tiles: " + signalCount +
    "<br>💣 Selected Mines: " + mines;

}

function resetGrid(){

    for(let i=0;i<25;i++){

        let cell = document.getElementById("cell"+i);

        cell.className = "cell";

        cell.innerHTML = "◆";

    }

    document.getElementById("result").innerHTML =
    "WAITING FOR SIGNAL...";

}

createGrid();

</script>

</body>
</html>
