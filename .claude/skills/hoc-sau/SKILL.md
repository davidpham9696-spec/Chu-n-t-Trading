---
name: hoc-sau
description: Học sâu một chủ đề bất kỳ cho Đạt — nghiên cứu có nguồn, giải thích kiểu Feynman (cơ chế trước, thuật ngữ sau, ví dụ đời thường), rồi dựng trang HTML trực quan có sơ đồ, ví dụ minh họa và ảnh thật có nguồn. Dùng khi user nói "học sâu", "giải thích cho tôi", "tôi muốn hiểu", "dạy tôi về", "X hoạt động thế nào", hoặc gõ /hoc-sau <chủ đề>. Gộp 3 skill: research (nghiên cứu), feynman-technique (giải thích), visual-explainer (trực quan).
---

# Học sâu (hoc-sau)

Mục tiêu: sau 10–15 phút đọc, Đạt **hiểu được cơ chế**, **tự giải thích lại được**, và **biết áp dụng vào việc thật** (trading, kinh doanh, nội dung). Không phải để đọc cho biết.

Viết tiếng Việt, xưng "tôi", gọi user là "anh". Ngắn, rõ, không văn AI, không khen sáo rỗng.

## Bước 0 — Chốt phạm vi (tối đa 2 câu hỏi, chỉ khi thật cần)

Nếu chủ đề rộng hoặc mơ hồ, hỏi nhanh bằng AskUserQuestion:
- Anh đang ở mức nào: mới nghe / biết sơ / dùng rồi muốn hiểu sâu?
- Học để làm gì: hiểu chung / áp dụng vào trading / làm nội dung / ra quyết định?

Đủ rõ thì làm luôn, không hỏi.

## Bước 1 — Nghiên cứu (chọn mức theo chủ đề)

| Mức | Khi nào | Cách làm |
|---|---|---|
| **Nhanh** (mặc định) | Khái niệm phổ biến, ổn định | 3–6 lượt WebSearch/WebFetch, lấy 3–5 nguồn tốt |
| **Sâu** | Chủ đề mới, gây tranh cãi, cần so sánh nhiều phương án, hoặc user nói "nghiên cứu kỹ" | Dùng skill `research` → `research-deep` → `research-report` |

Quy tắc nguồn:
- Ưu tiên: tài liệu gốc, sách/giáo trình, trang chính thức, bài nghiên cứu, chuyên gia có tên tuổi.
- Tách rõ **Sự thật / Suy luận / Ý kiến**. Chỗ nào các nguồn mâu thuẫn thì nói ra.
- Không bịa số liệu. Không chắc thì ghi "chưa kiểm chứng".
- Không đưa thông tin nhạy cảm của user (tên khách, tài khoản, số dư) vào từ khóa tìm kiếm.

## Bước 2 — Giải thích kiểu Feynman

Áp dụng skill `feynman-technique` (đọc `SKILL.md` của nó khi cần chi tiết). Tóm tắt luật:

1. **Cơ chế trước, tên gọi sau.** Kể "chuyện gì xảy ra, vì sao" bằng lời thường, rồi mới gắn thuật ngữ.
2. **Một phép so sánh đời thường, có nói giới hạn** ("giống như… nhưng khác ở chỗ…").
3. **Thang 3 bậc:** câu 1 dòng → giải thích cho người mới → chi tiết cho người muốn đào sâu.
4. **Ví dụ cụ thể có số liệu**, ưu tiên ví dụ gần với Đạt (vàng XAUUSD, trading, kinh doanh nhỏ, nội dung mạng xã hội) khi hợp lý.
5. **Lầm tưởng phổ biến** — 2–3 cái, sửa bằng cơ chế.

## Bước 3 — Dựng trang trực quan

Dùng skill `visual-explainer` để tạo 1 trang HTML. Cấu trúc trang:

1. **Tóm tắt 1 câu** + "Sau trang này anh sẽ hiểu được…"
2. **Sơ đồ cơ chế** (luồng/khối/chu trình) — hình là xương sống, chữ là chú thích.
3. **Giải thích Feynman** theo thang 3 bậc.
4. **Ví dụ minh họa có số** (bảng hoặc hình từng bước; dùng animation khi là quá trình/diễn biến).
5. **Ảnh thực tế** (nếu chủ đề có hình ảnh thật: sản phẩm, máy móc, biểu đồ thật, nơi chốn): chỉ dùng ảnh tìm được trên web **có dẫn link nguồn ngay dưới ảnh**; không có ảnh đáng tin thì bỏ, không bịa.
6. **Lầm tưởng vs Sự thật** (bảng 2 cột).
7. **Áp dụng thực tế**: 3–5 việc làm được ngay / checklist.
8. **Tự kiểm tra**: 3–5 câu hỏi, đáp án ẩn (bấm để xem).
9. **Nguồn tham khảo** có link.

