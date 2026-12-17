---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://mina103132-lab.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://mina103132-lab.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/mina103132-lab/20261217
📝 **HackMD 筆記**：https://hackmd.io/@tunni/By867MZZ7x
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 15:06:11

:::success
```tex!
【角色】短頭髮齊瀏海的女生，衣服要穿淺粉色<>下半生配灰色百褶裙
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】主角藥可以走進電動玩具店回答數學問題<選擇題問答題或是非題，題目要簡單的加減乘除
【使用對象】國小一年級到三年級的學生
【內容】滑鼠按到哪主ˇ教就會走到哪，主角藥可以用鍵盤的上下左右鍵控制我要像街道的感覺，要有騎樓有一種復古接到電玩店的感覺，要有人騎摩托車，有人在路邊下棋，有阿嬤在路邊聊天，遊戲在game/index.html，數學題目在math/index.html

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**game/assets/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>復古電玩店 - 數學闖關遊戲</title>
  <!-- 載入專案內的 p5.js -->
  <script src="./lib/p5.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
    body {
      background: #2b2d42;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      overflow: hidden;
      color: #fff;
    }
    canvas { border: 4px solid #ffd166; border-radius: 16px; max-width: 98vw; height: auto !important; }

    /* 關主數學題目彈窗 */
    #quiz-modal {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.68);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
      padding: 16px;
    }
    .quiz-card {
      background: #fff8f0;
      color: #333;
      border: 4px solid #ff8fa3;
      border-radius: 20px;
      padding: 22px;
      max-width: 420px;
      width: 100%;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.35);
    }
    .quiz-card h2 { color: #d6336c; margin-bottom: 8px; font-size: 20px; }
    .quiz-card p { font-size: 19px; font-weight: bold; margin-bottom: 16px; }
    .opt-btn {
      display: block;
      width: 100%;
      margin: 8px 0;
      padding: 12px;
      border: 2px solid #ffb3c6;
      border-radius: 12px;
      background: #ffe5ec;
      color: #4a1c2a;
      font-size: 17px;
      font-weight: bold;
      cursor: pointer;
    }
    .opt-btn:hover { background: #ffc2d1; }

    /* 問答題輸入框樣式 */
    .qa-row {
      display: flex;
      gap: 8px;
      margin-top: 8px;
    }
    #qa-input {
      flex: 1;
      padding: 10px;
      font-size: 18px;
      text-align: center;
      border: 3px solid #ffb3c6;
      border-radius: 12px;
    }
    #qa-submit {
      padding: 10px 16px;
      border: none;
      border-radius: 12px;
      background: #ff8fa3;
      color: #fff;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }

    /* 手機左右移動按鈕 */
    #mobile-bar {
      position: fixed;
      bottom: 16px;
      display: flex;
      gap: 24px;
      z-index: 20;
    }
    #mobile-bar button {
      width: 72px;
      height: 56px;
      border-radius: 16px;
      border: 3px solid #ffd166;
      background: rgba(255, 229, 236, 0.92);
      color: #333;
      font-size: 24px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div id="quiz-modal">
    <div class="quiz-card">
      <h2 id="quiz-title">關主提問</h2>
      <p id="quiz-question"></p>
      <div id="quiz-options"></div>
      <div id="quiz-feedback" style="margin-top:10px;font-weight:bold;color:#e63946;"></div>
    </div>
  </div>

  <div id="mobile-bar">
    <button id="m-left">◀</button>
    <button id="m-right">▶</button>
  </div>

  <script>
    // ==========================================
    // p5.js 電玩店闖關測驗（一進店就有數學暖身題＋三位關主＋出口）
    // ==========================================
    let playerX = 80;
    let playerY = 300;
    let score = 0;
    let movingLeft = false;
    let movingRight = false;
    let modalOpen = false;
    let activeGuardIndex = -1;
    let introQuizShown = false;

    // 進店即跳出的「迎賓數學題」（選擇題 / 問答題 / 是非題隨機抽一題，加減乘除）
    const welcomeQuestions = [
      {
        type: "選擇題",
        title: "復古電玩店迎賓數學題",
        q: "6 + 7 = ？",
        options: ["12", "13", "14"],
        answer: "13"
      },
      {
        type: "是非題",
        title: "復古電玩店迎賓數學題",
        q: "是非題：15 - 6 = 9 對嗎？",
        options: ["⭕ 對", "❌ 錯"],
        answer: "⭕ 對"
      },
      {
        type: "問答題",
        title: "復古電玩店迎賓數學題",
        q: "問答題：2 × 5 = ？",
        answer: "10"
      }
    ];

    // 三位關主與國小 1～3 年級簡單加減乘除關卡題目
    const guards = [
      {
        x: 240, name: "關主 1（加法選擇題）", answered: false, type: "選擇題",
        q: "7 + 8 = ？", options: ["13", "15", "16"], answer: "15"
      },
      {
        x: 470, name: "關主 2（減法是非題）", answered: false, type: "是非題",
        q: "是非題：12 - 5 = 7 對嗎？", options: ["⭕ 對", "❌ 錯"], answer: "⭕ 對"
      },
      {
        x: 690, name: "關主 3（乘除問答題）", answered: false, type: "問答題",
        q: "問答題：12 ÷ 3 = ？", answer: "4"
      }
    ];

    function setup() {
      createCanvas(900, 420);
      const btnL = document.getElementById("m-left");
      const btnR = document.getElementById("m-right");
      btnL.addEventListener("pointerdown", () => movingLeft = true);
      btnL.addEventListener("pointerup", () => movingLeft = false);
      btnL.addEventListener("pointerleave", () => movingLeft = false);
      btnR.addEventListener("pointerdown", () => movingRight = true);
      btnR.addEventListener("pointerup", () => movingRight = false);
      btnR.addEventListener("pointerleave", () => movingRight = false);

      // 進入復古電玩店後立刻出第一道數學題
      if (!introQuizShown) {
        introQuizShown = true;
        const picked = welcomeQuestions[Math.floor(Math.random() * welcomeQuestions.length)];
        openQuestionModal(picked.title, `【${picked.type}】${picked.q}`, picked, () => {
          score += 50;
        });
      }
    }

    function draw() {
      // 繪製復古電玩店場景與地板
      background(40, 32, 72);
      fill(230, 215, 195);
      noStroke();
      rect(0, 330, width, 90);

      // 顯示分數與關主進度
      fill(255);
      textSize(18);
      textAlign(LEFT, TOP);
      const doneCount = guards.filter(g => g.answered).length;
      text(`分數：${score} ｜ 已完成關主：${doneCount} / 3`, 20, 18);

      // 繪製最右邊的「出口」（答完三位關主後亮綠燈）
      fill(doneCount === 3 ? "#52b788" : "#6c757d");
      rect(815, 210, 65, 120, 8);
      fill(255);
      textAlign(CENTER, CENTER);
      textSize(16);
      text("出口\nEXIT", 847, 270);

      // 繪製三位關主
      guards.forEach(g => {
        fill(g.answered ? "#95d5b2" : "#ff8fa3");
        rect(g.x - 20, 265, 40, 65, 10);
        fill(255, 224, 189);
        circle(g.x, 245, 36);
        fill(255);
        textSize(13);
        text(g.answered ? "✔ 已通關" : g.name, g.x, 212);
      });

      // 繪製主角
      drawHero(playerX, playerY);

      // 控制主角移動與關卡觸發
      if (!modalOpen) {
        if (keyIsDown(LEFT_ARROW) || movingLeft) playerX -= 4.5;
        if (keyIsDown(RIGHT_ARROW) || movingRight) playerX += 4.5;
        playerX = constrain(playerX, 30, width - 30);

        for (let i = 0; i < guards.length; i++) {
          if (!guards[i].answered && abs(playerX - guards[i].x) < 38) {
            openGuardQuiz(i);
            break;
          }
        }

        // 答完三位關主且走到最右邊出口，帶得分回到 3D 小鎮
        if (doneCount === 3 && playerX > 815) {
          window.location.href = `../index.html?cleared=1&score=${score}`;
        }
      }
    }

    // 繪製短髮齊瀏海、淺粉上衣、灰百褶裙主角
    function drawHero(x, y) {
      fill(255, 228, 214);
      rect(x - 10, y + 10, 7, 22);
      rect(x + 3, y + 10, 7, 22);
      fill(142, 148, 153);
      triangle(x, y - 10, x - 20, y + 14, x + 20, y + 14);
      fill(255, 209, 220);
      rect(x - 14, y - 32, 28, 28, 6);
      fill(255, 228, 214);
      circle(x, y - 48, 30);
      fill(43, 33, 30);
      arc(x, y - 50, 34, 34, PI, TWO_PI);
      rect(x - 15, y - 56, 30, 8);
    }

    // 通用數學題目彈窗（支援選擇題、是非題、問答題）
    function openQuestionModal(title, questionText, item, onCorrect) {
      modalOpen = true;
      document.getElementById("quiz-title").innerText = title;
      document.getElementById("quiz-question").innerText = questionText;
      document.getElementById("quiz-feedback").innerText = "";
      const box = document.getElementById("quiz-options");
      box.innerHTML = "";

      const verifyAnswer = (userAns) => {
        if (String(userAns).trim() === String(item.answer).trim()) {
          document.getElementById("quiz-modal").style.display = "none";
          modalOpen = false;
          onCorrect();
        } else {
          document.getElementById("quiz-feedback").innerText = "差一點點！再算一次看看～";
        }
      };

      if (item.type === "問答題") {
        const row = document.createElement("div");
        row.className = "qa-row";
        const input = document.createElement("input");
        input.id = "qa-input";
        input.type = "number";
        input.placeholder = "輸入數字";
        const btn = document.createElement("button");
        btn.id = "qa-submit";
        btn.innerText = "送出";
        btn.onclick = () => verifyAnswer(input.value);
        input.addEventListener("keydown", e => {
          if (e.key === "Enter") verifyAnswer(input.value);
        });
        row.appendChild(input);
        row.appendChild(btn);
        box.appendChild(row);
      } else {
        item.options.forEach(opt => {
          const btn = document.createElement("button");
          btn.className = "opt-btn";
          btn.innerText = opt;
          btn.onclick = () => verifyAnswer(opt);
          box.appendChild(btn);
        });
      }

      document.getElementById("quiz-modal").style.display = "flex";
    }

    // 觸發三位關主的數學測驗
    function openGuardQuiz(index) {
      activeGuardIndex = index;
      const g = guards[index];
      openQuestionModal(g.name, `【${g.type}】${g.q}`, g, () => {
        score += 100;
        g.answered = true;
        playerX += 42;
      });
    }
  </script>
</body>
</html>
```
:::
:::info
**game/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>復古電玩店 - 數學闖關遊戲</title>
  <!-- 載入專案內的 p5.js -->
  <script src="./lib/p5.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
    body {
      background: #2b2d42;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      overflow: hidden;
      color: #fff;
    }
    canvas { border: 4px solid #ffd166; border-radius: 16px; max-width: 98vw; height: auto !important; }

    /* 關主數學題目彈窗 */
    #quiz-modal {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.68);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
      padding: 16px;
    }
    .quiz-card {
      background: #fff8f0;
      color: #333;
      border: 4px solid #ff8fa3;
      border-radius: 20px;
      padding: 22px;
      max-width: 420px;
      width: 100%;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.35);
    }
    .quiz-card h2 { color: #d6336c; margin-bottom: 8px; font-size: 20px; }
    .quiz-card p { font-size: 19px; font-weight: bold; margin-bottom: 16px; }
    .opt-btn {
      display: block;
      width: 100%;
      margin: 8px 0;
      padding: 12px;
      border: 2px solid #ffb3c6;
      border-radius: 12px;
      background: #ffe5ec;
      color: #4a1c2a;
      font-size: 17px;
      font-weight: bold;
      cursor: pointer;
    }
    .opt-btn:hover { background: #ffc2d1; }

    /* 問答題輸入框樣式 */
    .qa-row {
      display: flex;
      gap: 8px;
      margin-top: 8px;
    }
    #qa-input {
      flex: 1;
      padding: 10px;
      font-size: 18px;
      text-align: center;
      border: 3px solid #ffb3c6;
      border-radius: 12px;
    }
    #qa-submit {
      padding: 10px 16px;
      border: none;
      border-radius: 12px;
      background: #ff8fa3;
      color: #fff;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }

    /* 手機左右移動按鈕 */
    #mobile-bar {
      position: fixed;
      bottom: 16px;
      display: flex;
      gap: 24px;
      z-index: 20;
    }
    #mobile-bar button {
      width: 72px;
      height: 56px;
      border-radius: 16px;
      border: 3px solid #ffd166;
      background: rgba(255, 229, 236, 0.92);
      color: #333;
      font-size: 24px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div id="quiz-modal">
    <div class="quiz-card">
      <h2 id="quiz-title">關主提問</h2>
      <p id="quiz-question"></p>
      <div id="quiz-options"></div>
      <div id="quiz-feedback" style="margin-top:10px;font-weight:bold;color:#e63946;"></div>
    </div>
  </div>

  <div id="mobile-bar">
    <button id="m-left">◀</button>
    <button id="m-right">▶</button>
  </div>

  <script>
    // ==========================================
    // p5.js 電玩店闖關測驗（一進店就有數學暖身題＋三位關主＋出口）
    // ==========================================
    let playerX = 80;
    let playerY = 300;
    let score = 0;
    let movingLeft = false;
    let movingRight = false;
    let modalOpen = false;
    let activeGuardIndex = -1;
    let introQuizShown = false;

    // 進店即跳出的「迎賓數學題」（選擇題 / 問答題 / 是非題隨機抽一題，加減乘除）
    const welcomeQuestions = [
      {
        type: "選擇題",
        title: "復古電玩店迎賓數學題",
        q: "6 + 7 = ？",
        options: ["12", "13", "14"],
        answer: "13"
      },
      {
        type: "是非題",
        title: "復古電玩店迎賓數學題",
        q: "是非題：15 - 6 = 9 對嗎？",
        options: ["⭕ 對", "❌ 錯"],
        answer: "⭕ 對"
      },
      {
        type: "問答題",
        title: "復古電玩店迎賓數學題",
        q: "問答題：2 × 5 = ？",
        answer: "10"
      }
    ];

    // 三位關主與國小 1～3 年級簡單加減乘除關卡題目
    const guards = [
      {
        x: 240, name: "關主 1（加法選擇題）", answered: false, type: "選擇題",
        q: "7 + 8 = ？", options: ["13", "15", "16"], answer: "15"
      },
      {
        x: 470, name: "關主 2（減法是非題）", answered: false, type: "是非題",
        q: "是非題：12 - 5 = 7 對嗎？", options: ["⭕ 對", "❌ 錯"], answer: "⭕ 對"
      },
      {
        x: 690, name: "關主 3（乘除問答題）", answered: false, type: "問答題",
        q: "問答題：12 ÷ 3 = ？", answer: "4"
      }
    ];

    function setup() {
      createCanvas(900, 420);
      const btnL = document.getElementById("m-left");
      const btnR = document.getElementById("m-right");
      btnL.addEventListener("pointerdown", () => movingLeft = true);
      btnL.addEventListener("pointerup", () => movingLeft = false);
      btnL.addEventListener("pointerleave", () => movingLeft = false);
      btnR.addEventListener("pointerdown", () => movingRight = true);
      btnR.addEventListener("pointerup", () => movingRight = false);
      btnR.addEventListener("pointerleave", () => movingRight = false);

      // 進入復古電玩店後立刻出第一道數學題
      if (!introQuizShown) {
        introQuizShown = true;
        const picked = welcomeQuestions[Math.floor(Math.random() * welcomeQuestions.length)];
        openQuestionModal(picked.title, `【${picked.type}】${picked.q}`, picked, () => {
          score += 50;
        });
      }
    }

    function draw() {
      // 繪製復古電玩店場景與地板
      background(40, 32, 72);
      fill(230, 215, 195);
      noStroke();
      rect(0, 330, width, 90);

      // 顯示分數與關主進度
      fill(255);
      textSize(18);
      textAlign(LEFT, TOP);
      const doneCount = guards.filter(g => g.answered).length;
      text(`分數：${score} ｜ 已完成關主：${doneCount} / 3`, 20, 18);

      // 繪製最右邊的「出口」（答完三位關主後亮綠燈）
      fill(doneCount === 3 ? "#52b788" : "#6c757d");
      rect(815, 210, 65, 120, 8);
      fill(255);
      textAlign(CENTER, CENTER);
      textSize(16);
      text("出口\nEXIT", 847, 270);

      // 繪製三位關主
      guards.forEach(g => {
        fill(g.answered ? "#95d5b2" : "#ff8fa3");
        rect(g.x - 20, 265, 40, 65, 10);
        fill(255, 224, 189);
        circle(g.x, 245, 36);
        fill(255);
        textSize(13);
        text(g.answered ? "✔ 已通關" : g.name, g.x, 212);
      });

      // 繪製主角
      drawHero(playerX, playerY);

      // 控制主角移動與關卡觸發
      if (!modalOpen) {
        if (keyIsDown(LEFT_ARROW) || movingLeft) playerX -= 4.5;
        if (keyIsDown(RIGHT_ARROW) || movingRight) playerX += 4.5;
        playerX = constrain(playerX, 30, width - 30);

        for (let i = 0; i < guards.length; i++) {
          if (!guards[i].answered && abs(playerX - guards[i].x) < 38) {
            openGuardQuiz(i);
            break;
          }
        }

        // 答完三位關主且走到最右邊出口，帶得分回到 3D 小鎮
        if (doneCount === 3 && playerX > 815) {
          window.location.href = `../index.html?cleared=1&score=${score}`;
        }
      }
    }

    // 繪製短髮齊瀏海、淺粉上衣、灰百褶裙主角
    function drawHero(x, y) {
      fill(255, 228, 214);
      rect(x - 10, y + 10, 7, 22);
      rect(x + 3, y + 10, 7, 22);
      fill(142, 148, 153);
      triangle(x, y - 10, x - 20, y + 14, x + 20, y + 14);
      fill(255, 209, 220);
      rect(x - 14, y - 32, 28, 28, 6);
      fill(255, 228, 214);
      circle(x, y - 48, 30);
      fill(43, 33, 30);
      arc(x, y - 50, 34, 34, PI, TWO_PI);
      rect(x - 15, y - 56, 30, 8);
    }

    // 通用數學題目彈窗（支援選擇題、是非題、問答題）
    function openQuestionModal(title, questionText, item, onCorrect) {
      modalOpen = true;
      document.getElementById("quiz-title").innerText = title;
      document.getElementById("quiz-question").innerText = questionText;
      document.getElementById("quiz-feedback").innerText = "";
      const box = document.getElementById("quiz-options");
      box.innerHTML = "";

      const verifyAnswer = (userAns) => {
        if (String(userAns).trim() === String(item.answer).trim()) {
          document.getElementById("quiz-modal").style.display = "none";
          modalOpen = false;
          onCorrect();
        } else {
          document.getElementById("quiz-feedback").innerText = "差一點點！再算一次看看～";
        }
      };

      if (item.type === "問答題") {
        const row = document.createElement("div");
        row.className = "qa-row";
        const input = document.createElement("input");
        input.id = "qa-input";
        input.type = "number";
        input.placeholder = "輸入數字";
        const btn = document.createElement("button");
        btn.id = "qa-submit";
        btn.innerText = "送出";
        btn.onclick = () => verifyAnswer(input.value);
        input.addEventListener("keydown", e => {
          if (e.key === "Enter") verifyAnswer(input.value);
        });
        row.appendChild(input);
        row.appendChild(btn);
        box.appendChild(row);
      } else {
        item.options.forEach(opt => {
          const btn = document.createElement("button");
          btn.className = "opt-btn";
          btn.innerText = opt;
          btn.onclick = () => verifyAnswer(opt);
          box.appendChild(btn);
        });
      }

      document.getElementById("quiz-modal").style.display = "flex";
    }

    // 觸發三位關主的數學測驗
    function openGuardQuiz(index) {
      activeGuardIndex = index;
      const g = guards[index];
      openQuestionModal(g.name, `【${g.type}】${g.q}`, g, () => {
        score += 100;
        g.answered = true;
        playerX += 42;
      });
    }
  </script>
