# Tiêu chuẩn tạo ticket Jira

Nguồn: hướng dẫn viết ticket Jira của team ("Quy chuẩn viết ticket Jira: hướng dẫn cho trợ lý AI"), áp dụng cho
mọi team và mọi board. Dùng khi viết ticket **mới**.

**Chỉ ticket mới** do flow tạo theo tiêu chuẩn này. Ticket có sẵn (người dùng đưa mã ticket) được dùng nguyên
trạng: không kiểm tra, không cảnh báo, không sửa (tiêu đề, description, Priority, Fix Version).

Ký hiệu: **BẮT BUỘC** = thiếu thì ticket chưa đạt; *Tuỳ chọn* = có thì ghi, không có thì bỏ dòng đó.

---

## 1. Năm nguyên tắc

| # | Nguyên tắc | Hệ quả khi viết |
|---|---|---|
| 1 | Ngắn mà rõ | Ticket ghi lại điều team đã trao đổi, không thay thế việc trao đổi. |
| 2 | Không đoán, không bịa | Thiếu build, số màn, link Notion, thông số… → hỏi lại, hoặc ghi `<cần bổ sung: …>`. Không tự điền, không tự tạo link. |
| 3 | Mỗi ticket một việc | Việc dài hơn một sprint → đề xuất tách. |
| 4 | Tiếng Việt, giữ thuật ngữ team | RV, IV, LD, GD, Beta, UAT… giữ nguyên, không dịch. |
| 5 | Không ghi estimate | Người làm tự estimate sau. |

## 2. Loại ticket

Flow chỉ dùng **Story** và **Bug**. **Không bao giờ dùng Task.**

| Nội dung | Loại |
|---|---|
| Tính năng, nội dung mới, việc kỹ thuật / hỗ trợ (setup, config, tool, nâng cấp SDK…) | Story |
| Hành vi sai so với thiết kế hoặc kết quả mong đợi | Bug |
| Góp ý / đề xuất cần làm | Story |
| Góp ý / ghi chú chỉ để lưu ý | Comment vào ticket liên quan |

Góp ý, đề xuất **không bao giờ** tạo dưới loại Bug.

## 3. Tiêu đề (Summary)

Tiêu đề ticket mới **tối đa 150 ký tự** (tiêu đề được dùng làm commit message). Dài hơn → rút gọn, không cắt cụt
giữa chừng.

### 3.1 Story

```
[Bộ phận] Là <ai>, tôi muốn <điều gì>, để <lợi ích gì>
```

| Vế | Quy tắc |
|---|---|
| `[Bộ phận]` | BẮT BUỘC, **đúng một** tag: team thực hiện việc này, team nào cũng được (Dev, GD, Art, QC, UI, Sound…). Chính tả: viết tắt thì viết hoa toàn bộ (`[GD]`, `[QC]`, `[UI]`), từ thường thì viết hoa chữ đầu (`[Dev]`, `[Art]`, `[Sound]`). Không thêm tag nào khác trong ngoặc vuông (không mảng, không tên tính năng, không tên Epic). `[DEV]`, `[dev]`, `[Gd]`, `[IOS]`, `[Dev][UI]` là sai. |
| `Là <ai>` | Người **hưởng lợi**, không phải người viết (người viết đã có ở Reporter). Mặc định "người chơi"; chọn theo bảng 3.2. |
| `tôi muốn <điều gì>` | Điều người đó làm được / nhìn thấy, **không** phải cách làm kỹ thuật. Tên nhánh git được tạo từ vế này, nên viết ngắn gọn, cụ thể. |
| `để <lợi ích gì>` | BẮT BUỘC. Là giá trị mang lại; không viết "để xong việc", không lặp lại vế 2. |

Việc kỹ thuật thuần vẫn đủ 3 vế, "ai" là bộ phận hưởng lợi. Ví dụ: `[Dev] Là QC, tôi muốn có build tự động mỗi
đêm, để có bản test mới mỗi sáng`.

