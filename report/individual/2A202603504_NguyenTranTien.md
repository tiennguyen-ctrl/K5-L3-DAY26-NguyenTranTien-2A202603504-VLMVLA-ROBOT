# Báo cáo Day 26 · VLA có người giám sát · Nhánh Robot

- Họ tên: Nguyen Tran Tien
- MSSV: 2A202603504
- Repo: https://github.com/tiennguyen-ctrl/K5-L3-DAY26-NguyenTranTien-2A202603504-VLMVLA-ROBOT

Lấy số đo từ `src/robot/results.json` và `src/robot/results/*.csv`. Mọi kết quả là mô phỏng (2D numpy và MuJoCo Panda). Khi so sánh, ghi rõ **metric** (tới đích/5, va chạm/5, takeover/lần, `min_clearance`) và **điều kiện** (τ, biên, thiết kế guard, `handback`, đích có dời không, split tuning/eval). Mỗi thí nghiệm chỉ chạy một lần (`attempt` = 1), không chạy lại sau khi xem số eval. Mẫu nhỏ (5 seed mỗi split), nên mọi chênh lệch dưới đây là xu hướng, không phải kết luận thống kê.

## 0. Dự đoán so với kết quả

Cột dự đoán là tóm tắt, nguyên văn nằm trong `results.json`.

| TN | Dự đoán (tóm tắt) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | Hạ τ làm takeover/lần tăng và lỗi lọt giảm; drift bị τ chặn, spike không; ở τ = 0,01 takeover nhiều hơn hẳn và có thể không giảm thêm va chạm | Tuning: takeover/lần 0,40 → 1,40, va chạm 2 → 1 ở τ = 0,01; lỗi lọt 0,00 ở mọi τ | Đúng một phần | Takeover tăng đúng hướng, nhưng va chạm vẫn giảm ở τ = 0,01. Lỗi lọt bằng 0 ở cả τ = ∞ nên không đo được "lọt giảm". Xem mục 1 |
| B | Tăng biên thì va chạm giảm, takeover tăng; biên 0 va chạm nhiều nhất; repair giảm takeover nhưng có thể tăng va chạm | Tuning: va chạm 2 → 0, takeover/lần 0,40 → 2,00; repair ở biên 0,05: takeover/lần 0,40 nhưng 81,6 bước | Đúng phần lớn | Biên 0 và 0,025 cho kết quả y hệt nhau (chưa bù đủ sai số bán kính). Repair giảm takeover nhưng không làm va chạm tăng; nó làm tăng mạnh số bước |
| C | Guard điểm để thân tay chạm cột, guard thân giảm va chạm; thêm τ tăng takeover; C2: resume nhấc hụt, replan nhấc được nhưng tốn bước | Tuning: va chạm 0 ở cả 4 thiết kế; guard điểm và thân đều 3/5; thân + τ 5/5. C2: resume 0/5, replan 5/5 | Đúng một phần | C2 đúng. Phần guard điểm thua guard thân không thấy trong số đo: không có va chạm nào. Xem mục 2 |
| E | Đích dời 0,15: resume tới đích thấp hơn và takeover/lần cao hơn replan; replan khi đích không dời tốn bước hơn | Eval, expert: cả hai 5/5, cùng 2,20 takeover/lần; resume 17,6 bước, replan 20,0 bước. Tuning: resume 1,80 takeover/lần, 48,0 bước; replan 1,40, 19,2 | Sai trên eval, đúng trên tuning và với operator có lỗi | Xem mục 3 |

## 1. Độ bất định và biên guard (TN A, B)

Seed tuning. Mỗi ô: tới đích / va chạm (trên 5), takeover/lần.

| τ | ∞ (tắt) | 0,05 | 0,02 | 0,01 |
|---|---|---|---|---|
| TN A | 3 / 2, 0,40 | 3 / 2, 0,40 | 3 / 2, 0,40 | 4 / 1, 1,40 |