</body>
</html>
```
:::
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>復古騎樓小鎮 - 3D 冒險</title>
  <style>
    /* 重置預設邊距並防止手機誤觸選取 */
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
    body { overflow: hidden; font-family: "Microsoft JhengHei", "PingFang TC", sans-serif; background: #cde7f5; }
    canvas { display: block; }

    /* 頂部操作與數學題庫連結列 */
    #hud-top {
      position: fixed;
      top: 12px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(255, 255, 255, 0.92);
      border: 3px solid #ffe5ec;
      border-radius: 16px;
      padding: 8px 18px;
      color: #444;
      font-weight: bold;
      font-size: 14px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.12);
      z-index: 10;
      text-align: center;
      max-width: 94vw;
    }
    #hud-top a {
      color: #d6336c;
      text-decoration: none;
      margin-left: 8px;
      padding: 2px 8px;
      border-radius: 8px;
      background: #ffe5ec;
    }

    /* 靠近電玩店門口的提示氣泡 */
    #door-prompt {
      position: fixed;
      bottom: 135px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(255, 229, 236, 0.96);
      border: 3px solid #ff8fa3;
      color: #5a2a38;
      padding: 10px 20px;
      border-radius: 20px;
      font-size: 15px;
      font-weight: bold;
      display: none;
      z-index: 15;
      box-shadow: 0 4px 12px rgba(0,0,0,0.15);
      animation: bounce 1.2s infinite;
      white-space: nowrap;
    }
    @keyframes bounce {
      0%, 100% { transform: translate(-50%, 0); }
      50% { transform: translate(-50%, -6px); }
    }

    /* 闖關完成與得分顯示橫幅 */
    #result-banner {
      position: fixed;
      top: 76px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #fff8d6, #ffe5ec);
      border: 4px solid #ffb703;
      border-radius: 20px;
      padding: 14px 26px;
      color: #333;
      font-size: 17px;
      font-weight: bold;
      text-align: center;
      display: none;
      z-index: 20;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      min-width: 240px;
    }
    #result-banner button {
      margin-top: 10px;
      padding: 6px 18px;
      border: none;
      border-radius: 12px;
      background: #ff8fa3;
      color: white;
      font-weight: bold;
      font-size: 14px;
      cursor: pointer;
    }

    /* 手機虛擬方向鍵與開門鍵 */
    #mobile-controls {
      position: fixed;
      bottom: 18px;
      left: 0;
      right: 0;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      padding: 0 18px;
      pointer-events: none;
      z-index: 15;
    }
    .dpad {
      display: grid;
      grid-template-columns: repeat(3, 52px);
      grid-template-rows: repeat(3, 52px);
      gap: 6px;
      pointer-events: auto;
    }
    .dpad button, #btn-door {
      background: rgba(255, 255, 255, 0.88);
      border: 2px solid #ffb3c6;
      border-radius: 14px;
      font-size: 20px;
      font-weight: bold;
      color: #555;
      box-shadow: 0 3px 8px rgba(0,0,0,0.15);
      touch-action: manipulation;
    }
    .dpad button:active, #btn-door:active {
      background: #ffe5ec;
      transform: scale(0.95);
    }
    #btn-door {
      pointer-events: auto;
      padding: 16px 20px;
      font-size: 16px;
      border-radius: 18px;
      background: rgba(255, 229, 236, 0.94);
      color: #6b2d3c;
    }
  </style>
</head>
<body>
  <div id="hud-top">
    方向鍵 / 點擊地面移動，前往「復古電玩店」闖關！
    <a href="./math/index.html">🧮 數學練習</a>
  </div>
  <div id="door-prompt">按下「開門」(E / Space) 進入復古電玩店</div>
  <div id="result-banner">
    <div id="result-text"></div>
    <button onclick="document.getElementById('result-banner').style.display='none'">太棒了！</button>
  </div>

  <!-- 手機操作按鈕 -->
  <div id="mobile-controls">
    <div class="dpad">
      <div></div>
      <button id="btn-up">▲</button>
      <div></div>
      <button id="btn-left">◀</button>
      <button id="btn-down">▼</button>
      <button id="btn-right">▶</button>
    </div>
    <button id="btn-door">🚪 開門</button>
  </div>

  <script type="module">
    // 引入專案內 lib/three.module.js
    import * as THREE from "./lib/three.module.js";

    // ==========================================
    // 1. 初始化場景、相機與渲染器
    // ==========================================
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xcde7f5); // 清爽天空藍
    scene.fog = new THREE.Fog(0xcde7f5, 28, 70);

    const camera = new THREE.PerspectiveCamera(55, window.innerWidth / window.innerHeight, 0.1, 120);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(renderer.domElement);

    // 環境光與方向光（投影設定）
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0xffe5ec, 0.9);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xfff4e0, 0.85);
    dirLight.position.set(16, 28, 18);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.set(2048, 2048);
    dirLight.shadow.camera.left = -28;
    dirLight.shadow.camera.right = 28;
    dirLight.shadow.camera.top = 28;
    dirLight.shadow.camera.bottom = -28;
    scene.add(dirLight);

    // 小鎮邊界與碰撞箱清單
    const TOWN_LIMIT = 21;
    const colliders = [];
    function addCollider(cx, cz, w, d) {
      colliders.push({ minX: cx - w / 2, maxX: cx + w / 2, minZ: cz - d / 2, maxZ: cz + d / 2 });
    }

    // ==========================================
    // 2. 地面、柏油街道與復古騎樓人行道
    // ==========================================
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(50, 50),
      new THREE.MeshStandardMaterial({ color: 0xa8d5a2 })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    ground.name = "walkable";
    scene.add(ground);

    // 東西向柏油馬路
    const road = new THREE.Mesh(
      new THREE.PlaneGeometry(50, 8),
      new THREE.MeshStandardMaterial({ color: 0x55595c })
    );
    road.rotation.x = -Math.PI / 2;
    road.position.set(0, 0.02, 2);
    road.receiveShadow = true;
    road.name = "walkable";
    scene.add(road);

    // 馬路中央白色虛線
    for (let x = -22; x <= 22; x += 4) {
      const line = new THREE.Mesh(
        new THREE.PlaneGeometry(2, 0.25),
        new THREE.MeshBasicMaterial({ color: 0xffffff })
      );
      line.rotation.x = -Math.PI / 2;
      line.position.set(x, 0.03, 2);
      scene.add(line);
    }

    // 北側騎樓人行道
    const sidewalk = new THREE.Mesh(
      new THREE.BoxGeometry(36, 0.16, 6),
      new THREE.MeshStandardMaterial({ color: 0xe6dfd3 })
    );
    sidewalk.position.set(0, 0.08, -5);
    sidewalk.receiveShadow = true;
    sidewalk.name = "walkable";
    scene.add(sidewalk);

    // 南側人行道（供下棋與阿嬤聊天）
    const southWalk = new THREE.Mesh(
      new THREE.BoxGeometry(36, 0.16, 5),
      new THREE.MeshStandardMaterial({ color: 0xe6dfd3 })
    );
    southWalk.position.set(0, 0.08, 8.5);
    southWalk.receiveShadow = true;
    southWalk.name = "walkable";
    scene.add(southWalk);

    // ==========================================
    // 3. 招牌文字貼圖產生器
    // ==========================================
    function createSignTexture(text, bgColor, textColor, borderColor = "#ffffff") {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext("2d");
      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 12;
      ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);
      ctx.fillStyle = textColor;
      ctx.font = "bold 72px Microsoft JhengHei, sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillText(text, canvas.width / 2, canvas.height / 2);
      return new THREE.CanvasTexture(canvas);
    }

    // ==========================================
    // 4. 建立 3 棟騎樓建築（含「復古電玩店」與旋轉門）
    // ==========================================
    let arcadeDoorPivot = null;
    let isDoorOpen = false;
    let doorTargetAngle = 0;
    let isEnteringArcade = false;
    const ARCADE_DOOR_POS = new THREE.Vector3(0, 0, -5.2);

    function createArcadeShop(x, z) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 店面建築本體
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(7.5, 6.2, 6),
        new THREE.MeshStandardMaterial({ color: 0xffe8c2 })
      );
      body.position.set(0, 3.1, -3);
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 騎樓頂棚
      const canopy = new THREE.Mesh(
        new THREE.BoxGeometry(8, 2.2, 3.2),
        new THREE.MeshStandardMaterial({ color: 0x90dbf4 })
      );
      canopy.position.set(0, 5.1, 1.5);
      canopy.castShadow = true;
      group.add(canopy);

      // 騎樓柱子
      [-3.5, 3.5].forEach(px => {
        const pillar = new THREE.Mesh(
          new THREE.BoxGeometry(0.45, 4.2, 0.45),
          new THREE.MeshStandardMaterial({ color: 0xf4a261 })
        );
        pillar.position.set(px, 2.1, 2.8);
        pillar.castShadow = true;
        group.add(pillar);
      });

      // 電玩店招牌
      const signTex = createSignTexture("復古電玩店 ★", "#ff4d6d", "#fff59d", "#ffd166");
      const sign = new THREE.Mesh(
        new THREE.BoxGeometry(6.8, 1.6, 0.35),
        new THREE.MeshStandardMaterial({ map: signTex, emissive: 0x331118 })
      );
      sign.position.set(0, 5.2, 3.25);
      group.add(sign);

      // 門框後方深色空間
      const inner = new THREE.Mesh(
        new THREE.PlaneGeometry(1.8, 2.8),
        new THREE.MeshBasicMaterial({ color: 0x1a1a2e })
      );
      inner.position.set(0, 1.4, 0.02);
      group.add(inner);

      // 旋轉門樞紐（位於左側門框）
      arcadeDoorPivot = new THREE.Group();
      arcadeDoorPivot.position.set(-0.9, 0, 0.08);
      const doorMesh = new THREE.Mesh(
        new THREE.BoxGeometry(1.8, 2.8, 0.14),
        new THREE.MeshStandardMaterial({ color: 0xffb703 })
      );
      doorMesh.position.set(0.9, 1.4, 0);
      doorMesh.castShadow = true;
      arcadeDoorPivot.add(doorMesh);

      const handle = new THREE.Mesh(
        new THREE.SphereGeometry(0.1, 12, 12),
        new THREE.MeshStandardMaterial({ color: 0xffffff })
      );
      handle.position.set(1.55, 1.35, 0.12);
      arcadeDoorPivot.add(handle);

      group.add(arcadeDoorPivot);
      scene.add(group);
      addCollider(x, z - 3, 7.6, 6.2);
    }

    function createNormalHouse(x, z, wallColor, roofColor, signText, signBg) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(7, 5.8, 6),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.set(0, 2.9, -3);
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const canopy = new THREE.Mesh(
        new THREE.BoxGeometry(7.2, 2, 3.2),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      canopy.position.set(0, 4.9, 1.5);
      canopy.castShadow = true;
      group.add(canopy);

      [-3.2, 3.2].forEach(px => {
        const pillar = new THREE.Mesh(
          new THREE.BoxGeometry(0.45, 4, 0.45),
          new THREE.MeshStandardMaterial({ color: 0xe0d6c8 })
        );
        pillar.position.set(px, 2, 2.8);
        pillar.castShadow = true;
        group.add(pillar);
      });

      const tex = createSignTexture(signText, signBg, "#ffffff");
      const sign = new THREE.Mesh(
        new THREE.BoxGeometry(5.2, 1.2, 0.3),
        new THREE.MeshStandardMaterial({ map: tex })
      );
      sign.position.set(0, 4.9, 3.2);
      group.add(sign);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.6, 2.6, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x8d6e63 })
      );
      door.position.set(0, 1.3, 0.05);
      group.add(door);

      scene.add(group);
      addCollider(x, z - 3, 7.2, 6.2);
    }

    createArcadeShop(0, -6.2);
    createNormalHouse(-9, -6.2, 0xfaf3dd, 0xb8f2e6, "阿明柑仔店", "#2a9d8f");
    createNormalHouse(9, -6.2, 0xffe5ec, 0xffb3c6, "古早味冰果室", "#e76f51");

    // ==========================================
    // 5. 種植小鎮樹木
    // ==========================================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.38, 2, 8),
        new THREE.MeshStandardMaterial({ color: 0x8d6e63 })
      );
      trunk.position.y = 1;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.SphereGeometry(1.35, 12, 12),
        new THREE.MeshStandardMaterial({ color: 0x6bbf59 })
      );
      leaves.position.y = 2.8;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);
      addCollider(x, z, 1.2, 1.2);
    }

    createTree(-15.5, -5);
    createTree(15.5, -5);
    createTree(-14, 9);
    createTree(14, 9);

    // ==========================================
    // 6. 街道人物：騎摩托車、路邊下棋、聊天阿嬤
    // ==========================================
    // 騎摩托車的人（沿著馬路來回騎行）
    const scooterGroup = new THREE.Group();
    const scooterBody = new THREE.Mesh(
      new THREE.BoxGeometry(1.5, 0.5, 0.65),
      new THREE.MeshStandardMaterial({ color: 0x457b9d })
    );
    scooterBody.position.y = 0.55;
    scooterGroup.add(scooterBody);

    const wheelGeo = new THREE.CylinderGeometry(0.28, 0.28, 0.2, 12);
    const wheelMat = new THREE.MeshStandardMaterial({ color: 0x222222 });
    const w1 = new THREE.Mesh(wheelGeo, wheelMat);
    w1.rotation.x = Math.PI / 2; w1.position.set(-0.5, 0.28, 0);
    const w2 = new THREE.Mesh(wheelGeo, wheelMat);
    w2.rotation.x = Math.PI / 2; w2.position.set(0.5, 0.28, 0);
    scooterGroup.add(w1, w2);

    const riderBody = new THREE.Mesh(
      new THREE.BoxGeometry(0.5, 0.8, 0.45),
      new THREE.MeshStandardMaterial({ color: 0xf4a261 })
    );
    riderBody.position.set(-0.1, 1.2, 0);
    const riderHead = new THREE.Mesh(
      new THREE.SphereGeometry(0.26, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffe0bd })
    );
    riderHead.position.set(-0.1, 1.85, 0);
    const helmet = new THREE.Mesh(
      new THREE.SphereGeometry(0.29, 12, 12, 0, Math.PI * 2, 0, Math.PI / 2),
      new THREE.MeshStandardMaterial({ color: 0xe63946 })
    );
    helmet.position.set(-0.1, 1.87, 0);
    scooterGroup.add(riderBody, riderHead, helmet);
    scooterGroup.position.set(-18, 0.05, 1.2);
    scene.add(scooterGroup);

    function createNPC(x, z, shirtColor, hairColor, rotY = 0) {
      const g = new THREE.Group();
      g.position.set(x, 0.16, z);
      g.rotation.y = rotY;
      const legs = new THREE.Mesh(
        new THREE.BoxGeometry(0.45, 0.5, 0.35),
        new THREE.MeshStandardMaterial({ color: 0x5c677d })
      );
      legs.position.y = 0.25;
      const torso = new THREE.Mesh(
        new THREE.BoxGeometry(0.55, 0.7, 0.38),
        new THREE.MeshStandardMaterial({ color: shirtColor })
      );
      torso.position.y = 0.85;
      const head = new THREE.Mesh(
        new THREE.SphereGeometry(0.28, 12, 12),
        new THREE.MeshStandardMaterial({ color: 0xffe0bd })
      );
      head.position.y = 1.48;
      const hair = new THREE.Mesh(
        new THREE.SphereGeometry(0.3, 12, 12, 0, Math.PI * 2, 0, Math.PI / 1.8),
        new THREE.MeshStandardMaterial({ color: hairColor })
      );
      hair.position.y = 1.52;
      g.add(legs, torso, head, hair);
      scene.add(g);
      return g;
    }

    // 路邊下棋（棋桌＋棋盤＋兩位對弈者）
    const table = new THREE.Mesh(
      new THREE.BoxGeometry(1.2, 0.65, 1.2),
      new THREE.MeshStandardMaterial({ color: 0xb08968 })
    );
    table.position.set(-6, 0.48, 8.5);
    table.castShadow = true;
    scene.add(table);
    const board = new THREE.Mesh(
      new THREE.BoxGeometry(0.8, 0.05, 0.8),
      new THREE.MeshStandardMaterial({ color: 0xf4e4c1 })
    );
    board.position.set(-6, 0.82, 8.5);
    scene.add(board);
    createNPC(-7.1, 8.5, 0x74c69d, 0x999999, Math.PI / 2);
    createNPC(-4.9, 8.5, 0x90e0ef, 0xbbbbbb, -Math.PI / 2);
    addCollider(-6, 8.5, 2.8, 1.6);

    // 兩位阿嬤在路邊聊天
    const grandma1 = createNPC(5.5, 8.4, 0xd8a7b1, 0xdcdcdc, Math.PI / 2.2);
    const grandma2 = createNPC(6.8, 8.6, 0xb5838d, 0xcccccc, -Math.PI / 2.2);
    addCollider(6.1, 8.5, 2.4, 1.4);

    // ==========================================
    // 7. 主角：短髮齊瀏海、淺粉色上衣、灰色百褶裙
    // ==========================================
    const hero = new THREE.Group();
    const skinMat = new THREE.MeshStandardMaterial({ color: 0xffe4d6 });
    const hairMat = new THREE.MeshStandardMaterial({ color: 0x2b211e });
    const shirtMat = new THREE.MeshStandardMaterial({ color: 0xffd1dc }); // 淺粉色上衣
    const skirtMat = new THREE.MeshStandardMaterial({ color: 0x8e9499 }); // 灰色百褶裙

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.15, 0.65, 0);
    const legGeo = new THREE.CylinderGeometry(0.08, 0.07, 0.6, 10);
    const leftLeg = new THREE.Mesh(legGeo, skinMat);
    leftLeg.position.y = -0.3;
    const shoeGeo = new THREE.BoxGeometry(0.18, 0.12, 0.26);
    const shoeMat = new THREE.MeshStandardMaterial({ color: 0x4a4e69 });
    const leftShoe = new THREE.Mesh(shoeGeo, shoeMat);
    leftShoe.position.set(0, -0.6, 0.05);
    leftLegPivot.add(leftLeg, leftShoe);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.15, 0.65, 0);
    const rightLeg = new THREE.Mesh(legGeo, skinMat);
    rightLeg.position.y = -0.3;
    const rightShoe = new THREE.Mesh(shoeGeo, shoeMat);
    rightShoe.position.set(0, -0.6, 0.05);
    rightLegPivot.add(rightLeg, rightShoe);

    const skirt = new THREE.Mesh(
      new THREE.CylinderGeometry(0.24, 0.42, 0.42, 16),
      skirtMat
    );
    skirt.position.y = 0.78;
    skirt.castShadow = true;

    const torso = new THREE.Mesh(
      new THREE.BoxGeometry(0.5, 0.62, 0.32),
      shirtMat
    );
    torso.position.y = 1.24;
    torso.castShadow = true;

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.33, 1.48, 0);
    const armGeo = new THREE.CylinderGeometry(0.07, 0.06, 0.55, 10);
    const leftArm = new THREE.Mesh(armGeo, shirtMat);
    leftArm.position.y = -0.25;
    leftArmPivot.add(leftArm);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.33, 1.48, 0);
    const rightArm = new THREE.Mesh(armGeo, shirtMat);
    rightArm.position.y = -0.25;
    rightArmPivot.add(rightArm);

    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.32, 16, 16),
      skinMat
    );
    head.position.y = 1.88;
    head.castShadow = true;

    // 短髮與齊瀏海
    const hairTop = new THREE.Mesh(
      new THREE.SphereGeometry(0.34, 16, 16, 0, Math.PI * 2, 0, Math.PI * 0.62),
      hairMat
    );
    hairTop.position.y = 1.9;
    const hairBack = new THREE.Mesh(
      new THREE.CylinderGeometry(0.34, 0.36, 0.42, 16, 1, false, Math.PI * 0.7, Math.PI * 1.6),
      hairMat
    );
    hairBack.position.set(0, 1.78, -0.02);
    const bangs = new THREE.Mesh(
      new THREE.BoxGeometry(0.52, 0.14, 0.12),
      hairMat
    );
    bangs.position.set(0, 2.02, 0.27);

    const eyeGeo = new THREE.SphereGeometry(0.035, 8, 8);
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x222222 });
    const eyeL = new THREE.Mesh(eyeGeo, eyeMat);
    eyeL.position.set(-0.11, 1.86, 0.29);
    const eyeR = new THREE.Mesh(eyeGeo, eyeMat);
    eyeR.position.set(0.11, 1.86, 0.29);

    hero.add(leftLegPivot, rightLegPivot, skirt, torso, leftArmPivot, rightArmPivot, head, hairTop, hairBack, bangs, eyeL, eyeR);
    hero.position.set(0, 0.08, 3.5);
    scene.add(hero);

    // ==========================================
    // 8. 鍵盤、手機按鈕與滑鼠點擊地面控制
    // ==========================================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null;

    window.addEventListener("keydown", e => {
      if (e.key === "ArrowUp" || e.key === "w" || e.key === "W") { keys.up = true; clickTarget = null; }
      if (e.key === "ArrowDown" || e.key === "s" || e.key === "S") { keys.down = true; clickTarget = null; }
      if (e.key === "ArrowLeft" || e.key === "a" || e.key === "A") { keys.left = true; clickTarget = null; }
      if (e.key === "ArrowRight" || e.key === "d" || e.key === "D") { keys.right = true; clickTarget = null; }
      if (e.key === "e" || e.key === "E" || e.key === " ") tryOpenDoor();
    });
    window.addEventListener("keyup", e => {
      if (e.key === "ArrowUp" || e.key === "w" || e.key === "W") keys.up = false;
      if (e.key === "ArrowDown" || e.key === "s" || e.key === "S") keys.down = false;
      if (e.key === "ArrowLeft" || e.key === "a" || e.key === "A") keys.left = false;
      if (e.key === "ArrowRight" || e.key === "d" || e.key === "D") keys.right = false;
    });

    function bindBtn(id, dir) {
      const btn = document.getElementById(id);
      btn.addEventListener("pointerdown", e => { e.preventDefault(); keys[dir] = true; clickTarget = null; });
      btn.addEventListener("pointerup", () => keys[dir] = false);
      btn.addEventListener("pointerleave", () => keys[dir] = false);
    }
    bindBtn("btn-up", "up");
    bindBtn("btn-down", "down");
    bindBtn("btn-left", "left");
    bindBtn("btn-right", "right");
    document.getElementById("btn-door").addEventListener("click", tryOpenDoor);

    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    renderer.domElement.addEventListener("pointerdown", e => {
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObjects(scene.children, false);
      const floorHit = hits.find(h => h.object.name === "walkable");
      if (floorHit) {
        clickTarget = new THREE.Vector3(floorHit.point.x, hero.position.y, floorHit.point.z);
      }
    });

    function tryOpenDoor() {
      if (hero.position.distanceTo(ARCADE_DOOR_POS) < 3.6) {
        isDoorOpen = true;
        doorTargetAngle = -Math.PI * 0.55;
        document.getElementById("door-prompt").innerText = "門開了！快往電玩店裡面走進去～";
      }
    }

    function canMoveTo(nx, nz) {
      if (Math.abs(nx) > TOWN_LIMIT || Math.abs(nz) > TOWN_LIMIT) return false;
      const r = 0.45;
      for (const c of colliders) {
        if (nx + r > c.minX && nx - r < c.maxX && nz + r > c.minZ && nz - r < c.maxZ) {
          return false;
        }
      }
      return true;
    }

    // ==========================================
    // 9. 從 game/index.html 通關返回時的跑出與得分提示
    // ==========================================
    let runOutTimer = 0;
    const params = new URLSearchParams(window.location.search);
    if (params.get("cleared") === "1") {
      const score = params.get("score") || "0";
      const banner = document.getElementById("result-banner");
      document.getElementById("result-text").innerHTML = `🎉 闖關完成！<br>你在電玩店獲得了 <span style="color:#e63946;font-size:22px;">${score}</span> 分！`;
      banner.style.display = "block";
      hero.position.set(0, 0.08, -5.8);
      hero.rotation.y = 0;
      isDoorOpen = true;
      doorTargetAngle = -Math.PI * 0.55;
      runOutTimer = 1.6;
    }

    // ==========================================
    // 10. 動畫迴圈
    // ==========================================
    const clock = new THREE.Clock();
    let walkTime = 0;

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      scooterGroup.position.x += 7.5 * dt;
      if (scooterGroup.position.x > 24) scooterGroup.position.x = -24;

      const t = clock.elapsedTime;
      grandma1.rotation.z = Math.sin(t * 2) * 0.04;
      grandma2.rotation.z = Math.sin(t * 2 + 1.5) * 0.04;

      if (arcadeDoorPivot) {
        arcadeDoorPivot.rotation.y += (doorTargetAngle - arcadeDoorPivot.rotation.y) * 0.12;
      }

      let mx = 0, mz = 0;
      if (runOutTimer > 0) {
        runOutTimer -= dt;
        mz = 1;
      } else {
        if (keys.up) mz -= 1;
        if (keys.down) mz += 1;
        if (keys.left) mx -= 1;
        if (keys.right) mx += 1;

        if (mx === 0 && mz === 0 && clickTarget) {
          const dx = clickTarget.x - hero.position.x;
          const dz = clickTarget.z - hero.position.z;
          if (Math.hypot(dx, dz) > 0.25) {
            mx = dx; mz = dz;
          } else {
            clickTarget = null;
          }
        }
      }

      const len = Math.hypot(mx, mz);
      if (len > 0) {
        const speed = runOutTimer > 0 ? 5.2 : 4.2;
        const stepX = (mx / len) * speed * dt;
        const stepZ = (mz / len) * speed * dt;
        if (canMoveTo(hero.position.x + stepX, hero.position.z)) hero.position.x += stepX;
        if (canMoveTo(hero.position.x, hero.position.z + stepZ)) hero.position.z += stepZ;
        hero.rotation.y = Math.atan2(mx, mz);

        walkTime += dt * 11;
        leftLegPivot.rotation.x = Math.sin(walkTime) * 0.6;
        rightLegPivot.rotation.x = -Math.sin(walkTime) * 0.6;
        leftArmPivot.rotation.x = -Math.sin(walkTime) * 0.5;
        rightArmPivot.rotation.x = Math.sin(walkTime) * 0.5;
      } else {
        leftLegPivot.rotation.x *= 0.8;
        rightLegPivot.rotation.x *= 0.8;
        leftArmPivot.rotation.x *= 0.8;
        rightArmPivot.rotation.x *= 0.8;
      }

      const distToDoor = hero.position.distanceTo(ARCADE_DOOR_POS);
      const promptEl = document.getElementById("door-prompt");
      if (distToDoor < 3.6 && runOutTimer <= 0) {
        promptEl.style.display = "block";
        if (isDoorOpen && hero.position.z < -5.4 && Math.abs(hero.position.x) < 1.3 && !isEnteringArcade) {
          isEnteringArcade = true;
          window.location.href = "./game/index.html";
        }
      } else {
        promptEl.style.display = "none";
      }

      const camTarget = new THREE.Vector3(hero.position.x, hero.position.y + 5.6, hero.position.z + 8.5);
      camera.position.lerp(camTarget, 0.08);
      camera.lookAt(hero.position.x, hero.position.y + 1.3, hero.position.z);

      renderer.render(scene, camera);
    }

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
:::info
**math/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>國小數學小挑戰（加減乘除）</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      background: linear-gradient(135deg, #ffe5ec, #e2ece9);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .card {
      background: #fff;
      border: 4px solid #ffb3c6;
      border-radius: 24px;
      padding: 26px;
      max-width: 480px;
      width: 100%;
      box-shadow: 0 8px 24px rgba(0,0,0,0.12);
      text-align: center;
    }
    h1 { color: #d6336c; font-size: 24px; margin-bottom: 6px; }
    .sub { color: #666; font-size: 14px; margin-bottom: 18px; }
    #q-type {
      display: inline-block;
      background: #fff3bf;
      color: #8f5c00;
      padding: 4px 12px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: bold;
      margin-bottom: 10px;
    }
    #q-text { font-size: 22px; font-weight: bold; color: #333; margin-bottom: 16px; }
    .btn {
      display: block;
      width: 100%;
      padding: 12px;
      margin: 8px 0;
      border: 2px solid #ffb3c6;
      border-radius: 14px;
      background: #ffe5ec;
      color: #5a2a38;
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
    }
    .btn:hover { background: #ffc2d1; }
    #input-box { display: none; margin-bottom: 12px; }
    #ans-input {
      width: 140px;
      padding: 10px;
      font-size: 20px;
      text-align: center;
      border: 3px solid #ffb3c6;
      border-radius: 12px;
    }
    #msg { margin-top: 12px; font-size: 16px; font-weight: bold; min-height: 24px; }
    .back-link {
      display: inline-block;
      margin-top: 18px;
      color: #2a9d8f;
      font-weight: bold;
      text-decoration: none;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>🧮 國小數學小挑戰</h1>
    <div class="sub">適合國小一年級～三年級｜選擇題・問答題・是非題</div>
    <div id="q-type"></div>
    <div id="q-text"></div>
    <div id="options"></div>
    <div id="input-box">
      <input id="ans-input" type="number" placeholder="輸入答案" />
      <button class="btn" onclick="submitInput()">送出答案</button>
    </div>
    <div id="msg"></div>
    <a class="back-link" href="../index.html">⬅ 回到 3D 復古騎樓小鎮</a>
  </div>

  <script>
    // 國小 1～3 年級加減乘除題庫（涵蓋選擇題、問答題、是非題）
    const questions = [
      { type: "選擇題", q: "9 + 6 = ？", options: ["14", "15", "16"], answer: "15" },
      { type: "問答題", q: "18 - 9 = ？", answer: "9" },
      { type: "是非題", q: "4 × 5 = 20 對嗎？", options: ["⭕ 對", "❌ 錯"], answer: "⭕ 對" },
      { type: "選擇題", q: "12 ÷ 3 = ？", options: ["3", "4", "6"], answer: "4" },
      { type: "是非題", q: "7 + 5 = 11 對嗎？", options: ["⭕ 對", "❌ 錯"], answer: "❌ 錯" },
      { type: "問答題", q: "6 × 3 = ？", answer: "18" }
    ];

    let idx = 0;
    let score = 0;

    // 渲染目前題目與作答介面
    function renderQuestion() {
      const qBox = document.getElementById("options");
      const inputBox = document.getElementById("input-box");
      const msg = document.getElementById("msg");
      qBox.innerHTML = "";
      msg.innerText = "";

      if (idx >= questions.length) {
        document.getElementById("q-type").innerText = "完成挑戰";
        document.getElementById("q-text").innerText = `🎉 你答對了 ${score} / ${questions.length} 題！`;
        inputBox.style.display = "none";
        return;
      }

      const item = questions[idx];
      document.getElementById("q-type").innerText = `${item.type}（第 ${idx + 1} / ${questions.length} 題）`;
      document.getElementById("q-text").innerText = item.q;

      if (item.type === "問答題") {
        inputBox.style.display = "block";
        document.getElementById("ans-input").value = "";
      } else {
        inputBox.style.display = "none";
        item.options.forEach(opt => {
          const btn = document.createElement("button");
          btn.className = "btn";
          btn.innerText = opt;
          btn.onclick = () => checkAnswer(opt);
          qBox.appendChild(btn);
        });
      }
    }

    // 處理問答題輸入送出
    function submitInput() {
      const val = document.getElementById("ans-input").value.trim();
      checkAnswer(val);
    }

    // 比對答案並切換下一題
    function checkAnswer(userAns) {
      const msg = document.getElementById("msg");
      if (userAns === questions[idx].answer) {
        score++;
        msg.style.color = "#2a9d8f";
        msg.innerText = "✅ 答對了！好棒！";
        idx++;
        setTimeout(renderQuestion, 700);
      } else {
        msg.style.color = "#e63946";
        msg.innerText = "❌ 再想一下喔！";
      }
    }

    renderQuestion();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:48:13）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
