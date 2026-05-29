# 전력 매출 및 비용 집계 관리
**Condition:** 사무수탁 팀·고객사 로그인 후 정산 메뉴 진입 | **Depth:** 정산 관리 > 4-2. 전력 매출 및 비용 집계 | **Role:** 사무수탁 팀(Write) · 고객사(Read-only) | **Action:** 조회, 수기 등록, 엑셀 업로드, 증빙 매칭·열람

## UI Rendering

```html
<div class="min-h-screen bg-[#0b111d] font-['Pretendard',sans-serif] text-[rgba(199,208,222,0.88)]" id="fundadmin-settlement-page">
  <header class="px-8 py-2 text-base font-medium text-[rgba(199,208,222,0.88)] border-b border-[rgba(79,94,114,0.32)]" data-hotspot="1">
  정산 관리 &gt; 전력 매출 및 비용 집계
  </header>

  <div class="flex flex-wrap items-center justify-between gap-6 px-8 py-4 border-b border-[rgba(79,94,114,0.32)]" data-hotspot="2">
    <div class="flex flex-wrap items-center gap-4">
      
      <details class="relative group" data-hotspot="2">
        <summary class="inline-flex items-center gap-2 h-9 min-w-[220px] px-4 rounded-full bg-[rgba(79,94,114,0.28)] border border-[rgba(79,94,114,0.32)] text-[#f7f8fa] text-sm font-medium hover:bg-[rgba(79,94,114,0.4)] transition-colors cursor-pointer list-none [&::-webkit-details-marker]:hidden focus:outline-none focus:ring-1 focus:ring-[#2daeff]">
          <span>㈜그린에너지파트너스</span>
          <svg class="w-4 h-4 text-[rgba(160,176,197,0.7)] transition-transform group-open:rotate-180" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M4 6l4 4 4-4"/></svg>
        </summary>
        <div class="absolute top-full left-0 mt-2 w-72 rounded-xl bg-[#1c2736] border border-[#4f5e72] shadow-2xl overflow-hidden z-50">
          <div class="p-2 space-y-1">
            <label class="flex flex-col px-3 py-2 rounded-lg bg-[rgba(27,140,227,0.16)] cursor-pointer">
              <span class="text-sm font-medium text-[#2daeff]">㈜그린에너지파트너스</span>
              <span class="text-xs text-[rgba(160,176,197,0.7)] mt-0.5">123-45-67890 (발전소 3개소)</span>
            </label>
            <label class="flex flex-col px-3 py-2 rounded-lg hover:bg-[rgba(79,94,114,0.28)] transition-colors cursor-pointer">
              <span class="text-sm font-medium text-[rgba(199,208,222,0.88)]">㈜한국태양광솔루션</span>
              <span class="text-xs text-[rgba(160,176,197,0.7)] mt-0.5">234-56-78901 (발전소 5개소)</span>
            </label>
            <label class="flex flex-col px-3 py-2 rounded-lg hover:bg-[rgba(79,94,114,0.28)] transition-colors cursor-pointer">
              <span class="text-sm font-medium text-[rgba(199,208,222,0.88)]">㈜에너닷테크</span>
              <span class="text-xs text-[rgba(160,176,197,0.7)] mt-0.5">345-67-89012 (발전소 1개소)</span>
            </label>
          </div>
        </div>
      </details>

      <span class="text-base" data-hotspot="2">
        <span class="text-[rgba(160,176,197,0.7)] mr-2">사업자등록번호</span>
        <span class="text-[rgba(199,208,222,0.88)]">123-45-67890</span>
      </span>
      <span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm" data-hotspot="2">발전소 3개소</span>
    </div>
    
    <div class="flex items-center gap-1 rounded-lg bg-[rgba(79,94,114,0.15)] p-1" data-hotspot="3">
      <label class="cursor-pointer">
        <input type="radio" name="viewMode" class="peer sr-only" checked>
        <div class="h-8 px-4 flex items-center justify-center rounded-md text-[rgba(160,176,197,0.7)] text-sm font-medium peer-checked:bg-[#1b8ce3] peer-checked:text-white hover:text-[rgba(199,208,222,0.88)] peer-checked:hover:text-white transition-colors">발전소 단위</div>
      </label>
      <label class="cursor-pointer">
        <input type="radio" name="viewMode" class="peer sr-only">
        <div class="h-8 px-4 flex items-center justify-center rounded-md text-[rgba(160,176,197,0.7)] text-sm font-medium peer-checked:bg-[#1b8ce3] peer-checked:text-white hover:text-[rgba(199,208,222,0.88)] peer-checked:hover:text-white transition-colors">법인 합산</div>
      </label>
    </div>
  </div>

  <nav class="flex items-center px-8 border-b border-[rgba(79,94,114,0.32)] overflow-x-auto gap-2" data-hotspot="4">
    <label class="cursor-pointer relative">
      <input type="radio" name="plantTab" class="peer sr-only" checked>
      <div class="px-4 py-3 text-sm font-medium text-[rgba(160,176,197,0.7)] peer-checked:text-[#2daeff] hover:text-[rgba(199,208,222,0.88)] transition-colors whitespace-nowrap">태양광 A (500kW)</div>
      <div class="absolute bottom-0 left-0 w-full h-[2px] bg-[#2daeff] scale-x-0 peer-checked:scale-x-100 transition-transform origin-left"></div>
    </label>
    <label class="cursor-pointer relative">
      <input type="radio" name="plantTab" class="peer sr-only">
      <div class="px-4 py-3 text-sm font-medium text-[rgba(160,176,197,0.7)] peer-checked:text-[#2daeff] hover:text-[rgba(199,208,222,0.88)] transition-colors whitespace-nowrap">태양광 B (300kW)</div>
      <div class="absolute bottom-0 left-0 w-full h-[2px] bg-[#2daeff] scale-x-0 peer-checked:scale-x-100 transition-transform origin-left"></div>
    </label>
    <label class="cursor-pointer relative">
      <input type="radio" name="plantTab" class="peer sr-only">
      <div class="px-4 py-3 text-sm font-medium text-[rgba(160,176,197,0.7)] peer-checked:text-[#2daeff] hover:text-[rgba(199,208,222,0.88)] transition-colors whitespace-nowrap">풍력 C (1.2MW)</div>
      <div class="absolute bottom-0 left-0 w-full h-[2px] bg-[#2daeff] scale-x-0 peer-checked:scale-x-100 transition-transform origin-left"></div>
    </label>
    <label class="cursor-pointer relative">
      <input type="radio" name="plantTab" class="peer sr-only">
      <div class="px-4 py-3 text-sm font-medium text-[rgba(160,176,197,0.7)] peer-checked:text-[#2daeff] hover:text-[rgba(199,208,222,0.88)] transition-colors whitespace-nowrap">전체 발전소</div>
      <div class="absolute bottom-0 left-0 w-full h-[2px] bg-[#2daeff] scale-x-0 peer-checked:scale-x-100 transition-transform origin-left"></div>
    </label>
  </nav>

  <main class="px-8 py-6 space-y-6">
    <section class="rounded-xl border border-[#4f5e72] bg-[#1c2736] px-5 py-4" data-hotspot="5">
      <div class="flex flex-wrap items-center justify-between gap-4">
        
        <div class="flex flex-wrap items-center gap-2" data-hotspot="5">
          <label class="cursor-pointer">
            <input type="radio" name="periodFilter" class="peer sr-only" checked>
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors">월</div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="periodFilter" class="peer sr-only">
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors">분기</div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="periodFilter" class="peer sr-only">
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors">반기</div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="periodFilter" class="peer sr-only">
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors">연간</div>
          </label>
        </div>

        <div class="flex items-center gap-3" data-hotspot="6">
          <button type="button" class="inline-flex items-center justify-center w-8 h-8 rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" aria-label="이전 기간" data-hotspot="6">‹</button>
          
          <div class="relative w-[160px] h-10" data-hotspot="6">
            <input type="month" id="filter-date" name="filterDate" value="2026-05" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer z-10" />
            <div class="absolute inset-0 flex items-center justify-center rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm pointer-events-none group-focus-within:border-[#2daeff]">
              <span class="mr-6">2026년 5월</span>
              <svg class="absolute right-3 w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><rect x="2" y="3" width="12" height="11" rx="1"/><path d="M2 6h12M5 1v3M11 1v3"/></svg>
            </div>
          </div>

          <button type="button" class="inline-flex items-center justify-center w-8 h-8 rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" aria-label="다음 기간" data-hotspot="6">›</button>
          <span class="text-sm text-[rgba(160,176,197,0.7)]" data-hotspot="6">2026-05-01 – 2026-05-31</span>
        </div>
      </div>
    </section>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4" data-hotspot="7">
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="7">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1">매출 합계</p>
        <p class="text-[32px] font-bold leading-tight text-[#65e679]">48,250,000<span class="text-base align-super ml-0.5">원</span></p>
        <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1">SMP·REC·예측정산금</p>
      </div>
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="7">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1">비용 합계</p>
        <p class="text-[32px] font-bold leading-tight text-[#ff4577]">12,840,000<span class="text-base align-super ml-0.5">원</span></p>
        <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1">수수료·공과금·안전관리비 등</p>
      </div>
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="7">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1">순 정산액</p>
        <p class="text-[32px] font-bold leading-tight text-[#e4e8ef]">35,410,000<span class="text-base align-super ml-0.5">원</span></p>
        <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1">매출 − 비용</p>
      </div>
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="7">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1">증빙 미매칭</p>
        <p class="text-[32px] font-bold leading-tight text-[#ffc107]">2<span class="text-base align-super ml-0.5">건</span></p>
        <p class="text-sm text-[#ffc107] mt-1">검토 필요</p>
      </div>
    </div>

    <section class="rounded-xl border border-[#4f5e72] bg-[#1c2736] px-5 py-4" data-hotspot="11">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-4" data-hotspot="10">
        <h3 class="text-lg font-medium text-[#c7d0de]">매출·비용 내역</h3>
        <div class="flex flex-wrap items-center gap-2">
          <div class="relative w-[220px]" data-hotspot="10">
            <svg class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><circle cx="7" cy="7" r="4.5"/><path d="M10.5 10.5L14 14"/></svg>
            <input type="search" id="search-keyword" name="searchKeyword" placeholder="항목·메모 검색" class="h-10 w-full pl-9 pr-3 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] focus:outline-none focus:border-[#2daeff] focus:ring-1 focus:ring-[#2daeff]" data-hotspot="10" />
          </div>
          
          <div class="flex flex-wrap items-center gap-2" data-hotspot="10">
            <label class="cursor-pointer">
              <input type="radio" name="tableFilter" class="peer sr-only" checked>
              <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors">전체</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="tableFilter" class="peer sr-only">
              <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors">매출</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="tableFilter" class="peer sr-only">
              <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors">비용</div>
            </label>
          </div>

          <button type="button" class="inline-flex items-center justify-center h-9 px-3.5 rounded-lg border border-[rgba(79,94,114,0.48)] bg-transparent text-[rgba(199,208,222,0.88)] text-sm font-medium hover:bg-[rgba(79,94,114,0.16)] transition-colors" data-hotspot="9">
            + 수기 등록
          </button>
          <button type="button" class="inline-flex items-center justify-center h-9 px-3.5 rounded-lg bg-[#1b8ce3] text-white text-sm font-medium hover:bg-[#2daeff] transition-colors" data-hotspot="8">
            <svg class="w-4 h-4 mr-1.5" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M8 2v8M4 6h8M2 12h12"/></svg>
            엑셀 일괄 업로드
          </button>
        </div>
      </div>

      <div class="overflow-x-auto rounded-xl bg-[#1c2736]" data-hotspot="11">
        <table class="w-full border-collapse text-sm min-w-[960px]" data-hotspot="11">
          <thead>
            <tr class="bg-[#2f3a4f] text-[rgba(199,208,222,0.88)]">
              <th class="px-4 py-2.5 text-left font-normal w-10"><label class="group inline-flex items-center gap-2 cursor-pointer" for="checkbox-all"><input type="checkbox" id="checkbox-all" name="selectAll" class="sr-only peer" /><span class="w-4 h-4 rounded border border-[rgba(79,94,114,0.48)] bg-[#1c2736] peer-checked:bg-[#2daeff] peer-checked:border-[#2daeff] flex items-center justify-center"><svg class="w-3 h-3 text-white hidden peer-checked:block" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 8l3 3 7-7"/></svg></span></label></th>
              <th class="px-4 py-2.5 text-left font-normal">구분</th>
              <th class="px-4 py-2.5 text-left font-normal">세부 항목</th>
              <th class="px-4 py-2.5 text-left font-normal">발전소</th>
              <th class="px-4 py-2.5 text-right font-normal">금액(원)</th>
              <th class="px-4 py-2.5 text-center font-normal">거래일</th>
              <th class="px-4 py-2.5 text-center font-normal" data-hotspot="12">증빙 상태</th>
              <th class="px-4 py-2.5 text-center font-normal" data-hotspot="13">증빙</th>
              <th class="px-4 py-2.5 text-center font-normal">액션</th>
            </tr>
          </thead>
          <tbody>
            <tr class="border-b border-[rgba(79,94,114,0.2)] hover:bg-[rgba(79,94,114,0.08)]" data-hotspot="11">
              <td class="px-4 py-3"><label class="group inline-flex items-center cursor-pointer" for="checkbox-row-1"><input type="checkbox" id="checkbox-row-1" name="selectRow1" class="sr-only peer" /><span class="w-4 h-4 rounded border border-[rgba(79,94,114,0.48)] bg-[#1c2736] peer-checked:bg-[#2daeff] peer-checked:border-[#2daeff] flex items-center justify-center"><svg class="w-3 h-3 text-white opacity-0 peer-checked:opacity-100" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 8l3 3 7-7"/></svg></span></label></td>
              <td class="px-4 py-3"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm">매출</span></td>
              <td class="px-4 py-3 text-left">SMP</td>
              <td class="px-4 py-3 text-left text-[rgba(160,176,197,0.7)]">태양광 A</td>
              <td class="px-4 py-3 text-right font-medium">18,420,000</td>
              <td class="px-4 py-3 text-center text-[rgba(160,176,197,0.7)]">2026-05-15</td>
              <td class="px-4 py-3 text-center" data-hotspot="12">
                <span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm font-medium">
                  <span class="w-2 h-2 rounded-full bg-[#65e679] shadow-[0_0_4px_rgba(101,230,121,0.5)]"></span>
                  매칭 완료
                </span>
              </td>
              <td class="px-4 py-3 text-center" data-hotspot="13">
                <button type="button" class="inline-flex items-center justify-center h-9 px-3 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="13">세금계산서 보기</button>
              </td>
              <td class="px-4 py-3 text-center">
                
                <details class="relative group">
                  <summary class="inline-flex items-center justify-center w-10 h-10 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.4)] cursor-pointer list-none [&::-webkit-details-marker]:hidden">
                    <svg class="w-5 h-5" viewBox="0 0 20 20" fill="currentColor"><circle cx="10" cy="4" r="1.5"/><circle cx="10" cy="10" r="1.5"/><circle cx="10" cy="16" r="1.5"/></svg>
                  </summary>
                  <div class="absolute right-0 top-full mt-1 w-32 rounded-lg bg-[#1c2736] border border-[#4f5e72] shadow-xl overflow-hidden z-40 text-left">
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.28)] transition-colors">내역 수정</button>
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[#ff4577] hover:bg-[rgba(255,69,119,0.12)] transition-colors">기록 삭제</button>
                  </div>
                </details>

              </td>
            </tr>
            <tr class="border-b border-[rgba(79,94,114,0.2)] hover:bg-[rgba(79,94,114,0.08)]" data-hotspot="11">
              <td class="px-4 py-3"><label class="group inline-flex items-center cursor-pointer" for="checkbox-row-2"><input type="checkbox" id="checkbox-row-2" name="selectRow2" class="sr-only peer" /><span class="w-4 h-4 rounded border border-[rgba(79,94,114,0.48)] bg-[#1c2736] peer-checked:bg-[#2daeff] peer-checked:border-[#2daeff] flex items-center justify-center"><svg class="w-3 h-3 text-white opacity-0 peer-checked:opacity-100" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 8l3 3 7-7"/></svg></span></label></td>
              <td class="px-4 py-3"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm">매출</span></td>
              <td class="px-4 py-3 text-left">REC</td>
              <td class="px-4 py-3 text-left text-[rgba(160,176,197,0.7)]">태양광 A</td>
              <td class="px-4 py-3 text-right font-medium">22,100,000</td>
              <td class="px-4 py-3 text-center text-[rgba(160,176,197,0.7)]">2026-05-20</td>
              <td class="px-4 py-3 text-center" data-hotspot="12">
                <span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm font-medium">
                  <span class="w-2 h-2 rounded-full bg-[#65e679]"></span>
                  매칭 완료
                </span>
              </td>
              <td class="px-4 py-3 text-center" data-hotspot="13">
                <button type="button" class="inline-flex items-center justify-center h-9 px-3 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="13">세금계산서 보기</button>
              </td>
              <td class="px-4 py-3 text-center">
                <details class="relative group">
                  <summary class="inline-flex items-center justify-center w-10 h-10 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.4)] cursor-pointer list-none [&::-webkit-details-marker]:hidden">
                    <svg class="w-5 h-5" viewBox="0 0 20 20" fill="currentColor"><circle cx="10" cy="4" r="1.5"/><circle cx="10" cy="10" r="1.5"/><circle cx="10" cy="16" r="1.5"/></svg>
                  </summary>
                  <div class="absolute right-0 top-full mt-1 w-32 rounded-lg bg-[#1c2736] border border-[#4f5e72] shadow-xl overflow-hidden z-40 text-left">
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.28)] transition-colors">내역 수정</button>
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[#ff4577] hover:bg-[rgba(255,69,119,0.12)] transition-colors">기록 삭제</button>
                  </div>
                </details>
              </td>
            </tr>
            <tr class="border-b border-[rgba(79,94,114,0.2)] hover:bg-[rgba(79,94,114,0.08)]" data-hotspot="11">
              <td class="px-4 py-3"><label class="group inline-flex items-center cursor-pointer" for="checkbox-row-3"><input type="checkbox" id="checkbox-row-3" name="selectRow3" class="sr-only peer" /><span class="w-4 h-4 rounded border border-[rgba(79,94,114,0.48)] bg-[#1c2736] peer-checked:bg-[#2daeff] peer-checked:border-[#2daeff] flex items-center justify-center"><svg class="w-3 h-3 text-white opacity-0 peer-checked:opacity-100" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 8l3 3 7-7"/></svg></span></label></td>
              <td class="px-4 py-3"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(255,69,119,0.16)] text-[#ff4577] text-sm">비용</span></td>
              <td class="px-4 py-3 text-left">
                사무수탁 수수료
                <span class="inline-flex items-center justify-center ml-1 min-w-[20px] h-5 px-1 rounded bg-[#193c70] text-xs text-[#2daeff] cursor-help" title="계약 수수료율 3.2% 기준 예상 1,250,000원 · 실입력 1,380,000원 (차이 +130,000원)" data-hotspot="14">ⓘ</span>
              </td>
              <td class="px-4 py-3 text-left text-[rgba(160,176,197,0.7)]">법인 공통</td>
              <td class="px-4 py-3 text-right font-medium" data-hotspot="14">1,380,000</td>
              <td class="px-4 py-3 text-center text-[rgba(160,176,197,0.7)]">2026-05-10</td>
              <td class="px-4 py-3 text-center" data-hotspot="12">
                <span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm font-medium">
                  <span class="w-2 h-2 rounded-full bg-[#65e679]"></span>
                  매칭 완료
                </span>
              </td>
              <td class="px-4 py-3 text-center" data-hotspot="13">
                <button type="button" class="inline-flex items-center justify-center h-9 px-3 rounded-lg bg-[rgba(79,94,114,0.28)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="13">세금계산서 보기</button>
              </td>
              <td class="px-4 py-3 text-center">
                <details class="relative group">
                  <summary class="inline-flex items-center justify-center w-10 h-10 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.4)] cursor-pointer list-none [&::-webkit-details-marker]:hidden">
                    <svg class="w-5 h-5" viewBox="0 0 20 20" fill="currentColor"><circle cx="10" cy="4" r="1.5"/><circle cx="10" cy="10" r="1.5"/><circle cx="10" cy="16" r="1.5"/></svg>
                  </summary>
                  <div class="absolute right-0 top-full mt-1 w-32 rounded-lg bg-[#1c2736] border border-[#4f5e72] shadow-xl overflow-hidden z-40 text-left">
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.28)] transition-colors">내역 수정</button>
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[#ff4577] hover:bg-[rgba(255,69,119,0.12)] transition-colors">기록 삭제</button>
                  </div>
                </details>
              </td>
            </tr>
            <tr class="border-b border-[rgba(255,69,119,0.32)] bg-[rgba(255,69,119,0.08)]" data-hotspot="15">
              <td class="px-4 py-3"><label class="group inline-flex items-center cursor-pointer" for="checkbox-row-4"><input type="checkbox" id="checkbox-row-4" name="selectRow4" class="sr-only peer" /><span class="w-4 h-4 rounded border border-[rgba(79,94,114,0.48)] bg-[#1c2736] peer-checked:bg-[#2daeff] peer-checked:border-[#2daeff] flex items-center justify-center"><svg class="w-3 h-3 text-white opacity-0 peer-checked:opacity-100" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 8l3 3 7-7"/></svg></span></label></td>
              <td class="px-4 py-3"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(255,69,119,0.16)] text-[#ff4577] text-sm">비용</span></td>
              <td class="px-4 py-3 text-left text-[#ff4577]">전력비(공과금)</td>
              <td class="px-4 py-3 text-left">태양광 B</td>
              <td class="px-4 py-3 text-right font-medium text-[#ff4577]">842,000</td>
              <td class="px-4 py-3 text-center">2026-05-08</td>
              <td class="px-4 py-3 text-center" data-hotspot="12">
                <span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(255,193,7,0.16)] text-[#ffc107] text-sm font-medium" data-hotspot="15">
                  <span class="w-2 h-2 rounded-full bg-[#ffc107]"></span>
                  ⚠ 증빙 필요
                </span>
              </td>
              <td class="px-4 py-3 text-center" data-hotspot="13">
                <button type="button" class="inline-flex items-center justify-center h-9 px-3 rounded-lg border border-[#ffc107] text-[#ffc107] text-sm hover:bg-[rgba(255,193,7,0.12)]" data-hotspot="13">증빙 업로드</button>
              </td>
              <td class="px-4 py-3 text-center">
                <details class="relative group">
                  <summary class="inline-flex items-center justify-center w-10 h-10 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.4)] cursor-pointer list-none [&::-webkit-details-marker]:hidden">
                    <svg class="w-5 h-5" viewBox="0 0 20 20" fill="currentColor"><circle cx="10" cy="4" r="1.5"/><circle cx="10" cy="10" r="1.5"/><circle cx="10" cy="16" r="1.5"/></svg>
                  </summary>
                  <div class="absolute right-0 top-full mt-1 w-32 rounded-lg bg-[#1c2736] border border-[#4f5e72] shadow-xl overflow-hidden z-40 text-left">
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.28)] transition-colors">내역 수정</button>
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[#ff4577] hover:bg-[rgba(255,69,119,0.12)] transition-colors">기록 삭제</button>
                  </div>
                </details>
              </td>
            </tr>
            <tr class="border-b border-[rgba(79,94,114,0.2)] hover:bg-[rgba(79,94,114,0.08)]" data-hotspot="11">
              <td class="px-4 py-3"><label class="group inline-flex items-center cursor-pointer" for="checkbox-row-5"><input type="checkbox" id="checkbox-row-5" name="selectRow5" class="sr-only peer" /><span class="w-4 h-4 rounded border border-[rgba(79,94,114,0.48)] bg-[#1c2736] peer-checked:bg-[#2daeff] peer-checked:border-[#2daeff] flex items-center justify-center"><svg class="w-3 h-3 text-white opacity-0 peer-checked:opacity-100" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 8l3 3 7-7"/></svg></span></label></td>
              <td class="px-4 py-3"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(255,69,119,0.16)] text-[#ff4577] text-sm">비용</span></td>
              <td class="px-4 py-3 text-left">안전관리비</td>
              <td class="px-4 py-3 text-left text-[rgba(160,176,197,0.7)]">풍력 C</td>
              <td class="px-4 py-3 text-right font-medium">320,000</td>
              <td class="px-4 py-3 text-center text-[rgba(160,176,197,0.7)]">2026-05-12</td>
              <td class="px-4 py-3 text-center" data-hotspot="12">
                <span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm font-medium">
                  <span class="w-2 h-2 rounded-full bg-[rgba(160,176,197,0.7)]"></span>
                  검토 중
                </span>
              </td>
              <td class="px-4 py-3 text-center" data-hotspot="13">
                <button type="button" class="inline-flex items-center justify-center h-9 px-3 rounded-lg bg-[rgba(79,94,114,0.28)] text-sm" data-hotspot="13">고지서 보기</button>
              </td>
              <td class="px-4 py-3 text-center">
                <details class="relative group">
                  <summary class="inline-flex items-center justify-center w-10 h-10 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.4)] cursor-pointer list-none [&::-webkit-details-marker]:hidden">
                    <svg class="w-5 h-5" viewBox="0 0 20 20" fill="currentColor"><circle cx="10" cy="4" r="1.5"/><circle cx="10" cy="10" r="1.5"/><circle cx="10" cy="16" r="1.5"/></svg>
                  </summary>
                  <div class="absolute right-0 top-full mt-1 w-32 rounded-lg bg-[#1c2736] border border-[#4f5e72] shadow-xl overflow-hidden z-40 text-left">
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.28)] transition-colors">내역 수정</button>
                    <button type="button" class="w-full text-left px-4 py-2.5 text-sm text-[#ff4577] hover:bg-[rgba(255,69,119,0.12)] transition-colors">기록 삭제</button>
                  </div>
                </details>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <nav class="flex items-center justify-center gap-1 mt-4" aria-label="페이지네이션" data-hotspot="11">
        <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)] disabled:opacity-40" disabled>‹</button>
        <button class="w-8 h-8 flex items-center justify-center rounded-lg bg-[#1b8ce3] text-white text-sm font-medium">1</button>
        <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.28)]">2</button>
        <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]">›</button>
      </nav>
    </section>
  </main>
</div>
```

