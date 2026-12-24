Welcome to my explorable
<!DOCTYPE html>
<html>
  <head>
    <title> Pizza Math</title>
    <style>
      .pizza {
        display: inline-block;
        width: 100px;
        height: 100px;
        background: #f6c945;
        border: 8px solid #c8742c;
        border-radius: 50%;
      }
      .bar {
        height: 30 px;
        background: #c8742c;
        border-radius: 15px;
      }
    </style>
  </head>
  <body>
    <p> I Love pizza!!</p>
    <input type="range" id="size" min="6" max="20" value="10">
    <p>Diameter: <span id="sizeLabel">10</span>inches</p>
    <p>Area: <span id="area">79</span>square inches</p>
    <p>One pizza:</p>
    <div class="pizza" id="bigPizza"></div>
    <p> Two 10-inch pizzas (157 square inches):</p>
    <div class="pizza"></div>
    <div class="pizza"></div>
    <p>Area of one pizza:</p>
    <div class="bar" id="oneBar" style="width: 79 px"></div>
    <p>Area of two 10-inch pizzas:</p>
    <div class="bar" style="width:157 px"></div>
    <h2 id="verdict">Two pizzas win!</h2>
    
    <script>
      const slider = document.getElementbyId("size");
      const sizeLabel = document.getElementnyId("sizeLabel");
      const area = document.getElementbyId("area");
      const bigPizza = document.getElementbyId("bigPizza");
      const oneBar = document.getElementbyId("oneBar");
      const verdict = document.getElementbyId("verdict");
      const twoArea = 2 * Math.PI * 5 * 5;

    slider.addEventListener("input", () => {
      const radius = slider.value / 2;
      sizeLabel.textContent = slider.value;
      area.textContent = Math.round(Math.PI * radius * radius);
      bigPizza.style.width = slider.value * 10 + "px";
      bigPizza.style.height = slider.value * 10 + "px";
      const oneArea = Math.PI * radius * radius;
      oneBar.style.width = oneArea + "px";
      if (oneArea > twoArea) {
        verdict.textContent = "One pizza wins!";} else {verdict.textContent = "Two pizzas win!";}
        
      });
    </script>
  </body>







  
</html>
