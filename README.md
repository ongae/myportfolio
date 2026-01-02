# myportfolio
나의 포트폴리오 페이지
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>Social Welfare & Data Portfolio</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #f9fafb;
      color: #333;
    }

    header {
      background: #2f6f6d;
      color: white;
      padding: 40px 20px;
      text-align: center;
    }

    section {
      padding: 40px 20px;
      max-width: 900px;
      margin: auto;
    }

    h2 {
      border-left: 5px solid #2f6f6d;
      padding-left: 10px;
    }

    .skills {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
    }

    .card {
      background: white;
      padding: 20px;
      border-radius: 8px;
      flex: 1;
      min-width: 250px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }

    footer {
      text-align: center;
      padding: 20px;
      font-size: 0.9em;
      color: #666;
    }
  </style>
</head>

<body>

<header>
  <h1>사회복지 × 데이터 분석 포트폴리오</h1>
  <p>사람을 이해하고, 데이터로 문제를 해결합니다</p>
</header>

<section>
  <h2>👤 About Me</h2>
  <p>
    사회복지학을 전공하며 현장의 문제를 경험했고,  
    데이터 분석을 통해 복지 정책과 서비스의 효과를 객관적으로 설명하고자 합니다.
  </p>
</section>

<section>
  <h2>🛠 Skills</h2>
  <div class="skills">
    <div class="card">
      <h3>사회복지</h3>
      <ul>
        <li>사례관리</li>
        <li>욕구 사정</li>
        <li>프로그램 기획</li>
        <li>복지 정책 이해</li>
      </ul>
    </div>

    <div class="card">
      <h3>데이터 분석</h3>
      <ul>
        <li>Python / Pandas</li>
        <li>SQL</li>
        <li>기초 통계 분석</li>
        <li>데이터 시각화</li>
      </ul>
    </div>
  </div>
</section>

<section>
  <h2>📊 Projects</h2>
  <div class="card">
    <h3>청년 복지 프로그램 효과 분석</h3>
    <p>
      설문 데이터를 기반으로 프로그램 참여 전·후 만족도 변화를 분석하고  
      정책 개선을 위한 시사점을 도출했습니다.
    </p>
  </div>
</section>

<footer>
  © 2026 Social Welfare & Data Portfolio
</footer>

</body>
</html>
