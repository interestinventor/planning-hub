# O&M 현황 대시보드
**Condition:** 관리자 권한으로 로그인 성공 시 | **Depth:** O&M 현황 > 대시보드 | **Role:** 통합 관리자 | **Action:** 조회, 보고서 생성

## UI Rendering

```html
<style>
    /* 
      독립적인 스타일링을 위해 모든 CSS 규칙은 #om-dashboard-container ID를 기준으로 적용됩니다.
      폰트는 Pretendard를 우선 사용하며, 없을 경우 시스템 기본 폰트를 사용합니다.
      이미지의 다크모드 색상 테마를 기반으로 스타일을 작성합니다.
    */
    #om-dashboard-container {
        display: flex;
        font-family: 'Pretendard', sans-serif;
        background-color: #0D1117;
        color: #c9d1d9;
        height: 100vh; /* Viewport height for full screen layout */
        overflow: hidden;
    }
    #om-dashboard-container a {
        color: inherit;
        text-decoration: none;
    }

    /* 5. Left IA Sidebar */
    #om-dashboard-container .sidebar {
        width: 240px;
        background-color: #161B22;
        padding: 20px;
        border-right: 1px solid #30363d;
        flex-shrink: 0;
    }
    #om-dashboard-container .sidebar h1 {
        font-size: 24px;
        font-weight: 600;
        margin-bottom: 30px;
    }
    #om-dashboard-container .sidebar .nav-group {
        margin-bottom: 20px;
    }
    #om-dashboard-container .sidebar .nav-group-title {
        font-size: 12px;
        font-weight: 500;
        color: #8b949e;
        text-transform: uppercase;
        margin-bottom: 10px;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }
    #om-dashboard-container .sidebar .nav-item {
        padding: 10px 15px;
        border-radius: 6px;
        font-size: 14px;
        margin-bottom: 5px;
        cursor: pointer;
        transition: background-color 0.2s;
    }
    #om-dashboard-container .sidebar .nav-item.active,
    #om-dashboard-container .sidebar .nav-item:hover {
        background-color: #0164F9;
        color: #ffffff;
    }
    #om-dashboard-container .sidebar .nav-item.sub-item {
        padding-left: 30px;
    }

    /* Main Content */
    #om-dashboard-container .main-content {
        flex-grow: 1;
        padding: 20px 30px;
        display: flex;
        flex-direction: column;
        overflow-y: auto;
    }

    /* Main Header */
    #om-dashboard-container .main-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 20px;
    }
    #om-dashboard-container .group-selector {
        background-color: #30363d;
        padding: 10px 20px;
        border-radius: 6px;
        font-size: 14px;
        cursor: pointer;
    }
    #om-dashboard-container .report-btn {
        background-color: #0164F9;
        color: #ffffff;
        padding: 10px 20px;
        border-radius: 6px;
        font-size: 14px;
        font-weight: 600;
        cursor: pointer;
    }

    /* Sub Header (Month Nav) */
    #om-dashboard-container .sub-header {
        display: flex;
        align-items: center;
        gap: 15px;
        margin-bottom: 20px;
    }
    #om-dashboard-container .month-nav {
        display: flex;
        align-items: center;
        gap: 10px;
        font-size: 20px;
        font-weight: 600;
    }
    #om-dashboard-container .month-nav button {
        background: none;
        border: none;
        color: #c9d1d9;
        font-size: 24px;
        cursor: pointer;
    }

    /* Status Cards */
    #om-dashboard-container .status-grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 20px;
        margin-bottom: 30px;
    }
    #om-dashboard-container .status-group {
        background-color: #161B22;
        padding: 20px;
        border-radius: 8px;
        border: 1px solid #30363d;
    }
    #om-dashboard-container .status-group h3 {
        font-size: 14px;
        color: #8b949e;
        margin-bottom: 15px;
    }
    #om-dashboard-container .card-row {
        display: flex;
        gap: 15px;
    }
    #om-dashboard-container .status-card {
        flex-grow: 1;
        background-color: #0D1117;
        padding: 15px;
        border-radius: 6px;
        text-align: center;
        cursor: pointer;
    }
    #om-dashboard-container .status-card .label {
        font-size: 14px;
        margin-bottom: 5px;
    }
    #om-dashboard-container .status-card .label.needed {
        color: #F85149;
    }
    #om-dashboard-container .status-card .count {
        font-size: 28px;
        font-weight: bold;
    }

    /* Power Plant List */
    #om-dashboard-container .list-header {
        font-size: 18px;
        font-weight: 600;
        margin-bottom: 15px;
    }
    #om-dashboard-container .plant-table {
        width: 100%;
        border-collapse: collapse;
        background-color: #161B22;
        border: 1px solid #30363d;
        border-radius: 8px;
        overflow: hidden;
    }
    #om-dashboard-container .plant-table th, 
    #om-dashboard-container .plant-table td {
        padding: 15px;
        text-align: left;
        border-bottom: 1px solid #30363d;
    }
    #om-dashboard-container .plant-table th {
        font-size: 12px;
        color: #8b949e;
        background-color: #21262d;
    }
    #om-dashboard-container .plant-table td {
        font-size: 14px;
    }
    #om-dashboard-container .plant-table tr:last-child td {
        border-bottom: none;
    }
    #om-dashboard-container .plant-table .plant-name span {
        display: block;
    }
    #om-dashboard-container .plant-table .plant-name .sub-text {
        font-size: 12px;
        color: #8b949e;
    }
    #om-dashboard-container .plant-table .status-needed {
        color: #F85149;
        font-weight: 600;
    }
</style>
<div id="om-dashboard-container">
    <nav class="sidebar" data-hotspot="5">
        <h1>O&M</h1>
        <div class="nav-group">
            <div class="nav-group-title">O&M 현황</div>
            <div class="nav-item active">대시보드</div>
            <div class="nav-item sub-item">전체 보고서</div>
            <div class="nav-item sub-item">발전소별 보고서</div>
        </div>
        <div class="nav-group">
            <div class="nav-group-title">비정기 요청</div>
        </div>
        <div class="nav-group">
            <div class="nav-group-title">설정</div>
        </div>
    </nav>
    <main class="main-content">
        <header class="main-header">
            <div class="group-selector" data-hotspot="6">엔비전 그룹기능</div>
            <button class="report-btn">보고서 작성</button>
        </header>
        <div class="sub-header">
            <div class="month-nav" data-hotspot="1">
                <button>&lt;</button>
                <span>2026년 5월</span>
                <button>&gt;</button>
            </div>
        </div>
        <div class="status-grid">
            <div class="status-group" data-hotspot="2">
                <h3>정기점검</h3>
                <div class="card-row">
                    <div class="status-card">
                        <div class="label needed">검사 필요</div>
                        <div class="count">0</div>
                    </div>
                </div>
            </div>
            <div class="status-group">
                <h3>직무고시(별지 #2 ~ #8)</h3>
                <div class="card-row">
                    <div class="status-card">
                        <div class="label needed">검사 필요</div>
                        <div class="count">0</div>
                    </div>
                </div>
            </div>
            <div class="status-group">
                <h3>O&M 정기점검</h3>
                <div class="card-row">
                    <div class="status-card">
                        <div class="label needed">검사 필요</div>
                        <div class="count">0</div>
                    </div>
                    <div class="status-card">
                        <div class="label">미계약</div>
                        <div class="count">0</div>
                    </div>
                </div>
            </div>
        </div>
        <div class="status-grid" data-hotspot="3">
            <div class="status-group">
                <h3>발전설비 정기검사</h3>
                <div class="card-row">
                    <div class="status-card">
                        <div class="label needed">검사 필요</div>
                        <div class="count">0</div>
                    </div>
                    <div class="status-card">
                        <div class="label">검사 지연</div>
                        <div class="count">0</div>
                    </div>
                </div>
            </div>
            <div class="status-group">
                <h3>부지·구조물 정기검사</h3>
                <div class="card-row">
                    <div class="status-card">
                        <div class="label needed">검사 필요</div>
                        <div class="count">0</div>
                    </div>
                    <div class="status-card">
                        <div class="label">검사 지연</div>
                        <div class="count">0</div>
                    </div>
                     <div class="status-card">
                        <div class="label">대상아님</div>
                        <div class="count">0</div>
                    </div>
                </div>
            </div>
        </div>
        <div class="list-section" data-hotspot="4">
            <h2 class="list-header">발전소 리스트</h2>
            <table class="plant-table">
                <thead>
                    <tr>
                        <th>발전소명</th>
                        <th>용량(kW)</th>
                        <th>정기점검</th>
                        <th>직무고시</th>
                        <th>정기 O&M</th>
                        <th>발전설비 정기검사</th>
                        <th>부지·구조물 정기검사</th>
                        <th>추가작업</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="plant-name">
                            <span>케이지스틸 인천공장 B</span>
                            <span class="sub-text">인천 서구 백범로 789</span>
                        </td>
                        <td>1,435.2</td>
                        <td>-</td>
                        <td>-</td>
                        <td>-</td>
                        <td>-</td>
                        <td>-</td>
                        <td>0회</td>
                    </tr>
                    <tr>
                        <td class="plant-name">
                            <span>비즌비츠로10</span>
                            <span class="sub-text">강원 철원군 갈말읍 문혜리 140-30번지</span>
                        </td>
                        <td>2,065.68</td>
                        <td class="status-needed">검사필요</td>
                        <td class="status-needed">검사필요</td>
                        <td class="status-needed">검사필요</td>
                        <td class="status-needed">검사필요</td>
                        <td class="status-needed">검사필요</td>
                        <td>0회</td>
                    </tr>
                    <tr>
                        <td class="plant-name">
                            <span>백현고흥호</span>
                            <span class="sub-text">전남 고흥군 도덕면 용동리</span>
                        </td>
                        <td>20,004</td>
                        <td class="status-needed">검사필요</td>
                        <td class="status-needed">검사필요</td>
                        <td class="status-needed">검사필요</td>
                        <td class="status-needed">검사지연</td>
                        <td class="status-needed">검사지연</td>
                        <td>0회</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </main>
</div>
```

