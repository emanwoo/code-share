<%*
const ref = tp.file.title;            // 파일 이름이 YYYY-MM-DD 라고 가정
const fmt = "YYYY-MM-DD";
const dow = Number(tp.date.now("d", 0, ref, fmt)); // 0=일 ... 6=토
const days = ["일", "월", "화", "수", "목", "금", "토"];
const isSunday = dow === 0;
-%>
---
date: <% tp.date.now("YYYY-MM-DD", 0, ref, fmt) %>
tags: daily
---
# <% tp.date.now("YYYY년 M월 D일", 0, ref, fmt) %> (<% days[dow] %>)

<< [[<% tp.date.now(fmt, -1, ref, fmt) %>|어제]] · [[<% tp.date.now(fmt, 1, ref, fmt) %>|내일]] >>

## ✅ 오늘의 루틴
<%* if (!isSunday) { -%>
- [ ] 🏊 수영
<%* } else { -%>
- 🏖️ 일요일은 수영 쉬는 날
<%* } -%>
- [ ] 🚶 손목닥터 8,000보 이상 — 걸음 수: 
- [ ] 🦉 듀오링고

## 📝 기록

### 🌿 일상
- 

### 🔬 과학수업
- 

### 👨‍👩‍👧 가족
- 

### 🎨 취미
- 