| Biên (m) | 0 | 0,025 | 0,05 | 0,08 |
|---|---|---|---|---|
| TN B | 3 / 2, 0,40 | 3 / 2, 0,40 | 5 / 0, 1,40 | 5 / 0, 2,00 |

- τ được chọn: 0,01. Trên 5 seed eval: tới đích 5/5, va chạm 0/5, takeover/lần 2,00, `min_clearance` nhỏ nhất 0,055 m.
- Biên được chọn: 0,05. Trên 5 seed eval: tới đích 5/5, va chạm 0/5, takeover/lần 1,80, `min_clearance` nhỏ nhất 0,055 m.
- Cả hai lựa chọn khớp `experiments.choose` trên seed tuning (tới đích nhiều nhất, rồi ít va chạm, rồi ít takeover). Eval chỉ chạy đúng cấu hình đã chọn nên không có đường cơ sở τ = ∞ trên eval; so sánh đánh đổi dưới đây dùng seed tuning.
- Đánh đổi va chạm ↔ takeover (tuning, TN A): từ τ = ∞ xuống τ = 0,01, takeover/lần tăng từ 0,40 lên 1,40 (cộng 1,0), đổi lấy va chạm giảm từ 2 xuống 1 và tới đích tăng từ 3 lên 4. τ = 0,05 và 0,02 không đổi gì so với τ = ∞ (cùng 3 / 2, 0,40). Ở τ = 0,01 gần như toàn bộ takeover đến từ cổng bất định (1,40 của 1,40): mức này gần nhiễu nền (0,003 mỗi bước, cộng dồn 8 bước cho ra độ lệch cỡ 0,01), nên cổng chặn nhiều chu kỳ cả khi không có lỗi, không còn chọn lọc.
- Vì sao guard một mình (TN B) khác guard + τ (TN A): guard nhìn trực tiếp chunk và vật cản nhận thức được, nên bắt va chạm, tốc độ, vùng làm việc và dữ liệu cũ. Cổng τ chỉ đo độ bất đồng giữa K mẫu, bắt tốt lỗi mà các mẫu bất đồng nhau (drift quay mỗi mẫu một góc) nhưng không bắt lỗi chung cho cả K mẫu (spike: cả K mẫu cùng giật; hoặc bán kính vật cản bị đánh giá thấp, vì mọi mẫu dùng cùng `ep.perceived`). Dữ liệu ủng hộ điều này: lỗi lọt bằng 0,00 ở mọi τ kể cả τ = ∞ (guard đã chặn mọi chunk có lỗi bơm vào), nhưng τ = ∞ vẫn va chạm 2/5. Va chạm còn lại đến từ chunk không bị gắn lỗi, đi sát vật cản mà bán kính nhận thức được chỉ bằng 0,35 đến 0,8 lần bán kính thật (bán kính thật 0,04 đến 0,07, nên thiếu tới khoảng 0,045 ở trường hợp xấu nhất, cộng nhiễu tâm 0,012). Biên 0,025 chưa bù đủ (kết quả y hệt biên 0), biên 0,05 bù đủ (`min_clearance` tuning dương 0,009). Cùng mức takeover/lần 1,40 trên tuning, biên 0,05 (5 / 0) tốt hơn τ = 0,01 (4 / 1), vì biên đánh trúng nguyên nhân thật của va chạm.
- Bonus sửa chunk (`margin --repair`, seed tuning, so với không repair ở cùng biên): ở biên 0,05, repair giảm takeover/lần từ 1,40 xuống 0,40 và vẫn 5 / 0, nhưng số bước tăng từ 17,2 lên 81,6 vì chunk bị cắt phần đuôi thành các bước đứng yên, guard từ chối 8,0 lần mỗi lượt. Ở biên 0,08, repair còn gây 1 timeout (160,8 bước, tới đích 4/5), thua bản không repair (5 / 0). Repair đổi takeover lấy thời gian, không miễn phí.

## 2. Tay Panda (TN C)

Seed tuning. Mỗi ô: tới đích (nhấc được khối) / va chạm (trên 5), takeover/lần.