## Detailed Policy

### [1] 월 단위 이동 기능
- **위치:** 메인 컨텐츠 상단 서브 헤더
- **기능:** 좌/우 화살표 버튼 클릭 시, 현재 표시되는 월을 기준으로 이전/다음 달의 O&M 현황 데이터를 다시 불러와 대시보드 전체를 리프레시한다.
- **초기 상태:** 페이지 진입 시 현재 날짜가 속한 월을 기본으로 표시한다.

### [2] 정기점검 갯수 카드
- **위치:** 상단 상태 카드 그리드
- **기능:** 현재 선택된 월 기준으로, O&M 정기점검 상태가 '검사 필요'인 발전소의 총 수를 집계하여 표시한다.
- **인터랙션:** 카드 클릭 시, 하단의 '발전소 리스트' 테이블의 데이터가 '정기점검' 상태가 "검사 필요"인 항목들로 필터링된다. 필터링 시 다른 카드들의 선택은 해제된다.

### [3] 검사 필요 상세 정책
- **정의:** '검사 필요'는 예정된 점검일이 도래했으나 아직 완료 보고서가 제출되지 않은 상태를 의미한다.
- **필터링:** '정기점검 갯수 카드' 외 다른 카드들(직무고시, 발전설비 정기검사 등)의 '검사 필요' 카드 또한 클릭 시 해당 항목 기준으로 하단 리스트를 필터링하는 동일한 인터랙션을 가진다.
- **상태 표시:** '발전소 리스트' 테이블 내에서 '검사 필요' 상태의 텍스트는 주의를 요하는 색상(e.g., Red)으로 표시된다. '검사 지연'은 더 높은 단계의 경고 색상으로 표시될 수 있다.