## Detailed Policy

### [1] 페이지 헤더 및 IA
- **위치:** 화면 최상단 Top Bar
- **기능:** 현재 화면이 `정산 관리 > 전력 매출 및 비용 집계` IA에 위치함을 표시한다. 글로벌 사이드바에서 본 메뉴 진입 시 본 화면이 로드된다.
- **권한:** 고객사 계정은 동일 레이아웃으로 진입하되, 하단 Write 액션(수기 등록·엑셀 업로드)은 비활성화된다.

### [2] 법인 선택 (Context Bar)
- **위치:** Context Bar 좌측 Dropdown Pill
- **기능:** 통합 플랫폼 SSOT에서 연동된 법인 목록을 단일 선택한다. 선택 시 해당 법인에 매칭된 1:N 발전소 탭·집계 데이터가 즉시 갱신된다.
- **데이터:** 법인명, 사업자등록번호, 소속 발전소 수(Chip)를 메타데이터로 노출한다.
- **예외:** 연동 필수 정보 누락 시 법인명 옆 Warning Chip 및 통합 플랫폼 딥링크를 제공한다(overview §1 Edge Cases 상속).

### [3] 조회 단위 토글 (발전소 단위 / 법인 합산)
- **위치:** Context Bar 우측 세그먼트 토글
- **기능:** `발전소 단위` 선택 시 개별 발전소별 상세 Row를 표시하고, `법인 합산` 선택 시 동일 기간·항목을 법인 전체로 Roll-up하여 합산 금액만 표시한다. KPI 카드·테이블 금액이 동시에 재계산된다.
- **연동:** 법인 합산 모드에서는 발전소 탭([4])이 비활성(숨김) 처리되고, 테이블의 발전소 컬럼은 `법인 공통` 또는 `—`로 표기한다.