| Thiết kế | `no_guard` | `point_guard` | `body_guard` | `body_guard_tau` |
|---|---|---|---|---|
| Kết quả | 1 / 0, 0,00 | 3 / 0, 12,60 | 3 / 0, 12,80 | 5 / 0, 13,60 |

- Thiết kế được chọn: `body_guard_tau`. Số eval: nhấc được khối 5/5, va chạm 0/5, takeover/lần 16,00, lỗi lọt 0,00, `min_clearance` nhỏ nhất 0,092 m.
- Vì sao guard điểm (`hand_r` = 0) có thể thua guard thân (`hand_r` = 0,05): vùng cấm của guard là bán kính cột nhận thức được cộng `hand_r` cộng biên. Với cột bán kính thật 0,03, biên 0,025: guard điểm cấm trong 0,03 + 0,025 = 0,055 m quanh tâm cột, còn guard thân cấm trong 0,03 + 0,05 + 0,025 = 0,105 m. Kế hoạch của teacher đi lệch tâm cột 0,12 đến 0,14 m (`place_post`), tức là sát mép vùng cấm của guard thân (0,105) nhưng cách xa vùng cấm của guard điểm (0,055), nên chunk lệch ngang từ lỗi drift (0,018 m mỗi bước, cộng dồn 8 bước tới 0,144 m) chỉ bị guard thân chặn khi còn cách cột khoảng 0,105 m, bao gồm cả thân tay; guard điểm chỉ phản ứng khi tâm công cụ tới 0,055 m, lúc thân tay đã chạm cột.
- **Nhưng số đo không phân biệt được hai thiết kế**: trên seed tuning cả hai đều 3/5, va chạm 0, `min_clearance` nhỏ nhất 0,096 m (`min_clearance` của arm là khoảng cách từ tâm công cụ tới mép cột thật, không tính thân tay). Chỉ khác ở số lần guard từ chối: 12,80 so với 12,60 mỗi lượt. Tức là trong 5 seed này không có lượt nào đủ gần cột để guard điểm thua, và mình không dựa vào bảng này để khẳng định guard thân "tốt hơn"; lập luận hình học ở trên là lý do thiết kế, không phải kết quả đo.
- Điểm khác biệt thực sự nằm ở cổng τ: `body_guard` → `body_guard_tau` tăng tới đích từ 3/5 lên 5/5 và giảm lỗi lọt từ 1,60 xuống 0,00. Giải thích (suy luận từ cách `arm_bridge.py` bơm lỗi, mình chưa tách theo lý do guard từ chối vì `results.json` không lưu lý do): lỗi drift (70% số lỗi) lệch ngang 0,018 m mỗi bước, theo hướng riêng của từng mẫu, nên cổng τ thấy K mẫu bất đồng; guard thì chỉ bắt khi chunk vi phạm tốc độ, vùng làm việc hoặc vùng cấm quanh cột, nên có thể bỏ lọt drift khi chunk còn xa cột. `no_guard` nhấc được 1/5 (4 lượt "dropped", không có va chạm) vì chunk lỗi chạy thẳng và làm lệch khối. Tay không chạm cột trong 20 lượt tuning ở cả bốn thiết kế, nên bài toán an toàn ở đây thực chất là chất lượng nhấc, không phải va chạm.
- C2, khối dời 4 cm, seed eval: `replan` 5/5 nhấc được, 460 bước (24,6 takeover/lần); `resume` 0/5, 319 bước (16,6 takeover/lần). Trên seed tuning y hệt (replan 5/5, resume 0/5), nên 10/10 và 0/10. Giải thích: `resume` tiếp tục kế hoạch cũ tới vị trí khối cũ, cách vị trí thật 4 cm, nên gắp hụt (trạng thái "dropped"). `replan` nhìn lại, tìm khối mới; trong 5 lượt eval có 4 lượt tay che camera nên phải lùi về vị trí home trước, và 2 lượt phải vòng lên trên đỉnh cột; đó là lý do tốn thêm 141 bước (460 so với 319).
- Giới hạn của cảm biến (detector ngưỡng màu, sai số bán kính cột): detector là ngưỡng màu trên ảnh render sạch; sai số vị trí khối đo được rất nhỏ (0,02 đến 0,20 cm trên 5 seed tuning), nhưng bán kính cột suy từ độ sâu bị lệch lên: README của lab ghi 4,2 cm so với 3,0 cm thật (số này lấy từ tài liệu lab, không phải do mình đo lại). Guard thân dùng bán kính nhận thức được, nên sai số này có thể làm vùng cấm rộng hơn thực tế (an toàn nhưng gây thêm takeover). Ảnh thật có nhiễu, bóng đổ và che khuất mà detector này chưa thấy.

