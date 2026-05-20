# EDS Web UI Components Dictionary

> **Source:** [⭐️EDS_Web (Envision Design System)](https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=27-1025)
> **Font:** Pretendard · **Theme:** Dark Web · **Styling:** Tailwind CSS inline classes
> **Note:** `data-hotspot="[번호]"` 는 기획서(`ui_spec.md`) 정책 번호와 1:1 매칭 시 채워 넣습니다.

---

## 1. Buttons

### Primary Button (Large)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-primary-lg

Usage: 페이지·섹션의 핵심 CTA(저장, 제출, 확인, 출동요청 등)에 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center justify-center h-10 px-4 rounded-lg bg-[#1b8ce3] text-white text-sm font-medium shadow-[0_1px_2px_rgba(0,0,0,0.24)] hover:bg-[#2daeff] active:bg-[#1578c4] disabled:bg-[rgba(79,94,114,0.28)] disabled:text-[rgba(160,176,197,0.5)] disabled:cursor-not-allowed transition-colors" data-hotspot="[번호]">
  확인
</button>
```

### Primary Button (Medium)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-primary-md

Usage: 테이블 툴바·모달 푸터 등 중간 밀도 영역의 주요 액션에 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center justify-center h-9 px-3.5 rounded-lg bg-[#1b8ce3] text-white text-sm font-medium hover:bg-[#2daeff] active:bg-[#1578c4] disabled:opacity-50 disabled:cursor-not-allowed transition-colors" data-hotspot="[번호]">
  저장
</button>
```

### Secondary Button (Outlined)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-secondary

Usage: 취소, 닫기, 보조 액션 등 Primary와 함께 배치되는 2차 버튼에 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center justify-center h-10 px-4 rounded-lg border border-[rgba(79,94,114,0.48)] bg-transparent text-[rgba(199,208,222,0.88)] text-sm font-medium hover:bg-[rgba(79,94,114,0.16)] active:bg-[rgba(79,94,114,0.28)] disabled:opacity-50 disabled:cursor-not-allowed transition-colors" data-hotspot="[번호]">
  취소
</button>
```

### Tertiary / Ghost Button
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-tertiary

Usage: 테이블 행 액션, 아이콘 옆 보조 텍스트 버튼 등 시각적 부담이 낮아야 할 때 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center justify-center h-9 px-3 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)] active:bg-[rgba(79,94,114,0.48)] disabled:opacity-50 disabled:cursor-not-allowed transition-colors" data-hotspot="[번호]">
  더보기
</button>
```

### Pill Button (Filter / Context)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-filter

Usage: 컨텍스트 바·차트 툴바의 필터, 정렬, 상태 전환 등 캡슐형 액션에 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center gap-1.5 h-8 px-3.5 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.4)] active:bg-[rgba(79,94,114,0.48)] transition-colors" data-hotspot="[번호]">
  최신순
</button>
```

### Icon Button
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-icon

Usage: 행 액션, 모달 닫기, 다운로드 등 아이콘만으로 의미가 명확한 경우에 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center justify-center w-10 h-10 rounded-lg bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.4)] active:bg-[rgba(79,94,114,0.48)] disabled:opacity-50 disabled:cursor-not-allowed transition-colors" aria-label="더보기" data-hotspot="[번호]">
  <svg class="w-5 h-5" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true"><circle cx="10" cy="4" r="1.5"/><circle cx="10" cy="10" r="1.5"/><circle cx="10" cy="16" r="1.5"/></svg>
</button>
```

### Icon Overlay Button
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-iconOverlay

Usage: 이미지·카드·썸네일 위에 겹쳐 배치되는 오버레이 액션에 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center justify-center w-9 h-9 rounded-full bg-[rgba(11,17,29,0.72)] text-white backdrop-blur-sm hover:bg-[rgba(11,17,29,0.88)] transition-colors" aria-label="확대" data-hotspot="[번호]">
  <svg class="w-4 h-4" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M7 3v8M3 7h8"/></svg>