### [4] 발전소 1:N 선택 탭
- **위치:** Context Bar 하단 In-Page Nav Tab
- **기능:** 선택 법인 소속 발전소를 탭으로 전환하며, `전체 발전소` 탭은 해당 법인 소속 전 건을 한 테이블에 나열한다. 조회 단위가 `발전소 단위`일 때만 노출된다.
- **데이터:** 탭 라벨 = 발전소명 + 설비용량(kW/MW). 통합 플랫폼 마스터와 실시간 동기화(Read-only).

### [5] 기간 단위 필터 (월 / 분기 / 반기 / 연간)
- **위치:** 기간 필터 Section Card 상단 Interactive Chip Group
- **기능:** 집계 Granularity를 전환한다. 월→일별 상세, 분기→3개월 묶음, 반기→6개월, 연간→12개월 합산 기준으로 KPI·테이블이 재조회된다.
- **기본값:** 현재 회계 월(월 단위)이 선택된 상태로 진입한다.

### [6] 기간 범위 네비게이션
- **위치:** 기간 필터 Section Card 우측 Date Field + 이전/다음 버튼
- **기능:** 선택된 단위에 맞는 기간 라벨(예: `2026년 5월`, `2026 Q2`)을 표시하고, 화살표 또는 Date Field 클릭으로 이전·다음 기간으로 이동한다. 하단에 실제 조회 시작·종료일(YYYY-MM-DD)을 보조 텍스트로 노출한다.