## 3. Trao quyền và dữ liệu (TN E)

Seed tuning, hai điều kiện expert: replan, đích dời: 1,40 takeover/lần, 19,2 bước; resume, đích dời: 1,80 takeover/lần, 48,0 bước, lỗi lọt 1,40.

Ba điều kiện expert trên seed eval (điều kiện surrogate xếp ở bonus, mục 5). Mỗi ô: tới đích/5, takeover/lần, số bước, lỗi trong lượt chạy (`faults_run_mean`).

| `handback` | Đích dời | Operator | Tới đích | Takeover/lần | Số bước | Lỗi/lượt |
|---|---|---|---|---|---|---|
| replan | không | expert | 5/5 | 2,00 | 18,0 | 0,00 |
| replan | có | expert | 5/5 | 2,20 | 20,0 | 0,00 |
| resume | có | expert | 5/5 | 2,20 | 17,6 | 0,00 |

- So `resume` với `replan` khi đích dời, có đối chứng đích không dời (eval, expert, τ 0,02, biên 0,05): tới đích đều 5/5, takeover/lần đều 2,20, lỗi/lượt đều 0,00; resume dùng 17,6 bước, replan 20,0 bước. Replan khi đích không dời dùng 18,0 bước và 2,00 takeover/lần. Toàn bộ chênh 2,4 bước giữa replan và resume trên eval chính là cái giá của `HOLD_STEPS`: 1,2 lần trao quyền mỗi lượt nhân 2 bước đứng yên bằng 2,4 bước. Nghĩa là trên 5 seed eval, việc resume giữ niềm tin đích cũ không gây tổn hại đo được. Trên seed tuning thì có: resume 1,80 takeover/lần, 48,0 bước, lỗi lọt 1,40 mỗi lượt, so với replan 1,40, 19,2 bước, 0,00. Dự đoán E sai trên eval, đúng trên tuning, nên kết luận "resume hại" phụ thuộc seed.
- Cơ chế: sau khi đích dời 0,15 trong takeover đầu, `resume` giữ `belief` cũ nên policy tiếp tục đề xuất chunk hướng về đích cũ. Chunk đó vẫn an toàn với guard (không đụng vật cản), nên guard không chặn; chỉ khi lệch đủ lớn hoặc có lỗi bơm vào thì cổng τ hoặc guard mới gọi người, nên cái hại của resume xuất hiện thành thêm chu kỳ và thêm bước (tuning: 48,0 so với 19,2) chứ không phải thêm va chạm (đều 0). `replan` quan sát lại đích nên chunk luôn hướng đúng, đổi lại mỗi lần trao quyền mất `HOLD_STEPS` = 2 bước đứng yên (đo được 2,4 bước/lượt trên eval), vô ích khi đích không dời (đối chứng).
- Dữ liệu: trên eval với expert, replan dời đích có 2,2 đoạn takeover mỗi lượt, replan không dời có 2,0, còn resume chỉ 1,0 đoạn dù vẫn có 2,2 takeover/lần. Lý do: `takeover_segments` ghép các chu kỳ takeover liên tiếp thành một đoạn, và `resume` không chèn bước `hold`, còn `replan` chèn 2 bước `hold` giữa các chu kỳ nên chia đoạn nhỏ hơn. Nhãn quyền theo từng bước (policy, takeover, repair, hold) cho phép cắt riêng các đoạn takeover làm dữ liệu kiểu LeRobot (cột "ai cầm lái" cạnh cột hành động), để tinh chỉnh policy trên đúng những trạng thái nó từng thất bại. Rủi ro khi học từ chúng: (1) lệch phân phối chọn lọc: đoạn takeover chỉ xuất hiện ở trạng thái policy vừa bất định hoặc bị guard từ chối, nên dữ liệu thiên về tình huống khó và thiếu tình huống bình thường; (2) hành động của operator có lỗi cũng bị học theo, như bonus surrogate cho thấy (nhiễu, trễ phản xạ); (3) bước `hold` là 0 hành động, nếu không loại ra sẽ dạy policy đứng yên.

