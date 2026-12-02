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
<%* if (!isSunday) { -%>
swim: false
<%* } -%>
walk: false
steps: 0
duolingo: false
---
# <% tp.date.now("YYYY년 M월 D일", 0, ref, fmt) %> (<% days[dow] %>)

<< [[<% tp.date.now(fmt, -1, ref, fmt) %>|어제]] · [[<% tp.date.now(fmt, 1, ref, fmt) %>|내일]] · [[루틴 대시보드|📊 대시보드]] >>

> [!success] ✅ 오늘의 루틴
<%* if (!isSunday) { -%>
> 🏊 **수영** `INPUT[toggle:swim]`
<%* } else { -%>
> 🏖️ **일요일은 수영 쉬는 날**
<%* } -%>
> 🚶 **손목닥터 8,000보** `INPUT[toggle:walk]` 　걸음 수 `INPUT[number(placeholder(걸음 수)):steps]`
> 🦉 **듀오링고** `INPUT[toggle:duolingo]`
>
> ```dataviewjs
> const p = dv.current();
> const isSunday = moment(p.file.name, "YYYY-MM-DD").day() === 0;
> const steps = Number(p.steps ?? 0);
> const items = [];
> if (!isSunday) items.push(!!p.swim);
> items.push(!!p.walk || steps >= 8000);
> items.push(!!p.duolingo);
> const done = items.filter(Boolean).length;
> const pct = Math.round(done / items.length * 100);
> const stepPct = Math.min(100, Math.round(steps / 8000 * 100));
> const bar = (v, color) => `<div style="background:var(--background-modifier-border);border-radius:6px;height:10px;overflow:hidden"><div style="width:${v}%;height:100%;background:${color};border-radius:6px"></div></div>`;
> dv.el("div",
>   `<div style="margin:4px 0">오늘 달성 <b>${done}/${items.length}</b> (${pct}%)${pct === 100 ? " 🎉" : ""}</div>` +
>   bar(pct, "var(--color-green)") +
>   `<div style="margin:8px 0 4px">걸음 수 <b>${steps.toLocaleString()}</b> / 8,000 (${stepPct}%)</div>` +
>   bar(stepPct, "var(--color-blue)"));
> ```

## 📝 기록

### 🌿 일상
- 

### 🔬 과학수업
- 

### 👨‍👩‍👧 가족
- 

### 🎨 취미
- 