### [7] 매출·비용 KPI 요약 카드
- **위치:** 기간 필터 하단 KPI Box 그리드(4열)
- **기능:** 현재 필터(법인/발전소·기간) 기준으로 ①매출 합계(SMP+REC+발전량예측정산금) ②비용 합계 ③순 정산액 ④증빙 미매칭 건수를 실시간 표시한다.
- **규칙:** 증빙 미매칭 건수 클릭 시 테이블이 `증빙 필요` 상태만 필터링된다.

### [8] 엑셀 일괄 업로드
- **위치:** 테이블 툴바 Primary Button (Medium)
- **기능:** 지정 템플릿(.xlsx) 업로드 모달을 연다. 파싱 후 법인·발전소·항목·금액·거래일 컬럼을 DB에 매핑하며, 필수값 누락 Row는 업로드 직후 [15] 상태로 표시한다.
- **권한:** 사무수탁 팀만 활성. 고객사는 버튼 미노출.
- **Future Scope:** 국세청 스크래핑([overview §2-3]) 연동 시 본 버튼 옆에 보조 진입점 추가 예정.

### [9] 수기 등록
- **위치:** 테이블 툴바 Secondary Button (Outlined)
- **기능:** 단건 매출/비용 등록 모달을 연다. 구분(매출|비용), 세부 항목(드롭다운), 금액, 거래일, 발전소, 증빙 파일(PDF/Img) 업로드를 입력받는다.
- **항목 분류:**
  - 매출: SMP, REC, 발전량예측정산금(참여 발전소만 노출)
  - 비용: 수수료(관리운영/사무수탁/전력거래/REC발급매도), 공과금, 안전관리비, 세금, 인건비, 보험료
- **권한:** 사무수탁 팀 Write. 저장 시 증빙 미첨부면 [12] `증빙 필요` 상태로 등록된다.

### [10] 테이블 검색 및 유형 필터
- **위치:** 테이블 헤더 툴바 Search Box + Interactive Chip Group
- **기능:** 키워드로 세부 항목·메모·발전소명을 검색한다. `전체`/`매출`/`비용` 칩으로 구분 필터링하며, 복수 조건은 AND로 적용된다.

### [11] 매출·비용 집계 테이블
- **위치:** 메인 Section Card Data Table
- **기능:** 선택 범위 내 모든 매출·비용 Row를 표시한다. 컬럼: 체크박스(일괄 작업), 구분, 세부 항목, 발전소, 금액, 거래일, 증빙 상태, 증빙 액션, 행 메뉴.
- **정렬:** 기본 거래일 내림차순. 금액·항목명 헤더 클릭 시 정렬 토글.
- **일괄 작업:** 체크 선택 후 삭제·증빙 일괄 업로드(사무수탁 팀).
- **페이지네이션:** 20건 단위. 하단 Pagination 컴포넌트로 이동.

