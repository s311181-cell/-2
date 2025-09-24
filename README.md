<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <title>我的追星追劇日記</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    h1 { color: #444; }
    .diary-entry { 
      border: 1px solid #ccc; 
      border-radius: 8px; 
      padding: 10px; 
      margin: 10px 0; 
    }
    .delete-btn {
      background-color: #ff4d4d;
      color: white;
      border: none;
      border-radius: 5px;
      padding: 5px 10px;
      cursor: pointer;
      margin-top: 5px;
    }
    .delete-btn:hover { background-color: #cc0000; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <h1>我的追星追劇日記</h1>

  <!-- 模式切換 -->
  <label>選擇模式：</label>
  <select id="modeSelect">
    <option value="concert">追星日記</option>
    <option value="drama">追劇日記</option>
  </select>

  <!-- 追星日記表單 -->
  <form id="concertForm">
    <h2>追星日記</h2>
    <label>日期：</label>
    <input type="date" id="concertDate" required><br><br>

    <label>心情日記：</label><br>
    <textarea id="concertContent" rows="4" cols="40" required></textarea><br><br>

    <label>插入圖片：</label>
    <input type="file" id="concertImage"><br><br>

    <label>演唱會票價：</label>
    <input type="number" id="concertPrice"><br><br>

    <label>演唱會地點：</label>
    <input type="text" id="concertLocation"><br><br>

    <label>演唱會座位：</label>
    <input type="text" id="concertSeat"><br><br>

    <button type="submit">新增追星日記</button>
  </form>

  <!-- 追劇日記表單 -->
  <form id="dramaForm" class="hidden">
    <h2>追劇日記</h2>
    <label>日期：</label>
    <input type="date" id="dramaDate" required><br><br>

    <label>心情日記：</label><br>
    <textarea id="dramaContent" rows="4" cols="40" required></textarea><br><br>

    <label>插入圖片：</label>
    <input type="file" id="dramaImage"><br><br>

    <label>劇名：</label>
    <input type="text" id="dramaName"><br><br>

    <label>集數：</label>
    <input type="text" id="dramaEpisode"><br><br>

    <button type="submit">新增追劇日記</button>
  </form>

  <h2>日記列表</h2>
  <div id="diaryList"></div>

  <script>
    const modeSelect = document.getElementById("modeSelect");
    const concertForm = document.getElementById("concertForm");
    const dramaForm = document.getElementById("dramaForm");
    const diaryList = document.getElementById("diaryList");

    // 模式切換
    modeSelect.addEventListener("change", () => {
      if (modeSelect.value === "concert") {
        concertForm.classList.remove("hidden");
        dramaForm.classList.add("hidden");
      } else {
        dramaForm.classList.remove("hidden");
        concertForm.classList.add("hidden");
      }
    });

    // 追星日記提交
    concertForm.addEventListener("submit", function(e) {
      e.preventDefault();
      const date = document.getElementById("concertDate").value;
      const content = document.getElementById("concertContent").value;
      const image = document.getElementById("concertImage").files[0];
      const price = document.getElementById("concertPrice").value;
      const location = document.getElementById("concertLocation").value;
      const seat = document.getElementById("concertSeat").value;

      const entryDiv = document.createElement("div");
      entryDiv.className = "diary-entry";

      let html = `<h3>🎤 追星日記</h3><strong>${date}</strong><p>${content}</p>`;
      if (image) {
        const imgURL = URL.createObjectURL(image);
        html += `<img src="${imgURL}" width="200"><br>`;
      }
      if (price) html += `<p>票價：${price} 元</p>`;
      if (location) html += `<p>地點：${location}</p>`;
      if (seat) html += `<p>座位：${seat}</p>`;

      // 刪除按鈕
      const deleteBtn = document.createElement("button");
      deleteBtn.innerText = "刪除日記";
      deleteBtn.className = "delete-btn";
      deleteBtn.addEventListener("click", () => {
        diaryList.removeChild(entryDiv);
      });

      entryDiv.innerHTML = html;
      entryDiv.appendChild(deleteBtn);
      diaryList.appendChild(entryDiv);

      concertForm.reset();
    });

    // 追劇日記提交
    dramaForm.addEventListener("submit", function(e) {
      e.preventDefault();
      const date = document.getElementById("dramaDate").value;
      const content = document.getElementById("dramaContent").value;
      const image = document.getElementById("dramaImage").files[0];
      const dramaName = document.getElementById("dramaName").value;
      const episode = document.getElementById("dramaEpisode").value;

      const entryDiv = document.createElement("div");
      entryDiv.className = "diary-entry";

      let html = `<h3>📺 追劇日記</h3><strong>${date}</strong><p>${content}</p>`;
      if (image) {
        const imgURL = URL.createObjectURL(image);
        html += `<img src="${imgURL}" width="200"><br>`;
      }
      if (dramaName) html += `<p>劇名：${dramaName}</p>`;
      if (episode) html += `<p>集數：${episode}</p>`;

      // 刪除按鈕
      const deleteBtn = document.createElement("button");
      deleteBtn.innerText = "刪除日記";
      deleteBtn.className = "delete-btn";
      deleteBtn.addEventListener("click", () => {
        diaryList.removeChild(entryDiv);
      });

      entryDiv.innerHTML = html;
      entryDiv.appendChild(deleteBtn);
      diaryList.appendChild(entryDiv);

      dramaForm.reset();
    });
  </script>
</body>
</html>