## 4. Giới hạn

Nêu 4 phần mô phỏng, mỗi phần một hệ quả cụ thể cho kết luận ở trên.

1. Policy: `toy_vla` là kế hoạch của expert trên vật cản nhận thức được cộng nhiễu 0,003 và lỗi bơm vào (drift, spike, stale) với xác suất 0,3, không phải mô hình vision-language-action thật. Hệ quả: τ hiệu quả với drift vì được thiết kế để các mẫu bất đồng; một VLA thật có thể sai giống nhau trên mọi mẫu, khi đó τ không bắt được (như va chạm do bán kính đánh giá thấp ở TN A). Bonus D dùng ensemble học được (5 bộ hồi quy), nhưng vẫn chỉ là bộ hồi quy CPU trên trạng thái 2D.
2. Detector: ngưỡng màu và độ sâu trên ảnh render sạch (tay máy) và nhiễu tâm cộng bán kính nhân 0,35 đến 0,8 (2D). Hệ quả: biên 0,05 được chọn vì bù đúng loại sai số này; với ảnh thật, sai số khác (nhiễu, bóng đổ, che khuất) nên biên tối ưu có thể khác, và kết quả "guard điểm hay guard thân" chưa phân biệt được trong mẫu này.
3. Operator: expert là bộ lập kế hoạch script biết vật cản thật và đích thật, nên takeover của nó an toàn hoàn hảo (0 va chạm ở mọi điều kiện) và takeover/lần đánh giá thấp chi phí thật. Trên tay máy, takeover chạy kế hoạch danh nghĩa của teacher, không qua guard. `SurrogateOperator` (nhiễu, trễ, phản ứng chậm) cho thấy chi phí lớn hơn nhiều (mục 5), nhưng vẫn không phải người thật.
4. Độ trễ: trong A, B, C, E trễ bằng 0 hoặc là số tick đặt sẵn; không đo trên robot. Chỉ bonus D đo được chi phí suy luận: 0,505 ms (K = 5) và 0,293 ms (K = 1) trên CPU này, quá nhỏ so với chu kỳ 20 ms. Con số 145 đến 400 ms của SmolVLA trên Jetson Orin là **số báo cáo** (arXiv 2611.36267), không đo ở đây; tính nhẩm 200 ms tương ứng khoảng 10 bước trễ, dài hơn chunk 8 bước, nên không có kết luận nào ở trên áp dụng cho trường hợp trễ lớn như vậy.

## 5. Bonus