Chọn `data-register` là `paper` (mặc định cho bài học), `blueprint` (kỹ thuật), `editorial` hoặc `instrument`. Render theo hướng dẫn trong `visual-explainer/SKILL.md` (`node .claude/skills/visual-explainer/kit/render.mjs <ten>.src.html`).
Lưu file vào `hoc-tap/<YYYY-MM-DD>-<chu-de-khong-dau>.html` trong repo. **Luôn publish file `.html` đã render (KHÔNG phải `.src.html`) bằng Artifact** và đưa link `claude.ai/artifact/...` cho user — user không đọc code, chỉ bấm link để xem.

## Bước 4 — Trả lời trong chat (ngắn)

- 3–5 dòng tóm ý chính.
- Link/đường dẫn trang.
- Gợi ý 1 bước tiếp: "Anh thử tự giải thích lại X bằng 3 câu, tôi chấm" hoặc chủ đề nên học tiếp.

## Chế độ nhanh

User nói "nhanh", "tóm tắt thôi", hoặc câu hỏi nhỏ → bỏ Bước 3, chỉ trả lời Feynman ngắn trong chat (thang 3 bậc + 1 ví dụ + nguồn). Tiết kiệm token.

## Kiểm tra trước khi gửi

- [ ] Có sơ đồ cơ chế, không chỉ chữ
- [ ] Có ít nhất 1 ví dụ có số cụ thể
- [ ] Có phép so sánh + giới hạn của nó
- [ ] Mọi số liệu/ảnh đều có nguồn
- [ ] Tách sự thật / suy luận / ý kiến
- [ ] Có phần áp dụng + câu hỏi tự kiểm tra
- [ ] Chủ đề trading: không phím lệnh, có disclaimer ngắn

## Sắp xếp thư viện (bắt buộc sau mỗi bài)

- `<title>` của bài: `Học · <Chủ đề ngắn>` để các bài đứng cạnh nhau trong mục Artifacts.
- Thư viện có **ba nhánh**: `<section data-nhanh="dmc">` (tài liệu, kiến thức của DMC và của thầy; ghi tên DMC, không ghi Chuẩn Đạt Trading), `<section data-nhanh="media">` (edit, motion, sound design, VFX, AI video, marketing) và `<section data-nhanh="chung">` (mọi bài tự học khác). Bài mới mặc định vào nhánh **chung**, bài về media vào nhánh **media**; chỉ vào nhánh DMC khi user nói rõ là tài liệu DMC. Cập nhật số đếm trên nút tab.
- Thêm 1 dòng vào artifact Thư viện https://claude.ai/artifact/EqWjhzc72UGy1qfFwYDDb5 (bản đang chạy là bản gốc, repo không giữ file này) (đúng nhóm chủ đề: Trading / Công cụ AI / Kinh doanh / Khác; tạo nhóm mới nếu cần), gồm tên bài, ngày, 1 dòng mô tả, link artifact, và `data-k` là từ khóa tiếng Việt không/có dấu.
- Nhiều phiên cùng sửa thư viện: đọc artifact ngay trước khi sửa, sửa trên bản mới nhất, đăng lại bằng tham số `url`, rồi nhắc user link mục lục.

## Khi bài học dành cho nhân viên hoặc người khác (có kiểm tra)

- Đọc tài liệu đã soạn trước (Claude Docs, Drive, slide) để nối tiếp, không làm trùng.
- Làm **hai trang riêng**: trang học (gửi được) và trang chấm (giữ riêng). Đáp án, tiêu chí chấm **không bao giờ** nằm trong trang học, vì ai mở trang cũng xem được mã nguồn. Repo này công khai: không commit trang chấm.
- Người ngoài tổ chức Claude không lưu được bài lên trang. Cho họ làm trên máy, bấm chép bài nộp gửi Zalo; người dạy dán vào trang chấm (có `db`, chỉ chủ đọc).
- Hỏi hoặc suy ra **trình độ thật** trước. Người đã có nghề thì không dạy lại nghề, vào thẳng phần tối ưu bằng AI.
- Bài tập là **sản phẩm**: clip, file skill, ảnh chụp màn hình. Không làm bộ câu trắc nghiệm.
- Cuối khóa cho làm một việc tại chỗ để biết học viên làm được thật.

## Hình là chính (anh Đạt chốt 23/12/2026)

- Bài về media, đồ họa, video: khoảng 80% hình và video, 20% chữ. Mở mỗi phần bằng hình, chữ chỉ là chú thích. Không viết đoạn dài.
- Lấy hình từ project thật của anh trước: Drive (slide, Bộ skill Media), các artifact portfolio (`img/`, `vid/`). Không dùng hình của khách khi bản đó chưa công bố.
- Chạy thật quy trình một lần rồi chụp từng bước, kể cả bản lỗi. Cặp trước/sau từ lỗi thật dạy tốt hơn hình vẽ.
- Kiểu trình bày hợp: video bấm xem, thanh kéo so trước/sau, bật tắt vùng an toàn, bảng cắt có hình nhỏ, câu "Nói với Claude Code" có nút chép.
- Đăng hình, video thành file đi kèm trang. Repo này công khai: không commit hình của khách hay của công ty khác.
- Lời nói của anh qua micro hay bị nghe sai: "test" có thể là "text", "cọt" có thể là "quay". Đọc theo ý cả câu.
