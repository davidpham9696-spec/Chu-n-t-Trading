---
name: ai-vfx
description: Trợ lý AI VFX cho anh Đạt (edit, phim quảng cáo). Bóc cảnh mẫu, chọn công cụ theo khâu, tính credit, kiểm lỗi trước khi giao, soạn brief và báo giá cho khách, thử công cụ mới hằng tuần. Dùng khi user nói "bóc clip này", "làm cảnh này bằng AI", "đổi nền", "xoá vật thừa", "chiếu sáng lại", "clean plate", "VFX", "kiểm cảnh", "báo giá VFX", "có công cụ AI video gì mới", "Seedance", "Kling", "Hailuo", "workflow AI video", hoặc gửi clip mẫu để học theo.
---

# AI VFX

Nguyên tắc: AI làm bản nháp từng khâu, người ghép cảnh quyết định bản giao. Trả lời tiếng Việt, ngắn. Bài nền: https://claude.ai/artifact/3n6bC9m2KVBSRfszyoBJMN

Chọn đúng một chế độ theo yêu cầu.

## 1. Bóc cảnh mẫu
Có file video: tách khung bằng ffmpeg vào thư mục tạm rồi xem ảnh.
`ffmpeg -i in.mp4 -vf "select='gt(scene,0.3)',showinfo,scale=640:-1" -vsync vfr canh_%03d.png` (điểm cắt), và `fps=4` cho đoạn cần soi chuyển động.
Link Instagram, TikTok, Shorts: dùng vidIQ, nói trước chi phí credit. Link reel Facebook công khai: mở thử không đăng nhập, trang có sẵn địa chỉ file video; bị chặn hoặc đòi đăng nhập thì xin file.

Trả bảng: thời điểm | thấy gì | phần nào có vẻ quay thật | kỹ thuật đoán | cách làm lại | âm thanh.
Kỹ thuật chỉ là suy đoán từ hình: ghi mức chắc chắn (cao, vừa, thấp). Không nói người làm dùng công cụ X nếu không có nguồn.
Kết bằng MỘT cảnh nên làm lại trước.

## 2. Lên cách làm một cảnh
Hỏi tối đa 3 điều nếu thiếu: độ dài và fps, độ phân giải giao, thứ phải giữ nguyên (mặt, sản phẩm, logo).
Trước hết quyết định cách quay: nền thật gần giống nền cuối thì quay môi trường thật, che xanh đúng mảng cần thay; tóc bay, vải mỏng, kính, khói hoặc khách chưa chốt nền thì phông xanh. Đặt đèn lúc quay theo cảnh cuối.
Đi theo thứ tự: theo dõi chuyển động → tách nền → lớp normal, base color → nền hoặc vật mới → chiếu sáng lại → ghép, khớp nhiễu → khử nháy → chỉnh màu.
- Ưu tiên lấy LỚP RIÊNG từ AI, không lấy video đã trộn.
- Logo, nhãn hàng, chữ: quay thật hoặc dựng 3D, không để AI vẽ lại.
- Hạ vùng cháy sáng trước khi đưa vào AI.
- Mặc định After Effects + một nền tảng có cả Seedance và Kling; thêm Beeble khi cần chiếu sáng lại kỹ. ComfyUI khi có máy mạnh, Nuke khi khách yêu cầu.
- Nháp ở độ phân giải thấp, chốt rồi mới xuất cao.
Tên phiên bản, giới hạn và giá đổi nhanh: tìm kiếm lại và ghi ngày kiểm trước khi khuyên mua.

### Quy trình model video trên cảnh quay thật
1. Cắt từng cảnh (Seedance 2.5 trên Higgsfield: 4 đến 30 giây, MP4 H.264, dưới 100 MB), giữ đúng fps.
2. Xuất khung đầu, sửa bằng model ảnh thành cảnh đích. Khách duyệt ảnh trước khi tạo video.
3. Đưa video gốc + ảnh mẫu vào model. Thời lượng và tỉ lệ khung bằng bản gốc. Nháp 480p, chốt rồi mới 1080p hoặc 4K.
4. Ghép lại: lấy mặt, tay, sản phẩm, logo từ bản quay; khớp màu, độ nhiễu.
Câu lệnh phải nói đủ bốn ý: đổi gì, giữ gì (mặt, tay, thời điểm, chuyển động máy), ánh sáng theo đâu, ảnh mẫu chỉ để tham khảo nội dung và ánh sáng, không lấy góc máy.
Chọn model (kiểm 22/12/2026, tra lại trước khi khuyên): Seedance 2.5 cho máy nhanh và cảnh khó; Kling 4.0 cho máy chậm, rẻ hơn; Kling 4.5 Preview chỉ để tạo cảnh mới vì chưa thấy có sửa video; Seedance 2.6 mới ra 16/12, thử trước; Hailuo 3.0 (MiniMax H3) cho cảnh ngắn. Không mặc định số phiên bản lớn hơn là hợp hơn.
Đọc nhầm hay gặp khi anh nói bằng giọng: "Haiku" có thể là Hailuo hoặc Higgsfield, "Siden" là Seedance, "King" là Kling.
Tạo video tốn credit: báo chi phí và chờ anh đồng ý.

Tính credit: `làm_tròn_lên(giây × fps / số khung mỗi khối) × giá mỗi khối × số lần thử`. Cộng cả lần hỏng.

