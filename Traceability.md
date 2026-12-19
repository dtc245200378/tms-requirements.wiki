# Traceability Matrix — TMS

| REQ ID | NEED | FEAT | UC | SUPL | Status | Milestone |
|--------|------|------|----|------|--------|-----------|
| #6 | NEED-01 | — | — | — | Backlog | Phase 1 — MVP |
| #7 | NEED-02 | — | — | — | Backlog | Phase 2 — Enhanced |
| #1 | NEED-01 | FEAT-01 | — | — | Backlog | Phase 1 — MVP |
| #8 | NEED-01 | FEAT-02 | — | — | Backlog | Phase 1 — MVP |
| #9 | NEED-01 | FEAT-04 | — | — | Backlog | Phase 1 — MVP |
| #2 | NEED-01 | FEAT-01 | UC-DK-01 | — | Backlog | Phase 1 — MVP |
| #3 | NEED-01 | FEAT-01 | UC-DK-02 | — | Backlog | Phase 1 — MVP |
| #4 | NEED-02 | FEAT-01 | UC-DK-03 | — | Backlog | Phase 2 — Enhanced |
| #5 | NEED-01 | FEAT-01, FEAT-02 | — | SUPL-P-01 | Backlog | Phase 1 — MVP |

## Quy tắc truy vết
- Mỗi `FEAT` liên kết tới `NEED` cha và chứa Task List trỏ đến các `UC` con.
- Mỗi `UC` chứa `FEAT ID:` liên kết về `FEAT` cha (được kiểm tra tự động hàng tuần bởi workflow `Check Traceability`).
- Mỗi `SUPL` ghi rõ nhãn `non-functional` + nhãn `FURPS-*` và liên kết về các `FEAT` liên quan.