### 3.2 Bảng chọn "Là <ai>"

| Nội dung story | Là |
|---|---|
| Tính năng, UI, gameplay, phần thưởng, level, sự kiện… người chơi thấy hoặc dùng | người chơi |
| Tutorial, onboarding, màn đầu | người chơi mới |
| IAP, gói ưu đãi, VIP | người chơi trả phí |
| Tích hợp SDK, tracking, log, ads mediation | team UA / team Data / PO |
| Tool nội bộ, remote config, cheat/debug | GD / QC (người dùng tool đó) |
| Tối ưu, sửa crash, hiệu năng | người chơi |

Nội dung mơ hồ (vd: log khi mua gói là cho team Data hay PO?): chọn theo bảng và nêu lý do ngắn; không chắc thì
đưa **2 phương án** để người viết chọn, không tự quyết.

### 3.3 Bug

```
Hiện tượng + ở đâu (+ điều kiện nếu cần)
```

**Không** có tag ngoặc vuông, **không** dạng user story, không bắt đầu bằng "Sửa lỗi…". Ví dụ: `Xem RV lần 2 ở
Lucky Spin bị thay bằng IV khi bật bid floor`, `Không đăng nhập được bằng Google trên Android 14`.

### 3.4 Cấm với mọi loại

Tiêu đề chung chung: "Fix bug", "Update UI", "Lỗi game"…

## 4. Description

Viết bằng **Jira wiki markup** để dán thẳng: `*đậm*`, `# danh sách số`, `* gạch đầu dòng`, `{{code}}`.
Dòng *Tuỳ chọn* không có nội dung thì bỏ hẳn dòng đó.

### 4.1 Story

```
*Bối cảnh:* <thông tin giúp hiểu story>                         (Tuỳ chọn)

*Yêu cầu:*                                                      (BẮT BUỘC)
* <yêu cầu 1>
* <yêu cầu 2>

*Tiêu chí hoàn thành (AC):*                                     (BẮT BUỘC)
# <Khi/Nếu … thì …, kiểm tra được>
# <…>

*Notion:* <link trang Notion | Không>                           (BẮT BUỘC có dòng)
*Thiết kế / Tài liệu khác:* <Figma, file config, mockup>         (Tuỳ chọn)
*Ngoài phạm vi:* <những gì không làm trong ticket này>           (Tuỳ chọn)
```

Quy tắc AC:
- BẮT BUỘC có, không giới hạn số lượng; mỗi ý **test được**; đủ để biết story xong hay chưa.
- Viết dạng checklist; dùng Given/When/Then khi logic phức tạp.
- Xong luồng chính thì cân nhắc thêm trường hợp biên / lỗi (gợi ý, không bắt buộc).
- Quá khoảng **7–8 AC** → đề xuất tách story.
- Không dùng từ mơ hồ ("mượt", "nhanh", "đẹp") → thay bằng con số / tiêu chí cụ thể.

Quy tắc Notion:
- GD mô tả đầy đủ tính năng trên Notion; Description chỉ tóm tắt Yêu cầu + AC.
- Story có thiết kế của GD → **bắt buộc link Notion**. Không có trang Notion → ghi `*Notion:* Không`.
- Người dùng chưa đưa link → hỏi; không tự tạo link.

### 4.2 Bug

```
*Build:* <version (build number)> - <Alpha/Beta/Release> - <Android/iOS, thiết bị>   (BẮT BUỘC)
*Điều kiện trước:* <tài khoản, cấu hình, tiến độ cần có | Không>                     (BẮT BUỘC có dòng)

*Các bước:*                                                                           (BẮT BUỘC)
# <bước 1>
# <bước 2>

*Thực tế:* <điều đang xảy ra>                                                         (BẮT BUỘC)
*Mong đợi:* <điều đúng ra phải xảy ra, theo thiết kế nào nếu có>                     (BẮT BUỘC)

*Tần suất:* <Luôn luôn | Thỉnh thoảng (x/10 lần) | Một lần>                          (BẮT BUỘC)
*Bằng chứng:* <ảnh, video, log đính kèm>                                              (BẮT BUỘC)
```

