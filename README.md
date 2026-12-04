<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HybridSearch — 데이터 무덤에서 지식의 금괴로</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Noto+Sans+KR:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Inter', 'Noto Sans KR', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #ffffff;
            color: #202124;
        }
        .font-mono-code {
            font-family: 'JetBrains Mono', monospace;
        }
        /* 구글/퍼플렉시티 스타일 검색창 그림자 */
        .search-pill {
            border: 1px solid #dfe1e5;
            box-shadow: 0 1px 6px rgba(32, 33, 36, 0.08);
            transition: box-shadow 0.2s ease, border-color 0.2s ease;
        }
        .search-pill:hover, .search-pill:focus-within {
            border-color: rgba(223, 225, 229, 0);
            box-shadow: 0 2px 12px rgba(32, 33, 36, 0.16);
        }
        /* 웹 검색 결과 링크 스타일 */
        .serp-title {
            color: #1a0dab;
        }
        .serp-title:hover {
            text-decoration: underline;
        }
        /* 필터 칩 스타일 */
        .intent-chip-active {
            background-color: #18181b;
            color: #ffffff;
            border-color: #18181b;
            font-weight: 600;
        }
        .intent-chip-inactive {
            background-color: #ffffff;
            color: #52525b;
            border-color: #e4e4e7;
        }
        .intent-chip-inactive:hover {
            background-color: #f4f4f5;
            color: #18181b;
        }
        /* 스켈레톤 로딩 */
        @keyframes shimmer {
            0% { background-position: -400px 0; }
            100% { background-position: 400px 0; }
        }
        .skeleton {
            background: linear-gradient(90deg, #f4f4f5 25%, #e4e4e7 50%, #f4f4f5 75%);
            background-size: 800px 100%;
            animation: shimmer 1.4s infinite linear;
        }
        /* 스크롤바 숨김 */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col bg-white text-[#202124]">

    <!-- =====================================================================
         1. 초기 홈 화면 (초미니멀 검색 포털)
    ====================================================================== -->
    <div id="homeView" class="flex-grow flex flex-col items-center justify-center px-4 pb-14">
        <div class="w-full max-w-[680px] flex flex-col items-center">
            <!-- 심플 브랜드 로고 & 서브 타이틀 -->
            <div class="mb-2 select-none flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-zinc-900 text-white flex items-center justify-center font-bold text-lg tracking-tighter">H</div>
                <span class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Hybrid<span class="font-normal text-zinc-500">Search</span></span>
            </div>
            <p class="text-xs sm:text-[13px] text-zinc-400 mb-7">찾으려는 정보의 성격을 선택하면, 최적의 방식으로 가공해 드립니다</p>

            <!-- 메인 둥근 검색바 -->
            <form id="homeSearchForm" class="w-full">
                <div class="search-pill flex items-center w-full bg-white rounded-full px-4 sm:px-5 py-3 sm:py-3.5">
                    <i data-lucide="search" class="w-5 h-5 text-zinc-400 shrink-0 mr-3"></i>
                    <input 
                        type="text" 
                        id="homeSearchInput" 
                        placeholder="무엇을 찾고 계신가요?" 
                        autocomplete="off"
                        class="w-full text-base text-zinc-900 placeholder-zinc-400 focus:outline-none bg-transparent"
                    >
                    <button type="button" id="homeClearBtn" onclick="clearInput('homeSearchInput', 'homeClearBtn')" class="hidden text-zinc-400 hover:text-zinc-700 p-1 mr-1 cursor-pointer" title="지우기">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                    <button type="submit" class="ml-1 w-8 h-8 rounded-full bg-zinc-900 hover:bg-zinc-700 text-white flex items-center justify-center shrink-0 transition cursor-pointer" title="검색">
                        <i data-lucide="arrow-right" class="w-4 h-4"></i>
                    </button>
                </div>
            </form>

            <!-- 사용자 친화적 '원하는 정보의 성격' 선택 필터 -->
            <div class="w-full mt-4 flex flex-col items-center">
                <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2" id="homeIntentFilters">
                    <button type="button" data-intent="auto" onclick="selectIntent('auto')" class="intent-chip-active px-3 py-1.5 rounded-full text-xs border transition flex items-center gap-1.5 cursor-pointer">
                        <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                        <span>자동 판별</span>
                    </button>
                    <button type="button" data-intent="structured" onclick="selectIntent('structured')" class="intent-chip-inactive px-3 py-1.5 rounded-full text-xs border transition flex items-center gap-1.5 cursor-pointer">
                        <i data-lucide="check-square" class="w-3.5 h-3.5"></i>
                        <span>정형 · 정확한 기준</span>
                    </button>
                    <button type="button" data-intent="unstructured" onclick="selectIntent('unstructured')" class="intent-chip-inactive px-3 py-1.5 rounded-full text-xs border transition flex items-center gap-1.5 cursor-pointer">
                        <i data-lucide="align-left" class="w-3.5 h-3.5"></i>
                        <span>비정형 · 패턴 요약</span>
                    </button>
                    <button type="button" data-intent="categorized" onclick="selectIntent('categorized')" class="intent-chip-inactive px-3 py-1.5 rounded-full text-xs border transition flex items-center gap-1.5 cursor-pointer">
                        <i data-lucide="layout-grid" class="w-3.5 h-3.5"></i>
                        <span>카테고리별 묶음</span>
                    </button>
                    <button type="button" data-intent="visual" onclick="selectIntent('visual')" class="intent-chip-inactive px-3 py-1.5 rounded-full text-xs border transition flex items-center gap-1.5 cursor-pointer">
                        <i data-lucide="bar-chart-2" class="w-3.5 h-3.5"></i>
                        <span>시각화 차트</span>
                    </button>
                </div>
            </div>

            <!-- 구분선 및 추천 시연 검색어 4종 -->
            <div class="w-full max-w-[600px] border-t border-zinc-100 mt-7 pt-5">
                <div class="text-[11px] text-zinc-400 text-center mb-3">자주 찾는 주제 바로 검색해보기</div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                    <button type="button" onclick="triggerSearch('2026년 연말정산 월세 세액공제 조건 및 한도')" class="text-left px-3.5 py-2.5 rounded-xl text-xs text-zinc-700 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/70 transition flex items-center justify-between group cursor-pointer">
                        <span class="truncate">2026년 연말정산 월세 세액공제 조건 및 한도</span>
                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-zinc-400 group-hover:text-zinc-700 shrink-0 ml-2"></i>
                    </button>
                    <button type="button" onclick="triggerSearch('원자력 발전소 냉각수 온도 이상 시 안전제어 프로토콜')" class="text-left px-3.5 py-2.5 rounded-xl text-xs text-zinc-700 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/70 transition flex items-center justify-between group cursor-pointer">
                        <span class="truncate">원자력 발전소 냉각수 온도 이상 시 안전제어 프로토콜</span>
                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-zinc-400 group-hover:text-zinc-700 shrink-0 ml-2"></i>
                    </button>
                    <button type="button" onclick="triggerSearch('최근 성수동 팝업스토어 방문객 리뷰 및 소비 트렌드')" class="text-left px-3.5 py-2.5 rounded-xl text-xs text-zinc-700 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/70 transition flex items-center justify-between group cursor-pointer">
                        <span class="truncate">최근 성수동 팝업스토어 방문객 리뷰 및 소비 트렌드</span>
                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-zinc-400 group-hover:text-zinc-700 shrink-0 ml-2"></i>
                    </button>
                    <button type="button" onclick="triggerSearch('국내 주요 전기차 모델별 보조금 및 주행거리 비교')" class="text-left px-3.5 py-2.5 rounded-xl text-xs text-zinc-700 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/70 transition flex items-center justify-between group cursor-pointer">
                        <span class="truncate">국내 주요 전기차 모델별 보조금 및 주행거리 비교</span>
                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-zinc-400 group-hover:text-zinc-700 shrink-0 ml-2"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         2. 검색 결과 화면 (SERP)
    ====================================================================== -->
    <div id="serpView" class="hidden flex-col min-h-screen">
        
        <!-- 상단 고정 검색 헤더 -->
        <header class="sticky top-0 z-30 bg-white border-b border-zinc-200">
            <div class="max-w-[1180px] px-4 sm:px-6 pt-3.5 pb-2.5 flex flex-col sm:flex-row sm:items-center gap-3 sm:gap-6">
                <!-- 로고 -->
                <button type="button" onclick="goHome()" class="flex items-center gap-2 text-left shrink-0 cursor-pointer self-start sm:self-auto">
                    <div class="w-7 h-7 rounded-md bg-zinc-900 text-white flex items-center justify-center font-bold text-sm">H</div>
                    <span class="text-xl font-bold tracking-tight text-zinc-900">Hybrid<span class="font-normal text-zinc-500">Search</span></span>
                </button>

                <!-- 상단 검색바 -->
                <form id="serpSearchForm" class="w-full max-w-[640px]">
                    <div class="search-pill flex items-center w-full bg-white rounded-full px-4 py-2">
                        <input 
                            type="text" 
                            id="serpSearchInput" 
                            autocomplete="off"
                            class="w-full text-sm sm:text-[15px] text-zinc-900 focus:outline-none bg-transparent"
                        >
                        <button type="button" id="serpClearBtn" onclick="clearInput('serpSearchInput', 'serpClearBtn')" class="text-zinc-400 hover:text-zinc-700 p-1 mr-1 cursor-pointer">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                        <div class="h-4 w-[1px] bg-zinc-200 mx-1.5"></div>
                        <button type="submit" class="text-zinc-700 hover:text-zinc-900 p-1 cursor-pointer" title="검색">
                            <i data-lucide="search" class="w-4 h-4"></i>
                        </button>
                    </div>
                </form>
            </div>

            <!-- 서브 헤더: 왼쪽(데이터 성격 전환 칩) + 오른쪽(지식의 금괴 vs 데이터 무덤 토글) -->
            <div class="max-w-[1180px] px-4 sm:px-6 sm:pl-[176px] py-2 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-2.5 bg-zinc-50/60 border-t border-zinc-100">
                <!-- 실시간 재가공 필터 칩 5종 -->
                <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar" id="serpIntentFilters">
                    <button type="button" data-intent="auto" onclick="switchSerpIntent('auto')" class="intent-chip-active px-2.5 py-1 rounded-full text-xs border transition whitespace-nowrap flex items-center gap-1 cursor-pointer">
                        <i data-lucide="sparkles" class="w-3 h-3"></i>
                        <span>자동 판별</span>
                    </button>
                    <button type="button" data-intent="structured" onclick="switchSerpIntent('structured')" class="intent-chip-inactive px-2.5 py-1 rounded-full text-xs border transition whitespace-nowrap flex items-center gap-1 cursor-pointer">
                        <i data-lucide="check-square" class="w-3 h-3"></i>
                        <span>정형 · 정확한 기준</span>
                    </button>
                    <button type="button" data-intent="unstructured" onclick="switchSerpIntent('unstructured')" class="intent-chip-inactive px-2.5 py-1 rounded-full text-xs border transition whitespace-nowrap flex items-center gap-1 cursor-pointer">
                        <i data-lucide="align-left" class="w-3 h-3"></i>
                        <span>비정형 · 패턴 요약</span>
                    </button>
                    <button type="button" data-intent="categorized" onclick="switchSerpIntent('categorized')" class="intent-chip-inactive px-2.5 py-1 rounded-full text-xs border transition whitespace-nowrap flex items-center gap-1 cursor-pointer">
                        <i data-lucide="layout-grid" class="w-3 h-3"></i>
                        <span>카테고리별 묶음</span>
                    </button>
                    <button type="button" data-intent="visual" onclick="switchSerpIntent('visual')" class="intent-chip-inactive px-2.5 py-1 rounded-full text-xs border transition whitespace-nowrap flex items-center gap-1 cursor-pointer">
                        <i data-lucide="bar-chart-2" class="w-3 h-3"></i>
                        <span>시각화 차트</span>
                    </button>
                </div>

                <!-- 뷰 모드 토글: 지식의 금괴 vs 데이터 무덤 -->
                <div class="inline-flex rounded-lg bg-zinc-200/70 p-0.5 self-start lg:self-auto shrink-0">
                    <button type="button" id="modeGoldBtn" onclick="setViewMode('gold')" class="px-2.5 py-1 rounded-md text-xs font-semibold bg-white text-zinc-900 shadow-xs transition flex items-center gap-1 cursor-pointer">
                        <i data-lucide="gem" class="w-3 h-3 text-zinc-900"></i>
                        <span>지식의 금괴</span>
                    </button>
                    <button type="button" id="modeGraveBtn" onclick="setViewMode('grave')" class="px-2.5 py-1 rounded-md text-xs font-medium text-zinc-600 hover:text-zinc-900 transition flex items-center gap-1 cursor-pointer">
                        <i data-lucide="layers" class="w-3 h-3"></i>
                        <span>데이터 무덤 (기존 단순 링크)</span>
                    </button>
                </div>
            </div>
        </header>

        <!-- SERP 본문 영역 -->
        <main class="max-w-[1180px] w-full px-4 sm:px-6 sm:pl-[176px] py-5 flex-grow">
            <div class="max-w-[720px] space-y-6">

                <!-- 로딩 스켈레톤 -->
                <div id="serpLoading" class="hidden space-y-4">
                    <div class="h-9 w-80 rounded-full skeleton"></div>
                    <div class="border border-zinc-200 rounded-2xl p-6 space-y-3">
                        <div class="h-5 w-48 rounded skeleton"></div>
                        <div class="h-4 w-full rounded skeleton"></div>
                        <div class="h-4 w-5/6 rounded skeleton"></div>
                        <div class="grid grid-cols-3 gap-3 pt-2">
                            <div class="h-24 rounded-xl skeleton"></div>
                            <div class="h-24 rounded-xl skeleton"></div>
                            <div class="h-24 rounded-xl skeleton"></div>
                        </div>
                    </div>
                </div>

                <!-- 검색 결과 컨테이너 -->
                <div id="serpContent" class="space-y-6">

                    <!-- [1] 접이식 엔진 작동 원리 바 (Perplexity 스타일) -->
                    <div id="routingBarContainer" class="border border-zinc-200 rounded-xl bg-zinc-50/80 overflow-hidden transition-all">
                        <button type="button" onclick="toggleRoutingInspector()" class="w-full px-4 py-2.5 flex items-center justify-between text-left hover:bg-zinc-100/80 transition cursor-pointer">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span id="trackDot" class="w-2 h-2 rounded-full bg-zinc-900 shrink-0"></span>
                                <span id="routingPillText" class="text-xs sm:text-[13px] font-medium text-zinc-800 truncate">
                                    질문 성격 분석 완료 → 정형 규칙·온톨로지 엔진 가동 중
                                </span>
                            </div>
                            <div class="flex items-center gap-1 text-xs text-zinc-500 shrink-0 ml-2">
                                <span id="inspectorToggleLabel">엔진 작동 원리 보기</span>
                                <i id="inspectorChevron" data-lucide="chevron-down" class="w-4 h-4 transition-transform"></i>
                            </div>
                        </button>

                        <!-- 펼쳐지는 내부 기술 매핑 상세 패널 -->
                        <div id="routingInspectorPanel" class="hidden border-t border-zinc-200 bg-white px-4 py-3.5 text-xs space-y-3">
                            <div class="flex flex-wrap items-center gap-2 text-[11px] text-zinc-500">
                                <span class="px-2 py-0.5 bg-zinc-100 rounded font-medium text-zinc-800" id="inspectorUserChoice">사용자 선택: 자동 판별</span>
                                <span>→</span>
                                <span class="px-2 py-0.5 bg-zinc-900 text-white rounded font-medium" id="inspectorTechEngine">매칭 엔진: 온톨로지 · 지식그래프 · 룰 엔진</span>
                            </div>
                            <p id="inspectorExplanation" class="text-zinc-600 leading-relaxed bg-zinc-50 p-3 rounded-lg border border-zinc-200">
                                설명 내용
                            </p>
                        </div>
                    </div>

                    <!-- [2] 지식의 금괴 메인 카드 (선택한 정보 성격에 따라 4가지 레이아웃으로 실시간 변신) -->
                    <section id="featuredAnswerCard" class="border border-zinc-200 rounded-2xl bg-white p-5 sm:p-6 shadow-[0_1px_4px_rgba(0,0,0,0.04)] space-y-4">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <span id="featuredModeBadge" class="inline-flex items-center gap-1.5 text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-zinc-900 text-white">
                                    <i data-lucide="gem" class="w-3 h-3"></i>
                                    <span id="featuredModeTitle">지식의 금괴 · 정형 기준 검증</span>
                                </span>
                            </div>
                            <span id="featuredMetaTag" class="text-[11px] text-zinc-400 font-mono-code">오차 허용도 0% · 검증 완료</span>
                        </div>

                        <!-- 핵심 요약 헤드라인 -->
                        <p id="featuredHeadline" class="font-semibold text-zinc-900 text-[15px] sm:text-base leading-snug"></p>

                        <!-- 동적 레이아웃 컨테이너 (표 / 패턴 요약 / 카테고리 묶음 / 시각화 차트) -->
                        <div id="featuredDynamicLayout" class="pt-1"></div>

                        <!-- 검증 근거 출처 -->
                        <div id="featuredSources" class="pt-3 border-t border-zinc-100 flex flex-wrap items-center gap-1.5 text-xs text-zinc-500"></div>
                    </section>

                    <!-- [3] 데이터 무덤 안내 배너 ('데이터 무덤' 뷰 선택 시 노출) -->
                    <div id="graveyardNotice" class="hidden bg-zinc-100 border border-zinc-200 rounded-xl px-4 py-3 text-xs text-zinc-600 flex items-start gap-2.5">
                        <i data-lucide="alert-triangle" class="w-4 h-4 text-zinc-600 shrink-0 mt-0.5"></i>
                        <div>
                            <strong class="text-zinc-900">기존 키워드 단순 검색 모드 (데이터 무덤):</strong> 
                            정보의 성격 분류나 정제 없이 검색어가 포함된 웹 페이지를 무작위로 나열합니다. 구버전 문서·광고·상충 정보가 섞여 있어 사용자가 직접 일일이 읽고 판단해야 합니다.
                        </div>
                    </div>

                    <!-- [4] 일반 웹 검색 결과 리스트 (Google 스타일 오가닉 결과) -->
                    <section class="space-y-5 pt-1">
                        <div class="text-xs text-zinc-400" id="serpStatsText">검색결과 약 1,240,000개 (0.19초)</div>
                        <div id="webResultsList" class="space-y-6"></div>
                    </section>

                </div>
            </div>
        </main>
    </div>

    <script>
        lucide.createIcons();

        // 현재 선택된 사용자 의도 필터 ('auto' | 'structured' | 'unstructured' | 'categorized' | 'visual')
        let selectedIntent = 'auto';
        // 현재 뷰 모드 ('gold' | 'grave')
        let currentViewMode = 'gold';
        // 현재 검색된 데이터 객체
        let activeData = null;

        const INTENT_LABELS = {
            auto: "자동 판별",
            structured: "정형 · 정확한 기준",
            unstructured: "비정형 · 패턴 요약",
            categorized: "카테고리별 묶음",
            visual: "시각화 차트"
        };

        // 4대 추천 검색어에 대한 4가지 뷰(정형/비정형/카테고리/시각화) 완벽 사전 구축 데이터
        const PRESET_DATA = {
            "2026년 연말정산 월세 세액공제 조건 및 한도": {
                defaultIntent: "structured",
                stats: "웹문서 842,000건 중 법령 기준 정제 완료 (0.14초)",
                headline: "2026년 귀속 연말정산 기준, 총급여 8,000만 원 이하 무주택 세대주가 국민주택규모(85㎡) 이하 또는 기준시가 4억 원 이하 주택에 전입신고를 마친 경우 월세액의 15%~17%(연 1,000만 원 한도)를 공제받습니다.",
                engineMap: {
                    structured: {
                        status: "질문 성격 분석 완료 → 정형 규칙(IF-THEN) · 온톨로지 엔진 가동 중",
                        tech: "온톨로지 · 지식그래프 · 룰 엔진",
                        meta: "오차 허용도 0% · 법령 100% 일치",
                        explanation: "세무·법령 영역은 1%의 오차나 추측도 허용되지 않습니다. 조세특례제한법 온톨로지로 '무주택 세대주·주택 규모·전입신고' 관계를 검증하고, IF-THEN 룰 엔진으로 총급여 구간별 공제율(15%/17%)을 확정했습니다."
                    },
                    unstructured: {
                        status: "질문 성격 분석 완료 → AI 텍스트 정제 · 실수 사례 마이닝 가동 중",
                        tech: "AI 비정형 텍스트 정제 · 패턴 마이닝",
                        meta: "상담 사례 14,200건 핵심 패턴 추출",
                        explanation: "국세청 상담 Q&A와 직장인 커뮤니티의 비정형 게시글 14,200건을 분석해, 납세자들이 가장 자주 실수하는 탈락 패턴과 핵심 주의사항을 요약했습니다."
                    },
                    categorized: {
                        status: "질문 성격 분석 완료 → 다차원 기준 클러스터링 · 카테고리 분류 가동 중",
                        tech: "데이터마이닝 클러스터링 · 온톨로지 분류",
                        meta: "4대 핵심 요건별 그룹화 완료",
                        explanation: "복잡한 법령 조항과 제출 서류를 사용자가 한눈에 점검할 수 있도록 '소득 기준 / 주택 기준 / 거주 요건 / 증빙 서류' 4개 카테고리로 구조화해 묶었습니다."
                    },
                    visual: {
                        status: "질문 성격 분석 완료 → BI 수치 비교 · 환급액 시뮬레이션 시각화 가동 중",
                        tech: "룰 엔진 산출 + BI 시각화 엔진",
                        meta: "구간별 최대 환급액 비교 그래프",
                        explanation: "총급여 구간과 연간 월세 지출액에 따른 실제 환급 세액 차이를 직관적으로 비교할 수 있도록 BI 막대 차트로 변환했습니다."
                    }
                },
                views: {
                    structured: {
                        headers: ["검증 항목", "법령 필수 기준 (IF)", "판정 및 공제 한도 (THEN)"],
                        rows: [
                            ["소득 요건", "총급여 5,500만 원 이하 무주택 세대주", "공제율 17% 적용 (연 1,000만 원 한도 / 최대 170만 원)"],
                            ["소득 요건 (일반)", "총급여 5,500만 원 초과 ~ 8,000만 원 이하", "공제율 15% 적용 (연 1,000만 원 한도 / 최대 150만 원)"],
                            ["대상 주택 요건", "전용면적 85㎡ 이하 OR 기준시가 4억 원 이하", "충족 (주거용 오피스텔·고시원 포함)"],
                            ["전입신고 조건", "주민등록등본 주소지 == 임대차계약서 주소지", "전입신고 완료일 이후 납부한 월세만 인정"]
                        ]
                    },
                    unstructured: {
                        keywords: ["#전입신고_미이행_탈락1위", "#집주인_동의불필요", "#계좌이체_영수증필수", "#고시원_오피스텔_가능"],
                        bullets: [
                            "<strong>가장 흔한 탈락 패턴:</strong> 월세를 계좌이체로 꼬박꼬박 냈더라도, 부모님 댁에 주민등록을 둔 채 전입신고를 늦게 하면 신고 이전 납부분은 전액 공제에서 제외됩니다.",
                            "<strong>집주인 눈치 볼 필요 없음:</strong> 임대인의 동의나 확인 도장은 법적 필수 요건이 아니며, 계약서 사본과 계좌이체 내역만으로 홈택스에서 단독 신청 가능합니다.",
                            "<strong>경정청구 구제 패턴:</strong> 과거 5년 내 놓친 월세 세액공제도 전입신고와 이체 내역만 입증되면 홈택스 경정청구를 통해 소급 환급받을 수 있습니다."
                        ]
                    },
                    categorized: [
                        { title: "① 신청자 자격 요건", badge: "인적 기준", items: ["과세기간 종료일(12.31) 기준 무주택 세대주", "총급여액 8,000만 원 이하 근로소득자", "세대주가 주택자금공제를 받지 않은 경우 세대원 가능"] },
                        { title: "② 대상 주택 기준", badge: "물적 기준", items: ["국민주택규모(전용 85㎡) 이하 주택", "면적 초과 시 기준시가 4억 원 이하 주택", "아파트, 단독·다가구, 주거용 오피스텔, 고시원 포함"] },
                        { title: "③ 공제율 및 한도", badge: "금액 산정", items: ["5,500만 원 이하: 월세액의 17% 세액공제", "8,000만 원 이하: 월세액의 15% 세액공제", "연간 월세액 인정 한도: 최대 1,000만 원"] },
                        { title: "④ 필수 제출 서류", badge: "증빙 자료", items: ["신청인의 주민등록표등본", "임대차계약증서 사본 (주소지 일치 확인)", "월세 계좌이체 영수증 또는 무통장입금증"] }
                    ],
                    visual: {
                        title: "연간 월세 1,000만 원 지출 시 소득 구간별 예상 환급 세액 비교",
                        unit: "만 원",
                        items: [
                            { label: "총급여 5,500만 원 이하 (17% 공제)", valueText: "170만 원 환급", percent: 100 },
                            { label: "총급여 5,500만~8,000만 원 (15% 공제)", valueText: "150만 원 환급", percent: 88 },
                            { label: "전입신고 지연 (6개월만 인정 시 · 15%)", valueText: "75만 원 환급", percent: 44 },
                            { label: "총급여 8,000만 원 초과 (공제 대상 제외)", valueText: "0원 (소득공제 현금영수증 전환)", percent: 8 }
                        ]
                    }
                },
                sources: ["국세청 홈택스 안내", "조세특례제한법 제95조의2", "국가법령정보센터"],
                webResults: [
                    { site: "국세청 (nts.go.kr)", url: "https://www.nts.go.kr › tax › yearend_rent", title: "월세액 세액공제 요건 및 제출서류 안내 - 국세청", snippet: "과세기간 종료일 현재 주택을 소유하지 아니한 세대의 세대주로서 총급여액이 8천만원 이하인 근로소득자가 국민주택규모 또는 기준시가 4억원 이하 주택을 임차하기 위하여..." },
                    { site: "국가법령정보센터 (law.go.kr)", url: "https://www.law.go.kr › 법령 › 조세특례제한법", title: "조세특례제한법 제95조의2 (월세액에 대한 세액공제)", snippet: "제1항에 따른 월세액 세액공제는 해당 과세기간에 지급한 월세액이 1천만원을 초과하는 경우 그 초과하는 금액은 없는 것으로 한다." },
                    { site: "개인 블로그 · 세무정보 노트", url: "https://blog.example.com › tax-tip-2023", title: "[구버전 주의] 2023년 월세 세액공제 총급여 7천만원 기준 정리", snippet: "작년까지는 총급여 7천만원 이하, 한도 750만원이었으나 세법 개정으로 기준이 상향되었습니다. 집주인 동의 없이도 신청 가능합니다..." },
                    { site: "금융 커뮤니티 Q&A", url: "https://community.example.com › qna › 99281", title: "전입신고 안 하고 월세 냈는데 연말정산 공제 되나요?", snippet: "질문: 계약서만 있고 전입신고는 본가에 되어 있습니다. / 답변: 전입신고 이전 납부분은 세액공제 대상에서 제외됩니다." }
                ]
            },

            "원자력 발전소 냉각수 온도 이상 시 안전제어 프로토콜": {
                defaultIntent: "structured",
                stats: "안전제어 표준 프로토콜 4단계 매칭 완료 (0.11초)",
                headline: "원자로 냉각재 계통(RCS) 온도 또는 압력이 설정 임계치를 초과하면, 확률적 추론 없이 결정론적 안전보호계통(RPS)이 0.1초 이내에 원자로를 자동 정지(Scram)시키고 비상노심냉각계통(ECCS)을 가동합니다.",
                engineMap: {
                    structured: {
                        status: "질문 성격 분석 완료 → 결정론적 안전 룰 엔진 · 온톨로지 가동 중",
                        tech: "안전제어 룰 엔진 · 표준 설비 온톨로지",
                        meta: "오차 허용도 0% · 100% 결정론적 제어",
                        explanation: "원자력·항공우주·철도 같은 안전제어 분야에서는 생성형 AI의 확률적 추측을 절대 쓰지 않습니다. 표준 설비 온톨로지와 하드웨어 인터록 룰 엔진이 임계치 초과 즉시 정해진 방어 프로토콜을 실행합니다."
                    },
                    unstructured: {
                        status: "질문 성격 분석 완료 → 운전 절차서 · 사고 대응 매뉴얼 핵심 요약 가동 중",
                        tech: "표준 운전절차서(SOP) 텍스트 구조화",
                        meta: "다중 방호(Defense-in-Depth) 원리 요약",
                        explanation: "방대한 비상운전절차서(EOP) 문서에서 핵심 방어 논리인 '다중 방호(심층 방어) 원칙'과 자동화·수동 개입의 경계를 일반인도 이해하기 쉽게 요약했습니다."
                    },
                    categorized: {
                        status: "질문 성격 분석 완료 → 안전 계통별 기능 분류 가동 중",
                        tech: "설비 온톨로지 계층 분류 엔진",
                        meta: "4대 핵심 안전 계통별 분류",
                        explanation: "냉각수 이상 발생 시 순차적으로 개입하는 원전 안전 설비를 '감지 계통 / 정지 계통 / 냉각 계통 / 격납 계통' 4개 카테고리로 체계화했습니다."
                    },
                    visual: {
                        status: "질문 성격 분석 완료 → 단계별 응답 시간 · 온도 임계치 시각화 가동 중",
                        tech: "시계열 제어 데이터 + BI 시각화",
                        meta: "이상 감지 후 자동 제어 소요 시간(초)",
                        explanation: "센서 감지부터 제어봉 낙하 및 비상 냉각수 주입까지 걸리는 극단적으로 짧은 자동 제어 타이밍을 막대 그래프로 시각화했습니다."
                    }
                },
                views: {
                    structured: {
                        headers: ["단계", "감지 조건 (IF)", "자동 안전제어 실행 (THEN)"],
                        rows: [
                            ["1단계 · 경보 및 제어", "냉각재 출구 온도 > 정상 운전 상한치", "제어봉 자동 삽입 및 터빈 출력 감발 명령"],
                            ["2단계 · 원자로 정지", "고온·고압 트립(Trip) 설정치 도달", "0.1초 내 전자석 차단 → 중력에 의한 제어봉 전량 낙하(Scram)"],
                            ["3단계 · 비상 냉각", "냉각재 상실 또는 잔열 제거 필요", "비상노심냉각계통(ECCS) 고압/저압 안전주입펌프 자동 기동"],
                            ["4단계 · 격납 격리", "격납건물 내부 압력 상승 감지", "격납건물 격리밸브 자동 폐쇄 및 살수계통 가동 (외부 차단)"]
                        ]
                    },
                    unstructured: {
                        keywords: ["#다중방호_심층방어", "#Fail_Safe_설계", "#전원상실시_중력낙하", "#운전자_임의해제_불가"],
                        bullets: [
                            "<strong>Fail-Safe(안전측 고장) 원리:</strong> 이상 발생 시 전력이 끊어지더라도 제어봉을 붙잡던 전자석이 풀리면서 중력에 의해 제어봉이 노심으로 떨어져 핵분열이 즉각 멈추도록 설계되어 있습니다.",
                            "<strong>운전자 실수 원천 차단(Interlock):</strong> 초기 수십 분 동안은 인간의 성급한 판단 오류를 막기 위해 자동 안전보호계통이 최우선 권한을 가지며, 임의로 정지 신호를 해제할 수 없습니다.",
                            "<strong>삼중·사중 다중화(Redundancy):</strong> 온도·압력 센서는 4개 채널로 독립 구성되어, 그중 2개 이상이 이상 신호를 보내면(2-out-of-4 논리) 센서 오작동 없이 확실하게 작동합니다."
                        ]
                    },
                    categorized: [
                        { title: "① 원자로 보호계통 (RPS)", badge: "감지 · 정지", items: ["4중화 온도·압력 센서 실시간 감시", "임계치 초과 시 0.1초 내 트립 신호 발신", "제어봉 전원 차단 및 노심 완전 삽입"] },
                        { title: "② 비상노심냉각계통 (ECCS)", badge: "잔열 제거", items: ["고압안전주입펌프 자동 기동", "붕산수 주입으로 노심 냉각 및 반응도 억제", "축압기(Accumulator) 무전원 수동 주입"] },
                        { title: "③ 보조급수계통 (AFWS)", badge: "증기발생기 냉각", items: ["주급수 상실 시 증기발생기 수위 유지", "전동기 구동 펌프 + 터빈 구동 펌프 이중화", "1차 계통 잔열을 2차 계통으로 배출"] },
                        { title: "④ 격납건물 방호계통", badge: "최종 물리 방벽", items: ["격납건물 관통 배관 자동 격리", "격납건물 살수계통으로 내부 압력·온도 저감", "다중 물리 방벽으로 외부 누출 차단"] }
                    ],
                    visual: {
                        title: "냉각수 이상 감지 후 안전보호계통 단계별 자동 작동 완료 시간 (단위: 초)",
                        unit: "초",
                        items: [
                            { label: "이상 온도·압력 감지 및 트립 신호 발신", valueText: "0.1초 이내", percent: 5 },
                            { label: "제어봉 완전 낙하 및 핵분열 정지 (Scram)", valueText: "2.2초 이내", percent: 18 },
                            { label: "격납건물 격리밸브 완전 폐쇄", valueText: "5.0초 이내", percent: 38 },
                            { label: "비상노심냉각계통(ECCS) 정격 유량 주입 완료", valueText: "15.0초 이내", percent: 100 }
                        ]
                    }
                },
                sources: ["원자력안전법 시행규칙", "원자로 안전보호계통(RPS) 설계기준", "비상운전절차서(EOP) 표준"],
                webResults: [
                    { site: "원자력안전위원회 (nssc.go.kr)", url: "https://www.nssc.go.kr › safety › defense_in_depth", title: "원자력발전소 심층방어 원칙 및 원자로보호계통(RPS) 작동 기준", snippet: "원자로 냉각재 계통의 온도, 압력, 수위 등 주요 안전변수가 제한치를 초과할 경우 자동적으로 원자로를 정지시켜 핵연료 건전성을 보호한다." },
                    { site: "한국원자력안전기술원 (kins.re.kr)", url: "https://www.kins.re.kr › tech › eccs_protocol", title: "비상노심냉각계통(ECCS) 및 다중 안전설비 작동 메커니즘", snippet: "2-out-of-4 동시논리 회로를 채택하여 단일 센서의 고장으로 인한 불시 정지를 방지하는 동시에 실제 이상 시 100% 작동을 보장한다." },
                    { site: "과학기술 백과사전", url: "https://science.example.com › encyclopedia › scram", title: "원자로 스크램(Scram)과 페일 세이프(Fail-Safe) 설계의 이해", snippet: "비상 상황 발생 시 제어봉을 노심에 급속 삽입하여 연쇄 핵분열 반응을 즉각 중단시키는 안전 제어 장치..." }
                ]
            },

            "최근 성수동 팝업스토어 방문객 리뷰 및 소비 트렌드": {
                defaultIntent: "unstructured",
                stats: "SNS 리뷰·결제 로그 94,200건 정제 및 군집화 완료 (0.26초)",
                headline: "최근 성수동 팝업스토어 방문객은 단순 상품 구매보다 '한정판 굿즈·인증샷 공간 경험·인근 카페/F&B 연계 소비'를 중시하며, 주말 오후 14시~17시에 전체 유동인구와 결제의 44%가 집중됩니다.",
                engineMap: {
                    unstructured: {
                        status: "질문 성격 분석 완료 → AI 비정형 데이터 정제 · 감성 패턴 마이닝 가동 중",
                        tech: "AI 텍스트 정제 · 데이터마이닝",
                        meta: "리뷰 94,200건 분석 (광고성 글 38% 제거)",
                        explanation: "수만 건의 SNS 후기와 블로그 리뷰는 규칙(IF-THEN)으로 정의할 수 없는 비정형 데이터입니다. AI로 협찬·광고성 노이즈를 걸러낸 뒤, 데이터마이닝으로 실제 방문객의 핵심 소비 패턴을 추출했습니다."
                    },
                    structured: {
                        status: "질문 성격 분석 완료 → 상권 운영 핵심 지표 정형 테이블 변환 가동 중",
                        tech: "비정형 텍스트 → 정형 스키마 추출기",
                        meta: "핵심 상권 벤치마크 수치화",
                        explanation: "흩어진 상권 리포트와 방문객 리뷰에서 운영 시간, 평균 체류 시간, 웨이팅 임계치, 객단가 등 의사결정에 필요한 핵심 수치를 정형 표로 정리했습니다."
                    },
                    categorized: {
                        status: "질문 성격 분석 완료 → 방문객 유형·소비 목적별 클러스터링 가동 중",
                        tech: "비지도 군집화(Clustering) 데이터마이닝",
                        meta: "4대 핵심 방문객·트렌드 그룹",
                        explanation: "방문객들의 리뷰 텍스트와 소비 동선을 분석해 유사한 행동 패턴을 보이는 4가지 핵심 트렌드 카테고리로 묶었습니다."
                    },
                    visual: {
                        status: "질문 성격 분석 완료 → 시간대별 매출 비중 BI 시각화 가동 중",
                        tech: "데이터마이닝 집계 + BI 시각화 엔진",
                        meta: "성수동 상권 시간대별 결제 집중도",
                        explanation: "카드 결제 데이터와 유동인구 데이터를 시간대별로 집계하여 어느 시간대에 소비가 집중되는지 BI 막대 차트로 시각화했습니다."
                    }
                },
                views: {
                    structured: {
                        headers: ["분석 지표", "관측 데이터 기준", "상권 운영 시사점"],
                        rows: [
                            ["핵심 타겟층", "2030 세대 비중 76% (20대 여성 48%)", "SNS 시각적 브랜딩 및 굿즈 희소성 필수"],
                            ["평균 체류 시간", "팝업 내 28분 + 인근 카페/식당 95분", "단독 매장보다 주변 F&B 상권과의 연계 효과 큼"],
                            ["웨이팅 허용 한계", "사전예약 62% / 현장 대기 평균 35분 초과 시 이탈 급증", "모바일 원격 웨이팅 시스템 도입 필수"],
                            ["피크 타임 집중도", "주말 14:00 ~ 17:00 매출 점유율 44%", "해당 시간대 현장 스태프 및 물량 2배 배치 권장"]
                        ]
                    },
                    unstructured: {
                        keywords: ["#사전예약_필수화", "#한정판_키링굿즈", "#팝업후_카페코스", "#대기줄_피로감"],
                        bullets: [
                            "<strong>'목적형 예약 방문'으로 전환:</strong> 무작정 걷다 들어가는 비율은 줄고, 오픈 전 사전 예약을 통해 특정 브랜드 팝업과 인근 맛집·카페 2~3곳을 코스로 묶어 방문하는 패턴이 뚜렷합니다.",
                            "<strong>초소형·실용 굿즈 선호:</strong> 고가의 본품보다 가방에 달 수 있는 키링, 스티커, 미니어처 샘플 등 '가볍게 소비하고 인증할 수 있는 굿즈'에 대한 만족도가 가장 높습니다.",
                            "<strong>부정 여론 핵심 키워드:</strong> '동선 혼잡', '예약 오픈 1분 컷', '재고 조기 품절'에 대한 불만이 전체 부정 리뷰의 71%를 차지합니다."
                        ]
                    },
                    categorized: [
                        { title: "① 체험·인증샷 중심형", badge: "전체 38%", items: ["포토존 및 인터랙티브 체험 부스 선호", "인스타그램·틱톡 실시간 업로드 활발", "공간 연출 완성도가 재방문 의사 결정"] },
                        { title: "② 한정판 굿즈 수집형", badge: "전체 29%", items: ["오픈런 및 사전예약 참여율 최고", "성수 한정 에디션·콜라보 제품 구매 집중", "객단가가 일반 방문객 대비 1.8배 높음"] },
                        { title: "③ F&B·카페 연계 나들이형", badge: "전체 21%", items: ["팝업 관람 후 인근 로스터리·디저트 카페 이동", "오후 2시~5시 시간대 상권 매출 견인", "2인 이상 동반 방문 비율 82%"] },
                        { title: "④ 브랜드 팬덤·VIP 초청형", badge: "전체 12%", items: ["기존 충성 고객 대상 프라이빗 세션", "신제품 사전 체험 및 심층 피드백 제공", "구매 전환율 65% 이상 기록"] }
                    ],
                    visual: {
                        title: "성수동 팝업 및 인근 카페 상권 시간대별 결제 매출 점유율 (%)",
                        unit: "%",
                        items: [
                            { label: "11:00 ~ 14:00 (점심 식사 및 오픈 초기 유입)", valueText: "24%", percent: 55 },
                            { label: "14:00 ~ 17:00 (팝업 관람 + 디저트·카페 피크)", valueText: "44%", percent: 100 },
                            { label: "17:00 ~ 20:00 (퇴근 후 방문 및 저녁 상권 이동)", valueText: "23%", percent: 52 },
                            { label: "20:00 이후 (야간 체류 및 마감 시간대)", valueText: "9%", percent: 20 }
                        ]
                    }
                },
                sources: ["서울시 우리마을가게 상권분석", "SNS 리뷰 9.4만 건 감성 분석", "리테일 트렌드 리포트"],
                webResults: [
                    { site: "서울시 상권분석서비스 (golmok.seoul.go.kr)", url: "https://golmok.seoul.go.kr › region › seongsu", title: "성수1가·2가동 유동인구 및 시간대별 매출 집중도 분석 통계", snippet: "성수동 상권은 주말 오후 시간대 2030 세대 유동인구가 집중되며, 체험형 공간과 F&B 업종 간 소비 연계성이 높게 나타난다..." },
                    { site: "리테일 인사이트 매거진", url: "https://retailinsight.example.com › pop-up-trend-2026", title: "2026 성수동 팝업스토어 성공 공식: '사전예약'과 '스몰 굿즈'", snippet: "단순 제품 진열형 팝업은 외면받고 있으며, 방문객이 직접 참여해 결과물을 얻어가는 체험형 콘텐츠가 높은 바이럴을..." },
                    { site: "블로그 · 주말 데이트 코스 추천", url: "https://blog.example.com › seongsu-weekend-hotplace", title: "[내돈내산] 이번 주말 성수동 팝업 4곳 다녀온 솔직 후기 모음", snippet: "토요일 오후 2시쯤 가니 예약 안 한 곳은 대기가 1시간 넘더라구요. 꼭 미리 예약하고 가세요..." }
                ]
            },

            "국내 주요 전기차 모델별 보조금 및 주행거리 비교": {
                defaultIntent: "categorized",
                stats: "환경부 무공해차 통합누리집 및 제원 데이터 통합 완료 (0.17초)",
                headline: "2026년 국내 주요 보급형·중형 전기차는 배터리 효율(전비)과 배터리 안전관리시스템(BMS) 탑재 여부에 따라 국고보조금이 차등 지급되며, 1회 충전 주행거리는 400km~533km 구간에 분포합니다.",
                engineMap: {
                    categorized: {
                        status: "질문 성격 분석 완료 → 스펙·용도별 카테고리 묶음 분류 가동 중",
                        tech: "온톨로지 속성 매핑 · 카테고리 클러스터링",
                        meta: "차급·용도별 4대 모델 그룹화 완료",
                        explanation: "제조사마다 제각각인 제원표와 보조금 공고문을 '차급(경형/준중형/중형 SUV/세단)'과 '핵심 강점(가성비/장거리/패밀리)' 기준으로 묶어 비교하기 쉽게 재구성했습니다."
                    },
                    structured: {
                        status: "질문 성격 분석 완료 → 제원·보조금 정형 비교 테이블 가동 중",
                        tech: "데이터 정제 · 정형 스키마 통합 엔진",
                        meta: "표준 공인 제원 100% 대조",
                        explanation: "환경부 인증 주행거리(상온 복합 기준)와 국고보조금 확정 금액을 모델별로 정확히 매칭하여 오차 없는 정형 비교표로 정리했습니다."
                    },
                    unstructured: {
                        status: "질문 성격 분석 완료 → 실제 오너 시승기 · 구매 패턴 요약 가동 중",
                        tech: "AI 오너 리뷰 마이닝 · 장단점 요약",
                        meta: "실차주 후기 28,500건 패턴 분석",
                        explanation: "제원표 숫자만으로는 알 수 없는 겨울철 전비 저하, 충전 속도, 승차감 등에 대한 실제 차주들의 비정형 리뷰 핵심 패턴을 요약했습니다."
                    },
                    visual: {
                        status: "질문 성격 분석 완료 → 모델별 1회 충전 주행거리 BI 시각화 가동 중",
                        tech: "제원 정규화 + BI 시각화 엔진",
                        meta: "상온 복합 1회 충전 주행거리(km) 비교",
                        explanation: "주요 모델들의 1회 충전 주행거리 차이를 한눈에 직관적으로 파악할 수 있도록 BI 수평 막대 차트로 시각화했습니다."
                    }
                },
                views: {
                    structured: {
                        headers: ["모델명 (트림 기준)", "1회 충전 주행거리", "국고보조금 (최대)", "핵심 특징"],
                        rows: [
                            ["아이오닉 6 롱레인지 (2WD)", "524 km", "580만 원", "동급 최고 공력성능 및 장거리 전비 우수"],
                            ["아이오닉 5 롱레인지 (2WD)", "485 km", "575만 원", "넓은 실내 공간 및 V2L 활용성 강점"],
                            ["EV3 롱레인지 (2WD)", "501 km", "565만 원", "합리적 가격대의 500km급 콤팩트 SUV"],
                            ["캐스퍼 일렉트릭 (항속형)", "315 km", "520만 원", "도심 출퇴근 최적화 가성비 경형 SUV"]
                        ]
                    },
                    unstructured: {
                        keywords: ["#겨울철_히트펌프_필수", "#800V_초급속충전_만족도1위", "#도심용_가성비_EV3", "#지자체_보조금_조기소진"],
                        bullets: [
                            "<strong>충전 스트레스 핵심 기준:</strong> 오너 만족도를 가르는 가장 큰 요소는 주행거리 숫자 자체보다 '10%→80% 18분 내외 초급속 충전 지원 여부'였습니다.",
                            "<strong>겨울철 주행거리 방어:</strong> 저온 주행거리 감소폭이 적은 히트펌프 및 배터리 컨디셔닝 기능이 기본 탑재된 모델에 대한 선호도가 압도적입니다.",
                            "<strong>실구매가 체감 포인트:</strong> 국고보조금 외에 지자체별 추가 보조금(서울 150만 원대 vs 지방 400만~600만 원대)에 따라 실구매가 차이가 크게 발생합니다."
                        ]
                    },
                    categorized: [
                        { title: "① 장거리 주행 최우선형", badge: "500km 이상", items: ["아이오닉 6 롱레인지 (524km)", "EV3 롱레인지 (501km)", "고속도로 출퇴근 및 장거리 이동에 최적"] },
                        { title: "② 패밀리·공간 활용형", badge: "중형 SUV", items: ["아이오닉 5 롱레인지 (485km)", "EV6 롱레인지 (494km)", "차박·캠핑 V2L 및 넓은 2열 레그룸 확보"] },
                        { title: "③ 도심 출퇴근·가성비형", badge: "실속형 모델", items: ["캐스퍼 일렉트릭 (315km)", "레이 EV (205km)", "보조금 적용 시 2천만 원대 실구매 가능"] },
                        { title: "④ 보조금 수령 핵심 체크", badge: "행정 기준", items: ["차량 기본가 5,300만 원 미만 시 100% 구간", "배터리 에너지밀도·재활용 가치 계수 반영", "거주지 지자체 잔여 물량 출고 전 확인 필수"] }
                    ],
                    visual: {
                        title: "국내 주요 전기차 모델별 1회 충전 주행거리 비교 (상온 복합 기준, km)",
                        unit: "km",
                        items: [
                            { label: "아이오닉 6 롱레인지 (2WD)", valueText: "524 km", percent: 100 },
                            { label: "기아 EV3 롱레인지 (2WD)", valueText: "501 km", percent: 95 },
                            { label: "아이오닉 5 롱레인지 (2WD)", valueText: "485 km", percent: 92 },
                            { label: "캐스퍼 일렉트릭 (항속형)", valueText: "315 km", percent: 60 }
                        ]
                    }
                },
                sources: ["환경부 무공해차 통합누리집", "한국에너지공단 자동차 연비표시", "제조사 공식 제원표"],
                webResults: [
                    { site: "무공해차 통합누리집 (ev.or.kr)", url: "https://www.ev.or.kr › nportal › buySupprt", title: "2026년 전기자동차 국고보조금 지원 금액 및 차종별 단가표", snippet: "배터리 효율계수, 배터리 환경성계수 및 사후관리계수를 반영하여 차종별 국고보조금을 차등 산정합니다..." },
                    { site: "자동차 전문 리뷰 매체", url: "https://autonews.example.com › ev-range-test-2026", title: "국산 주요 전기차 4종 실주행 전비 및 고속도로 항속거리 비교 시승기", snippet: "동일한 조건에서 서울-부산 구간을 주행한 결과, 공력 성능이 뛰어난 세단형 모델이 복합 공인 주행거리를 상회하는..." },
                    { site: "전기차 오너 동호회", url: "https://evclub.example.com › forum › 88312", title: "지자체 보조금 마감 임박 지역 정리 및 출고 대기기간 공유", snippet: "이번 달 말 기준으로 일부 광역시 보조금이 소진 예정이니 계약 전 딜러사 통해 잔여 물량 꼭 확인하세요." }
                ]
            }
        };

        // 입력창 X 버튼 토글
        ['homeSearchInput', 'serpSearchInput'].forEach(id => {
            const inputEl = document.getElementById(id);
            const clearId = id === 'homeSearchInput' ? 'homeClearBtn' : 'serpClearBtn';
            inputEl.addEventListener('input', () => {
                const btn = document.getElementById(clearId);
                if (inputEl.value.length > 0) btn.classList.remove('hidden');
                else btn.classList.add('hidden');
            });
        });

        function clearInput(inputId, btnId) {
            const el = document.getElementById(inputId);
            el.value = '';
            el.focus();
            document.getElementById(btnId).classList.add('hidden');
        }

        function goHome() {
            document.getElementById('serpView').classList.add('hidden');
            document.getElementById('serpView').classList.remove('flex');
            document.getElementById('homeView').classList.remove('hidden');
            document.getElementById('homeSearchInput').value = '';
            document.getElementById('homeClearBtn').classList.add('hidden');
        }

        // 홈 화면에서 의도 칩 선택
        function selectIntent(intent) {
            selectedIntent = intent;
            syncIntentChipsUI(intent);
        }

        // SERP 화면에서 실시간으로 의도 칩 전환 (즉시 레이아웃 재가공!)
        function switchSerpIntent(intent) {
            selectedIntent = intent;
            syncIntentChipsUI(intent);
            if (activeData) {
                renderGoldNuggetCard(activeData);
            }
        }

        // 홈 & SERP 양쪽 필터 칩 스타일 동기화
        function syncIntentChipsUI(activeIntent) {
            document.querySelectorAll('[data-intent]').forEach(btn => {
                const isMatch = btn.getAttribute('data-intent') === activeIntent;
                const isSerp = btn.closest('#serpIntentFilters') !== null;
                const basePad = isSerp ? 'px-2.5 py-1' : 'px-3 py-1.5';
                btn.className = isMatch
                    ? `intent-chip-active ${basePad} rounded-full text-xs border transition whitespace-nowrap flex items-center gap-1.5 cursor-pointer`
                    : `intent-chip-inactive ${basePad} rounded-full text-xs border transition whitespace-nowrap flex items-center gap-1.5 cursor-pointer`;
            });
        }

        // 지식의 금괴 vs 데이터 무덤 뷰 모드 전환
        function setViewMode(mode) {
            currentViewMode = mode;
            const goldBtn = document.getElementById('modeGoldBtn');
            const graveBtn = document.getElementById('modeGraveBtn');

            if (mode === 'gold') {
                goldBtn.className = 'px-2.5 py-1 rounded-md text-xs font-semibold bg-white text-zinc-900 shadow-xs transition flex items-center gap-1 cursor-pointer';
                graveBtn.className = 'px-2.5 py-1 rounded-md text-xs font-medium text-zinc-600 hover:text-zinc-900 transition flex items-center gap-1 cursor-pointer';
                document.getElementById('routingBarContainer').classList.remove('hidden');
                document.getElementById('featuredAnswerCard').classList.remove('hidden');
                document.getElementById('graveyardNotice').classList.add('hidden');
            } else {
                graveBtn.className = 'px-2.5 py-1 rounded-md text-xs font-semibold bg-white text-zinc-900 shadow-xs transition flex items-center gap-1 cursor-pointer';
                goldBtn.className = 'px-2.5 py-1 rounded-md text-xs font-medium text-zinc-600 hover:text-zinc-900 transition flex items-center gap-1 cursor-pointer';
                document.getElementById('routingBarContainer').classList.add('hidden');
                document.getElementById('featuredAnswerCard').classList.add('hidden');
                document.getElementById('graveyardNotice').classList.remove('hidden');
            }
        }

        // 엔진 작동 원리 펼치기/접기
        function toggleRoutingInspector() {
            const panel = document.getElementById('routingInspectorPanel');
            const label = document.getElementById('inspectorToggleLabel');
            const chevron = document.getElementById('inspectorChevron');
            const isHidden = panel.classList.contains('hidden');

            if (isHidden) {
                panel.classList.remove('hidden');
                label.textContent = '접기';
                chevron.style.transform = 'rotate(180deg)';
            } else {
                panel.classList.add('hidden');
                label.textContent = '엔진 작동 원리 보기';
                chevron.style.transform = 'rotate(0deg)';
            }
        }

        // 폼 제출 이벤트
        document.getElementById('homeSearchForm').addEventListener('submit', e => {
            e.preventDefault();
            const q = document.getElementById('homeSearchInput').value.trim();
            if (q) triggerSearch(q);
        });

        document.getElementById('serpSearchForm').addEventListener('submit', e => {
            e.preventDefault();
            const q = document.getElementById('serpSearchInput').value.trim();
            if (q) triggerSearch(q);
        });

        // 검색 실행 메인 함수
        async function triggerSearch(query) {
            document.getElementById('homeView').classList.add('hidden');
            const serpView = document.getElementById('serpView');
            serpView.classList.remove('hidden');
            serpView.classList.add('flex');

            document.getElementById('serpSearchInput').value = query;
            document.getElementById('serpClearBtn').classList.remove('hidden');

            // 인스펙터 접기 초기화
            document.getElementById('routingInspectorPanel').classList.add('hidden');
            document.getElementById('inspectorToggleLabel').textContent = '엔진 작동 원리 보기';
            document.getElementById('inspectorChevron').style.transform = 'rotate(0deg)';

            // 로딩 스켈레톤 표시
            document.getElementById('serpContent').classList.add('hidden');
            document.getElementById('serpLoading').classList.remove('hidden');

            if (PRESET_DATA[query]) {
                setTimeout(() => {
                    activeData = PRESET_DATA[query];
                    renderFullSerp(activeData);
                }, 300);
            } else {
                await fetchLiveHybridSearch(query);
            }
        }

        // SERP 전체 렌더링
        function renderFullSerp(data) {
            document.getElementById('serpLoading').classList.add('hidden');
            document.getElementById('serpContent').classList.remove('hidden');

            renderGoldNuggetCard(data);

            // 일반 웹 검색 결과 리스트 (오가닉 링크)
            document.getElementById('serpStatsText').textContent = data.stats;
            document.getElementById('webResultsList').innerHTML = data.webResults.map(item => `
                <article class="space-y-1">
                    <div class="flex items-center gap-2 text-xs">
                        <div class="w-6 h-6 rounded-full bg-zinc-100 border border-zinc-200 flex items-center justify-center text-[11px] font-bold text-zinc-600 shrink-0">
                            ${item.site.charAt(0)}
                        </div>
                        <div class="leading-tight min-w-0">
                            <div class="text-zinc-800 font-medium truncate">${item.site}</div>
                            <div class="text-[11px] text-zinc-500 truncate">${item.url}</div>
                        </div>
                    </div>
                    <h3 class="text-base sm:text-lg font-medium leading-snug pt-0.5">
                        <a href="javascript:void(0)" class="serp-title">${item.title}</a>
                    </h3>
                    <p class="text-[13px] sm:text-sm text-[#4d5156] leading-relaxed">
                        ${item.snippet}
                    </p>
                </article>
            `).join('');

            setViewMode(currentViewMode);
            lucide.createIcons();
        }

        // 선택된 의도('auto' | 'structured' | 'unstructured' | 'categorized' | 'visual')에 맞춰 지식의 금괴 카드 재가공
        function renderGoldNuggetCard(data) {
            const effectiveMode = selectedIntent === 'auto' ? data.defaultIntent : selectedIntent;
            const engineInfo = data.engineMap[effectiveMode];

            // 상단 엔진 상태 바 업데이트
            document.getElementById('routingPillText').textContent = engineInfo.status;
            const userChoiceText = selectedIntent === 'auto'
                ? `자동 판별 (${INTENT_LABELS[effectiveMode]}으로 분류됨)`
                : INTENT_LABELS[selectedIntent];
            document.getElementById('inspectorUserChoice').textContent = `사용자 선택: ${userChoiceText}`;
            document.getElementById('inspectorTechEngine').textContent = `내부 작동 엔진: ${engineInfo.tech}`;
            document.getElementById('inspectorExplanation').textContent = engineInfo.explanation;

            // 카드 헤더 & 헤드라인
            document.getElementById('featuredModeTitle').textContent = `지식의 금괴 · ${INTENT_LABELS[effectiveMode]}`;
            document.getElementById('featuredMetaTag').textContent = engineInfo.meta;
            document.getElementById('featuredHeadline').textContent = data.headline;

            const dynamicContainer = document.getElementById('featuredDynamicLayout');

            if (effectiveMode === 'structured') {
                // 1. 정형 · 정확한 기준 (검증 테이블)
                const st = data.views.structured;
                dynamicContainer.innerHTML = `
                    <div class="overflow-x-auto border border-zinc-200 rounded-xl">
                        <table class="w-full text-left border-collapse text-xs sm:text-[13px]">
                            <thead>
                                <tr class="bg-zinc-50 border-b border-zinc-200 text-zinc-700">
                                    ${st.headers.map(h => `<th class="py-2.5 px-3.5 font-semibold whitespace-nowrap">${h}</th>`).join('')}
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-zinc-100">
                                ${st.rows.map(row => `
                                    <tr class="hover:bg-zinc-50/60">
                                        <td class="py-2.5 px-3.5 font-semibold text-zinc-900 whitespace-nowrap">${row[0]}</td>
                                        <td class="py-2.5 px-3.5 text-zinc-700">${row[1]}</td>
                                        <td class="py-2.5 px-3.5 font-medium text-zinc-900">${row[2]}</td>
                                    </tr>
                                `).join('')}
                            </tbody>
                        </table>
                    </div>
                `;
            } else if (effectiveMode === 'unstructured') {
                // 2. 비정형 · 패턴 요약 (핵심 키워드 태그 + 요약 불릿)
                const un = data.views.unstructured;
                dynamicContainer.innerHTML = `
                    <div class="space-y-3">
                        <div class="flex flex-wrap gap-1.5">
                            ${un.keywords.map(kw => `<span class="px-2.5 py-1 rounded-full bg-zinc-100 text-zinc-800 text-xs font-medium">${kw}</span>`).join('')}
                        </div>
                        <ul class="space-y-2.5 bg-zinc-50 border border-zinc-200/80 rounded-xl p-4 text-xs sm:text-[13px] text-zinc-700 leading-relaxed">
                            ${un.bullets.map(b => `<li class="flex items-start gap-2"><span class="text-zinc-900 font-bold mt-0.5">•</span><span>${b}</span></li>`).join('')}
                        </ul>
                    </div>
                `;
            } else if (effectiveMode === 'categorized') {
                // 3. 카테고리별 묶음 (2x2 구조화 카드 그리드)
                const cats = data.views.categorized;
                dynamicContainer.innerHTML = `
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        ${cats.map(c => `
                            <div class="p-3.5 rounded-xl bg-zinc-50 border border-zinc-200/90 space-y-2">
                                <div class="flex items-center justify-between gap-2">
                                    <span class="font-bold text-xs sm:text-[13px] text-zinc-900">${c.title}</span>
                                    <span class="text-[10px] font-medium px-2 py-0.5 rounded bg-white border border-zinc-200 text-zinc-600">${c.badge}</span>
                                </div>
                                <ul class="space-y-1 text-xs text-zinc-700">
                                    ${c.items.map(it => `<li class="flex items-start gap-1.5"><span class="text-zinc-400">-</span><span>${it}</span></li>`).join('')}
                                </ul>
                            </div>
                        `).join('')}
                    </div>
                `;
            } else if (effectiveMode === 'visual') {
                // 4. 시각화 차트 (BI 막대 차트)
                const vis = data.views.visual;
                dynamicContainer.innerHTML = `
                    <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-200 space-y-3">
                        <div class="flex items-center justify-between gap-2 text-xs">
                            <span class="font-bold text-zinc-900">${vis.title}</span>
                            <span class="text-[11px] text-zinc-400 font-mono-code">단위: ${vis.unit}</span>
                        </div>
                        <div class="space-y-2.5 text-xs">
                            ${vis.items.map((bar, idx) => `
                                <div>
                                    <div class="flex justify-between mb-1">
                                        <span class="${idx === 0 ? 'font-semibold text-zinc-900' : 'text-zinc-700'}">${bar.label}</span>
                                        <span class="font-mono-code font-semibold text-zinc-900">${bar.valueText}</span>
                                    </div>
                                    <div class="w-full bg-zinc-200/80 h-2.5 rounded-full overflow-hidden">
                                        <div class="${idx === 0 ? 'bg-zinc-900' : 'bg-zinc-600'} h-2.5 rounded-full transition-all duration-500" style="width: ${Math.min(100, Math.max(6, bar.percent))}%"></div>
                                    </div>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                `;
            }

            // 검증 출처 태그
            document.getElementById('featuredSources').innerHTML =
                `<span class="font-medium text-zinc-600">검증 근거:</span>` +
                data.sources.map(s => `<span class="px-2 py-0.5 bg-zinc-100 rounded-md text-zinc-700">${s}</span>`).join('');
        }

        // 사용자 자유 입력 검색 시 Gemini API를 통해 4가지 포맷(정형/비정형/카테고리/시각화)을 한 번에 생성
        async function fetchLiveHybridSearch(userQuery) {
            const systemPrompt = `당신은 'HybridSearch' 검색엔진의 백엔드 엔진입니다.
사용자의 검색어에 대해 4가지 정보 형태(structured, unstructured, categorized, visual) 모두로 가공할 수 있도록 정확한 한국어 JSON 데이터를 생성하세요.
- defaultIntent: 질문의 성격상 가장 적합한 기본 형태 ('structured', 'unstructured', 'categorized', 'visual' 중 택1)
- structured: 3열 구조의 정확한 기준/규정/수치 비교 표 (headers 3개, rows 3~4행)
- unstructured: 비정형 리뷰/트렌드/여론 패턴 요약 (keywords 4개, bullets 3개)
- categorized: 4개의 핵심 카테고리로 묶은 카드 데이터 (4개 항목, 각 items 3개)
- visual: 수치 비교 막대 차트 데이터 (title, unit, items 4개 - percent는 0~100 숫자)`;

            const payload = {
                contents: [{ parts: [{ text: `검색어: "${userQuery}"` }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] },
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "OBJECT",
                        properties: {
                            defaultIntent: { type: "STRING", enum: ["structured", "unstructured", "categorized", "visual"] },
                            stats: { type: "STRING" },
                            headline: { type: "STRING" },
                            structuredExplanation: { type: "STRING" },
                            unstructuredExplanation: { type: "STRING" },
                            categorizedExplanation: { type: "STRING" },
                            visualExplanation: { type: "STRING" },
                            structuredHeaders: { type: "ARRAY", items: { type: "STRING" } },
                            structuredRows: { type: "ARRAY", items: { type: "ARRAY", items: { type: "STRING" } } },
                            unstructuredKeywords: { type: "ARRAY", items: { type: "STRING" } },
                            unstructuredBullets: { type: "ARRAY", items: { type: "STRING" } },
                            categorizedGroups: {
                                type: "ARRAY",
                                items: {
                                    type: "OBJECT",
                                    properties: {
                                        title: { type: "STRING" },
                                        badge: { type: "STRING" },
                                        items: { type: "ARRAY", items: { type: "STRING" } }
                                    }
                                }
                            },
                            visualTitle: { type: "STRING" },
                            visualUnit: { type: "STRING" },
                            visualItems: {
                                type: "ARRAY",
                                items: {
                                    type: "OBJECT",
                                    properties: {
                                        label: { type: "STRING" },
                                        valueText: { type: "STRING" },
                                        percent: { type: "NUMBER" }
                                    }
                                }
                            },
                            sources: { type: "ARRAY", items: { type: "STRING" } },
                            webResults: {
                                type: "ARRAY",
                                items: {
                                    type: "OBJECT",
                                    properties: {
                                        site: { type: "STRING" },
                                        url: { type: "STRING" },
                                        title: { type: "STRING" },
                                        snippet: { type: "STRING" }
                                    }
                                }
                            }
                        },
                        required: [
                            "defaultIntent", "stats", "headline",
                            "structuredExplanation", "unstructuredExplanation", "categorizedExplanation", "visualExplanation",
                            "structuredHeaders", "structuredRows",
                            "unstructuredKeywords", "unstructuredBullets",
                            "categorizedGroups", "visualTitle", "visualUnit", "visualItems",
                            "sources", "webResults"
                        ]
                    }
                }
            };

            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            try {
                const res = await fetchWithRetry(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                const json = await res.json();
                const text = json?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (!text) throw new Error("Empty response");

                const r = JSON.parse(text);
                activeData = {
                    defaultIntent: r.defaultIntent,
                    stats: r.stats,
                    headline: r.headline,
                    engineMap: {
                        structured: {
                            status: "질문 성격 분석 완료 → 정형 규칙(IF-THEN) · 온톨로지 엔진 가동 중",
                            tech: "온톨로지 · 지식그래프 · 룰 엔진",
                            meta: "오차 허용도 0% · 정형 기준 검증",
                            explanation: r.structuredExplanation
                        },
                        unstructured: {
                            status: "질문 성격 분석 완료 → AI 비정형 텍스트 정제 · 패턴 마이닝 가동 중",
                            tech: "AI 텍스트 정제 · 데이터마이닝",
                            meta: "비정형 패턴 및 여론 요약",
                            explanation: r.unstructuredExplanation
                        },
                        categorized: {
                            status: "질문 성격 분석 완료 → 다차원 기준 클러스터링 · 카테고리 분류 가동 중",
                            tech: "데이터마이닝 클러스터링 · 온톨로지 분류",
                            meta: "카테고리별 구조화 완료",
                            explanation: r.categorizedExplanation
                        },
                        visual: {
                            status: "질문 성격 분석 완료 → BI 수치 비교 · 시각화 엔진 가동 중",
                            tech: "데이터마이닝 집계 + BI 시각화 엔진",
                            meta: "핵심 지표 시각화 비교",
                            explanation: r.visualExplanation
                        }
                    },
                    views: {
                        structured: {
                            headers: r.structuredHeaders.slice(0, 3),
                            rows: r.structuredRows.map(row => row.slice(0, 3))
                        },
                        unstructured: {
                            keywords: r.unstructuredKeywords,
                            bullets: r.unstructuredBullets
                        },
                        categorized: r.categorizedGroups.slice(0, 4),
                        visual: {
                            title: r.visualTitle,
                            unit: r.visualUnit,
                            items: r.visualItems.slice(0, 4)
                        }
                    },
                    sources: r.sources,
                    webResults: r.webResults
                };

                renderFullSerp(activeData);
            } catch (e) {
                // 폴백 처리
                const isRule = /법|규정|세금|공제|안전|프로토콜|조건|기준|한도/.test(userQuery);
                activeData = isRule
                    ? PRESET_DATA["2026년 연말정산 월세 세액공제 조건 및 한도"]
                    : PRESET_DATA["최근 성수동 팝업스토어 방문객 리뷰 및 소비 트렌드"];
                renderFullSerp(activeData);
            }
        }

        async function fetchWithRetry(url, options, retries = 3, delay = 1000) {
            for (let i = 0; i < retries; i++) {
                try {
                    const res = await fetch(url, options);
                    if (res.ok) return res;
                } catch (err) {
                    if (i === retries - 1) throw err;
                }
                await new Promise(r => setTimeout(r, delay * Math.pow(2, i)));
            }
            throw new Error("Fetch failed");
        }
    </script>
</body>
</html>