</button>
```

### Button Group
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=button-group

Usage: 모달 푸터·폼 하단 등 2개 이상의 버튼을 일관된 간격으로 묶을 때 사용합니다.

Code Snippet:
```html
<div class="flex items-center justify-end gap-2" data-hotspot="[번호]">
  <button class="inline-flex items-center justify-center h-10 px-4 rounded-lg border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm font-medium hover:bg-[rgba(79,94,114,0.16)] transition-colors" data-hotspot="[번호]">취소</button>
  <button class="inline-flex items-center justify-center h-10 px-4 rounded-lg bg-[#1b8ce3] text-white text-sm font-medium hover:bg-[#2daeff] transition-colors" data-hotspot="[번호]">확인</button>
</div>
```

---

## 2. Badges & Tags

### Status Badge — Success
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=badge-status-success

Usage: 정상·통신 양호·가동 중 등 긍정 상태를 표시할 때 사용합니다.

Code Snippet:
```html
<span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(101,230,121,0.16)] text-[#65e679] text-sm font-medium" data-hotspot="[번호]">
  <span class="w-2 h-2 rounded-full bg-[#65e679] shadow-[0_0_4px_rgba(101,230,121,0.5)]"></span>
  정상
</span>
```

### Status Badge — Error
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=badge-status-error

Usage: 장애·통신 이상·알람 발생 등 부정 상태를 표시할 때 사용합니다.

Code Snippet:
```html
<span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(255,69,119,0.16)] text-[#ff4577] text-sm font-medium" data-hotspot="[번호]">
  <span class="w-2 h-2 rounded-full bg-[#ff4577]"></span>
  이상
</span>
```

### Status Badge — Warning
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=badge-status-warning

Usage: 주의·점검 필요·지연 등 경고 상태를 표시할 때 사용합니다.

Code Snippet:
```html
<span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(255,193,7,0.16)] text-[#ffc107] text-sm font-medium" data-hotspot="[번호]">
  <span class="w-2 h-2 rounded-full bg-[#ffc107]"></span>
  주의
</span>
```

### Status Badge — Neutral
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=badge-status-neutral

Usage: 대기·미확인·비활성 등 중립 상태를 표시할 때 사용합니다.

Code Snippet:
```html
<span class="inline-flex items-center gap-1.5 h-7 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm font-medium" data-hotspot="[번호]">
  <span class="w-2 h-2 rounded-full bg-[rgba(160,176,197,0.7)]"></span>
  대기
</span>
```

### Chip (Neutral Tag)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=chip-neutral

Usage: 카테고리·속성·메타 정보 등 읽기 전용 라벨을 표시할 때 사용합니다.

Code Snippet:
```html
<span class="inline-flex items-center h-6 px-2 rounded bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm" data-hotspot="[번호]">
  태양광
</span>
```

### Interactive Chip (Filter Toggle)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=interactive-chip

Usage: 필터·범례·정렬 옵션 등 클릭으로 선택/해제되는 칩에 사용합니다.

Code Snippet:
```html
<button class="inline-flex items-center h-8 px-3 rounded-full border border-[rgba(79,94,114,0.32)] bg-[rgba(79,94,114,0.15)] text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.28)] aria-pressed:false transition-colors" data-hotspot="[번호]">
  발전량
</button>
<!-- Selected state: aria-pressed="true" bg-[#1b8ce3] border-[#2daeff] text-white -->
```

### Interactive Chip Group
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=interactive-chip-group

Usage: 차트 범례·상태 필터 등 다중 선택 칩을 가로로 묶을 때 사용합니다.

Code Snippet:
```html
<div class="flex flex-wrap items-center gap-2" data-hotspot="[번호]">
  <button class="inline-flex items-center h-8 px-3 rounded-full bg-[#1b8ce3] text-white text-sm" data-hotspot="[번호]">전체</button>
  <button class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm" data-hotspot="[번호]">태양광</button>
  <button class="inline-flex items-center h-8 px-3 rounded-full bg-[rgba(79,94,114,0.28)] text-[rgba(199,208,222,0.88)] text-sm" data-hotspot="[번호]">ESS</button>
</div>
```

### Comm Status Pill
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=comm-pill

Usage: RTU·통신모듈 등 장비별 통신 상태를 인라인으로 표시할 때 사용합니다.

Code Snippet:
```html
<div class="inline-flex items-center gap-2 h-8 px-3 rounded-3xl border border-[rgba(79,94,114,0.32)] text-sm" data-hotspot="[번호]">
  <span class="text-[rgba(160,176,197,0.7)]">RTU-01</span>
  <span class="w-2 h-2 rounded-full bg-[#65e679] shadow-[0_0_4px_rgba(101,230,121,0.5)]"></span>
  <span class="text-[#8ae3a1] font-medium">정상</span>
</div>
```

---

## 3. Inputs & Form Fields

### Text Input (Default)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=input-field-base

Usage: 단일 행 텍스트·숫자 입력 등 기본 폼 필드에 사용합니다.

Code Snippet:
```html
<div class="flex flex-col gap-1.5" data-hotspot="[번호]">
  <label class="text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">발전소명</label>
  <input type="text" placeholder="발전소명을 입력하세요" class="h-10 w-full px-3 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] focus:outline-none focus:border-[#2daeff] focus:ring-1 focus:ring-[#2daeff] disabled:bg-[rgba(79,94,114,0.16)] disabled:text-[rgba(160,176,197,0.5)] disabled:cursor-not-allowed" data-hotspot="[번호]" />
  <p class="text-xs text-[rgba(160,176,197,0.7)]" data-hotspot="[번호]">최대 50자까지 입력 가능합니다.</p>
</div>
```

### Text Input (Error)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=input-field-error

Usage: 유효성 검증 실패 시 에러 상태를 표시할 때 사용합니다.

Code Snippet:
```html
<div class="flex flex-col gap-1.5" data-hotspot="[번호]">
  <label class="text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">이메일</label>
  <input type="email" value="invalid-email" class="h-10 w-full px-3 rounded-lg bg-[#1c2736] border border-[#ff4577] text-[rgba(199,208,222,0.88)] text-sm focus:outline-none focus:ring-1 focus:ring-[#ff4577]" data-hotspot="[번호]" />
  <p class="text-xs text-[#ff4577]" data-hotspot="[번호]">올바른 이메일 형식이 아닙니다.</p>
</div>
```

### Text Input (Readonly)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=input-field-readonly

Usage: 시스템 생성값·승인된 값 등 수정 불가 필드를 표시할 때 사용합니다.

Code Snippet:
```html
<div class="flex flex-col gap-1.5" data-hotspot="[번호]">
  <label class="text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">자원 ID</label>
  <input type="text" value="VPP-2024-001" readonly class="h-10 w-full px-3 rounded-lg bg-[rgba(79,94,114,0.16)] border border-[rgba(79,94,114,0.32)] text-[rgba(160,176,197,0.7)] text-sm cursor-default" data-hotspot="[번호]" />
</div>
```

### Password Input
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=input-password

Usage: 비밀번호·민감 정보 입력 필드에 사용합니다.

Code Snippet:
```html
<div class="relative" data-hotspot="[번호]">
  <input type="password" placeholder="비밀번호" class="h-10 w-full pl-3 pr-10 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] focus:outline-none focus:border-[#2daeff] focus:ring-1 focus:ring-[#2daeff]" data-hotspot="[번호]" />
  <button type="button" class="absolute right-2 top-1/2 -translate-y-1/2 w-7 h-7 flex items-center justify-center text-[rgba(160,176,197,0.7)] hover:text-[rgba(199,208,222,0.88)]" aria-label="비밀번호 표시" data-hotspot="[번호]">
    <svg class="w-4 h-4" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 3C4.5 3 1.73 5.61 1 9c.73 3.39 3.5 6 7 6s6.27-2.61 7-6c-.73-3.39-3.5-6-7-6zm0 10c-2.21 0-4-1.79-4-4s1.79-4 4-4 4 1.79 4 4-1.79 4-4 4z"/></svg>
  </button>
</div>
```

### Textarea
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=input-textarea

Usage: 메모·설명·다중 행 텍스트 입력에 사용합니다.

Code Snippet:
```html
<div class="flex flex-col gap-1.5" data-hotspot="[번호]">
  <label class="text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">비고</label>
  <textarea rows="4" placeholder="내용을 입력하세요" class="w-full px-3 py-2.5 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] resize-y focus:outline-none focus:border-[#2daeff] focus:ring-1 focus:ring-[#2daeff]" data-hotspot="[번호]"></textarea>
</div>
```

### Search Box
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=input-search

Usage: 목록·테이블 상단의 키워드 검색에 사용합니다.

Code Snippet:
```html
<div class="relative" data-hotspot="[번호]">
  <svg class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><circle cx="7" cy="7" r="4.5"/><path d="M10.5 10.5L14 14"/></svg>
  <input type="search" placeholder="검색어를 입력하세요" class="h-10 w-full pl-9 pr-3 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] focus:outline-none focus:border-[#2daeff] focus:ring-1 focus:ring-[#2daeff]" data-hotspot="[번호]" />
</div>
```

### Dropdown / Select (Single)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=dropdown-single

Usage: 단일 옵션 선택(집합자원, 발전소, 상태 등)에 사용합니다.

Code Snippet:
```html
<button type="button" class="inline-flex items-center justify-between gap-2 h-10 min-w-[200px] px-3 rounded-lg bg-[rgba(79,94,114,0.28)] border border-[rgba(79,94,114,0.32)] text-[#f7f8fa] text-sm font-medium hover:bg-[rgba(79,94,114,0.4)] transition-colors" data-hotspot="[번호]">
  <span data-hotspot="[번호]">집합자원 A</span>
  <svg class="w-4 h-4 text-[rgba(160,176,197,0.7)] shrink-0" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M4 6l4 4 4-4"/></svg>
</button>
```

### Dropdown / Select (Pill — Context Bar)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=dropdown-pill

Usage: 컨텍스트 바에서 현재 선택된 리소스·범위를 캡슐 형태로 표시할 때 사용합니다.

Code Snippet:
```html
<button type="button" class="inline-flex items-center gap-2 h-9 min-w-[200px] px-4 rounded-full bg-[rgba(79,94,114,0.28)] border border-[rgba(79,94,114,0.32)] text-[#f7f8fa] text-sm font-medium hover:bg-[rgba(79,94,114,0.4)] transition-colors" data-hotspot="[번호]">
  <span data-hotspot="[번호]">서울권 집합자원</span>
  <svg class="w-4 h-4 text-[rgba(160,176,197,0.7)]" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M4 6l4 4 4-4"/></svg>
</button>
```

### Date Field
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=date-field

Usage: 날짜·기간 선택 입력에 사용합니다 (캘린더 팝업과 조합).

Code Snippet:
```html
<div class="relative" data-hotspot="[번호]">
  <input type="text" placeholder="YYYY-MM-DD" readonly class="h-10 w-full pl-3 pr-10 rounded-lg bg-[#1c2736] border border-[rgba(79,94,114,0.48)] text-[rgba(199,208,222,0.88)] text-sm placeholder:text-[rgba(160,176,197,0.5)] focus:outline-none focus:border-[#2daeff] cursor-pointer" data-hotspot="[번호]" />
  <svg class="absolute right-3 top-1/2 -translate-y-1/2 w-4 h-4 text-[rgba(160,176,197,0.7)] pointer-events-none" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><rect x="2" y="3" width="12" height="11" rx="1"/><path d="M2 6h12M5 1v3M11 1v3"/></svg>
</div>
```

### Checkbox
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=checkbox

Usage: 다중 선택·동의 확인·테이블 일괄 선택에 사용합니다.

Code Snippet:
```html
<label class="group inline-flex items-center gap-2 cursor-pointer" data-hotspot="[번호]">
  <input type="checkbox" class="sr-only" data-hotspot="[번호]" />
  <span class="w-4 h-4 rounded border border-[rgba(79,94,114,0.48)] bg-[#1c2736] group-has-[:checked]:bg-[#1b8ce3] group-has-[:checked]:border-[#2daeff] flex items-center justify-center transition-colors" data-hotspot="[번호]">
    <svg class="w-3 h-3 text-white opacity-0 group-has-[:checked]:opacity-100 transition-opacity" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M2 6l3 3 5-5"/></svg>
  </span>
  <span class="text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">전체 선택</span>
</label>
```

### Toggle Switch (Auto Control)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=toggle-auto

Usage: 자동제어 ON/OFF 등 이진 설정 전환에 사용합니다.

Code Snippet:
```html
<button type="button" role="switch" aria-checked="true" class="inline-flex items-center gap-2 h-9 pl-3 pr-1 rounded-full bg-[#1b8ce3] border border-[#2daeff] text-white text-sm transition-colors" data-hotspot="[번호]">
  <span data-hotspot="[번호]">자동제어</span>
  <span class="w-7 h-7 rounded-full bg-[#c2e8ff] shadow-sm" data-hotspot="[번호]"></span>
</button>
<!-- OFF state: bg-[rgba(79,94,114,0.28)] border-[rgba(79,94,114,0.32)] text-[rgba(199,208,222,0.88)], knob bg-[rgba(160,176,197,0.7)] -->
```

---

## 4. Cards & Containers

### Section Card (Default)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=card-section

Usage: 대시보드·상세 화면의 주요 정보 블록(실시간 데이터, KPI 등)을 감쌀 때 사용합니다.

Code Snippet:
```html
<section class="rounded-xl border border-[#4f5e72] bg-[#1c2736] px-5 py-3" data-hotspot="[번호]">
  <h3 class="text-lg font-medium text-[#c7d0de] mb-3" data-hotspot="[번호]">실시간 발전</h3>
  <div data-hotspot="[번호]"><!-- content --></div>
</section>
```

### Section Card (Large Radius — Chart)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=card-chart

Usage: 차트·그래프·대형 데이터 시각화 영역을 감쌀 때 사용합니다.

Code Snippet:
```html
<section class="rounded-[20px] bg-[#1c2736] p-4" data-hotspot="[번호]">
  <div class="flex items-center gap-2 mb-3" data-hotspot="[번호]"><!-- toolbar --></div>
  <div class="h-[280px] rounded-lg border border-dashed border-[rgba(79,94,114,0.4)] bg-gradient-to-b from-[rgba(27,140,227,0.08)] to-transparent flex items-center justify-center text-sm text-[rgba(160,176,197,0.5)]" data-hotspot="[번호]">
    Chart Area
  </div>
</section>
```

### KPI Box
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=card-kpi

Usage: 단일 지표(발전량, 수익, 오류율 등)를 컴팩트하게 표시할 때 사용합니다.

Code Snippet:
```html
<div class="min-w-[160px] rounded-lg bg-[rgba(79,94,114,0.28)] p-3" data-hotspot="[번호]">
  <p class="text-base text-[rgba(199,208,222,0.88)] mb-1" data-hotspot="[번호]">금일 발전량</p>
  <p class="text-[32px] font-bold leading-tight text-[#e4e8ef]" data-hotspot="[번호]">1,284<span class="text-base align-super ml-0.5">kWh</span></p>
  <p class="text-sm text-[rgba(160,176,197,0.7)] mt-1" data-hotspot="[번호]">전일 대비 +12%</p>
</div>
```

### Period Card
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=card-period

Usage: 시간대별·기간별 요약(금일/금주/금월)을 그리드로 나열할 때 사용합니다.

Code Snippet:
```html
<div class="rounded-lg bg-[rgba(79,94,114,0.15)] p-3" data-hotspot="[번호]">
  <p class="text-sm text-[rgba(160,176,197,0.7)]" data-hotspot="[번호]">금일</p>
  <p class="text-sm my-2 text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">00:00 – 23:59</p>
  <p class="text-xl font-bold text-[#e4e8ef]" data-hotspot="[번호]">842 kWh</p>
</div>
```

### Status Action Card
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=card-status-action

Usage: 발전소·장비 상태별 액션 버튼 그룹을 카드 형태로 배치할 때 사용합니다.

Code Snippet:
```html
<div class="flex-1 rounded-lg border border-[rgba(79,94,114,0.32)] bg-[rgba(79,94,114,0.28)] p-3 text-center text-sm text-[rgba(199,208,222,0.88)] cursor-pointer hover:bg-[rgba(79,94,114,0.4)] transition-colors" data-hotspot="[번호]">
  정상 <span class="block text-lg font-bold text-[#65e679] mt-1" data-hotspot="[번호]">12</span>
</div>
```

### Rate Badge (Inline Metric)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=rate-badge

Usage: 테이블·프로그레스 바 옆에 비율·수치를 강조 표시할 때 사용합니다.

Code Snippet:
```html
<span class="inline-flex items-center justify-center min-w-[48px] h-7 px-2.5 rounded-lg bg-[#193c70] text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">
  87%
</span>
```

---

## 5. Tables & Lists

### Data Table
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=table-base

Usage: 발전소 목록·알람 이력·가동 이력 등 구조화된 데이터 표시에 사용합니다.

Code Snippet:
```html
<div class="overflow-x-auto rounded-xl bg-[#1c2736]" data-hotspot="[번호]">
  <table class="w-full border-collapse text-sm" data-hotspot="[번호]">
    <thead>
      <tr class="bg-[#2f3a4f] text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">
        <th class="px-4 py-2.5 text-left font-normal" data-hotspot="[번호]">발전소</th>
        <th class="px-4 py-2.5 text-center font-normal" data-hotspot="[번호]">용량</th>
        <th class="px-4 py-2.5 text-center font-normal" data-hotspot="[번호]">상태</th>
      </tr>
    </thead>
    <tbody>
      <tr class="border-b border-[rgba(79,94,114,0.2)]" data-hotspot="[번호]">
        <td class="px-4 py-3 text-left" data-hotspot="[번호]">태양광 A</td>
        <td class="px-4 py-3 text-center" data-hotspot="[번호]">500kW</td>
        <td class="px-4 py-3 text-center" data-hotspot="[번호]"><!-- Status Badge --></td>
      </tr>
    </tbody>
  </table>
</div>
```

### Table Header (Toolbar)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=table-header

Usage: 테이블 상단의 제목·필터·액션 버튼 영역에 사용합니다.

Code Snippet:
```html
<div class="flex items-center justify-between mb-3" data-hotspot="[번호]">
  <h3 class="text-lg font-medium text-[#c7d0de]" data-hotspot="[번호]">발전소 목록</h3>
  <div class="flex items-center gap-2" data-hotspot="[번호]">
    <!-- Search / Filter / Primary Button -->
  </div>
</div>
```

### List Table Row
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=list-table-row

Usage: `<table>` 대신 flex/grid 기반 목록 행을 구성할 때 사용합니다.

Code Snippet:
```html
<div class="flex items-center gap-4 px-4 py-3 border-b border-[rgba(79,94,114,0.2)] hover:bg-[rgba(79,94,114,0.08)] transition-colors" data-hotspot="[번호]">
  <div class="flex-1" data-hotspot="[번호]">
    <p class="text-lg font-medium text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">태양광 A</p>
    <p class="text-sm text-[rgba(160,176,197,0.7)]" data-hotspot="[번호]">500kW</p>
  </div>
  <div class="text-center" data-hotspot="[번호]"><!-- metric --></div>
  <div data-hotspot="[번호]"><!-- action --></div>
</div>
```

### Pagination
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=pagination

Usage: 테이블·목록 하단 페이지 이동에 사용합니다.

Code Snippet:
```html
<nav class="flex items-center justify-center gap-1 mt-4" aria-label="페이지네이션" data-hotspot="[번호]">
  <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)] disabled:opacity-40" disabled data-hotspot="[번호]">‹</button>
  <button class="w-8 h-8 flex items-center justify-center rounded-lg bg-[#1b8ce3] text-white text-sm font-medium" data-hotspot="[번호]">1</button>
  <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(199,208,222,0.88)] text-sm hover:bg-[rgba(79,94,114,0.28)]" data-hotspot="[번호]">2</button>
  <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" data-hotspot="[번호]">›</button>
