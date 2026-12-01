# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy bằng `diffusers` trên Google Colab T4. Ảnh 768×432, 30 steps, CFG 7.5, seed cơ sở 1729. Đợt đầu 40 ảnh sinh bằng [notebooks](https://colab.research.google.com/drive/1XfX4qCRfmlXeMcl7jvGnNxOZ04hsL0q1), các đợt sinh lại dùng cùng cấu hình, đổi seed và prompt.
- Prompt (ghi các prompt đã dùng): xem bảng ở cuối file. Negative prompt dùng chung: `cartoon, illustration, painting, deformed body, extra limbs, distorted face, warped car, melted wheels, aerial view, text, watermark, blurry`.
- Số ảnh sinh ra: 135            Số ảnh giữ lại: 22

  Loại 113 ảnh, tức chỉ giữ khoảng 16%. Đợt đầu sinh 40 ảnh, sau đó sinh lại 95 ảnh để thay ảnh không đạt. G3 khó nhất, phải sinh 50 ảnh mới giữ được 5.

  | Nhóm | Sinh ra | Giữ | Box `person` | Box `car` | Box `bus` |
  |---|---:|---:|---:|---:|---:|
  | G1 Trẻ em sau xe buýt | 24 | 4 | 10 | 4 | 6 |
  | G2 Đêm mưa | 18 | 4 | 12 | 0 | 0 |
  | G3 Ngõ hẹp | 50 | 5 | 26 | 17 | 0 |
  | G4 Sương mù, ngược sáng | 19 | 5 | 11 | 17 | 6 |
  | G5 Giờ tan tầm | 24 | 4 | 23 | 14 | 6 |
  | **Tổng** | **135** | **22** | **82** | **52** | **18** |

- Lỗi thường gặp ở ảnh AI:
  1. **Thiếu vật chính trong prompt.** G1 hay mất xe buýt hoặc mất trẻ em. G3 có người thì mất ô tô đỗ, có ô tô thì mất người. Đợt đầu của G4 nhiều ảnh chỉ có đường vắng.
  2. **Người biến dạng.** Mất mặt, thiếu bàn chân, dính chân, hai người dính vào nhau, người dính vào xe.
  3. **Xe sai hình hoặc sai tỉ lệ.** Có ảnh đuôi xe méo, có ảnh xe buýt thấp hơn đứa trẻ.
  4. **Sai góc nhìn.** Nhiều ảnh G5 nhìn từ trên cao, một số ảnh G1 chụp ngang hông xe, không giống dashcam.
  5. **Sai điều kiện.** Một số ảnh G2 ra trời còn sáng, một số ảnh G3 ra đường rộng thay vì ngõ.
  6. **Lỗi còn sót ở ảnh đã giữ.** Chữ trên xe và biển hiệu không đọc được. `g1_03` một chân trẻ quá mảnh, `g4_02` đầu ô tô méo nhẹ, `g4_05` vạch đường rối, `g5_02` xe đỏ vàng gần như không thấy bánh. Người trong G2 phần lớn chỉ là bóng đen. `g2_03` người đi dọc đường nhiều hơn là băng ngang. `g4_03`, `g4_04`, `g4_05` bối cảnh chưa rõ là Việt Nam. `g5_04` không có xe buýt.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:

  **Hơn**
  - Bù được các tình huống lô CARLA còn thiếu: trẻ em (G1), người cầm ô (`g2_02`, `g4_01`), nhiều người trong một ảnh (G3, G5), xe máy (`g5_01`, `g5_04`).
  - Mưa và đường ướt thấy rõ hơn: `g2_01` nhìn được hạt mưa, trong khi lô CARLA đa số gần như không thấy mưa.
  - Đa dạng hơn: nhiều kiểu xe buýt và đường phố, có ban ngày, sương mù, ngược sáng. Lô CARLA lặp cùng một xe buýt, gần như cùng góc và cùng một người đi bộ chính.
  - Nhiều vật hơn trên mỗi ảnh. 22 ảnh AI có trung bình 3,7 người và 2,4 ô tô mỗi ảnh. 30 ảnh CARLA có 1,1 người và 0,2 ô tô mỗi ảnh, chỉ tính vật có visibility từ 0,2 và box từ 400 px².

  **Kém**
  - Không có nhãn tự động. CARLA cho sẵn box, instance mask và visibility. Ảnh AI phải gán box riêng, không có mask và visibility.
  - Nhãn kém chắc chắn hơn: người dính nhau thì khó tách box (`g5_01`, `g5_03`), xe van và xe buýt nhỏ khó phân biệt (`g4_05`, `g5_02`).
  - Khó điều khiển. CARLA đặt được vị trí, khoảng cách và lượng mưa bằng tham số, ảnh AI chỉ đổi được prompt rồi sinh lại nhiều lần.
  - Hình dạng không đáng tin: chi, mặt và bánh xe có thể sai. CARLA có lỗi đặt vật (bánh lún, xuyên cây, chân hở mặt đường) nhưng người và xe không bị biến dạng kiểu này.
  - Không có kích thước và khoảng cách thật, các ảnh không nối thành chuỗi nên không dùng để học chuyển động hoặc đo khoảng cách.
  - Vẫn chưa có ca người mới ló nửa thân từ sau xe buýt: trẻ em trong G1 không bị xe buýt che. Ca này nên sinh bằng CARLA.