- Các bước phải đủ để **người khác làm lại được**.
- Phải có **cả** Thực tế và Mong đợi.
- Bằng chứng BẮT BUỘC; người dùng chưa có → ghi `*Bằng chứng:* <cần bổ sung: ảnh / video / log>`, không bỏ dòng.
- Mức độ lỗi **không** ghi trong Description — gợi ý ở trường Priority (mục 5.1).

## 5. Các trường Jira khác

### 5.1 Priority (Bug mới)

Khi tạo Bug mới, AI **gợi ý** một mức theo bảng (kèm lý do ngắn) và hỏi người dùng chọn. Người dùng không biết →
không đặt (Jira dùng mức mặc định). Story và ticket có sẵn: không đụng tới Priority.

| Priority | Khi nào |
|---|---|
| Blocker | Lỗi chặn hoàn toàn, không chơi / test tiếp được |
| Critical | Crash, mất dữ liệu |
| High | Sai dữ liệu hoặc sai luồng so với thiết kế |
| Medium | Có thể ảnh hưởng tiến độ |
| Low | Lỗi nhỏ hoặc dễ né |

### 5.2 Fix Version

Chỉ ticket mới, tự gợi ý theo sprint:
1. Ticket được đưa vào sprint → xem các ticket trong sprint đó, đếm Fix Version của chúng (chỉ tính phiên bản
   **chưa phát hành, chưa lưu trữ** của project), gợi ý phiên bản được dùng nhiều nhất.
2. Ticket để ở backlog → bỏ qua, không đặt Fix Version.
3. Nhiều phiên bản hoà nhau ở vị trí cao nhất → hỏi người dùng chọn một trong số đó (hoặc bỏ qua).
4. Không có phiên bản nào / không có quyền xem / Jira không cho đặt trường này → bỏ qua, kèm ghi chú.

Fix Version **không bao giờ** làm việc tạo ticket thất bại; đặt không được sau khi ticket đã tạo thì chỉ ghi chú,
không tạo lại ticket.

### 5.3 Không ghi

Estimate (Original Estimate, Story Points…) — người làm tự điền sau.

### 5.4 Các trường còn lại

Epic, Labels, Components, Sprint, người được giao (assignee)…: tiêu chuẩn này không quy định, giữ nguyên cách flow
đang xử lý.

## 6. Quy trình khi làm việc với người dùng

1. Người dùng đưa nội dung thô (ghi chú họp, tin nhắn, mô tả lỗi, thay đổi code) → xác định loại ticket → điền vào
   mẫu.