</nav>
```

---

## 6. Navigation & Layout

### Sidebar Nav Item
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=nav-sidebar

Usage: 좌측 글로벌 네비게이션 메뉴 항목에 사용합니다.

Code Snippet:
```html
<!-- Default -->
<a href="#" class="block mx-3 px-4 py-2.5 rounded-md text-sm text-[rgba(199,208,222,0.88)] hover:bg-[rgba(79,94,114,0.28)] transition-colors" data-hotspot="[번호]">발전소</a>
<!-- Active -->
<a href="#" class="block mx-3 px-4 py-2.5 rounded-md text-sm bg-[#1b8ce3] text-white font-medium" data-hotspot="[번호]">집합자원</a>
```

### Sidebar Nav Sub Item
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=nav-sub

Usage: 1depth 메뉴 하위의 2depth 항목에 사용합니다.

Code Snippet:
```html
<a href="#" class="block pl-7 pr-4 py-2 text-[13px] text-[rgba(160,176,197,0.7)] hover:text-[rgba(199,208,222,0.88)] transition-colors" data-hotspot="[번호]">집합자원 상세</a>
```

### Top Bar
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=topbar

Usage: 페이지 최상단 타이틀·브레드크럼 영역에 사용합니다.

Code Snippet:
```html
<header class="px-8 py-2 text-base font-medium text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">
  집합자원 상세
