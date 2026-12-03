# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Trọng Hướng (`NguyenTrongHuong`)
- MSSV: `2A202603607`
- Lớp: `K5-L3L4-Track2`
- Repo bài nộp: `https://github.com/trongjhuongwr/K5-L3L4-Track2-DAY19-NguyenTrongHuong-2A202603607-Lakehouse-AI-Data`
- Commit được nộp: Nhánh `main` (hoàn thiện code M1–M5 + S1 tại `31ee29d`, log kiểm thử tại `65d9f1a`, hoàn tất báo cáo ở commit cuối trên `main`)
- Python, hệ điều hành và phiên bản dependency thực tế:
  - Hệ điều hành: `Windows-11-10.0.26300-SP0`
  - Python: `3.12.13` (trong `.venv` tại root repo)
  - Dependency: `numpy==2.0.2`, `pytest==8.4.2`

## 2. Tóm tắt cách làm

Trong Lab 19, toàn bộ 7 TODO (`TODO 1–6` phần Core và `TODO 7` phần Stretch S1) đã được hoàn thiện trong [`lab/src/template.py`](../../lab/src/template.py) (giữ nguyên tên hàm, chữ ký hàm và giữ nguyên toàn bộ 17 tệp khóa trong `FROZEN.sha256`):

- **Time Travel & Run Manifest (M1):** Thiết kế `build_run_manifest` để ghim bộ tham số tái lập (`run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`) và lưu xuống `run_manifest.json` tại snapshot v1 (`1001`). Sau khi cập nhật bảng lên v2 (`1002`), đọc ngược `run_manifest.json` để truy xuất đúng dữ liệu lịch sử qua `table.read_rows(snapshot_id=...)` mà không làm thay đổi `current_snapshot_id`.
- **Control Plane (M2):** Tách biệt đường đọc trực tiếp `DirectPathTableReader` (chỉ đọc từ `metadata_path`, ném `PermissionError` khi gọi `write_rows`) với `LocalIcebergCatalog` (quản lý con trỏ atomic CAS khi append dữ liệu mới).
- **Xóa logic và xóa vật lý (M3):** Nạp `CHUNK-RECALL-01` trong một commit riêng để quan sát đầy đủ 3 bước: `logical_delete` ẩn dòng khỏi `latest` nhưng giữ nguyên ở snapshot cũ và file vật lý; `expire_snapshots(keep_last=1)` loại snapshot cũ khỏi metadata nhưng file vẫn còn; chỉ khi chạy `remove_orphan_files()` thì tệp dữ liệu không còn được snapshot nào tham chiếu mới bị xóa khỏi đĩa.
- **Incremental Re-Embed theo Hash (M4):** Trong `reembed_incremental`, dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để bỏ qua các chunk không đổi khi cập nhật v2 và giữ toàn bộ các hàng vector cũ trong `output = list(existing_embeddings)` để hai chiều `64d` và `128d` cùng tồn tại song song khi cutover.
- **Partition Pruning (M5):** Tạo bảng phân vùng `bucket(4, depot_id)` và `truncate(2, region)`, ghi 8 chunk theo 4 nhóm `depot_id` thành 4 tệp riêng biệt, và kiểm tra kế hoạch lọc `explain_pruning(region_prefix="HN", depot_id="HN-CG")`.
- **Nâng cấp v2 → v3 (Stretch S1):** Nâng `format-version` từ `2` lên `3` qua `upgrade_to_v3()`, thực hiện `logical_delete(["CHUNK-SLA-04B"])` để engine sinh sidecar JSON mô phỏng Deletion Vector trong `puffin/dv-*.json`, đồng thời đọc xuyên suốt cả snapshot v2 (8 dòng) và v3 (7 dòng) với `_row_id`.

