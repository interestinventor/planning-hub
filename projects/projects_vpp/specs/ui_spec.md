# 집합자원 상세
**Condition:** VPP 플랫폼 로그인 후 집합자원 목록에서 특정 자원 선택 시 | **Depth:** VPP > 집합자원 > 상세 | **Role:** 운영자·관리자 | **Action:** 실시간 모니터링, 자동제어, 출동요청, 발전소 상세 이동

## UI Rendering

```html
<style>
    #vpp-detail-container {
        display: flex;
        font-family: 'Pretendard', sans-serif;
        background-color: #0b111d;
        color: rgba(199, 208, 222, 0.88);
        min-height: 100vh;
        overflow: hidden;
    }
    #vpp-detail-container * { box-sizing: border-box; }
    #vpp-detail-container .sidebar {
        width: 240px;
        background-color: #161b22;
        border-right: 1px solid rgba(79, 94, 114, 0.32);
        flex-shrink: 0;
        display: flex;
        flex-direction: column;
    }
    #vpp-detail-container .sidebar-footer {
        margin-top: auto;
        padding: 12px 20px;
        border-top: 1px solid rgba(79, 94, 114, 0.32);
        font-size: 12px;
        color: rgba(160, 176, 197, 0.7);
    }
    #vpp-detail-container .nav-item {
        padding: 10px 16px;
        font-size: 14px;
        border-radius: 6px;
        margin: 2px 12px;
        cursor: pointer;
    }
    #vpp-detail-container .nav-item.active { background-color: #1b8ce3; color: #fff; }
    #vpp-detail-container .nav-sub { padding-left: 28px; font-size: 13px; color: rgba(160, 176, 197, 0.7); }
    #vpp-detail-container .main { flex: 1; display: flex; flex-direction: column; overflow: hidden; }
    #vpp-detail-container .topbar {
        padding: 8px 32px;
        font-size: 16px;
        font-weight: 500;
        color: rgba(199, 208, 222, 0.88);
    }
    #vpp-detail-container .context-bar {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 4px 32px 12px;
        gap: 24px;
        flex-wrap: wrap;
    }
    #vpp-detail-container .resource-select {
        background: rgba(79, 94, 114, 0.28);
        border: 1px solid rgba(79, 94, 114, 0.32);
        border-radius: 100px;
        padding: 8px 16px;
        min-width: 200px;
        font-weight: 500;
        color: #f7f8fa;
    }
    #vpp-detail-container .meta-label { color: rgba(160, 176, 197, 0.7); font-size: 16px; margin-right: 8px; }
    #vpp-detail-container .meta-value { color: rgba(199, 208, 222, 0.88); }
    #vpp-detail-container .control-group {
        display: flex;
        align-items: center;
        gap: 12px;
        margin-left: auto;
    }
    #vpp-detail-container .error-rate .value { font-size: 20px; font-weight: 700; color: #f7f8fa; }
    #vpp-detail-container .btn-pill {
        background: rgba(79, 94, 114, 0.28);
        border: none;
        border-radius: 100px;
        padding: 6px 14px;
        color: rgba(199, 208, 222, 0.88);
        font-size: 14px;
        cursor: pointer;
    }
    #vpp-detail-container .toggle-auto {
        display: flex;
        align-items: center;
        gap: 8px;
        background: #1b8ce3;
        border: 1px solid #2daeff;
        border-radius: 100px;
        padding: 4px 4px 4px 12px;
        color: #fff;
        font-size: 14px;
    }
    #vpp-detail-container .toggle-knob {
        width: 28px; height: 28px;
        background: #c2e8ff;
        border-radius: 50%;
    }
    #vpp-detail-container .content-scroll {
        flex: 1;
        overflow-y: auto;
        padding: 16px 32px 32px;
    }
    #vpp-detail-container .comm-bar {
        display: flex;
        flex-wrap: wrap;
        gap: 8px;
        align-items: center;
        margin-bottom: 20px;
    }
    #vpp-detail-container .comm-pill {
        display: flex;
        align-items: center;
        gap: 8px;
        border: 1px solid rgba(79, 94, 114, 0.32);
        border-radius: 24px;
        padding: 4px 12px;
        font-size: 14px;
    }
    #vpp-detail-container .comm-pill .label { color: rgba(160, 176, 197, 0.7); }
    #vpp-detail-container .comm-pill .status { color: #8ae3a1; font-weight: 500; }
    #vpp-detail-container .comm-pill .dot {
        width: 8px; height: 8px;
        background: #65e679;
        border-radius: 50%;
        box-shadow: 0 0 4px rgba(101, 230, 121, 0.5);
    }
    #vpp-detail-container .dashboard-grid {
        display: grid;
        grid-template-columns: 1fr 340px;
        gap: 24px;
        margin-bottom: 24px;
    }
    #vpp-detail-container .card-section {
        background: #1c2736;
        border: 1px solid #4f5e72;
        border-radius: 12px;
        padding: 12px 20px;
    }
    #vpp-detail-container .realtime-card {
        display: flex;
        gap: 24px;
        align-items: flex-start;
        flex-wrap: wrap;
        margin-bottom: 16px;
    }
    #vpp-detail-container .chip { background: rgba(79,94,114,0.28); padding: 2px 8px; border-radius: 4px; font-size: 14px; }
    #vpp-detail-container .time-label { font-size: 18px; color: rgba(160,176,197,0.7); margin-top: 8px; }
    #vpp-detail-container .metric-label { font-size: 16px; color: rgba(199,208,222,0.88); }
    #vpp-detail-container .metric-value { font-size: 32px; font-weight: 700; color: #e4e8ef; line-height: 1.25; }
    #vpp-detail-container .metric-unit { font-size: 16px; vertical-align: super; }
    #vpp-detail-container .sub-metric { font-size: 14px; color: rgba(160,176,197,0.7); margin-top: 4px; }
    #vpp-detail-container .kpi-box {
        background: rgba(79,94,114,0.28);
        border-radius: 8px;
        padding: 12px;
        min-width: 160px;
    }
    #vpp-detail-container .kpi-row {
        display: flex;
        justify-content: space-between;
        font-size: 16px;
        margin-bottom: 4px;
    }
    #vpp-detail-container .period-cards {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 12px;
        margin-bottom: 16px;
    }
    #vpp-detail-container .period-card {
        background: rgba(79,94,114,0.15);
        border-radius: 8px;
        padding: 12px;
    }
    #vpp-detail-container .period-card .range { font-size: 14px; margin: 8px 0; }
    #vpp-detail-container .plant-status-row {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 16px;
    }
    #vpp-detail-container .plant-status-group h4 { font-size: 14px; margin: 0 0 8px; color: rgba(160,176,197,0.7); }
    #vpp-detail-container .status-btns { display: flex; gap: 8px; }
    #vpp-detail-container .status-btn {
        flex: 1;
        background: rgba(79,94,114,0.28);
        border: 1px solid rgba(79,94,114,0.32);
        border-radius: 8px;
        padding: 12px;
        text-align: center;
        font-size: 14px;
        cursor: pointer;
    }
    #vpp-detail-container .alarm-panel {
        background: #1c2736;
        border-radius: 12px;
        padding: 16px;
        height: 100%;
    }
    #vpp-detail-container .alarm-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 12px;
    }
    #vpp-detail-container .alarm-header h3 { margin: 0; font-size: 18px; }
    #vpp-detail-container .btn-primary {
        background: #1b8ce3;
        color: #fff;
        border: none;
        border-radius: 8px;
        padding: 8px 16px;
        font-weight: 500;
        cursor: pointer;
    }
    #vpp-detail-container .alarm-table { width: 100%; border-collapse: collapse; font-size: 14px; }
    #vpp-detail-container .alarm-table th {
        background: #2f3a4f;
        padding: 10px 8px;
        text-align: left;
        font-weight: 400;
    }
    #vpp-detail-container .alarm-table td { padding: 10px 8px; border-bottom: 1px solid rgba(79,94,114,0.2); }
    #vpp-detail-container .chart-section {
        background: #1c2736;
        border-radius: 20px;
        padding: 16px;
        margin-bottom: 24px;
    }
    #vpp-detail-container .chart-toolbar {
        display: flex;
        gap: 8px;
        align-items: center;
        margin-bottom: 12px;
    }
    #vpp-detail-container .sort-chip {
        background: rgba(79,94,114,0.28);
        border-radius: 100px;
        padding: 6px 12px;
        font-size: 14px;
        cursor: pointer;
    }
    #vpp-detail-container .chart-placeholder {
        height: 280px;
        background: linear-gradient(180deg, rgba(27,140,227,0.08) 0%, transparent 100%);
        border: 1px dashed rgba(79,94,114,0.4);
        border-radius: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        color: rgba(160,176,197,0.5);
        font-size: 14px;
        position: relative;
    }
    #vpp-detail-container .chart-legend {
        display: flex;
        flex-wrap: wrap;
        gap: 16px;
        margin-top: 12px;
        font-size: 13px;
    }
    #vpp-detail-container .legend-item { display: flex; align-items: center; gap: 6px; }
    #vpp-detail-container .legend-dot { width: 10px; height: 10px; border-radius: 2px; }
    #vpp-detail-container .plants-section {
        background: #1c2736;
        border-radius: 20px;
        padding: 32px;
    }
    #vpp-detail-container .plants-section h2 { margin: 0 0 20px; font-size: 24px; color: #c7d0de; }
    #vpp-detail-container .plants-table { width: 100%; border-collapse: collapse; }
    #vpp-detail-container .plants-table th {
        background: #2f3a4f;
        padding: 10px 16px;
        font-size: 16px;
        font-weight: 400;
        text-align: center;
    }
    #vpp-detail-container .plants-table th:first-child { text-align: left; }
    #vpp-detail-container .plants-table td {
        padding: 12px 16px;
        border-bottom: 1px solid rgba(79,94,114,0.2);
        text-align: center;
        font-size: 16px;
    }
    #vpp-detail-container .plants-table td:first-child { text-align: left; }
    #vpp-detail-container .plant-name { font-size: 18px; font-weight: 500; }
    #vpp-detail-container .plant-cap { font-size: 14px; color: rgba(160,176,197,0.7); }
    #vpp-detail-container .progress-wrap { display: flex; align-items: center; gap: 8px; }
    #vpp-detail-container .progress-bar {
        flex: 1;
        height: 8px;
        background: #374a61;
        border-radius: 100px;
        overflow: hidden;
    }
    #vpp-detail-container .progress-fill { height: 100%; background: #2daeff; border-radius: 100px; }
    #vpp-detail-container .rate-badge {
        background: #193c70;
        padding: 4px 10px;
        border-radius: 8px;
        font-size: 14px;
        min-width: 48px;
    }
    #vpp-detail-container .badge-ok {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        padding: 4px 12px;
        border-radius: 100px;
        background: rgba(101,230,121,0.16);
        color: #65e679;
        font-size: 14px;
    }
    #vpp-detail-container .badge-err {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        padding: 4px 12px;
        border-radius: 100px;
        background: rgba(255,69,119,0.16);
        color: #ff4577;
        font-size: 14px;
    }
    #vpp-detail-container .badge-ok .dot, #vpp-detail-container .badge-err .dot {
        width: 8px; height: 8px; border-radius: 50%;
    }
    #vpp-detail-container .badge-ok .dot { background: #65e679; }
    #vpp-detail-container .badge-err .dot { background: #ff4577; }
    #vpp-detail-container .comm-time { font-size: 14px; color: rgba(160,176,197,0.7); line-height: 1.4; }
    #vpp-detail-container .row-action {
        width: 40px; height: 40px;
        background: rgba(79,94,114,0.28);
        border: none;
        border-radius: 8px;
        color: rgba(199,208,222,0.88);
        cursor: pointer;
    }
</style>
<div id="vpp-detail-container">
    <aside class="sidebar" data-hotspot="1">
        <div style="padding:16px 12px">
            <div class="nav-item">대시보드</div>
            <div class="nav-item active">집합자원</div>
            <div class="nav-sub">집합자원 상세</div>
            <div class="nav-item">발전소</div>
            <div class="nav-item">알람</div>
            <div class="nav-item">설정</div>
        </div>
        <div class="sidebar-footer">ENERDOT</div>
    </aside>
    <main class="main">
        <header data-hotspot="2">
            <div class="topbar">집합자원 상세</div>
            <div class="context-bar">
                <div style="display:flex;align-items:center;gap:24px">
                    <select class="resource-select" data-hotspot="2">
                        <option>KT</option>
                    </select>
                    <span><span class="meta-label">집합자원 총 용량</span><span class="meta-value">5,354.8 kW</span></span>
                </div>
                <div class="control-group">
                    <span class="error-rate"><span class="meta-label">자동제어 오차율</span> <span class="value">8</span><span class="meta-label">%</span></span>
                    <button class="btn-pill">자동제어 설정</button>
                    <div class="toggle-auto"><span>자동제어</span><span class="toggle-knob"></span></div>
                </div>
            </div>
        </header>
        <div class="content-scroll">
            <div class="comm-bar" data-hotspot="3">
                <div class="comm-pill"><span class="label">신자취 데이터</span><span class="status">수신</span><span class="dot"></span></div>
                <div class="comm-pill"><span class="label">SET POINT</span><span class="status">제출</span><span class="dot"></span></div>
                <div class="comm-pill"><span class="label">ADMS 데이터</span><span class="status">정상</span><span class="dot"></span></div>
                <div class="comm-pill"><span class="label">ESS 통신</span><span class="status">정상</span><span class="dot"></span></div>
                <div class="comm-pill"><span class="label">화재방지설비 통신</span><span class="status">정상</span><span class="dot"></span></div>
                <button class="btn-pill">자세히보기</button>
            </div>

            <div class="dashboard-grid">
                <div>
                    <div class="card-section realtime-card" data-hotspot="4">
                        <div>
                            <span class="chip">1분</span>
                            <div class="time-label">11:16</div>
                        </div>
                        <div>
                            <div class="metric-label">SET_POINT</div>
                            <div><span class="metric-value">260</span><span class="metric-unit">kW</span></div>
                        </div>
                        <div>
                            <div class="metric-label">현재출력</div>
                            <div><span class="metric-value">205.23</span><span class="metric-unit">kW</span></div>
                            <div class="sub-metric">오차구간 8% : 143.3 ~ 376.7</div>
                        </div>
                        <div>
                            <div class="metric-label">ESS 충방전</div>
                            <div><span class="metric-value">200.23</span><span class="metric-unit">kW</span></div>
                            <button class="btn-pill" style="margin-top:8px">자세히보기</button>
                        </div>
                        <div class="kpi-box">
                            <div class="kpi-row"><span>이행률 ⓘ</span><span>- %</span></div>
                            <div class="kpi-row"><span>가동률</span><span>20 %</span></div>
                            <div class="kpi-row"><span>ESS SOC</span><span>40 %</span></div>
                        </div>
                    </div>

                    <div class="period-cards" data-hotspot="5">
                        <div class="period-card card-section">
                            <span class="chip">직전급전</span>
                            <div class="range">11:16 ~ 11:30</div>
                            <div><span class="metric-value" style="font-size:28px">26.24</span> kW</div>
                            <div class="kpi-row" style="margin-top:8px"><span>이행률</span><span>98%</span></div>
                            <div class="kpi-row"><span>가동률</span><span>20%</span></div>
                        </div>
                        <div class="period-card card-section">
                            <span class="chip">이번급전</span>
                            <div class="range">11:01 ~ 12:00</div>
                            <div><span class="metric-value" style="font-size:28px">24.51</span> kW</div>
                            <div class="kpi-row" style="margin-top:8px"><span>이행률</span><span>95%</span></div>
                            <div class="kpi-row"><span>가동률</span><span>20%</span></div>
                        </div>
                        <div class="period-card card-section">
                            <span class="chip">금일</span>
                            <div class="range">YYYY. MM. DD</div>
                            <div><span class="metric-value" style="font-size:28px">205.23</span> kW</div>
                            <div class="kpi-row" style="margin-top:8px"><span>이행률</span><span>95%</span></div>
                        </div>
                    </div>

                    <div class="plant-status-row" data-hotspot="6">
                        <div class="plant-status-group">
                            <h4>발전소 상태</h4>
                            <div class="status-btns">
                                <div class="status-btn">정상 12</div>
                                <div class="status-btn">이상 2</div>
                            </div>
                        </div>
                        <div class="plant-status-group">
                            <h4>통신 상태</h4>
                            <div class="status-btns">
                                <div class="status-btn">정상 13</div>
                                <div class="status-btn">이상 1</div>
                            </div>
                        </div>
                        <div class="plant-status-group">
                            <h4>RTU 전원</h4>
                            <div class="status-btns">
                                <div class="status-btn">정상 14</div>
                                <div class="status-btn">이상 0</div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="alarm-panel" data-hotspot="7">
                    <div class="alarm-header">
                        <h3>최근 알람</h3>
                        <button class="btn-primary">출동요청</button>
                    </div>
                    <table class="alarm-table">
                        <thead>
                            <tr>
                                <th>시간 ▼</th>
                                <th>자원명</th>
                                <th>항목</th>
                                <th>내용</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>YYYY.MM.DD<br>HH:MM:SS</td>
                                <td>가시태양광</td>
                                <td>인버터1</td>
                                <td>인버터 지락 검출</td>
                            </tr>
                            <tr>
                                <td>YYYY.MM.DD<br>HH:MM:SS</td>
                                <td>가시태양광</td>
                                <td>인버터 2</td>
                                <td>인버터 지락 검출</td>
                            </tr>
                        </tbody>
                    </table>
                    <button class="btn-pill" style="display:block;margin:12px auto 0">더보기 ›</button>
                </div>
            </div>

            <div class="chart-section" data-hotspot="8">
                <div class="chart-toolbar">
                    <span class="sort-chip">일</span>
                    <span class="sort-chip">15분</span>
                    <button class="btn-pill">새로고침</button>
                    <span style="margin-left:auto;font-size:14px">발전소</span>
                    <select class="resource-select" style="min-width:180px;padding:6px 12px"><option>전체</option></select>
                </div>
                <div class="chart-placeholder">시계열 차트 (막대: 출력 · 라인: 평균일사량·예측값 · 상단: 급전지시 구간)</div>
                <div class="chart-legend">
                    <span class="legend-item"><span class="legend-dot" style="background:#2daeff"></span>출력</span>
                    <span class="legend-item"><span class="legend-dot" style="background:#f5a623"></span>평균일사량</span>
                    <span class="legend-item"><span class="legend-dot" style="background:#8ae3a1"></span>예측값</span>
                    <span class="legend-item"><span class="legend-dot" style="background:#ff4577"></span>급전지시</span>
                </div>
            </div>

            <section class="plants-section" data-hotspot="9">
                <h2>개별 발전소</h2>
                <table class="plants-table">
                    <thead>
                        <tr>
                            <th>발전소명(용량)</th>
                            <th>현재출력</th>
                            <th>가동률 ▼</th>
                            <th>최대출력</th>
                            <th>가동</th>
                            <th>LTE통신</th>
                            <th>RTU 전원</th>
                            <th>최근 통신</th>
                            <th></th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><div class="plant-name">진주에너닷</div><div class="plant-cap">(1250kW)</div></td>
                            <td>353kW</td>
                            <td>
                                <div class="progress-wrap">
                                    <div class="progress-bar"><div class="progress-fill" style="width:0%"></div></div>
                                    <span class="rate-badge">0 %</span>
                                </div>
                            </td>
                            <td>50%</td>
                            <td><span class="badge-err"><span class="dot"></span>이상</span></td>
                            <td><span class="badge-err"><span class="dot"></span>이상</span></td>
                            <td><span class="badge-ok"><span class="dot"></span>정상</span></td>
                            <td class="comm-time">YYYY.MM.DD<br>HH:MM:SS</td>
                            <td><button class="row-action" data-link="발전소상세">›</button></td>
                        </tr>
                        <tr>
                            <td><div class="plant-name">가시태양광</div><div class="plant-cap">(980kW)</div></td>
                            <td>412kW</td>
                            <td>
                                <div class="progress-wrap">
                                    <div class="progress-bar"><div class="progress-fill" style="width:100%"></div></div>
                                    <span class="rate-badge">100 %</span>
                                </div>
                            </td>
                            <td>80%</td>
                            <td><span class="badge-ok"><span class="dot"></span>정상</span></td>
                            <td><span class="badge-ok"><span class="dot"></span>정상</span></td>
                            <td><span class="badge-ok"><span class="dot"></span>정상</span></td>
                            <td class="comm-time">YYYY.MM.DD<br>HH:MM:SS</td>
                            <td><button class="row-action" data-link="발전소상세">›</button></td>
                        </tr>
                    </tbody>
                </table>
            </section>
        </div>
    </main>
</div>
```