</header>
```

### Context Bar
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=context-bar

Usage: 리소스 선택·메타 정보·제어 버튼을 한 줄에 배치하는 컨텍스트 영역에 사용합니다.

Code Snippet:
```html
<div class="flex flex-wrap items-center justify-between gap-6 px-8 pb-3" data-hotspot="[번호]">
  <div class="flex items-center gap-4" data-hotspot="[번호]">
    <!-- Dropdown Pill + Metadata -->
  </div>
  <div class="flex items-center gap-3 ml-auto" data-hotspot="[번호]">
    <!-- Error Rate + Filter + Toggle -->
  </div>
</div>
```

### Metadata Label / Value
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=metadata-item

Usage: 컨텍스트 바·상세 헤더의 라벨-값 쌍 표시에 사용합니다.

Code Snippet:
```html
<span class="text-base" data-hotspot="[번호]">
  <span class="text-[rgba(160,176,197,0.7)] mr-2" data-hotspot="[번호]">소재지</span>
  <span class="text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">경기도 성남시</span>
</span>
```

### In-Page Nav Item (Tab)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=inpage-nav

Usage: 페이지 내부 섹션 전환(현황/이력/설정 등) 탭에 사용합니다.

Code Snippet:
```html
<nav class="flex items-center gap-1 border-b border-[rgba(79,94,114,0.32)]" data-hotspot="[번호]">
  <a href="#" class="px-4 py-2.5 text-sm font-medium text-[#2daeff] border-b-2 border-[#2daeff]" data-hotspot="[번호]">현황</a>
  <a href="#" class="px-4 py-2.5 text-sm text-[rgba(160,176,197,0.7)] hover:text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">가동이력</a>
