# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Lê Hoàng Sơn
- MSSV: 2A202603662
- Lớp: L3 · Track 2
- Repo bài nộp: https://github.com/Son0709/K5-L3L4-Track2-DAY19-LeHoangSon-2A202603662-Lakehouse-AI-Data
- Commit được nộp: a010aef
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.10, Windows 11, numpy 2.5.4, pytest 8.4.2

## 2. Tóm tắt cách làm

- **Ghim phiên bản (M1):** sau khi nạp corpus v1, tôi ghi `run_manifest.json` ghim `snapshot_id` cùng model, dimension, prompt và index. Sau đó corpus được cập nhật lên v2. Tôi đọc lại manifest từ đĩa và dùng `snapshot_id` đó để đọc snapshot cũ. Kết quả là đọc được 1.5% ở snapshot cũ và 2.0% ở latest, còn con trỏ snapshot hiện tại vẫn là v2, nên time travel không làm rollback bảng.
- **Đọc trực tiếp và qua catalog (M2):** đọc theo đường dẫn metadata chỉ đọc được và bị chặn ghi. Muốn ghi phải đi qua catalog, và catalog tạo snapshot mới.
- **Xóa logic và xóa vật lý (M3):** tôi tách thành ba bước độc lập là `logical_delete`, `expire_snapshots` và `remove_orphan_files`, rồi kiểm tra bằng `Path.exists()` sau từng bước. Chunk thu hồi biến mất khỏi latest ngay sau delete, nhưng snapshot cũ và file vật lý vẫn còn. Chỉ sau khi chạy cả expire lẫn dọn orphan thì file mới bị xóa.
- **Nhúng lại theo nội dung (M4):** mỗi vector được khóa theo `(chunk_hash, model_id, dimension)`. Chunk nào đã có khóa thì được dùng lại, chỉ chunk có nội dung hoặc cấu hình mới mới gọi embedder. Các hàng cũ được giữ nguyên nên vector 64d và 128d tồn tại song song khi chuyển chiều.
- **Cắt tỉa phân vùng (M5):** mỗi kho được ghi thành một file riêng. Khi lọc theo `HN-CG`, engine chỉ cần quét 1 trong 4 file nhờ tóm tắt phân vùng trong manifest.
- **Stretch S1:** nâng bảng từ v2 lên v3, xóa một chunk và quan sát file sidecar mô phỏng deletion vector. Snapshot cũ đọc 8 dòng, snapshot mới 7 dòng.

## 3. Kết quả và bằng chứng

Code: [`lab/src/template.py`](../../lab/src/template.py). Log trong [`lab/results`](../../lab/results). Mỗi milestone có một commit riêng. Mỗi log có hai bản: `-q` (lệnh chuẩn trong SUBMISSION.md) và `-v` (liệt kê từng test, dùng để đối chiếu từng milestone).

Lệnh đã chạy, đều sau `python lab/tools/check_frozen.py` báo FROZEN OK (17/17):

```bash
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"                       # pytest-core.txt: 8 passed, 2 deselected
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q       # pytest-edge.txt: 20 passed
python lab/tools/test_lab.py lab/tests/autograder -q -m stretch                             # pytest-stretch.txt: 2 passed
```

### M1 — Time Travel và Run Manifest

- Commit: `84c8038`. Hàm: `build_run_manifest`, `run_time_travel_proof`.
- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` (2 passed).
- Quan sát: `historical_cod_text` (snapshot v1) chứa `1.5%`, `latest_cod_text` (v2) chứa `2.0%`; `current_snapshot_after_time_travel == snap_v2`, `read_did_not_rollback == True`; có 8 `chunk_hash` ở snapshot cũ.
- Manifest thật: [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json) ghim `snapshot_id` 1001, `Qwen3-Embedding-0.6B-LocalZeroKey`, 64 chiều, `ops-assistant-v2.3`, `cosine-mrl64-v1`.
- Log: `lab/results/pytest-core.txt`, `lab/results/pytest-core-verbose.txt`.

### M2 — Direct Path và Catalog

- Commit: `31f266c`. Hàm: `run_direct_vs_catalog_drill`.
- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` (1 passed).
- Quan sát: `DirectPathTableReader` đọc 8 dòng, `write_rows` bị `PermissionError` (`direct_write_blocked == True`). Ghi qua catalog thêm chunk `CHUNK-EXTRA-05A` (do tôi tự tạo) thì có 9 dòng và snapshot tăng.
- Log: `lab/results/pytest-core.txt`, `lab/results/pytest-core-verbose.txt`.

### M3 — Delete-But-Still-There

- Commit: `511ed72`. Hàm: `run_delete_but_still_there_drill`.
- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` (2 passed).
- Quan sát theo ba pha:

| Sau bước | Latest có chunk | Snapshot cũ đọc được | File vật lý còn |
|---|---|---|---|
| `logical_delete` | Không | Có | Có |
| `expire_snapshots(keep_last=1)` | Không | Không (`KeyError`) | Có |
| `remove_orphan_files` | Không | Không | Không |

- `removed_orphan_files` có ít nhất 1 file. Chunk thu hồi `CHUNK-RECALL-01` được append trong một commit riêng để nằm ở file dữ liệu riêng.
- Log: `lab/results/pytest-core.txt`, `lab/results/pytest-core-verbose.txt`.

### M4 — Hash-Keyed Incremental Re-Embed

- Commit: `4a7569a`. Hàm: `reembed_incremental`.
- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` (2 passed).
- Quan sát: số lần gọi embedder là 8 (v1, 64d), 2 (v2 chỉ đổi `CHUNK-COD-01A` và `01B`), 8 (cutover 128d). Tổng 18 hàng, có cả 64d và 128d.
- Log: `lab/results/pytest-core.txt`, `lab/results/pytest-core-verbose.txt`.