### [12] 세금계산서·증빙 상태 뱃지
- **위치:** 테이블 `증빙 상태` 컬럼 Status Badge
- **기능:** Row별 증빙 매칭 상태를 시각화한다.
  - `매칭 완료`(Success): 세금계산서 또는 고지서 PDF가 1:1 매칭됨
  - `검토 중`(Neutral): 파일 업로드됐으나 금액·공급자 검증 대기
  - `⚠ 증빙 필요`(Warning): 증빙 없음 또는 금액 불일치
- **규칙:** overview §2 정책에 따라 증빙 없는 Row는 정산 확정 데이터로 인정하지 않으며, 청구 공문(§3) 생성 시 제외 대상으로 표시된다.

### [13] 증빙 서류 뷰어
- **위치:** 테이블 `증빙` 컬럼 버튼 → 우측 슬라이드 패널(또는 모달)
- **기능:** `세금계산서 보기`/`고지서 보기` 클릭 시 화면 이동 없이 PDF·이미지를 인라인 뷰어로 표시한다. 패널 내 다운로드·전체화면·이전/다음 증빙 탐색을 지원한다.
- **미매칭:** `증빙 업로드` 버튼으로 동일 패널에서 파일 첨부·매칭 완료 처리.
- **권한:** 고객사는 조회만 가능, 업로드·삭제 불가.

### [14] 수수료 자동 계산 안내 (Tooltip)
- **위치:** 비용 Row `사무수탁 수수료` 등 수수료 항목 금액 옆 ⓘ 아이콘
- **기능:** 통합 플랫폼 계약의 수수료율로 산출한 **예상 금액**과 실무자 **실입력 금액**을 비교하여 Tooltip으로 차이(±원)를 알린다.
- **임계값:** 오차율 5% 초과 또는 절대값 10만 원 초과 시 아이콘 색상을 Warning으로 전환한다.

### [15] 증빙 누락·불일치 행 하이라이트
- **위치:** Data Table 내 예외 Row (`tr` 전체)
- **기능:** 증빙 미매칭·엑셀 필수값 누락·금액 불일치 Row에 Error 톤 배경(`bg-[rgba(255,69,119,0.08)]`) 및 테두리를 적용하고, [12] `⚠ 증빙 필요` 뱃지와 연동한다.
- **액션 유도:** 해당 Row의 `증빙 업로드` CTA를 강조(Outlined Warning)하여 실무자 검토를 유도한다. KPI [7]의 미매칭 건수와 실시간 동기화된다.

---

# 상태 A: [법인 합산] 토글 뷰

