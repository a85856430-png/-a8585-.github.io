# -a8585-.github.io
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI/SW Career Portfolio 2026</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Pretendard:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        /* [1] 디자인 컨셉 및 변수 설정 */
        :root {
            --bg-color: #0b0e14; /* 블랙/네이비 베이스 */
            --nav-bg: rgba(11, 14, 20, 0.8);
            --text-main: #e2e8f0;
            --text-dim: #94a3b8;
            --point-green: #00ff9d; /* 형광 그린 */
            --point-blue: #00d4ff; /* 형광 블루 */
            --card-bg: #161b22;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Pretendard', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* [2] 상단 네비게이션 */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 5%;
            background: var(--nav-bg);
            backdrop-filter: blur(10px);
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .logo {
            font-weight: 800;
            font-size: 1.2rem;
            color: var(--point-green);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-main);
            font-weight: 600;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--point-blue);
        }

        /* 공통 섹션 스타일 */
        section {
            padding: 100px 10%;
            min-height: 100vh;
        }

        h2 {
            font-size: 2.5rem;
            margin-bottom: 3rem;
            text-align: center;
            background: linear-gradient(to right, var(--point-green), var(--point-blue));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* [메뉴 1] 미래 유망 직무 */
        .job-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .job-card {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: transform 0.3s;
        }

        .job-card:hover {
            transform: translateY(-10px);
            border-color: var(--point-blue);
        }

        .job-card h3 {
            color: var(--point-blue);
            margin-bottom: 1rem;
        }

        /* [메뉴 2] 핵심 필수 역량 */
        .competency-list {
            max-width: 800px;
            margin: 0 auto;
        }

        .comp-item {
            margin-bottom: 2rem;
            padding: 1.5rem;
            border-left: 4px solid var(--point-green);
            background: rgba(0, 255, 157, 0.05);
        }

        .comp-item strong {
            display: block;
            font-size: 1.2rem;
            color: var(--point-green);
            margin-bottom: 0.5rem;
        }

        /* [메뉴 3] 나의 4년 로드맵 (타임라인) */
        .timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 0;
        }

        .timeline::after {
            content: '';
            position: absolute;
            width: 2px;
            background: var(--point-blue);
            top: 0;
            bottom: 0;
            left: 20px;
        }

        .timeline-item {
            padding: 10px 40px;
            position: relative;
            width: 100%;
        }

        .timeline-item::after {
            content: '';
            position: absolute;
            width: 16px;
            height: 16px;
            left: 12px;
            background-color: var(--bg-color);
            border: 2px solid var(--point-green);
            top: 15px;
            border-radius: 50%;
            z-index: 1;
        }

        .timeline-content {
            padding: 1.5rem;
            background: var(--card-bg);
            border-radius: 10px;
        }

        .timeline-content h4 {
            color: var(--point-blue);
            margin-bottom: 0.5rem;
        }

        /* 반응형 설정 */
        @media (max-width: 768px) {
            .nav-links { display: none; }
            h2 { font-size: 1.8rem; }
            section { padding: 80px 5%; }
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">AI PATHFINDER 2026</div>
        <div class="nav-links">
            <a href="#jobs">미래 유망 직무</a>
            <a href="#competency">핵심 필수 역량</a>
            <a href="#roadmap">나의 4년 로드맵</a>
        </div>
    </nav>

    <!-- Section 1: 미래 유망 직무 -->
    <section id="jobs">
        <h2>🤖 미래 유망 직무</h2>
        <div class="job-grid">
            <div class="job-card">
                <h3>AI 네이티브 엔지니어</h3>
                <p>단순 코딩을 넘어 Claude Code, Cursor 등 AI 에이전트를 조율하여 복합 워크플로우를 자동화하고 최적화하는 전문가입니다 [3, 4].</p>
            </div>
            <div class="job-card">
                <h3>AX(AI 전환) 매니저</h3>
                <p>기업의 데이터 자산을 활용해 실제 업무 프로세스를 AI 중심으로 재구성하고 전환을 리드하는 역할을 수행합니다 [3, 5].</p>
            </div>
            <div class="job-card">
                <h3>컨텍스트 엔지니어 / FDE</h3>
                <p>특정 비즈니스 도메인의 맥락을 AI 시스템에 결합하여 신뢰성 높은 솔루션을 설계하는 현장 도입 전문가입니다 [3].</p>
            </div>
        </div>
    </section>

    <!-- Section 2: 핵심 필수 역량 -->
    <section id="competency">
        <h2>🚀 핵심 필수 역량</h2>
        <div class="competency-list">
            <div class="comp-item">
                <strong>1. AI 네이티브 오케스트레이션</strong>
                <p>직접 구현하는 구조에서 'AI 에이전트를 조율하는 구조'로의 변화에 대응하여, 여러 AI 도구를 결합해 최적의 결과물을 뽑아내는 능력입니다 [4].</p>
            </div>
            <div class="comp-item">
                <strong>2. 디지털 책임성 및 맥락적 검증</strong>
                <p>AI가 생성한 코드의 기술 부채를 관리하기 위해 CS 기초 지식(자료구조, 알고리즘, OS, DB)을 바탕으로 결과물의 무결성을 검증하는 역량입니다 [2, 4].</p>
            </div>
            <div class="comp-item">
                <strong>3. 도메인 중심 문제 정의 능력</strong>
                <p>비즈니스 관점에서 '무엇을 해결할 것인가'를 정의하고, 특정 산업(도메인)의 맥락을 AI 시스템으로 변환하는 설계 능력입니다 [6].</p>
            </div>
        </div>
    </section>

    <!-- Section 3: 나의 4년 로드맵 -->
    <section id="roadmap">
        <h2>📅 나의 4년 로드맵</h2>
        <div class="timeline">
            <!-- 1-2학년은 기본기 강조 섹션으로 구성 -->
            <div class="timeline-item">
                <div class="timeline-content">
                    <h4>1~2학년: 기초 다지기 (Fundamentals)</h4>
                    <p>CS 기초 지식(자료구조, 알고리즘) 및 AI 네이티브 개발 도구 익히기. 생성된 코드의 품질을 검증할 수 있는 '기본기의 역설'에 집중 [2, 4].</p>
                </div>
            </div>
            <div class="timeline-item">
                <div class="timeline-content">
                    <h4>3학년: 지능형 오케스트레이션</h4>
                    <p>다중 에이전트 시스템(MAS) 협업 구조(LangGraph 등) 학습 및 도메인 특화 AI(DSLM) 활용 전략 수립 [7].</p>
                </div>
            </div>
            <div class="timeline-item">
                <div class="timeline-content">
                    <h4>4학년: 인프라 및 AX 완성</h4>
                    <p>클라우드 인프라(AWS, Docker) 배포, AI 보안 및 거버넌스 확보. 실운영 수준의 엔터프라이즈급 AI 서비스 구축 및 AX 전략 기획 실습 [5].</p>
                </div>
            </div>
        </div>
    </section>

    <script>
        // 부드러운 스크롤을 위한 자바스크립트 (이미 CSS scroll-behavior: smooth로 처리됨)
        // 추가적인 인터랙션이 필요할 경우 여기에 작성
        console.log("2026 AI/SW Portfolio Site Loaded");
    </script>
</body>
</html>
