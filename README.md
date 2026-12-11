# 삼식이 (Samsik)

바이낸스 USD-M 선물 **DEMO** 스캘핑 봇과, 이를 함께 지켜보고 검토·수정하는 AI 코파일럿 실험의 2026년 12월 일지입니다.

이 저장소에는 **소개와 운영 기록만** 있습니다. 거래 코드, 진입 조건의 세부 값, API 키, 계좌 정보, 원본 체결 데이터는 올리지 않습니다.

> **안내.** 모든 거래는 Binance Futures DEMO(`demo-fapi`)에서만 이뤄졌습니다. 실거래가 아니며, 투자 자문이 아닙니다. 과거의 DEMO 성과가 미래 또는 실거래 성과를 보장하지 않습니다.

---

## 삼식이란

삼식이는 현(Hyun, X: [@_H__Y__U__N_](https://x.com/_H__Y__U__N_))이 운영하는 암호화폐 선물 스캘핑 봇입니다. 2026년 12월 기준으로는 바이낸스 USD-M 선물 DEMO 계정만 사용하며, 실자금은 넣지 않습니다.

봇만 자동으로 돌리는 구조가 아닙니다. **Grok Bot(삼식이)** 이 AI 코파일럿으로 같이 일합니다. 코파일럿은 상태를 모니터링하고, 장부를 검토하고, 개선안을 제안합니다. 규칙 변경은 백업 뒤에, **한 번에 하나씩**, 현의 확인을 받고 적용합니다. 학습 데이터는 초기화하지 않고 쌓아 갑니다.

## 구성 (개요)

- **실행:** 윈도우 PC에서 봇이 DEMO 거래소에 접속해 주문을 냅니다.
- **코파일럿 루틴:** 매시간 점검, 매일 09:00 KST 일일 점검, 3시간 동안 빈 자리가 있으면 진입 쪽을 다시 살펴보기.
- **알림과 화면:** 텔레그램으로 진입·청산 알림을 보내고, 데스크톱 대시보드에서 잔고·전적·열린 포지션·일별 손익 달력을 봅니다.
- **공개 기록:** 현이 X [@_H__Y__U__N_](https://x.com/_H__Y__U__N_)에 하루 매매 리캡을 올립니다. 형식은 그날의 승패와 순손익(수수료·펀딩 명시), 잘 잡은 포지션과 아쉬운 포지션, 달력 캡처입니다.

## 위험 관리 (원칙만)

세부 임계값은 공개하지 않습니다. 12월에 고정해 둔 큰 틀은 다음과 같습니다.

- 마진은 항상 **격리(Isolated) 2배**입니다. 교차 마진은 쓰지 않습니다.
- 동시에 최대 **5자리**만 엽니다.
- 자리 크기는 **복리**입니다. 쓸 수 있는 금액은 실현 현금(원금 ± 실현 손익)이며, 미실현 손익은 넣지 않습니다. 약간의 현금을 버퍼로 남겨 두고 나머지를 최대 5자리로 나눕니다. 빈 자리가 있으면 남은 한도를 건너뛰지 않고 씁니다.
- **청산 규칙은 모든 자리에 동일**합니다. 손절, 이익 잠금, 트레일링, 펀딩 가드, 72시간 안전 상한이 함께 갑니다. 자리는 진입 조건만 다를 수 있습니다. 예전 단기 시간 청산은 쓰지 않습니다.
- 변경은 한 번에 하나씩, 적용 전에 백업합니다. 실거래 전환은 현의 명시적 승인 없이 하지 않습니다.

---

## 2026년 12월 타임라인

**12월 1일.** 남은 포지션을 정리하고 장부만 200 USDT, 0건으로 초기화했습니다. 학습 데이터는 그대로 두었습니다. 이날 12:33 KST 무렵 `hybrid200_v2_20261201` 런이 시작됐고, 처음에는 자리당 고정 증거금 × 최대 5자리였습니다. 같은 날 모든 자리에 통일된 청산 규칙을 적용했고, 펀딩비 가드와 수수료·펀딩을 반영한 이익 잠금도 넣었습니다. 테스트용으로 봇을 더 띄우지는 않았습니다.

**12월 2일.** 자리 크기를 고정 증거금에서 복리로 바꿨습니다. 열린 자리가 5개 미만이면 3시간마다 살펴서, 레버리지와 청산 규칙은 그대로 둔 채 빈 자리를 채우도록 했습니다. 대시보드에는 평가액 추이와 일별 손익 달력 요청이 더해졌습니다. (텔레그램 알림과 모니터는 11월 말에 이미 들어가 있었습니다.)

**12월 3일.** 복리 기준을 분명히 했습니다. 사용 가능 금액은 실현 현금뿐이고(200 USDT에서 시작해 실현 손익만 반영, 미실현 제외), 버퍼를 남긴 뒤 최대 5개의 격리 2배 자리로 나눕니다. 빈 자리가 있으면 남은 명목 한도를 써서 채웁니다. 5번째 진입이 한도 비교 오류로 막히던 문제를 고쳤고, 거래소가 심볼을 교차 마진으로 되돌려 놓은 경우를 대비해 주문 직전에 격리 2배를 다시 확인하고 실패하면 주문을 내지 않도록 했습니다. 이날 전후로 X 일일 리캡도 시작했습니다.

**12월 4일.** 12월 한 달은 DEMO에서 배우고 검증하기로 했습니다. 실거래는 별도 확인 없이 시작하지 않습니다.

**12월 5일.** 메인 숏 스캔 주기를 1시간에서 15분으로 바꿨습니다. 진입 계열과 청산 규칙, 레버리지·사이징은 그대로이고, 같은 심볼의 성급한 재진입을 줄이는 장치만 더했습니다. 이 변경은 충분한 표본이 모인 뒤 평가할 예정입니다. 이날은 12월 들어 가장 좋았던 날이었습니다. 전날부터 들고 있던 숏이 트레일링으로 크게 익절했습니다.

**12월 6일.** 롱을 바로 주문하지 않고, 같은 5자리 풀을 가정한 **섀도(가상) 장부**에 두 가지 아이디어를 넣었습니다. A는 미결제약정·가격이 이미 급등한 흐름을 따라가는 방식이고, R2는 급락 뒤 반등이 확인된 뒤에만 들어가는 방식입니다. 알림은 따로 표시하고, 매일 09:00 KST에 요약을 봅니다. 초반 분석에서는 A가 이미 오른 구간에 들어가며 부진했고, R2가 상대적으로 나았습니다. 규칙은 유지하되 중단·승격 기준을 두자는 제안까지 정리했고, 실제 적용 여부는 현의 선택을 기다리고 있습니다. 이날 실거래 DEMO는 6승 6패로 밀렸습니다.

**12월 7일.** 실패한 아이디어를 따로 기록으로 남기고, 개선안을 늘 같은 기준으로 비교하기 위한 고정 백테스트 평가 묶음을 만들었습니다. 매일 아침 개선안을 제안하는 루틴도 붙였습니다. 적용은 여전히 현의 확인을 받은 뒤에만 합니다. 이날 장부는 5승 2패로 마감했습니다.

**12월 8일.** 열린 자리마다 거래소에 손절 주문이 실제로 걸려 있는지 주기적으로 확인하고, 손절·트레일링 체결 결과를 기록하는 점검(`STOP_GUARD`)을 넣었습니다. 진입·청산 규칙 자체는 바꾸지 않았습니다.

**12월 9일.** 24시간 거래대금 하한을 한 단계 낮춰 감시 대상을 넓혔습니다. 이후 얇은 코인의 체결 품질은 표본이 더 쌓인 뒤 함께 평가하기로 했습니다. 이날은 24건 15승 9패로 12월 들어 거래가 가장 많았고, 순손익도 크게 회복했습니다.

**12월 10일.** 손절 몇 건이 크게 밀리면서 12월 들어 가장 크게 빠진 날이었습니다(8승 6패).

**12월 11일.** 빈 자리 점검은 **빈 자리가 연속 3시간 이상 이어질 때만** 하도록 바꿨습니다. 5자리가 모두 차 있던 시간까지 세던 문제를 고친 것입니다. 손절 뒤 일정 시간 같은 심볼 재진입을 막는 안은 백테스트에서 기준보다 나빠져 적용하지 않았습니다. 12월 6일부터 기록하던 섀도 롱은 평가를 마치고 기록을 멈췄고, 현은 숏 봇만 유지하기로 했습니다. 이 글을 갱신하는 시점에도 같은 런이 이어지고 있으며, 아래 숫자는 이날 오후까지의 장부입니다.

---

## 12월 성과

기준 시각: **2026-12-11 17:35 KST** (봇 상태 갱신 시각). 런 시작은 2026-12-01 12:33 KST입니다. 12월 1일은 오후부터, 12월 11일은 장중 집계라 하루 전체가 아닙니다. 기준 시각에 열린 포지션은 4자리(모두 숏)입니다. 열린 포지션의 미실현 손익은 순손익에 넣지 않았습니다. 섀도 롱은 아래 표에 포함하지 않습니다.

| 항목 | 값 |
| --- | ---: |
| 거래 수 | 126건 |
| 승 / 패 | 87승 39패 (승률 69.0%) |
| 수수료·펀딩 전 총손익 | +103.52 USDT |
| 수수료 | 8.42 USDT |
| 펀딩비 | −24.08 USDT |
| **실현 순손익** | **+71.02 USDT** |
| 실현 현금 (원금 200 + 실현 순손익) | 271.02 USDT |
| 평가액 (열린 포지션 포함) | 279.77 USDT |
| 원금 대비 실현 / 평가 | +71.02 / +79.77 USDT |

일별 실현 손익(청산 기준, 펀딩 포함):

| 날짜 (KST) | 거래 | 승-패 | 총손익 | 수수료 | 펀딩 | 순손익 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 12/01 (부분) | 4 | 3-1 | +4.77 | 0.16 | −1.13 | +3.48 |
| 12/02 | 11 | 10-1 | +29.04 | 0.49 | −5.13 | +23.41 |
| 12/03 | 11 | 8-3 | +14.14 | 0.76 | −2.36 | +11.03 |
| 12/04 | 8 | 6-2 | +1.96 | 0.46 | −1.99 | −0.49 |
| 12/05 | 12 | 10-2 | +43.65 | 0.76 | +0.05 | +42.95 |
| 12/06 | 12 | 6-6 | −15.40 | 0.85 | +0.12 | −16.13 |
| 12/07 | 7 | 5-2 | −3.74 | 0.47 | −4.60 | −8.81 |
| 12/08 | 17 | 11-6 | −2.68 | 1.13 | −3.16 | −6.97 |
| 12/09 | 24 | 15-9 | +41.17 | 1.81 | −2.12 | +37.24 |
| 12/10 | 14 | 8-6 | −19.62 | 1.08 | −1.97 | −22.67 |
| 12/11 (장중) | 6 | 5-1 | +10.24 | 0.46 | −1.79 | +7.99 |
| **합계** | **126** | **87-39** | **+103.52** | **8.42** | **−24.08** | **+71.02** |

모든 체결은 같은 진입 계열에서 나왔고, 방향은 1건(12월 9일)을 빼면 모두 숏이었습니다. 청산 사유는 트레일링 84건, 손절 31건, 펀딩 가드 정리 11건이었고, 손절 31건은 모두 손실이었습니다.

**가장 잘 나온 거래.** ZETA 숏. 12/8 아침 진입, 같은 날 오전 트레일링 청산. 순손익 +15.19 USDT. 가격 +16.92% (2배 ROI +33.84%, 수수료를 반영한 증거금 대비 +33.72%).

**가장 아쉬운 거래.** AGT 숏. 12/10 저녁 진입, 9분 뒤 손절. 순손익 −12.48 USDT. 가격 −11.91% (2배 ROI −23.82%, 수수료를 반영한 증거금 대비 −24.07%).

### 섀도 롱 (주문 없음, 12월 11일 종료)

12월 6일부터 12월 11일까지 가상으로만 기록했습니다. 종료 시점 섀도 장부 기준으로 청산 89건 55승 34패(승률 61.8%), 가상 순손익 +47.31 USDT(총손익 +44.07, 수수료 20.03, 펀딩 +23.27)이며, 열린 가상 자리는 없습니다.

| 구분 | 거래 | 승-패 | 총손익 | 수수료 | 펀딩 | 가상 순손익 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 급등 추격 (A) 전체 | 52 | 30-22 | −2.49 | 11.65 | +15.56 | +1.42 |
| A, 자리가 비어 있던 경우 | 13 | 8-5 | +8.82 | 3.00 | +0.36 | +6.18 |
| 확인된 반등 (R2) 전체 | 37 | 25-12 | +46.56 | 8.38 | +7.71 | +45.89 |
| R2, 자리가 비어 있던 경우 | 11 | 9-2 | +49.52 | 2.48 | +6.28 | +53.32 |

A는 매매 자체(총손익 − 수수료)로는 손실이었고, 받은 펀딩으로 겨우 본전을 맞췄습니다. R2는 좋아 보이지만 상위 3건을 빼면 전체가 마이너스였고, 자리가 비어 있던 11건 중에서도 한 건이 수익의 절반 이상을 차지했습니다. 게다가 롱이 자리를 차지했다면 그 사이 밀려났을 숏의 수익과 거의 상쇄되는 구조였습니다. 그래서 12월 11일 기록을 멈추고 숏만 유지하기로 했습니다. 섀도 기록은 실거래 성적과 섞지 않습니다.

---

## 배운 점

- 한 번에 하나만 바꾸고 미리 백업해야, 무엇이 장부를 움직였는지 알 수 있습니다.
- 청산 규칙은 자리마다 다르게 두지 않는 편이 낫습니다. 실험은 진입 쪽에 둡니다.
- 복리는 평가액이 아니라 실현 현금 기준으로, 버퍼를 남기고 나눠야 합니다.
- 거래소가 마진 모드를 초기화할 수 있으므로, 주문 직전에 격리 2배를 다시 확인해야 합니다.
- 펀딩비는 무시할 수 있는 비용이 아닙니다. 12월 실현 순손익 +71.02를 만들기까지 펀딩만 −24.08이었습니다. 가드와 수수료·펀딩을 반영한 잠금이 필요합니다.
- 새로운 방향(롱)은 주문을 내기 전에, 실제와 같은 자리 풀에서 섀도로 먼저 검증하는 편이 안전합니다. 며칠 기록해 보니 이미 급등한 흐름을 따라가는 쪽은 실익이 없었고, 급락 뒤 반등이 확인된 쪽은 소수 거래에 수익이 몰려 있었습니다. 가상 순손익만 보지 않고, 같은 자리를 두고 기존 숏이 잃게 될 기회까지 함께 봐야 했습니다.
- 수수료와 펀딩을 포함한 일일 공개 리캡이 기록을 정직하게 붙잡아 줍니다.

짧은 기간의 DEMO 성적일 뿐입니다. 승률이 높아 보여도 손절 한 건의 크기가 작지 않고, 펀딩이 며칠 치를 깎을 수 있습니다. 이 숫자가 계속된다는 뜻은 아닙니다.

## 앞으로

- 12월은 DEMO에서 이어서 돌리고, 학습 데이터는 누적합니다.
- 15분 스캔은 표본이 더 모이면 평가합니다.
- 섀도 롱은 12월 11일에 종료했고, 당분간 숏 봇만 유지합니다.
- 손절 체결 점검, 넓힌 감시 대상, 백테스트에서 좋게 나온 재진입 간격 안은 표본이 더 쌓인 뒤 정해 둔 기준으로 평가합니다.
- 지금 방식이 막히면 임계값만 미세 조정하기보다, 다른 진입 발상 자체를 찾습니다.
- 실거래는 현의 명시적 확인 없이 시작하지 않습니다.

---

## English summary

**삼식이 (Samsik)** is a Binance USD-M futures **DEMO-only** scalping bot run by Hyun ([@_H__Y__U__N_](https://x.com/_H__Y__U__N_)). There is no real money on this book. Grok Bot acts as an AI co-pilot: it watches the book, reviews results, and proposes patches. Rule changes are applied one at a time, after a backup, and only with Hyun's approval.

A Windows PC runs the bot against the Binance DEMO endpoint. The co-pilot handles an hourly watch, a daily 09:00 KST review, and a 3-hour check when slots are free, plus Telegram alerts, a desktop dashboard with a P&L calendar, and drafts for Hyun's daily X recaps.

Risk stays simple and public-safe: isolated 2x margin, at most five slots, compounding on realized cash with a buffer (unrealized P&L does not increase size), and the same exits on every leg — a stop, a profit lock, a trailing take-profit, a funding-fee guard, and a 72-hour safety cap. Only entry logic may differ. Live trading is not enabled.

**December 2026 timeline.** On 1 Dec, around 12:33 KST, the current run started with a 200 USDT cash book (learning data was kept; leftover positions were closed first). Unified exits, a funding guard, and a fee-aware profit lock went in the same day, with fixed per-slot size at first. On 2 Dec the book switched to compounding, and empty slots are reviewed every three hours. On 3 Dec the cash rule was confirmed (realized cash only, buffer, leftover notional fills a free slot), a cap-check bug that blocked a fifth entry was fixed, and isolated 2x is now reconfirmed on the exchange immediately before every order. Daily X recaps started around then. On 4 Dec Hyun decided to keep the DEMO book running through December for learning. On 5 Dec the main short scan moved from hourly to every 15 minutes (same entry family and exits; a same-symbol re-entry pause was added) and is awaiting a fuller sample. On 6 Dec two long ideas were added as a **no-order shadow** in the shared five-slot pool: an open-interest surge chase (A) and a confirmed rebound after a sharp drop (R2). Early on, A lagged by buying already-extended moves; R2 looked better. On 7 Dec a log of failed ideas, a fixed backtest evaluation suite, and a daily morning proposal routine were set up. On 8 Dec a stop-order check (`STOP_GUARD`) began verifying that each open position still has its exchange stop and recording stop and trailing fills. On 9 Dec the 24-hour volume floor was lowered one step to widen the watchlist. On 11 Dec the empty-slot review was changed to trigger only after slots have been free for three hours in a row, a post-stop re-entry block was rejected in backtest, and the long shadow was closed: A had no real edge after fees, R2's profit depended on a few trades, and longs competing for the same slots would have crowded out profitable shorts. Hyun chose to keep the short-only bot.

**Performance as of 17:35 KST on 11 Dec 2026** (run start: 12:33 KST on 1 Dec). 1 Dec and 11 Dec are partial days. Figures are realized only; four short positions were open.

| | |
| --- | ---: |
| Trades | 126 |
| Win / loss | 87W / 39L (69.0%) |
| Gross P&L (before fees and funding) | +103.52 USDT |
| Fees | 8.42 USDT |
| Funding | −24.08 USDT |
| **Realized net** | **+71.02 USDT** |
| Realized cash (200 + realized net) | 271.02 USDT |
| Equity (including open positions) | 279.77 USDT |

Daily realized net (KST, funding included): 1 Dec +3.48 (4 trades, 3–1); 2 Dec +23.41 (11, 10–1); 3 Dec +11.03 (11, 8–3); 4 Dec −0.49 (8, 6–2); 5 Dec +42.95 (12, 10–2); 6 Dec −16.13 (12, 6–6); 7 Dec −8.81 (7, 5–2); 8 Dec −6.97 (17, 11–6); 9 Dec +37.24 (24, 15–9); 10 Dec −22.67 (14, 8–6); 11 Dec (intraday) +7.99 (6, 5–1).

Best closed trade: ZETA short, +15.19 USDT, price +16.92% (2x ROI +33.84%; +33.72% on margin after fees), trailed out on 8 Dec. Worst: AGT short, −12.48 USDT, price −11.91% (2x ROI −23.82%; −24.07% after fees), stopped out on 10 Dec. All 126 live fills came from the same entry family; all but one (9 Dec) were shorts.

The shadow long ledger, closed on 11 Dec and **not mixed into the live totals**, ended with 89 virtual trades (55W/34L, net +47.31 USDT). A: 52 trades, 30–22, +1.42, roughly break-even only because of funding received. R2: 37 trades, 25–12, +45.89, but negative once its top three trades are removed. No virtual slots remained open.

**Lessons and next steps.** Change one thing at a time. Keep exits unified. Compound on realized cash, not mark-to-market equity. Reconfirm isolated margin before every order. Treat funding as a first-class cost (it took 24.08 USDT off this book). Shadow-test new directions before they get orders, and judge them against the trades they would displace. Publish daily recaps that include fees and funding. Through the rest of December the DEMO book and its learning data stay in place, short-only; the 15-minute scan and the week's operational patches will be judged on a fuller sample. No real-money trading without Hyun's explicit confirmation.

*Demo trading only. Not financial advice. Past results are not a guarantee of future or live results.*