**Giới hạn mô phỏng của bài:** Engine `LocalIcebergCatalog`/`LocalIcebergTable` dùng định dạng JSON/JSONL trên filesystem cục bộ kết hợp khóa writer cục bộ và `os.replace`, không phải hệ thống Iceberg Parquet/Avro hay REST Catalog phân tán; sidecar `puffin/dv-*.json` là JSON mô phỏng Deletion Vector chứ không phải tệp Puffin nhị phân chuẩn; `bucket_transform` dùng MD5 thay cho Murmur3; và `DeterministicMrlEmbedder` là test double tạo vector xác định từ hash token để đếm số lần gọi chứ không tải model Qwen hay đo chất lượng truy hồi ngữ nghĩa.

## 3. Kết quả và bằng chứng

- Mã nguồn bài làm: [`lab/src/template.py`](../../lab/src/template.py)
- Bằng chứng kiểm thử và manifest đã lưu:
  - [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected in 1.46s`)
  - [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt) (`20 passed in 5.43s`)
  - [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected in 0.68s`)
  - [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)
- Kiểm tra toàn vẹn tệp khóa: `python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`
- Kiểm tra nội dung gói bài (`lab/tests/test_content_scope.py` cùng `test_edge_cases.py` và `test_frozen.py`): `25 passed in 6.95s`.

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2/2 test M1 đạt trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)) và kiểm tra trực tiếp [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json).
- **Hành vi & số liệu quan sát được:**
  - `run_manifest.json` ghim `run_id = "run-20261202-1610-001"`, `table = "logix.policy_chunks"`, `snapshot_id = 1001`, `model_id = "Qwen3-Embedding-0.6B-LocalZeroKey"`, `dimension = 64`, `prompt_version = "ops-assistant-v2.3"`, `index_version = "cosine-mrl64-v1"`.
  - Tại `snap_v1 = 1001`, đọc `CHUNK-COD-01A` thu được nội dung v1 chứa `1.5%` (`"...Phi dich vu COD ap dung la 1.5% gia tri don hang..."`) cùng đủ `8` `historical_chunk_hashes`.
  - Sau khi cập nhật v2 lên `snap_v2 = 1002`, đọc bản mới nhất thu được nội dung v2 chứa `2.0%` (`"...Phi dich vu COD cap nhat thanh 2.0% gia tri don hang..."`).
  - `current_snapshot_after_time_travel == 1002` và `read_did_not_rollback == True`, chứng minh thao tác Time Travel đọc snapshot cũ (`1001`) không làm rollback trạng thái hiện tại (`1002`).

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test M2 đạt trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & số liệu quan sát được:**
  - `DirectPathTableReader(table.metadata_path)` đọc được `direct_read_count = 8` dòng từ v1.
  - Khi gọi `direct_reader.write_rows(...)`, engine từ chối bằng `PermissionError`, ghi nhận `direct_write_blocked = True`.
  - Khi mở bảng qua `catalog.load_table("logix.policy_chunks")` và append thêm `CHUNK-EXTRA-01`, catalog commit atomic thành công: `catalog_count_after_write = 9`, `catalog_snapshot_advanced = True`.

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2/2 test M3 đạt trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & số liệu quan sát được:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest = False`, nhưng đọc qua Time Travel tại `snap_before_delete` vẫn có `present_in_prior_snapshot = True`, và tệp dữ liệu vật lý trên đĩa vẫn còn (`physical_file_exists_after_delete = True`).
  - Sau `expire_snapshots(keep_last=1)`: truy vấn qua `table.read_rows(snapshot_id=snap_before_delete)` ném `KeyError` (`prior_snapshot_readable_after_expire = False`), nhưng tệp vật lý vẫn chưa bị xóa (`physical_file_exists_after_expire_before_orphan = True`).
  - Sau `remove_orphan_files()`: trả về `removed_orphan_files` gồm tệp dữ liệu của `CHUNK-RECALL-01` (ví dụ `["data/part-4843a14cd4.jsonl"]` trong lượt chạy kiểm tra) và `physical_file_exists_after_orphan_cleanup = False`.

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2/2 test M4 đạt trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & số liệu quan sát được:**
  - Pha 1 (nhúng v1 ở `64d`): `initial_embed_calls = 8`.
  - Pha 2 (cập nhật v2 ở `64d`): `incremental_embed_calls = 2` (chỉ nhúng lại 2 chunk thuộc `POL-COD-01` có `chunk_hash` thay đổi, 6 chunk còn lại được tái sử dụng từ khóa `(chunk_hash, model_id, dimension)`).
  - Pha 3 (cutover lên `128d`): `cutover_dim128_calls = 8`.
  - Tổng số bản ghi trong kết quả: `total_embedding_rows = 18` (`8 + 2 + 8`) và `has_both_dim64_and_dim128 = True`.

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test M5 đạt trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & số liệu quan sát được:**
  - Bảng phân vùng với `partition_spec={"depot_buckets": 4, "region_truncate": 2}` khi ghi 4 nhóm `depot_id` (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`) tạo `total_files = 4`.
  - Khi chạy `explain_pruning(region_prefix="HN", depot_id="HN-CG")`: `files_scanned = 1`, `files_pruned = 3` (bỏ qua 3 tệp không khớp ở tầng manifest, thỏa `>= 2`) và trả về chính xác `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m stretch` (2/2 test stretch đạt trong [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)).