## UI Rendering
```html
<div class="min-h-screen bg-[#0b111d] font-['Pretendard',sans-serif] text-[rgba(199,208,222,0.88)]" id="fundadmin-settlement-state-a">
  <header class="px-8 py-2 text-base font-medium text-[rgba(199,208,222,0.88)] border-b border-[rgba(79,94,114,0.32)]" data-hotspot="16">
    정산 관리 &gt; 전력 매출 및 비용 집계
  </header>

  <div class="flex flex-wrap items-center justify-between gap-6 px-8 py-4 border-b border-[rgba(79,94,114,0.32)]" data-hotspot="17">
    <div class="flex items-center gap-4 flex-wrap" data-hotspot="17">
      
      <details class="relative group" data-hotspot="17">
        <summary class="inline-flex items-center gap-2 h-9 min-w-[220px] px-4 rounded-full bg-[rgba(79,94,114,0.28)] border border-[rgba(79,94,114,0.32)] text-[#f7f8fa] text-sm font-medium hover:bg-[rgba(79,94,114,0.4)] transition-colors cursor-pointer list-none [&::-webkit-details-marker]:hidden focus:outline-none focus:ring-1 focus:ring-[#2daeff]">
          <span data-hotspot="17">㈜그린에너지파트너스</span>
          <svg class="w-4 h-4 text-[rgba(160,176,197,0.7)] transition-transform group-open:rotate-180" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M4 6l4 4 4-4"/></svg>
        </summary>
        <div class="absolute top-full left-0 mt-2 w-72 rounded-xl bg-[#1c2736] border border-[#4f5e72] shadow-2xl overflow-hidden z-50">
          <div class="p-2 space-y-1">
            <label class="flex flex-col px-3 py-2 rounded-lg bg-[rgba(27,140,227,0.16)] cursor-pointer">
              <span class="text-sm font-medium text-[#2daeff]">㈜그린에너지파트너스</span>
              <span class="text-xs text-[rgba(160,176,197,0.7)] mt-0.5">123-45-67890 (발전소 3개소)</span>
            </label>
            <label class="flex flex-col px-3 py-2 rounded-lg hover:bg-[rgba(79,94,114,0.28)] transition-colors cursor-pointer">
              <span class="text-sm font-medium text-[rgba(199,208,222,0.88)]">㈜한국태양광솔루션</span>
              <span class="text-xs text-[rgba(160,176,197,0.7)] mt-0.5">234-56-78901 (발전소 5개소)</span>
            </label>
          </div>
        </div>
      </details>

      <span class="text-base" data-hotspot="17">
        <span class="text-[rgba(160,176,197,0.7)] mr-2" data-hotspot="17">사업자등록번호</span>
        <span class="text-[rgba(199,208,222,0.88)]" data-hotspot="17">123-45-67890</span>
      </span>
      <span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm" data-hotspot="17">
        법인 합산
      </span>
    </div>

    <div class="flex items-center gap-1 rounded-lg bg-[rgba(79,94,114,0.15)] p-1" data-hotspot="18" role="tablist" aria-label="조회 단위">
      <label class="cursor-pointer">
        <input type="radio" name="viewModeStateA" class="peer sr-only">
        <div class="h-8 px-4 flex items-center justify-center rounded-md text-[rgba(160,176,197,0.7)] text-sm font-medium peer-checked:bg-[#1b8ce3] peer-checked:text-white hover:text-[rgba(199,208,222,0.88)] peer-checked:hover:text-white transition-colors" data-hotspot="18">발전소 단위</div>
      </label>
      <label class="cursor-pointer">
        <input type="radio" name="viewModeStateA" class="peer sr-only" checked>
        <div class="h-8 px-4 flex items-center justify-center rounded-md text-[rgba(160,176,197,0.7)] text-sm font-medium peer-checked:bg-[#1b8ce3] peer-checked:text-white hover:text-[rgba(199,208,222,0.88)] peer-checked:hover:text-white transition-colors" data-hotspot="18">법인 합산</div>
      </label>
    </div>
  </div>

  <main class="px-8 py-6 space-y-6" data-hotspot="19">
    <section class="rounded-xl border border-[#4f5e72] bg-[#1c2736] px-5 py-4" data-hotspot="19">
      <div class="flex flex-wrap items-center justify-between gap-4" data-hotspot="19">
        
        <div class="flex flex-wrap items-center gap-2" data-hotspot="19">
          <label class="cursor-pointer">
            <input type="radio" name="periodFilterStateA" class="peer sr-only" checked>
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors" data-hotspot="19">월</div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="periodFilterStateA" class="peer sr-only">
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors" data-hotspot="19">분기</div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="periodFilterStateA" class="peer sr-only">
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors" data-hotspot="19">반기</div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="periodFilterStateA" class="peer sr-only">
            <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors" data-hotspot="19">연간</div>
          </label>
        </div>

        <div class="flex items-center gap-3" data-hotspot="19">
          <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" data-hotspot="19" aria-label="이전 기간">‹</button>
          
          <div class="relative w-[160px] h-10" data-hotspot="19">
            <input type="month" id="filter-date-state-a" name="filterDateStateA" value="2026-05" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer z-10" data-hotspot="19" />
            <div class="absolute inset-0 flex items-center justify-center rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm pointer-events-none group-focus-within:border-[#2daeff]">
              <span class="mr-6">2026년 5월</span>
              <svg class="absolute right-3 w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><rect x="2" y="3" width="12" height="11" rx="1"/><path d="M2 6h12M5 1v3M11 1v3"/></svg>
            </div>
          </div>

          <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" data-hotspot="19" aria-label="다음 기간">›</button>
          <span class="text-sm text-[rgba(160,176,197,0.7)]" data-hotspot="19">2026-05-01 – 2026-05-31</span>
        </div>
      </div>
    </section>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4" data-hotspot="19">
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="19">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1" data-hotspot="19">매출 합계 (법인)</p>
        <p class="text-[32px] font-bold leading-tight text-[#65e679]" data-hotspot="19">128,400,000<span class="text-base align-super ml-0.5">원</span></p>
        <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1" data-hotspot="19">SMP·REC·예측정산금</p>
      </div>
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="19">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1" data-hotspot="19">비용 합계 (법인)</p>
        <p class="text-[32px] font-bold leading-tight text-[#ff4577]" data-hotspot="19">34,120,000<span class="text-base align-super ml-0.5">원</span></p>
        <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1" data-hotspot="19">수수료·공과금·안전관리비 등</p>
      </div>
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="19">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1" data-hotspot="19">순 정산액</p>
        <p class="text-[32px] font-bold leading-tight text-[#e4e8ef]" data-hotspot="19">94,280,000<span class="text-base align-super ml-0.5">원</span></p>
        <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1" data-hotspot="19">매출 − 비용</p>
      </div>
      <div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="19">
        <p class="text-base text-[rgba(199,208,222,0.88)] mb-1" data-hotspot="19">증빙 미매칭</p>
        <p class="text-[32px] font-bold leading-tight text-[#ffc107]" data-hotspot="19">7<span class="text-base align-super ml-0.5">건</span></p>
        <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1" data-hotspot="19">상세는 발전소 단위에서 확인</p>
      </div>
    </div>

    <section class="rounded-xl border border-[#4f5e72] bg-[#1c2736] px-5 py-4" data-hotspot="20">
      <div class="flex items-center justify-between mb-3" data-hotspot="20">
        <h3 class="text-lg font-medium text-[#c7d0de]" data-hotspot="20">항목별 합산 요약</h3>
        <div class="flex items-center gap-2" data-hotspot="20">
          <div class="relative w-[220px]" data-hotspot="20">
            <svg class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><circle cx="7" cy="7" r="4.5"/><path d="M10.5 10.5L14 14"/></svg>
            <input type="search" placeholder="세부 항목 검색" class="h-10 w-full pl-9 pr-3 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] focus:outline-none focus:border-[#2daeff] focus:ring-1 focus:ring-[#2daeff]" data-hotspot="20" />
          </div>
          
          <div class="flex flex-wrap items-center gap-2" data-hotspot="20">
            <label class="cursor-pointer">
              <input type="radio" name="tableFilterStateA" class="peer sr-only" checked>
              <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors" data-hotspot="20">전체</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="tableFilterStateA" class="peer sr-only">
              <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors" data-hotspot="20">매출</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="tableFilterStateA" class="peer sr-only">
              <div class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] peer-checked:bg-[#1b8ce3] peer-checked:text-white text-sm hover:bg-[rgba(79,94,114,0.4)] peer-checked:hover:bg-[#1b8ce3] transition-colors" data-hotspot="20">비용</div>
            </label>
          </div>

        </div>
      </div>

      <div class="overflow-x-auto rounded-xl bg-[#1c2736]" data-hotspot="20">
        <table class="w-full border-collapse text-sm min-w-[720px]" data-hotspot="20">
          <thead>
            <tr class="bg-[#2f3a4f] text-[rgba(199,208,222,0.88)]" data-hotspot="20">
              <th class="px-4 py-2.5 text-left font-normal" data-hotspot="20">구분</th>
              <th class="px-4 py-2.5 text-left font-normal" data-hotspot="20">세부 항목</th>
              <th class="px-4 py-2.5 text-right font-normal" data-hotspot="20">거래 건수</th>
              <th class="px-4 py-2.5 text-right font-normal" data-hotspot="20">합계 금액(원)</th>
            </tr>
          </thead>
          <tbody>
            <tr class="border-b border-[rgba(79,94,114,0.2)]" data-hotspot="20">
              <td class="px-4 py-3" data-hotspot="20"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm" data-hotspot="20">매출</span></td>
              <td class="px-4 py-3" data-hotspot="20">SMP</td>
              <td class="px-4 py-3 text-right text-[rgba(160,176,197,0.7)]" data-hotspot="20">12</td>
              <td class="px-4 py-3 text-right font-medium" data-hotspot="20">52,800,000</td>
            </tr>
            <tr class="border-b border-[rgba(79,94,114,0.2)]" data-hotspot="20">
              <td class="px-4 py-3" data-hotspot="20"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm" data-hotspot="20">매출</span></td>
              <td class="px-4 py-3" data-hotspot="20">REC</td>
              <td class="px-4 py-3 text-right text-[rgba(160,176,197,0.7)]" data-hotspot="20">9</td>
              <td class="px-4 py-3 text-right font-medium" data-hotspot="20">62,100,000</td>
            </tr>
            <tr class="border-b border-[rgba(79,94,114,0.2)]" data-hotspot="20">
              <td class="px-4 py-3" data-hotspot="20"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(255,69,119,0.16)] text-[#ff4577] text-sm" data-hotspot="20">비용</span></td>
              <td class="px-4 py-3" data-hotspot="20">사무수탁 수수료</td>
              <td class="px-4 py-3 text-right text-[rgba(160,176,197,0.7)]" data-hotspot="20">3</td>
              <td class="px-4 py-3 text-right font-medium" data-hotspot="20">4,140,000</td>
            </tr>
          </tbody>
        </table>
      </div>

      <p class="text-xs text-[rgba(160,176,197,0.7)] mt-3" data-hotspot="20">
        증빙(세금계산서·고지서)은 개별 거래 단위로 연결됩니다. 법인 합산 뷰에서는 증빙 컬럼을 제공하지 않습니다.
      </p>
    </section>
  </main>
</div>
```

## Detailed Policy
### [16] 페이지 헤더 및 상태 식별(법인 합산)
- 위치: Top Bar 영역
- 기능: 동일 IA에서 “법인 합산” 상태임을 사용자에게 즉시 인지시킨다(법인 합산 Chip/라벨 포함).
- 연동: [18] 토글이 “법인 합산”일 때만 본 화면 레이아웃(발전소 탭 Hide + 요약 테이블)을 사용한다.

### [17] 법인 컨텍스트(법인 선택 + 메타)
- 위치: Context Bar 좌측 Dropdown Pill + 메타 라벨
- 기능: 선택 법인 기준으로 KPI/요약 테이블의 합산 범위를 결정한다.
- 데이터: 법인명/사업자등록번호는 SSOT 연동값(읽기)으로 노출한다.

### [18] 조회 단위 토글(법인 합산 활성)
- 위치: Context Bar 우측 세그먼트 토글
- 기능: “법인 합산”을 선택한 상태를 표시하고, 발전소 탭을 숨김 처리한다.
- 예외: 고객사 권한에서 법인 합산이 허용되지 않는 정책이면 비활성 처리(상태 B 참고).

### [19] 기간 필터 + KPI(법인 합산 금액)
- 위치: 메인 상단(기간 필터 카드 + KPI 카드 그리드)
- 기능: 월/분기/반기/연간 단위로 합산 기준을 전환하며, KPI는 법인 산하 전 발전소를 합산한 금액으로 표시한다.
- 규칙: 증빙 미매칭은 “개별 거래” 기준이므로, 법인 합산에서는 참고 지표로만 노출하고 상세 확인은 발전소 단위에서 수행한다.

### [20] 항목별 합산 요약 테이블(증빙 컬럼 제거)
- 위치: KPI 하단 Section Card 내 Data Table
- 기능: 개별 거래(Row) 나열 대신 “구분(매출/비용) × 세부 항목”으로 그룹핑된 합산 요약만 제공한다.
- 테이블 컬럼: 구분, 세부 항목, 거래 건수, 합계 금액.
- 제약: 본 테이블에는 “증빙 상태/증빙 보기” 컬럼을 렌더링하지 않는다(증빙은 개별 거래 종속).


# 상태 B: [고객사(Read-only)] 권한 뷰

