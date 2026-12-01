# my-moyenne
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Moyenne | معدلي</title>
<style>
body {
  font-family: Arial;
  background: #101827;
  color: white;
  text-align: center;
  padding: 15px;
}
h1 { color: #42d392; }
.card {
  background: #1e293b;
  padding: 18px;
  margin: 12px auto;
  border-radius: 15px;
  max-width: 450px;
}
input {
  width: 75px;
  padding: 10px;
  margin: 5px;
  border-radius: 8px;
  border: 0;
  text-align: center;
}
button {
  background: #42d392;
  border: 0;
  padding: 12px 20px;
  border-radius: 9px;
  margin: 8px;
  font-weight: bold;
}
.result {
  color: #42d392;
  font-size: 23px;
}
</style>
</head>
<body>

<h1>🎓 My Moyenne</h1>
<h3>معدلي - احسب معدلك بسهولة</h3>

<div id="subjects"></div>

<button onclick="addSubject()">+ إضافة مادة</button>
<button onclick="calculate()">احسب المعدل العام</button>

<h2 id="average" class="result">0 / 20</h2>

<script>
let count = 0;

function addSubject() {
  count++;
  let div = document.createElement("div");
  div.className = "card";
  div.innerHTML = `
    <h3>المادة ${count}</h3>
    اسم المادة:
    <input class="subject" placeholder="الاسم">
    <br>
    الفرض:
    <input class="test" type="number" min="0" max="20" step="0.25">
    <br>
    التقويم:
    <input class="assessment" type="number" min="0" max="20" step="0.25">
    <br>
    الامتحان:
    <input class="exam" type="number" min="0" max="20" step="0.25">
    <br>
    المعامل:
    <input class="coef" type="number" min="1" value="1">
    <h3 class="result">معدل المادة: --</h3>
  `;
  document.getElementById("subjects").appendChild(div);
}

function calculate() {
  let cards = document.querySelectorAll(".card");
  let total = 0, coefficients = 0;

  for (let card of cards) {
    let test = card.querySelector(".test").value;
    let assessment = card.querySelector(".assessment").value;
    let exam = card.querySelector(".exam").value;
    let coef = Number(card.querySelector(".coef").value);

    if (test === "" || assessment === "" ||
        exam === "" || coef <= 0 ||
        [test, assessment, exam].some(x => Number(x)<0 || Number(x)>20)) {
      alert("أدخل نقاطاً صحيحة من 0 إلى 20 والمعامل!");
      return;
    }

    let mark = (Number(test) + Number(assessment)
      + Number(exam)*2) / 4;

    card.querySelector(".result").textContent =
      "معدل المادة: " + mark.toFixed(2);

    total += mark * coef;
    coefficients += coef;
  }

  if (coefficients === 0) return;

  document.getElementById("average").textContent =
    (total / coefficients).toFixed(2) + " / 20";
}

addSubject();
</script>

</body>
</html>