</nav>
```

---

## 7. Feedback & Overlay

### Modal (Default)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=modal-default

Usage: 확인·입력·상세 정보 등 사용자 주의가 필요한 오버레이 대화상자에 사용합니다.

Code Snippet:
```html
<div class="fixed inset-0 z-50 flex items-center justify-center bg-[rgba(11,17,29,0.72)]" data-hotspot="[번호]">
  <div class="w-full max-w-md rounded-xl bg-[#1c2736] border border-[#4f5e72] shadow-2xl" data-hotspot="[번호]">
    <div class="flex items-center justify-between px-5 py-4 border-b border-[rgba(79,94,114,0.32)]" data-hotspot="[번호]">
      <h2 class="text-lg font-medium text-[#f7f8fa]" data-hotspot="[번호]">출동 요청</h2>
      <button class="w-8 h-8 flex items-center justify-center rounded-lg text-[rgba(160,176,197,0.7)] hover:bg-[rgba(79,94,114,0.28)]" aria-label="닫기" data-hotspot="[번호]">×</button>
    </div>
    <div class="px-5 py-4 text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]"><!-- body --></div>
    <div class="flex items-center justify-end gap-2 px-5 py-4 border-t border-[rgba(79,94,114,0.32)]" data-hotspot="[번호]"><!-- Button Group --></div>
  </div>