- **Hành vi & số liệu quan sát được:**
  - `upgrade_to_v3()` nâng `format_version_after_upgrade = 3` và bật row lineage (`_row_id`).
  - `logical_delete(["CHUNK-SLA-04B"])` sinh tệp sidecar JSON mô phỏng deletion vector trong thư mục `puffin/` (`puffin_dv_created = True`).
  - Đọc snapshot v2 trước khi xóa được `v2_snapshot_count = 8` dòng, snapshot v3 sau khi xóa được `v3_snapshot_count = 7` dòng (chênh đúng 1 dòng), toàn bộ đều có `_row_id` (`row_ids_present = True`).

## 4. Quyết định kỹ thuật

- **Tách riêng commit cho `CHUNK-RECALL-01` ở M3 và tách 4 lần `append_rows` theo `depot_id` ở M5:**
  - *Đầu vào / đầu ra:* Ở M3, tách commit giúp `CHUNK-RECALL-01` nằm trong một tệp `data/part-*.jsonl` độc lập, từ đó quan sát rõ sự khác biệt giữa 3 giai đoạn: ẩn khỏi snapshot mới (vẫn còn snapshot cũ và tệp vật lý), hết hạn snapshot cũ (không đọc được snapshot cũ nhưng tệp vẫn còn), và dọn tệp mồ côi. Ở M5, ghi tách theo `depot_id` giúp mỗi manifest entry mang partition summary riêng biệt cho phép manifest-level pruning loại bỏ 3/4 tệp.
  - *Đánh đổi:* Ghi nhiều commit nhỏ làm tăng số lượng manifest và tệp nhỏ trên đĩa; trong hệ thống production, cần kết hợp tác vụ compaction định kỳ (nhưng phải tuân thủ chu kỳ expire/orphan cleanup).
- **Bảo toàn toàn bộ `existing_embeddings` trong `reembed_incremental` (M4):**
  - *Đầu vào / đầu ra:* Nhận danh sách vector hiện có và danh sách chunk hiện hành, trả về danh sách hợp nhất giữ nguyên mọi dòng cũ và chỉ nối thêm vector cho cặp `(chunk_hash, model_id, dimension)` chưa từng xuất hiện.
  - *Đánh đổi:* Tốn thêm dung lượng lưu trữ trong giai đoạn chuyển tiếp vì tồn tại song song cả vector `64d` và `128d`, nhưng đổi lại tránh được downtime khi cutover index sang dimension/model mới và giữ nguyên khả năng tái lập cho các snapshot cũ.
- **Phân biệt mô phỏng với hệ thống Production:**
  - Trong production (như Iceberg + REST Catalog + DuckDB/Spark), metadata và manifest dùng Avro/JSON, dữ liệu dùng Parquet, Deletion Vector dùng Puffin nhị phân với Roaring Bitmap, partition bucket dùng Murmur3-32-x86, và concurrency control diễn ra qua REST endpoint (`updateTable` HTTP POST) thay vì file lock cục bộ (`msvcrt`/`fcntl`) và `os.replace`.