## UI Rendering
```html
<div class="min-h-screen bg-[#0b111d] font-['Pretendard',sans-serif] text-[rgba(199,208,222,0.88)]" id="fundadmin-settlement-state-b">
  <header class="px-8 py-2 text-base font-medium text-[rgba(199,208,222,0.88)] border-b border-[rgba(79,94,114,0.32)]" data-hotspot="21">
    정산 관리 &gt; 전력 매출 및 비용 집계
  </header>

  <div class="flex flex-wrap items-center justify-between gap-6 px-8 py-4 border-b border-[rgba(79,94,114,0.32)]" data-hotspot="22">
    <div class="flex items-center gap-4 flex-wrap" data-hotspot="22">
      <button type="button" class="inline-flex items-center gap-2 h-9 min-w-[220px] px-4 rounded-full bg-[rgba(79,94,114,0.28)] border border-[rgba(79,94,114,0.32)] text-[#f7f8fa] text-sm font-medium cursor-default opacity-80" data-hotspot="22" disabled aria-disabled="true">
        <span data-hotspot="22">㈜그린에너지파트너스</span>
        <svg class="w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M4 6l4 4 4-4"/></svg>
      </button>
      <span class="text-base" data-hotspot="22">
        <span class="text-[rgba(160,176,197,0.7)] mr-2" data-hotspot="22">권한</span>
        <span class="text-[rgba(199,208,222,0.88)]" data-hotspot="22">고객사(Read-only)</span>
      </span>
    </div>

    <div class="flex items-center gap-2 rounded-lg bg-[rgba(79,94,114,0.15)] p-1" data-hotspot="23" role="tablist" aria-label="조회 단위">
      <button type="button" role="tab" aria-selected="true" class="h-8 px-4 rounded-md bg-[#1b8ce3] text-white text-sm font-medium" data-hotspot="23">
        발전소 단위
      </button>
      <button type="button" role="tab" aria-selected="false" class="h-8 px-4 rounded-md text-[rgba(160,176,197,0.7)] text-sm" data-hotspot="23" disabled aria-disabled="true">
        법인 합산
      </button>
    </div>
  </div>

  <nav class="flex items-center gap-1 px-8 border-b border-[rgba(79,94,114,0.32)] overflow-x-auto" data-hotspot="24" role="tablist" aria-label="발전소 선택">
    <a href="#" class="px-4 py-2.5 text-sm font-medium text-[#2daeff] border-b-2 border-[#2daeff] whitespace-nowrap" data-hotspot="24">태양광 A (500kW)</a>
    <a href="#" class="px-4 py-2.5 text-sm text-[rgba(160,176,197,0.7)] hover:text-[rgba(199,208,222,0.88)] whitespace-nowrap" data-hotspot="24">태양광 B (300kW)</a>
  </nav>

  <main class="px-8 py-6 space-y-6" data-hotspot="25">
    <section class="rounded-xl border border-[#4f5e72] bg-[#1c2736] px-5 py-4" data-hotspot="25">
      <div class="flex flex-wrap items-center justify-between gap-4" data-hotspot="25">
        <div class="flex flex-wrap items-center gap-2" data-hotspot="25">
          <button class="inline-flex items-center h-8 px-3 rounded-full bg-[#1b8ce3] text-white text-sm" data-hotspot="25">월</button>
          <button class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="25">분기</button>
          <button class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="25">반기</button>
          <button class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="25">연간</button>
        </div>

        <div class="flex items-center gap-3" data-hotspot="25">
          <div class="relative" data-hotspot="25">
            <input type="text" value="2026년 5월" readonly class="h-10 w-[160px] pl-3 pr-10 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm text-center cursor-default" data-hotspot="25" />
            <svg class="absolute right-3 top-1/2 -translate-y-1/2 w-4 h-4 text-[rgba(160,176,197,0.7)] pointer-events-none" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><rect x="2" y="3" width="12" height="11" rx="1"/><path d="M2 6h12M5 1v3M11 1v3"/></svg>
          </div>
          <span class="text-sm text-[rgba(160,176,197,0.7)]" data-hotspot="25">2026-05-01 – 2026-05-31</span>
        </div>
      </div>
    </section>

    <section class="rounded-xl border border-[#4f5e72] bg-[#1c2736] px-5 py-4" data-hotspot="25">
      <div class="flex items-center justify-between mb-3" data-hotspot="25">
        <h3 class="text-lg font-medium text-[#c7d0de]" data-hotspot="25">매출·비용 내역</h3>
        <div class="flex items-center gap-2" data-hotspot="25">
          <div class="relative w-[220px]" data-hotspot="25">
            <svg class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><circle cx="7" cy="7" r="4.5"/><path d="M10.5 10.5L14 14"/></svg>
            <input type="search" placeholder="항목·메모 검색" class="h-10 w-full pl-9 pr-3 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] focus:outline-none focus:border-[#2daeff] focus:ring-1 focus:ring-[#2daeff]" data-hotspot="25" />
          </div>
          <button class="inline-flex items-center h-8 px-3 rounded-full bg-[#1b8ce3] text-white text-sm" data-hotspot="25">전체</button>
          <button class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="25">매출</button>
          <button class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)]" data-hotspot="25">비용</button>
        </div>
      </div>

      <div class="overflow-x-auto rounded-xl bg-[#1c2736]" data-hotspot="25">
        <table class="w-full border-collapse text-sm min-w-[880px]" data-hotspot="25">
          <thead>
            <tr class="bg-[#2f3a4f] text-[rgba(199,208,222,0.88)]" data-hotspot="25">
              <th class="px-4 py-2.5 text-left font-normal" data-hotspot="25">구분</th>
              <th class="px-4 py-2.5 text-left font-normal" data-hotspot="25">세부 항목</th>
              <th class="px-4 py-2.5 text-left font-normal" data-hotspot="25">발전소</th>
              <th class="px-4 py-2.5 text-right font-normal" data-hotspot="25">금액(원)</th>
              <th class="px-4 py-2.5 text-center font-normal" data-hotspot="25">거래일</th>
              <th class="px-4 py-2.5 text-center font-normal" data-hotspot="25">증빙 상태</th>
              <th class="px-4 py-2.5 text-center font-normal" data-hotspot="25">증빙</th>
            </tr>
          </thead>
          <tbody>
            <tr class="border-b border-[rgba(79,94,114,0.2)]" data-hotspot="25">
              <td class="px-4 py-3" data-hotspot="25"><span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm" data-hotspot="25">매출</span></td>
              <td class="px-4 py-3" data-hotspot="25">SMP</td>
              <td class="px-4 py-3 text-[rgba(160,176,197,0.7)]" data-hotspot="25">태양광 A</td>
              <td class="px-4 py-3 text-right font-medium" data-hotspot="25">18,420,000</td>
              <td class="px-4 py-3 text-center text-[rgba(160,176,197,0.7)]" data-hotspot="25">2026-05-15</td>
              <td class="px-4 py-3 text-center" data-hotspot="25">
                <span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm font-medium" data-hotspot="25">
                  <span class="w-2 h-2 rounded-full bg-[#65e679] shadow-[0_0_4px_rgba(101,230,121,0.5)]" data-hotspot="25"></span>
                  매칭 완료
                </span>
              </td>
              <td class="px-4 py-3 text-center" data-hotspot="25">
                <button class="inline-flex items-center justify-center h-9 px-3 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)] transition-colors" data-hotspot="25">
                  세금계산서 보기
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <nav class="flex items-center justify-center gap-1 mt-4" aria-label="페이지네이션" data-hotspot="25">
        <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)] disabled:opacity-40" disabled data-hotspot="25">‹</button>
        <button class="w-8 h-8 flex items-center justify-center rounded-lg bg-[#1b8ce3] text-white text-sm font-medium" data-hotspot="25">1</button>
        <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" data-hotspot="25">›</button>
      </nav>
    </section>
  </main>
</div>
```

## Detailed Policy
### [21] 페이지 헤더(고객사 Read-only)
- 위치: Top Bar
- 기능: 고객사 계정으로 접속한 열람 전용 화면임을 전제로, 동일 IA에서 “조회”만 가능하도록 구성한다.