</div>
```

### Modal (Confirm / Alert)
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=modal-check

Usage: 삭제·취소 등 되돌릴 수 없는 액션 확인에 사용합니다.

Code Snippet:
```html
<div class="fixed inset-0 z-50 flex items-center justify-center bg-[rgba(11,17,29,0.72)]" data-hotspot="[번호]">
  <div class="w-full max-w-sm rounded-xl bg-[#1c2736] border border-[#4f5e72] p-5" data-hotspot="[번호]">
    <p class="text-base text-[#f7f8fa] mb-1" data-hotspot="[번호]">정말 삭제하시겠습니까?</p>
    <p class="text-sm text-[rgba(160,176,197,0.7)] mb-5" data-hotspot="[번호]">삭제된 데이터는 복구할 수 없습니다.</p>
    <div class="flex justify-end gap-2" data-hotspot="[번호]"><!-- Cancel + Destructive Primary --></div>
  </div>
</div>
```

### Chart Tooltip
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=chart-tooltip

Usage: 차트 hover 시 데이터 포인트 상세값을 표시할 때 사용합니다.

Code Snippet:
```html
<div class="inline-flex flex-col gap-1 px-3 py-2 rounded-lg bg-[#2f3a4f] border border-[rgba(79,94,114,0.48)] shadow-lg text-xs" data-hotspot="[번호]">
  <span class="text-[rgba(160,176,197,0.7)]" data-hotspot="[번호]">14:00</span>
  <span class="text-sm font-medium text-[#e4e8ef]" data-hotspot="[번호]">842 kWh</span>
