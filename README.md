<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>تطبيق المدرسه الافتراضيه </title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #74ebd5, #ACB6E5);
      margin: 0;
      padding: 0;
      direction: rtl;
    }

    header {
      background-color: rgba(0,0,0,0.8);
      color: white;
      text-align: center;
      padding: 20px 0;
      font-size: 2em;
      font-weight: bold;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }

    .container {
      padding: 20px;
      max-width: 1200px;
      margin: auto;
    }

    .search-bar {
      margin-bottom: 20px;
      display: flex;
      justify-content: center;
    }

    .search-bar input {
      width: 50%;
      padding: 10px;
      border-radius: 10px;
      border: none;
      font-size: 1em;
      box-shadow: 0 2px 10px rgba(0,0,0,0.2);
    }

    .class-section {
      margin-bottom: 30px;
      background: rgba(255,255,255,0.95);
      border-radius: 15px;
      padding: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
      transition: 0.3s;
    }

    .class-section h2 {
      margin-bottom: 10px;
      color: #333;
      cursor: pointer;
      position: relative;
      padding-right: 20px;
    }

    .class-section h2::after {
      content: '▼';
      position: absolute;
      right: 0;
      transition: 0.3s;
    }

    .class-section.collapsed h2::after {
      transform: rotate(-90deg);
    }

    .materials {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      transition: 0.3s;
    }

    .materials button {
      flex: 1 1 150px;
      padding: 10px;
      background: linear-gradient(45deg, #4e54c8, #8f94fb);
      color: white;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.3s;
      font-size: 1em;
      box-shadow: 0 3px 8px rgba(0,0,0,0.2);
    }

    .materials button:hover {
      background: linear-gradient(45deg, #8f94fb, #4e54c8);
      transform: translateY(-5px);
      box-shadow: 0 5px 15px rgba(0,0,0,0.3);
    }
  </style>
</head>
<body>

<header>تطبيق المدرسة الافتراضيه  لجميع الصفوف</header>

<div class="container" id="app">
  <div class="search-bar">
    <input type="text" id="searchInput" placeholder="ابحث عن الصف أو المادة...">
  </div>
</div>

<script>
  const data = {
    "الصف الأول": ["رياضيات", "لغة عربية", "علوم", "تربية إسلامية"],
    "الصف الثاني": ["رياضيات", "لغة عربية", "علوم", "تربية إسلامية"],
    "الصف الثالث": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا"],
    "الصف الرابع": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا"],
    "الصف الخامس": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية"],
    "الصف السادس": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية"],
    "الصف السابع": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية", "تربية فنية"],
    "الصف الثامن": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية", "تربية فنية"],
    "الصف التاسع": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية", "حاسوب"],
    "الصف العاشر": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية", "حاسوب"],
    "الصف الحادي عشر": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية", "فيزياء", "كيمياء"],
    "الصف الثاني عشر": ["رياضيات", "لغة عربية", "علوم", "تاريخ", "جغرافيا", "لغة إنجليزية", "فيزياء", "كيمياء"]
  };

  const app = document.getElementById('app');

  const createSections = (filter = '') => {
    // إزالة المحتوى الحالي
    app.querySelectorAll('.class-section').forEach(el => el.remove());

    for (const [className, subjects] of Object.entries(data)) {
      if (filter && !className.includes(filter) && !subjects.some(s => s.includes(filter))) continue;

      const section = document.createElement('div');
      section.className = 'class-section';

      const h2 = document.createElement('h2');
      h2.textContent = className;
      section.appendChild(h2);

      const materialsDiv = document.createElement('div');
      materialsDiv.className = 'materials';

      subjects.forEach(subject => {
        const btn = document.createElement('button');
        btn.textContent = subject;
        btn.onclick = () => alert(`تم اختيار مادة: ${subject} في ${className}`);
        materialsDiv.appendChild(btn);
      });

      section.appendChild(materialsDiv);
      app.appendChild(section);

      // إخفاء/إظهار المواد
      h2.onclick = () => {
        if (materialsDiv.style.display === 'none') {
          materialsDiv.style.display = 'flex';
          section.classList.remove('collapsed');
        } else {
          materialsDiv.style.display = 'none';
          section.classList.add('collapsed');
        }
      };
    }
  };

  // إنشاء الصفوف لأول مرة
  createSections();

  // شريط البحث
  const searchInput = document.getElementById('searchInput');
  searchInput.addEventListener('input', (e) => {
    createSections(e.target.value.trim());
  });
</script>

</body>
</html>
يهدف إلى التعليم وتسهيل