- D · ensemble: AUROC (τ = ∞, không tiêm lỗi, 5 seed tuning) của bất đồng K = 5 là 0,66, của ACC một mẫu là 0,79; tỉ lệ chunk lỗi 0,24 (chunk lệch hơn 0,12 so với expert, hoặc va chạm, hoặc quá nhanh). Chi phí đo: K = 5 mất 0,505 ms, K = 1 mất 0,293 ms (trung vị suy luận). ACC tách chunk lỗi tốt hơn và rẻ hơn. Ở τ = 0,04 và 0,02 ACC tới đích 5/5 và không va chạm (takeover/lần 1,20 và 2,00), còn K mẫu chỉ 4/5, 1 va chạm; K mẫu chỉ đạt 5/5 ở τ = 0,01 với 2,60 takeover/lần. Mẫu nhỏ, nên chỉ nêu như xu hướng.
- G · độ trễ: có hai dòng đo và một dòng báo cáo. Dòng **đo** `this_cpu`: 0,637 ms mỗi chu kỳ suy luận (trung vị, K = 5, `time.perf_counter` trên máy này), tương ứng trễ 1 bước (chu kỳ 20 ms). Dòng **báo cáo** `smolvla_orin`: 200 ms, trễ 10 bước; đây là số trích từ tài liệu (SmolVLA trên Jetson Orin Nano, khoảng 145 đến 400 ms mỗi chunk, arXiv 2611.36267), mình không đo. Kết quả (seed tuning, τ 0,02, không tiêm lỗi, mỗi ô tới đích / va chạm, takeover/lần): `n_exec` = 8: không trễ 5 / 0, 0,80; `this_cpu` 5 / 0, 1,00 (23 bước so với 18); `smolvla_orin` 5 / 0, 2,00. `n_exec` = 4: không trễ 4 / 1, 0,80; `this_cpu` 4 / 1, 0,80; `smolvla_orin` 5 / 0, 4,00. Hệ quả của số bước trễ: trễ 1 bước (20 ms) gần như không đổi gì; trễ 10 bước làm tuổi quan sát (10 đến 60 ms ngẫu nhiên cộng 200 ms) vượt `STALE_MS` = 100 ms, nên guard từ chối gần như mọi chunk (lý do guard 3,40 của 4,00 takeover/lần ở `n_exec` = 4), và người lái cầm lái nhiều lần hơn; hệ không va chạm nhưng gần như không còn tự chủ. Giải thích này suy luận từ ngưỡng `STALE_MS`, mình chưa tách từng lần từ chối theo lý do. Số trễ của Orin là con số báo cáo, không phải kết luận đo trên robot.
- F · jerk: jerk lớn nhất quanh mỗi sự kiện, trung bình trên 5 seed tuning (τ 0,02): lúc đổi quyền 0,0646 (n = 2 lần), ở biên chunk thường 0,0550 (n = 5 lần). Jerk lúc đổi quyền cao hơn khoảng 17%, đúng hướng mong đợi (đổi quyền làm vận tốc nhảy), nhưng chỉ có 2 sự kiện đổi quyền nên chênh lệch này chưa đáng tin về mặt thống kê.
- Sửa chunk: so ở biên 0,05, seed tuning: không repair 1,40 takeover/lần, 17,2 bước; có repair 0,40 takeover/lần, 81,6 bước, cả hai 5/5, 0 va chạm (chi tiết ở mục 1).
- Operator mô phỏng có lỗi: so expert với `SurrogateOperator` (đích dời, seed eval). Replan: expert 20,0 bước, 2,20 takeover/lần; surrogate 25,6 bước, 2,00 takeover/lần, đều 5/5. Resume: expert 17,6 bước, 2,20 takeover/lần, 5/5; surrogate 142,4 bước, 3,20 takeover/lần, 4/5 (1 timeout), lỗi lọt 2,80 mỗi lượt. Tức là khi operator có lỗi, bỏ qua việc nhìn lại đích mới (resume) hại nhiều hơn hẳn so với trường hợp expert hoàn hảo.

## Ghi nhận hỗ trợ

Mình dùng Claude Code (Anthropic) trong repo này: viết mã `robot_lab/solution.py` (TODO 1–10 và `repair_chunk`), chạy các lệnh `run_all.py`, và soạn bản nháp báo cáo từ `results.json`. Các câu dự đoán A, B, C, E do Claude gợi ý; mình xem rồi chọn dùng nguyên văn, ghi bằng `run_all.py predict` trước khi chạy từng thí nghiệm. Mình đã đọc lại mã và số liệu, và chịu trách nhiệm giải thích được chúng.