## 5. Khó khăn và cách xử lý

- **Lỗi biên dịch `numpy==2.0.2` khi tạo `.venv` mặc định bằng Python 3.13 trên Windows:**
  - *Hiện tượng:* Lệnh `python` mặc định trỏ tới Microsoft Store stub, còn `py -3.13` chưa có wheel dựng sẵn cho `numpy==2.0.2` trên Windows nên `pip` tải mã nguồn `numpy-2.0.2.tar.gz` để biên dịch và bị treo ở bước chuẩn bị metadata.
  - *Cách xử lý:* Hủy tác vụ cũ, xóa `.venv` 3.13 và tạo lại `.venv` từ bản `Python 3.12.13` đã có sẵn trên máy. Với Python 3.12, `pip` tải trực tiếp wheel `numpy-2.0.2-cp312-cp312-win_amd64.whl` và `pytest-8.4.2`, cài đặt hoàn tất sạch sẽ; sau đó kiểm chứng lại bằng `check_frozen.py` và toàn bộ bộ test.

## 6. Tự đánh giá và sử dụng AI

### Tự đánh giá đối chiếu `docs/RUBRIC.md`

| Tiêu chí | Điểm tối đa | Tự đánh giá | Bằng chứng kiểm chứng |
|---|---:|---:|---|
| CP1 / M1 — Time Travel & Run Manifest | 25 | 25/25 | 2/2 test M1 đạt; [`run_manifest.json`](../../lab/results/run_manifest.json) |
| CP2 / M2 — Direct Path & Catalog | 10 | 10/10 | 1/1 test M2 đạt |
| CP3 / M3 — Delete-But-Still-There | 25 | 25/25 | 2/2 test M3 đạt |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed | 25 | 25/25 | 2/2 test M4 đạt |
| CP5 / M5 — Partition Pruning | 15 | 15/15 | 1/1 test M5 đạt |
| **Tổng điểm chính (Core)** | **100** | **100/100** | [`pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed`) |
| S1 — Stretch v2→v3 | +5 | +5/5 | [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed`) |

- Đạt điều kiện bắt buộc: tổng điểm core dự kiến `100/100` (≥ 75) và 3 milestone trọng tâm M1, M3, M4 đều đạt đầy đủ tiêu chí; không chỉnh sửa bất kỳ tệp nào trong `FROZEN.sha256` (`20 passed` ở `pytest-edge.txt`, `25 passed` khi chạy kèm `test_content_scope.py`).

### Sử dụng AI và tự kiểm chứng

- **Công cụ AI đã dùng:** Antigravity AI Assistant.
- **Mục đích sử dụng:** Phân tích cấu trúc repo và hợp đồng hàm trong `lakehouse_engine.py`, hỗ trợ triển khai mã cho `TODO 1–7` trong `lab/src/template.py`, xử lý sự cố cài `numpy==2.0.2` trên Python 3.13 bằng cách chuyển sang `.venv` Python 3.12, và tổng hợp số liệu chạy thật vào khung báo cáo.
- **Cách tự kiểm chứng:** Tất cả hành vi, số liệu và trạng thái đều được chạy kiểm chứng trực tiếp trên máy trong `.venv` bằng `python lab/tools/check_frozen.py`, `python lab/src/template.py`, `test_lab.py` cho core (`8 passed`), edge/frozen (`20 passed`), content scope (`5 passed`), stretch (`2 passed`), và xuất `run_manifest.json` từ lượt chạy thật của `run_time_travel_proof`; tôi đã đọc lại mã nguồn và hiểu rõ từng cơ chế để giải thích trực tiếp khi vấn đáp.

## 7. Tài liệu tham khảo

- Tài liệu nội bộ trong repo: `README.md`, `docs/RULES.md`, `docs/RUBRIC.md`, `docs/CHECKPOINTS.md`, `docs/exercises.md`, `docs/student_guide.md`, `docs/SUBMISSION.md`, `docs/references/README.md`.
- Không sử dụng nguồn dữ liệu bên ngoài để thay thế dữ liệu của bài.