## Detailed Policy

### [1] 좌측 GNB(LNB)
- **위치:** 화면 좌측 고정 네비게이션(240px)
- **기능:** VPP 플랫폼 전역 메뉴를 제공한다. DomainSwitcher, 1·2 depth 메뉴, 하단 계정/로고 영역으로 구성된다.
- **인터랙션:** 현재 화면(집합자원 상세)에 해당하는 메뉴는 활성 스타일로 표시한다. 다른 메뉴 선택 시 `data-link`에 정의된 Page ID로 라우팅한다.

### [2] 페이지 헤더(Context Bar)
- **위치:** 메인 영역 상단(TopBar + ContextBar, 총 96px)
- **구성:**
  - **Breadcrumb:** `집합자원 상세` 고정 표시
  - **집합자원 선택:** 드롭다운(예: KT). 사용자가 접근 가능한 집합자원 목록을 노출하고, 선택 시 본 화면 전체 데이터를 해당 자원 기준으로 재조회한다.
  - **집합자원 총 용량:** 선택된 집합자원에 속한 발전소 설비용량 합계(kW)를 표시한다.
  - **자동제어 오차율:** 현재 자동제어 허용 오차율(%)을 강조 숫자로 표시한다.
  - **자동제어 설정:** 클릭 시 자동제어 파라미터 설정 모달/페이지로 이동한다.
  - **자동제어 토글:** ON(파란 pill + 우측 knob) / OFF 상태 전환. OFF 시 수동 제어 모드로 전환되며 SET_POINT 제어 권한 정책이 변경된다.

