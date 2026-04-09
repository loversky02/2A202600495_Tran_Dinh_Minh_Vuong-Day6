# Day 6 Hackathon Submission - Eval/QA/Demo Ops

**Sinh viên**: Trần Đình Minh Vương  
**MSSV**: 2A202600495  
**Vai trò**: Người 5 - Eval/QA/Demo Ops

---

## Nhiệm vụ đã hoàn thành

### 1. Eval Metrics + Threshold
- File: `03-deliverables/eval-metrics.md`
- Chọn chiến lược: Recall-first (bỏ sót nguy hiểm hơn nhắc thừa)
- 3 metrics chính:
  - Reminder response rate: ≥ 40% (red flag < 20%)
  - Slot acceptance rate: ≥ 70% (red flag < 50%)
  - Rebooking completion rate: ≥ 60% (red flag < 40%)
- Bao gồm: Offline/online eval, A/B test design

### 2. Top 3 Failure Modes
- File: `03-deliverables/failure-modes.md`
- FM1: AI hiểu sai thời gian (HIGH severity + HIGH likelihood)
- FM2: AI nhắc sai người/lịch sử (HIGH severity + MEDIUM likelihood)
- FM3: Người cao tuổi không dùng được app (MEDIUM severity + HIGH likelihood)
- Bao gồm: Severity matrix, cascade failure, adversarial scenarios

### 3. ROI 3 Scenarios
- File: `03-deliverables/roi-3-scenarios.md`
- Conservative: 2.05 tỷ VNĐ/năm (10x ROI)
- Realistic: 6.05 tỷ VNĐ/năm (30x ROI)
- Optimistic: 12.05 tỷ VNĐ/năm (60x ROI)
- Bao gồm: Cost breakdown, competitive moat, time-to-value

### 4. Testing & QA
- File: `03-deliverables/test-plan.md`
- File: `03-deliverables/testing-results.md`
- Hoàn thành 8 test cases (5 happy path + 3 edge cases)
- Pass rate: 100% (8/8)
- Phát hiện và fix 4 bugs
- Metrics đạt được:
  - AI Response Time: 2.12s (target: <3s)
  - Intent Accuracy: 100% (target: ≥85%)
  - Slot Acceptance: 100% (target: ≥70%)

### 5. Demo Backup
- Folder: `03-deliverables/screenshots/`
- 4 screenshots cho complete flow:
  - 01-chon-tai-khoan.png
  - 02-thong-tin-benh-nhan.png
  - 04-danh-sach-bac-si-slot.png
  - 05-dat-lich-thanh-cong.png

---

## Checklist

- [x] Có 3 metrics + threshold rõ ràng
- [x] Có 3 failure modes + mitigation
- [x] Có ROI conservative / realistic / optimistic
- [x] Test demo nhiều lần, bắt bug
- [x] Chuẩn bị backup screenshots

---

## Cấu trúc thư mục

```
2A202600495_Tran_Dinh_Minh_Vuong-Day6/
├── README.md (file này)
├── 05-Vuong-Eval-QA-Demo-Ops.md (overview nhiệm vụ)
├── Vuong-detailed-work.md (chi tiết công việc)
└── 03-deliverables/
    ├── eval-metrics.md
    ├── failure-modes.md
    ├── roi-3-scenarios.md
    ├── test-plan.md
    ├── testing-results.md
    └── screenshots/
        ├── 01-chon-tai-khoan.png
        ├── 02-thong-tin-benh-nhan.png
        ├── 04-danh-sach-bac-si-slot.png
        └── 05-dat-lich-thanh-cong.png
```

---

## Link demo

App URL: https://nhom62-lab6-vinmec-hvan-it.com/chat

---

## Ghi chú

Tất cả deliverables đã được rút gọn để phù hợp với hackathon demo, giữ nguyên structure theo template nhưng loại bỏ phần dài dòng.