### [22] 법인 컨텍스트(고객사)
- 위치: Context Bar 좌측
- 기능: 고객사 권한에서는 법인 선택/변경이 제한될 수 있으므로(계약 범위), 드롭다운은 비활성(또는 단일 값 고정)으로 렌더링한다.

### [23] 조회 단위 토글(고객사 제약)
- 위치: Context Bar 우측 토글
- 기능: 고객사 정책에서 법인 합산이 금지되면 “법인 합산” 탭은 비활성 처리한다.
- 규칙: 비활성 상태는 클릭 불가 + 시각적 비활성(회색 텍스트)로 표현한다.

### [24] 발전소 1:N 선택 탭(고객사)
- 위치: Context Bar 하단 탭
- 기능: 고객사가 접근 가능한 발전소(계약/권한 범위) 내에서만 탭을 노출한다.

### [25] 열람 전용 테이블(체크박스/행 액션 컬럼 제거)
- 위치: 테이블 툴바 + Data Table + Pagination
- 기능: 고객사 화면에서는 Write 액션(수기 등록/엑셀 업로드) 버튼을 렌더링하지 않는다.
- 테이블 규칙: 좌측 체크박스 컬럼과 우측 행 액션(더보기/수정/삭제) 컬럼을 DOM에서 완전히 제거한다.
- 허용: 증빙 상태/증빙 보기 버튼은 “열람”만 제공(업로드/삭제/매칭 변경 불가).


# 모달: [엑셀 일괄 업로드] 화면

## UI Rendering
```html
<!-- 가상 브라우저 액자 프레임 (뷰어 스크롤 보호용) -->
<div class="relative w-full max-w-[720px] mx-auto my-8 bg-[#0b111d] border border-[#4f5e72] rounded-xl overflow-hidden shadow-2xl" id="mock-browser-modal-view">
  <!-- 가상 브라우저 헤더 -->
  <div class="flex items-center gap-1.5 px-4 py-3 bg-[#131c28] border-b border-[rgba(79,94,114,0.32)]">
    <span class="w-3 h-3 rounded-full bg-[#ff5f56]"></span>
    <span class="w-3 h-3 rounded-full bg-[#ffbd2e]"></span>
    <span class="w-3 h-3 rounded-full bg-[#27c93f]"></span>
    <span class="ml-4 text-xs text-[rgba(160,176,197,0.5)]">엑셀 일괄 업로드 모달 미리보기</span>
  </div>

  <!-- 가상 배경 레이어 위에 정적으로 떠있는 모달 -->
  <div class="p-10 bg-[rgba(11,17,29,0.72)] flex items-center justify-center" data-hotspot="26" aria-modal="true" role="dialog" aria-labelledby="excel-upload-title">
    
    <!-- 실제 모달 본체 -->
    <div class="w-full max-w-lg rounded-xl bg-[#1c2736] border border-[#4f5e72] shadow-2xl" data-hotspot="27">
      <div class="flex items-center justify-between px-5 py-4 border-b border-[rgba(79,94,114,0.32)]" data-hotspot="27">
        <h2 id="excel-upload-title" class="text-lg font-medium text-[#f7f8fa]" data-hotspot="27">엑셀 일괄 업로드</h2>
        <button type="button" class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" aria-label="닫기" data-hotspot="27">×</button>
      </div>

      <div class="px-5 py-4 text-sm text-[rgba(199,208,222,0.88)] space-y-4" data-hotspot="28">
        <div class="flex items-center justify-between gap-2 flex-wrap" data-hotspot="28">
          <p class="text-[rgba(160,176,197,0.7)]" data-hotspot="28">지정된 표준 템플릿(.xlsx)만 업로드할 수 있습니다.</p>
          <button type="button" class="inline-flex items-center justify-center h-10 px-4 rounded-lg border border-[rgba(79,94,114,0.48)] bg-transparent text-[rgba(199,208,222,0.88)] text-sm font-medium hover:bg-[rgba(79,94,114,0.16)] active:bg-[rgba(79,94,114,0.28)] transition-colors" data-hotspot="29">
            표준 템플릿 다운로드
          </button>
        </div>

        <div class="relative rounded-xl border-2 border-dashed border-[rgba(79,94,114,0.48)] bg-[rgba(79,94,114,0.12)] px-6 py-10 text-center hover:border-[#2daeff] hover:bg-[rgba(27,140,227,0.08)] transition-colors cursor-pointer" data-hotspot="30" role="button" tabindex="0" aria-label="파일을 드래그 앤 드롭하거나 클릭하여 선택">
          <input type="file" id="excel-file-upload" name="excelFileUpload" accept=".xlsx" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" />
          <p class="text-[rgba(199,208,222,0.88)] font-medium mb-1" data-hotspot="30">엑셀 파일을 이곳으로 끌어다 놓으세요</p>
          <p class="text-xs text-[rgba(160,176,197,0.7)] mb-4" data-hotspot="30">.xlsx · 최대 20MB</p>
          <button type="button" class="inline-flex items-center justify-center h-9 px-3.5 rounded-lg bg-[#1b8ce3] text-white text-sm font-medium hover:bg-[#2daeff] active:bg-[#1578c4] transition-colors pointer-events-none" data-hotspot="30">
            파일 찾기
          </button>
        </div>

        <p class="text-xs text-[rgba(160,176,197,0.7)]" data-hotspot="30">선택된 파일: <span class="text-[rgba(199,208,222,0.88)]" data-hotspot="30">정산_업로드_202605.xlsx</span></p>
      </div>

      <div class="flex items-center justify-end gap-2 px-5 py-4 border-t border-[rgba(79,94,114,0.32)]" data-hotspot="31">
        <button type="button" class="inline-flex items-center justify-center h-10 px-4 rounded-lg border border-[rgba(79,94,114,0.48)] bg-transparent text-[rgba(199,208,222,0.88)] text-sm font-medium hover:bg-[rgba(79,94,114,0.16)] active:bg-[rgba(79,94,114,0.28)] transition-colors" data-hotspot="31">
          취소
        </button>
        <button type="button" class="inline-flex items-center justify-center h-10 px-4 rounded-lg bg-[#1b8ce3] text-white text-sm font-medium shadow-[0_1px_2px_rgba(0,0,0,0.24)] hover:bg-[#2daeff] active:bg-[#1578c4] disabled:bg-[rgba(79,94,114,0.28)] disabled:text-[rgba(160,176,197,0.5)] disabled:cursor-not-allowed transition-colors" data-hotspot="31" disabled>
          업로드
        </button>
      </div>
    </div>
  </div>
</div>

```

## Detailed Policy
### [26] 모달 오버레이(엑셀 업로드)
- 위치: 화면 전체 fixed overlay
- 기능: 배경을 dim 처리하고 모달 외부와의 상호작용을 차단한다(스크롤 락 권장).
- 닫기: X 버튼/취소/ESC로 닫힐 수 있어야 한다(정책).

### [27] 모달 헤더(제목/닫기)
- 위치: 모달 상단
- 기능: 모달의 목적(엑셀 일괄 업로드)을 명확히 표시하고, 닫기 액션을 제공한다.

### [28] 안내 문구(템플릿 기반 업로드)
- 위치: 본문 상단
- 기능: 업로드 가능한 포맷이 “표준 템플릿(.xlsx)”임을 명확히 안내한다.

### [29] 표준 템플릿 다운로드
- 위치: 모달 상단 우측(Outlined 버튼)
- 기능: 최신 표준 템플릿을 다운로드한다(버전은 서버가 관리).
- 권한: 사무수탁 팀만 노출(고객사 화면에서는 모달 자체 진입 불가).

### [30] Drag & Drop Dropzone + 파일 찾기
- 위치: 모달 본문 중앙
- 기능: 드래그 앤 드롭 또는 파일 선택으로 업로드 파일을 지정한다.
- 검증: 확장자(.xlsx), 용량(예: 20MB) 검증 실패 시 에러 상태를 표시하고 업로드를 비활성한다.

### [31] 모달 하단 액션(취소/업로드)
- 위치: 모달 푸터
- 기능: 취소는 모달을 닫고 선택 파일을 초기화한다. 업로드는 서버로 파일을 전송해 파싱/매핑을 수행한다.
- 상태: 파일이 선택되기 전에는 “업로드” 버튼은 disabled 상태로 유지한다.