### [3] 통신 기록 상태 바
- **위치:** 콘텐츠 영역 최상단 가로 pill 목록
- **항목:** 신자취 데이터, SET POINT, ADMS 데이터, ESS 통신, 화재방지설비 통신 — 각각 라벨 + 상태 텍스트 + 상태 dot(정상: 녹색 `#65e679`)
- **상태값 예시:** 수신, 제출, 정상 등. 비정상 시 dot·텍스트 색상을 경고색으로 변경한다.
- **자세히보기:** 클릭 시 통신 이력 상세 화면(또는 드로어)으로 이동한다.

### [4] 실시간 운영 요약 카드
- **위치:** 대시보드 좌측 상단 카드
- **갱신 주기:** Chip `1분` — 1분 단위 폴링 또는 WebSocket으로 갱신
- **필드:**
  - **기준 시각(HH:MM):** 데이터 수집 기준 시각
  - **SET_POINT(kW):** 현재 급전 지시 목표값
  - **현재출력(kW):** 집합자원 합산 실측 출력. 하단 **오차구간 N% : min ~ max** 는 SET_POINT ± 오차율로 계산된 허용 구간
  - **ESS 충방전(kW):** 양수=충전, 음수=방전. **자세히보기** → ESS 상세 패널
  - **이행률:** SET_POINT 대비 이행 비율(%). tooltip(ⓘ)으로 산식 안내. 데이터 없을 때 `-` 표시
  - **가동률 / ESS SOC:** 집합 단위 집계 %