### [4] 발전소 리스트
- **위치:** 메인 컨텐츠 하단
- **기능:** 필터링된 조건에 맞는 발전소의 목록을 테이블 형태로 표시한다. 각 컬럼(용량, 정기점검 등)의 헤더를 클릭하여 오름차순/내림차순으로 정렬할 수 있다.
- **데이터:** 발전소명, 주소, 용량, 각 점검 항목별 현재 상태를 표시한다.

### [5] Left IA (GNB)
- **위치:** 화면 좌측 고정 사이드바
- **기능:** 서비스의 주요 메뉴(GNB)를 제공한다. 각 메뉴는 Depth 1, Depth 2의 계층 구조를 가질 수 있다.
- **인터랙션:** 현재 활성화된 메뉴는 하이라이트 처리된다(e.g., 배경색 변경). 다른 메뉴 클릭 시 해당 페이지로 이동하며, `data-link` 속성에 명시된 Page ID를 기준으로 라우팅된다.

### [6] 상단 그레이 박스 발전소 그룹핑 기능
- **위치:** 메인 헤더 좌측
- **기능:** 여러 발전소를 논리적인 그룹으로 묶어 관리하는 기능을 제공한다.
- **인터랙션:** 클릭 시 저장된 발전소 그룹 리스트가 드롭다운 형태로 노출된다. 특정 그룹을 선택하면, 대시보드에 표시되는 모든 데이터(상태 카드, 발전소 리스트 등)가 해당 그룹에 속한 발전소 기준으로 재조회 및 필터링된다. '전체' 그룹 선택 시 필터링이 해제된다.