2. Thiếu thông tin bắt buộc → **hỏi một lần cho đủ**, ngắn gọn (vd: "Build nào? Android hay iOS? Mong đợi là gì?
   Có ảnh / video không? Link Notion?"). Người dùng muốn viết luôn → để `<cần bổ sung: …>`.
3. Nội dung có nhiều việc → đề xuất tách thành nhiều Story, liệt kê tiêu đề từng ticket.
4. Trả kết quả theo thứ tự:
   1. Loại ticket
   2. Tiêu đề
   3. Description (trong khối code để copy)
   4. Priority gợi ý (nếu là Bug)
   5. Fix Version gợi ý (nếu ticket vào sprint)
   6. Các mục checklist còn thiếu

## 7. Checklist tự rà

**Chung**
- [ ] Đúng loại: Story / Bug; không Task; góp ý không tạo dưới loại Bug.
- [ ] Tiêu đề tối đa 150 ký tự.
- [ ] Đủ nhỏ để xong trong một sprint.
- [ ] Vào sprint: đã gợi ý Fix Version theo mục 5.2 (không có thì bỏ qua, có ghi chú).
- [ ] Không có estimate; không có thông tin tự bịa (chỗ thiếu ghi `<cần bổ sung: …>`).
- [ ] Không có từ mơ hồ ("mượt", "nhanh", "đẹp").

**Story**
- [ ] Tiêu đề có đúng một tag bộ phận, đúng chính tả (`[Dev]`, `[GD]`, `[Art]`, `[QC]`…), không tag nào khác.
- [ ] Tiêu đề đủ 3 vế: Là <người hưởng lợi>, tôi muốn <điều gì>, để <lợi ích>.
- [ ] Có Yêu cầu; có AC test được (≤ ~7–8 ý, nhiều hơn thì đề xuất tách).
- [ ] Có dòng Notion (link, hoặc "Không"); story có thiết kế GD thì phải là link.

**Bug**
- [ ] Tiêu đề không tag, không dạng user story, nêu hiện tượng + ở đâu.
- [ ] Có Build, Điều kiện trước, Các bước (làm lại được), Thực tế, Mong đợi, Tần suất, Bằng chứng.
- [ ] Đã gợi ý Priority và hỏi người dùng; không ghi mức độ trong Description.

## 8. Ví dụ

### Story

Chưa đạt: `[DEV] Setup deeplink để mở thẳng app khi có sẵn app trên máy`, mô tả trống
(sai chữ hoa tag, không phải user story, thiếu AC và Notion).

```
Loại: Story
Tiêu đề: [Dev] Là người chơi đã cài game, tôi muốn bấm link chia sẻ/quảng cáo là vào thẳng game, để không phải qua store và không bị rơi giữa chừng
Fix Version gợi ý: 1.50.0 (dùng nhiều nhất trong sprint)

*Bối cảnh:* Hiện bấm link luôn mở store kể cả khi máy đã cài game.

*Yêu cầu:*
* Hỗ trợ Android (App Links) và iOS (Universal Links)
* Link có tham số màn hoặc sự kiện thì mở đúng màn hình đó

*Tiêu chí hoàn thành (AC):*
# Máy đã cài game: bấm link thì mở game, không qua store
# Máy chưa cài: bấm link thì mở trang store của game
# Link có tham số {{event=lucky_spin}} thì vào thẳng Lucky Spin
# Game đang chạy nền: bấm link thì chuyển đúng màn hình, không crash

*Notion:* <cần bổ sung: link trang Notion tính năng Deeplink>
```

Story của team khác, cùng mẫu: `[Art] Là người chơi, tôi muốn thấy icon nhân vật mới, để nhận ra nhân vật dễ
hơn`, `[Sound] Là người chơi, tôi muốn nghe nhạc nền riêng ở màn Boss, để thấy trận đánh căng thẳng hơn`.

### Bug

Chưa đạt: `[IOS] Game bị giật lag khi start màn chơi`, mô tả trống
(có tag, không định lượng, thiếu build / các bước / thực tế / mong đợi / bằng chứng).

```
Loại: Bug
Tiêu đề: Giật lag 2–3 giây khi bắt đầu màn chơi trên iOS
Priority gợi ý: Medium

*Build:* 1.49.0(249003001) - Beta - iOS, iPhone 11 (iOS 17.5)
*Điều kiện trước:* Không

*Các bước:*
# Mở game, vào màn bất kỳ từ M1000 trở lên
# Bấm Play

*Thực tế:* Màn hình đứng 2–3 giây ngay khi vào màn, FPS tụt dưới 10
*Mong đợi:* Vào màn không khựng, FPS ổn định từ 30 trở lên như bản Android
*Tần suất:* Luôn luôn (10/10)
*Bằng chứng:* video đính kèm, log profiler
```

(Chi tiết trong ví dụ chỉ để minh hoạ.)