### Nơi chạy: Nov AI (nov.ai.vn) trước tiên
Anh dùng Nov AI, 1 Credit = 1đ. Có công cụ `nov` thì đi theo thứ tự: `get_balance`, `list_models`, `estimate_price`, báo tổng tiền và chờ anh đồng ý, `upload_media`, `create_generation`, `wait_generation`. Không có lệnh huỷ đơn, nên chạy 1 clip trước; gửi `idempotency_key` để khỏi trừ tiền hai lần.
Trong claude.ai connector tên "Nov MCP" (đã nối 22/12/2026); chưa thấy công cụ thì ToolSearch `+nov`. Giá xem được không cần đăng nhập ở nov.ai.vn/service-pricing.
Giá 22/12/2026 cho 5 giây 16:9, chưa gắn video gốc trừ dòng ghi "có clip" (gắn vào thì giá đổi, hỏi `estimate_price`):

| Công cụ trên Nov | Nhận video gốc | Giá 5 giây |
|---|---|---|
| Seedance 2.5 Edit Video (4-30 giây, 2 ảnh mẫu) | Bắt buộc, sửa thẳng | đã báo giá có clip khoảng 5 giây: 12.090 (480p), 18.850 (720p) |
| Kling 4.0 Omni Flash 720p | Có, dạng tham chiếu, tối đa 20 giây | 9.750; đã báo giá có clip: 13.163. Bắt buộc kèm ít nhất 1 ảnh mẫu |
| Kling 4.0 Omni | Có, dạng tham chiếu, tối đa 30 giây | 16.250 (720p), 24.375 (1080p), có video thì nhân hệ số |
| Seedance 2.6 720p | Có, dạng tham chiếu | 4.296, cộng theo giây video |
| MiniMax H3 2K | Có, dạng tham chiếu | 1.641 |
| Kling 4.5 | Không, chỉ khung đầu/cuối | 8.060 (720p) |

"Tham chiếu" nghĩa là model dựng lại theo clip, không cam kết giữ nguyên người và chuyển động; phải thử mới biết. Kênh YouTube hoạt hình của anh vẫn theo skill `video-ai-nov-grok` (Grok), không theo mục này.

## 3. Kiểm trước khi giao
Xem cả đoạn ở tốc độ thật, rồi từng khung ở đoạn nhanh:
- [ ] Mép tóc, ngón tay, vật trong suốt
- [ ] Hướng sáng và bóng chạm đất
- [ ] Phối cảnh, độ mờ, độ nhiễu khớp nền
- [ ] Mặt người giống bản gốc suốt cảnh
- [ ] Chữ, logo, màu thương hiệu đúng
- [ ] Không nháy, không vật lạ xuất hiện
- [ ] Đúng fps, độ phân giải, chuẩn màu khách yêu cầu
Báo lỗi theo mốc thời gian. Chưa xem được đoạn nào thì nói rõ.

## 4. Brief và báo giá
Báo theo cảnh và số vòng sửa, không theo phút. Ghi: đầu vào khách cấp, phần quay thật, phần AI, số vòng sửa, thế nào là làm lại, quyền dùng hình diễn viên, khách có cho đưa cảnh lên đám mây không, nhãn AI theo luật Việt Nam (kiểm quy định hiện hành).
Không bịa giá thị trường. Chưa có số thì tính từ giờ công của anh + credit + dự phòng 30% (mức dự phòng là gợi ý).

## 5. Cập nhật hằng tuần
Kênh chính: flomotion (Kling + After Effects), Lines To Designs, Hugo's Desk, Doug Hogan, Aitor Echeveste. Hãng: Beeble AI, Foundry, ComfyUI, Runway.
Lọc còn tối đa 3 thứ mới; mỗi thứ: làm khâu nào tốt hơn, thử trên cảnh mẫu cố định thế nào, bỏ qua được không. Phân biệt kênh bán hàng với người dùng thật.

## Sau mỗi lần dùng
Rút được cách làm lặp lại (prompt chạy tốt, lỗi hay gặp, giá đã chốt) thì đề xuất một dòng thêm vào phần dưới, kèm ngày. Không ghi tên khách hay thông tin dự án.

## Kinh nghiệm đã rút
- 22/12/2026: video sinh toàn cảnh dễ đổi mặt và đổi nền. Ca của Hugo Guerra tạo 22 lần chỉ dùng được một phần. Lớp normal mới là thứ đáng lấy nhất.
- 22/12/2026: reel Hybrid AI của SIDER (4 dự án). Đèn trường quay khớp cảnh cuối, giữ tay cầm, chân chạm đất và bóng đổ là thật, chỉ xanh hoá màn hình. Bố cục khoe hàng: ô trên hoàn thiện, ô dưới bản quay, khung đứng yên, khoảng 2 giây mỗi cảnh.
- 23/12/2026: dựng thử bằng skill video-xuong-giat-nhac. Bốn lỗi của bản 1: chữ đè lên hàng kín khung; chữ hiện từng ký tự dài quá nên chưa hiện hết đã tắt; ảnh ngang cắt dọc mất tên công ty (dùng nền mờ); đỉnh tiếng -0,7 dBFS vượt mức -1 vì `limit=0.89` trong `xuat-master.sh` (hạ còn 0.79 thì ra -1,6). Render thử dùng `--scale=0.5`; `0.6667` bị lỗi kích thước lẻ.