# O&M 보고서 작성
**State:** Editing | **Depth:** O&M 현황 > 보고서 작성

## UI Rendering

```html
<style>
    #report-form-container {
        font-family: 'Pretendard', sans-serif;
        background-color: #0D1117;
        color: #c9d1d9;
        padding: 40px;
        height: 100%;
    }
    #report-form-container .form-group {
        margin-bottom: 25px;
    }
    #report-form-container .form-label {
        display: block;
        font-size: 14px;
        font-weight: 500;
        color: #8b949e;
        margin-bottom: 8px;
    }
    #report-form-container .form-input,
    #report-form-container .form-textarea,
    #report-form-container .form-select {
        width: 100%;
        background-color: #161B22;
        border: 1px solid #30363d;
        border-radius: 6px;
        padding: 12px;
        color: #c9d1d9;
        font-size: 14px;
    }
    #report-form-container .form-textarea {
        min-height: 150px;
        resize: vertical;
    }
    #report-form-container .form-actions {
        display: flex;
        gap: 15px;
        border-top: 1px solid #30363d;
        padding-top: 25px;
    }
    #report-form-container .btn {
        padding: 10px 20px;
        border-radius: 6px;
        font-size: 14px;
        font-weight: 600;
        cursor: pointer;
        border: none;
    }
    #report-form-container .btn-primary {
        background-color: #0164F9;
        color: #ffffff;
    }
    #report-form-container .btn-secondary {
        background-color: #30363d;
        color: #c9d1d9;
    }
</style>
<div id="report-form-container">
    <div class="form-group" data-hotspot="7">
        <label class="form-label" for="report-title">보고서 제목</label>
        <input type="text" id="report-title" class="form-input" placeholder="예: 5월 정기점검 보고서">
    </div>
    <div class="form-group" data-hotspot="8">
        <label class="form-label" for="report-plant">발전소 선택</label>
        <select id="report-plant" class="form-select">
            <option>케이지스틸 인천공장 B</option>
            <option>비즌비츠로10</option>
            <option>백현고흥호</option>
        </select>
    </div>
    <div class="form-group">
        <label class="form-label" for="report-content">상세 내용</label>
        <textarea id="report-content" class="form-textarea" placeholder="점검 내용, 특이사항 등을 입력하세요."></textarea>
    </div>
    <div class="form-actions" data-hotspot="9">
        <button class="btn btn-primary">제출</button>
        <button class="btn btn-secondary">임시 저장</button>
    </div>
</div>
```

## Detailed Policy

### [7] 보고서 제목
- **기능:** 보고서의 제목을 입력하는 텍스트 필드.
- **유효성 검사:** 최소 5자 이상 입력해야 '제출' 버튼이 활성화된다.

### [8] 발전소 선택
- **기능:** 보고서를 작성할 대상 발전소를 선택하는 드롭다운 메뉴.
- **데이터:** 현재 사용자가 접근 가능한 발전소 목록을 동적으로 불러와 옵션으로 제공한다.

### [9] 최종 액션 버튼
- **제출:** 클릭 시, 작성된 보고서 내용을 서버로 전송하고 '전체 보고서' 페이지로 이동한다.
- **임시 저장:** 현재까지 작성된 내용을 서버 또는 로컬 스토리지에 임시로 저장하고, 사용자는 페이지를 벗어나도 내용을 보존할 수 있다.