### [5] 구간별 요약 카드(직전급전·이번급전·금일)
- **위치:** 실시간 카드 하단 3열 그리드
- **직전급전:** 직전 급전 구간 시간대(예: 11:16~11:30), 구간 평균/대표 출력(kW), 이행률·가동률
- **이번급전:** 현재 진행 중 급전 구간(예: 11:01~12:00) 동일 지표
- **금일:** 당일 누적(날짜 표시), 출력·이행률(가동률은 디자인상 숨김 가능)
- **데이터:** 급전 스케줄 API와 실측·집계 API를 조합해 산출한다.

### [6] 발전소 상태 요약 버튼
- **위치:** 구간 카드 하단 3그룹(발전소 상태 / 통신 상태 / RTU 전원)
- **기능:** 각 그룹별 정상·이상 건수를 카운트하여 버튼에 표시한다.
- **인터랙션:** 버튼 클릭 시 하단 **개별 발전소** 테이블을 해당 상태 조건으로 필터링한다. 복수 그룹 선택 시 AND 또는 마지막 선택 기준은 제품 정책에 따른다(기본: 마지막 클릭 필터 적용).

### [7] 최근 알람 패널
- **위치:** 대시보드 우측 열(약 552px)
- **헤더:** 제목 `최근 알람`, **출동요청** primary 버튼(선택 알람 또는 최상위 미처리 알람 기준 출동 워크플로우 시작)
- **테이블 컬럼:** 시간(내림차순 정렬), 자원명(필터), 항목, 내용(필터)
- **행:** 미처리·최근 알람 최대 N건(디자인 6~7행) 표시
- **더보기:** 알람 목록 전체 화면으로 이동