</div>
```

### Legend Item
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=legend-item

Usage: 차트·대시보드 범례 항목 표시에 사용합니다.

Code Snippet:
```html
<span class="inline-flex items-center gap-1.5 text-[13px] text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">
  <span class="w-2.5 h-2.5 rounded-sm bg-[#2daeff]" data-hotspot="[번호]"></span>
  발전량
</span>
```

### Progress Bar
Figma Ref: https://www.figma.com/design/B3zFhYIFeJGmp8m2fahZuD/%E2%AD%90%EF%B8%8FEDS_Web?node-id=progress-bar

Usage: 발전 효율·충전률·달성률 등 진행률 표시에 사용합니다.

Code Snippet:
```html
<div class="flex items-center gap-2" data-hotspot="[번호]">
  <div class="flex-1 h-2 rounded-full bg-[#374a61] overflow-hidden" data-hotspot="[번호]">
    <div class="h-full rounded-full bg-[#2daeff]" style="width: 87%" data-hotspot="[번호]"></div>
  </div>
  <span class="text-sm text-[rgba(199,208,222,0.88)]" data-hotspot="[번호]">87%</span>
</div>
```

---

## Design Tokens Reference

| Token | Value | Tailwind |
|---|---|---|
| `surface/page` | `#0b111d` | `bg-[#0b111d]` |
| `surface/raised` | `#1c2736` | `bg-[#1c2736]` |
| `surface/sidebar` | `#161b22` | `bg-[#161b22]` |
| `surface/table-header` | `#2f3a4f` | `bg-[#2f3a4f]` |
| `surface/muted` | `rgba(79,94,114,0.28)` | `bg-[rgba(79,94,114,0.28)]` |
| `border/default` | `#4f5e72` / `rgba(79,94,114,0.32)` | `border-[#4f5e72]` |
| `brand/primary` | `#1b8ce3` | `bg-[#1b8ce3]` |
| `brand/primary-hover` | `#2daeff` | `hover:bg-[#2daeff]` |
| `brand/primary-light` | `#c2e8ff` | `bg-[#c2e8ff]` |
| `text/primary` | `rgba(199,208,222,0.88)` | `text-[rgba(199,208,222,0.88)]` |
| `text/secondary` | `rgba(160,176,197,0.7)` | `text-[rgba(160,176,197,0.7)]` |
| `text/inverse` | `#f7f8fa` | `text-[#f7f8fa]` |
| `status/success` | `#65e679` | `text-[#65e679]` |
| `status/error` | `#ff4577` | `text-[#ff4577]` |
| `field/bg/default` | `#1c2736` | `bg-[#1c2736]` |
| `field/line/focus` | `#2daeff` | `focus:border-[#2daeff]` |
| `field/line/error` | `#ff4577` | `border-[#ff4577]` |
| `field/text/placeholder` | `rgba(160,176,197,0.5)` | `placeholder:text-[rgba(160,176,197,0.5)]` |
| `radius/sm` | `4px` | `rounded` |
| `radius/md` | `8px` | `rounded-lg` |
| `radius/lg` | `12px` | `rounded-xl` |
| `radius/xl` | `20px` | `rounded-[20px]` |
| `radius/pill` | `100px` | `rounded-full` |
| `font/body-sm` | `14px` | `text-sm` |
| `font/body-md` | `16px` | `text-base` |
| `font/heading-sm` | `18px` | `text-lg` |
| `font/heading-md` | `24px` | `text-2xl` |
| `font/metric-lg` | `32px` | `text-[32px]` |