### M5 — Partition Pruning

- Commit: `b582c49`. Hàm: `run_partition_pruning_drill`.
- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` (1 passed).
- Quan sát: bảng `bucket(4, depot_id)` + `truncate(2, region)`, mỗi kho một file (4 file). Lọc `HN` + `HN-CG`: quét 1 file, bỏ qua 3 file, trả `CHUNK-COD-01A`, `CHUNK-COD-01B`.
- Log: `lab/results/pytest-core.txt`, `lab/results/pytest-core-verbose.txt`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- Commit: `1df0c42`. Hàm: `run_v2_to_v3_upgrade_drill`. Đã làm.
- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` (2 passed).
- Quan sát: snapshot v2 đọc 8 dòng, snapshot v3 đọc 7 dòng (xóa `CHUNK-SLA-04B`), các dòng đều có `_row_id`, có sidecar JSON `puffin/dv-*.json` mô phỏng deletion vector (không phải file Puffin chuẩn).
- Log: `lab/results/pytest-stretch.txt`, `lab/results/pytest-stretch-verbose.txt`.
- Điểm +5 ghi riêng ngoài 100 điểm core.

## 4. Quyết định kỹ thuật

Quyết định kỹ thuật ảnh hưởng nhiều nhất đến kết quả của tôi nằm ở reembed_incremental (M4). Tôi khởi tạo danh sách kết quả bằng list(existing_embeddings) chứ không bắt đầu từ danh sách rỗng, rồi chỉ thêm hàng mới cho những chunk có khóa (chunk_hash, model_id, dimension) chưa tồn tại.

Nhờ vậy ở lượt cutover từ 64d lên 128d, hàm gọi embedder 8 lần cho 128d nhưng vẫn giữ nguyên 10 hàng 64d trước đó, tổng cộng 18 hàng. Nếu bắt đầu từ danh sách rỗng, kết quả chỉ còn 8 hàng 128d, vector 64d bị mất và không còn cách quay lại index cũ khi cần rollback.

Đánh đổi là dữ liệu vector tăng dần theo mỗi lần đổi model hoặc chiều, và các hàng của nội dung cũ (ví dụ chính sách COD v1) vẫn nằm lại. Trong bài này đó là điều có chủ đích để hai cấu hình sống song song. Ở production, cần có chính sách dọn vector cũ sau khi cutover ổn định và lưu vector trong bảng có phiên bản, chứ không phải list trong bộ nhớ như ở đây. Embedder của bài chỉ là test double dựa trên hash nên số lần gọi chỉ để kiểm đếm, không phản ánh chất lượng embedding thật.

## 5. Khó khăn và cách xử lý

Bài không gặp lỗi test hay lỗi engine nào. Các khó khăn thật gặp phải đều là chỗ đề không nêu rõ hoặc do quy trình làm việc:

1. **M2 thiếu dữ liệu cho chunk thứ 9.** Đề yêu cầu "ghi thêm một chunk qua catalog" nhưng thư mục `raw-data` không có sẵn chunk bổ sung. Tôi tự tạo chunk `CHUNK-EXTRA-05A` với đủ các trường như chunk v1 (`doc_id`, `depot_id`, `region`, `chunk_hash`...). Kiểm tra lại: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` đạt, `catalog_count_after_write == 9` và snapshot tăng.
2. **M5 khác kiểu dữ liệu giữa engine và đề.** `explain_pruning` trả về `matched_rows` (cả dòng dữ liệu) chứ không phải `chunk_id`, trong khi test cần `matched_chunk_ids` đã sắp xếp. Tôi lấy `chunk_id` từ từng dòng rồi `sorted(...)`. Kiểm tra lại: kết quả là `["CHUNK-COD-01A", "CHUNK-COD-01B"]`, test m5 đạt.
3. **Lẫn code của hai milestone khi commit.** Tôi làm xong M2 trong `template.py` khi M1 chưa được push, nên file chứa cả hai milestone trong khi cần commit riêng từng phần. Cách xử lý: gỡ phần M2 khỏi file, chạy lại `check_frozen.py` và test m1 để chắc chỉ còn M1, push M1, rồi viết lại M2. Kiểm tra lại: `git diff` chỉ còn phần M1 ở lần commit đó.

## 6. Tự đánh giá và sử dụng AI

- Đối chiếu rubric: M1 (25), M2 (10), M3 (25), M4 (25), M5 (15), tổng 100. Cả 8 test core đạt; M1, M3, M4 đạt đầy đủ.
- Công cụ AI: Claude Code (VS Code extension), dùng để hỗ trợ cài đặt các hàm TODO trong `template.py`, chạy lệnh test/lưu log. Phần kiểm chứng: `check_frozen.py` báo FROZEN OK (17/17), chạy autograder và test biên, đối chiếu kết quả với tiêu chí trong RUBRIC.md.
- Phần tôi tự làm/kiểm: Tự commit, push từng milestone và quyết định lưu thêm log `-v` để có bằng chứng từng test; Đã đọc lại code các hàm trong `template.py` và đối chiếu với `lakehouse_engine.py`

## 7. Tài liệu tham khảo

- Tài liệu trong repo: `docs/student_guide.md`, `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/RULES.md`, `docs/SUBMISSION.md`, `lab/src/lakehouse_engine.py` (đọc API).
- Công cụ AI: Claude Code, như đã nêu ở mục 6.