## Prompt đã dùng

Mọi prompt đều bắt đầu bằng `dashcam photo, `, bảng dưới ghi phần còn lại. Trong mỗi nhóm, hai prompt đầu là của đợt đầu (prompt thứ nhất lấy từ `SCENARIO.md`), các prompt sau dùng khi sinh lại.

| Nhóm | Prompt (sau `dashcam photo, `) | Giữ/Sinh |
|---|---|---:|
| G1 | Vietnamese residential street, child stepping out from behind a parked bus | 1/4 |
| G1 | Vietnamese street in the morning, schoolchild walking out in front of a parked bus, full body | 0/4 |
| G1 | large city bus parked at the curb, small child stepping out from behind the bus, Vietnamese street | 0/3 |
| G1 | big yellow bus parked on the right side of the street, schoolboy walking beside the bus, Vietnam, daytime | 0/3 |
| G1 | schoolboy with backpack crossing the road in front of a parked blue bus, full body, Vietnamese town street | 1/5 |
| G1 | two school children walking next to a parked public bus, rear view of bus, Vietnamese street, daytime, full body | 1/2 |
| G1 | large parked bus on the right, small schoolchild running out from behind the bus onto the road, Vietnamese street, full body | 1/3 |
| G2 | Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections | 0/4 |
| G2 | Hanoi street at night, heavy rain, person with umbrella crossing the road, car headlights | 2/4 |
| G2 | one pedestrian crossing the road in side view, car ahead, Hanoi street at night, heavy rain, wet asphalt reflections | 0/4 |
| G2 | woman with umbrella walking across the street in front of a car, Hanoi at night, rain, wet road reflections, full body | 0/4 |
| G2 | dark night, man walking across the road in headlights, cars behind him, Hanoi street, rain, wet road reflections, full body | 2/2 |
| G3 | narrow Vietnamese alley, parked cars, people walking, daytime | 0/4 |
| G3 | narrow alley in Ho Chi Minh City, parked cars on one side, two people walking, sunny day | 0/4 |
| G3 | white car parked in a narrow Vietnamese alley, two people walking beside the car, daytime, full body | 0/4 |
| G3 | cars parked along one side of a narrow alley in Hanoi, several pedestrians walking toward camera, sunny day | 0/4 |
| G3 | two women walking away in a narrow alley, silver car parked beside the wall, Vietnamese houses, daytime | 0/3 |
| G3 | group of people walking in a narrow alley past parked cars, Ho Chi Minh City, back view, daytime | 0/4 |
| G3 | white car parked on narrow alley, two people walking in front of the car, Hanoi, back view, daytime | 0/3 |
| G3 | large silver car parked close on the right, group of pedestrians walking on the left, narrow Vietnamese alley, daytime | 1/4 |
| G3 | row of parked cars in a narrow alley, group of people walking on the road next to the cars, Saigon, daytime | 0/3 |
| G3 | people walking between parked cars in a crowded narrow alley, sedan car and pedestrians, Vietnam, daytime | 3/11 |
| G3 | rear view of two men walking in a narrow alley, parked sedan cars on the right side, Saigon, daytime, full body | 0/3 |
| G3 | people walking between parked cars in a narrow alley, white sedan car and pedestrians, Vietnam, daytime | 1/3 |
| G4 | Vietnamese road in dense fog, bus and cars ahead, person on roadside | 0/4 |
| G4 | Vietnamese road, low sun glare, backlit, bus and cars ahead, person on roadside | 0/4 |
| G4 | large bus ahead and people walking on the roadside, Vietnamese city street, thick morning fog | 1/4 |
| G4 | pedestrian crossing in front of cars and a bus, Vietnamese city street, low sun glare, strong backlight, silhouettes | 2/4 |
| G4 | red bus and white car ahead, two pedestrians walking on the roadside, Hanoi street, thick fog, full body | 2/3 |
| G5 | crowded Vietnamese city street at rush hour, buses, cars, pedestrians | 0/4 |
| G5 | Vietnamese city street at dusk, traffic jam, buses, cars, people crossing | 0/4 |
| G5 | pedestrians crossing in front of a bus and cars, rush hour traffic jam, Hanoi street, eye level view from driver seat | 2/7 |
| G5 | bus and cars stopped in traffic, people walking between vehicles, busy Saigon street, late afternoon, street level | 0/3 |
| G5 | woman crossing the zebra crossing, red bus and cars waiting behind her, busy Hanoi street at rush hour, motorbikes | 1/3 |
| G5 | pedestrians crossing at zebra crossing, city bus and cars waiting behind them, rush hour, Hanoi street, street level | 1/3 |