### [8] 시계열 차트 영역
- **위치:** 중단 전체 너비 카드
- **툴바:** 기간 단위 SortControl(일/15분 등), 새로고침, 발전소 멀티 선택 드롭다운
- **차트 레이어:**
  - **Y축 좌:** 출력(kW) — 막대 그래프
  - **Y축 우:** 일사량 등 보조 지표
  - **라인:** 평균일사량, 예측값
  - **급전지시:** 시간축 상단 dot/markers로 구간 표시(최대 4구간)
  - **X축:** 시간(15분 또는 1분 슬롯)
- **인터랙션:** 호버 시 ChartTooltip(출력, 일사량, 급전지시, 오차범위 등). 범례(Legend)로 시리즈 on/off
- **갱신:** 툴바 새로고침 또는 선택 발전소·기간 변경 시 API 재호출

### [9] 개별 발전소 테이블
- **위치:** 화면 하단 섹션
- **컬럼:** 발전소명(용량), 현재출력, 가동률(정렬 가능), 최대출력, 가동, LTE통신, RTU 전원, 최근 통신, 상세 이동
- **가동률:** progress bar + % badge. 0%는 비활성 색, 고가동 시 accent blue fill
- **상태 badge:** 정상(녹색), 이상(적색) pill + dot
- **최근 통신:** `YYYY.MM.DD` / `HH:MM:SS` 2줄
- **행 액션(›):** `data-link="발전소상세"` — 해당 발전소 상세 화면으로 이동
- **정렬:** 가동률 컬럼 헤더 클릭 시 오름·내림차순 토글
