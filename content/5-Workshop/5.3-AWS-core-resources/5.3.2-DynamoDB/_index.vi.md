---
title: "Amazon DynamoDB"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

# 5.3.2. Tạo và cấu hình bảng Amazon DynamoDB

## a. Khai báo bảng và khóa chính

Trong AWS Console tại Region Singapore (`ap-southeast-1`), bảng được đặt tên `offboarding-gatekeeper-dev`. Khóa chính gồm partition key `PK` kiểu String và sort key `SK` kiểu String.

![Tên bảng và khóa chính DynamoDB](../../../../images/dynamodb-create-table.png)

*Hình 5.3.2.1. Bảng `offboarding-gatekeeper-dev` với partition key `PK` và sort key `SK`, cả hai có kiểu String.*

## b. Chọn lớp bảng và chế độ dung lượng

Ở phần Table settings, tùy chọn **Customize settings** được chọn. Lớp bảng là **DynamoDB Standard**; capacity mode là **On-demand**.

![Lớp bảng DynamoDB Standard và capacity mode On-demand](../../../../images/dynamodb-capacity-settings.png)

*Hình 5.3.2.2. Cấu hình lớp bảng DynamoDB Standard và chế độ On-demand trong quy trình tạo bảng.*

Ảnh cấu hình warm throughput cho thấy giữ nguyên giá trị mặc định. Các giá trị hiển thị trong wizard là **12.000 read units/second** và **4.000 write units/second**. Đây là warm throughput mặc định trong khi capacity mode của bảng là On-demand; chúng không phải read/write capacity được cấp phát ở chế độ Provisioned.

![Giá trị warm throughput mặc định](../../../../images/dynamodb-warm-throughput.png)

*Hình 5.3.2.3. Giữ nguyên các giá trị warm throughput mặc định trong wizard.*

![Giá trị warm throughput đọc và ghi](../../../../images/dynamodb-warm-throughput-values.png)

*Hình 5.3.2.4. Các giá trị warm throughput mặc định hiển thị phía sau hộp thoại tạo index.*

## c. Tạo global secondary index

Trong cấu hình secondary indexes, một global secondary index được thêm với tên `OpenTasksDueIndex`. Index dùng partition key `gsi1pk` kiểu String và sort key `gsi1sk` kiểu String; projected attributes được đặt là **All**. Ảnh cấu hình không cho thấy vector index nào được tạo.

![Cấu hình secondary index](../../../../images/dynamodb-secondary-index-setup.png)

*Hình 5.3.2.5. `OpenTasksDueIndex` được khai báo là global index với hai khóa String và projection All.*

Sau khi bảng được tạo, tab **Indexes** hiển thị một global secondary index ở trạng thái **Active**, với đúng hai khóa `gsi1pk` và `gsi1sk`; số vector index là 0.

![Trạng thái index sau khi tạo bảng](../../../../images/dynamodb-index-active.png)

*Hình 5.3.2.6. `OpenTasksDueIndex` ở trạng thái Active; không có vector index.*

## d. Gắn thẻ và tạo bảng

Trong wizard, các tag được nhập như sau: `Project=Offboarding-Gatekeeper`, `Environment=dev` và `ManagedBy=AWS-Console`.

![Các tag khai báo trong wizard](../../../../images/dynamodb-tags.png)

*Hình 5.3.2.7. Ba tag được nhập trước khi gửi yêu cầu tạo bảng.*

AWS Console xác nhận bảng đã được tạo thành công. Danh sách bảng hiển thị `offboarding-gatekeeper-dev` ở trạng thái **Active**, partition key `PK (S)`, sort key `SK (S)`, một index, không có replication region và deletion protection đang **Off**.

![AWS Console xác nhận bảng được tạo](../../../../images/dynamodb-created-table.png)

*Hình 5.3.2.8. Bảng đã tạo thành công và đang Active; deletion protection hiển thị Off.*

## e. Trạng thái bảng và kiểm tra item

Ở ảnh tổng quan bảng, `offboarding-gatekeeper-dev` đang **Active**, dùng capacity mode **On-demand**, có `PK` và `SK` kiểu String. Tại thời điểm ảnh được chụp, item count và table size đều bằng 0; Point-in-time recovery (PITR) đang **Off**, resource-based policy **Not active** và không có active alarm. Đây là trạng thái tại thời điểm chụp ảnh; các ảnh truy vấn phía sau đã hiển thị item trong bảng.

![Trạng thái tổng quan bảng DynamoDB](../../../../images/dynamodb-table-runtime-info.png)

*Hình 5.3.2.9. Bảng đang Active và On-demand; ảnh này ghi nhận item count bằng 0 tại thời điểm chụp.*

Một lệnh `GetItem` dùng consistent read với khóa `PK=EMP#EMP-TEST-001` và `SK=ACTIVE_DEPARTURE` trả về `null`. Kết quả chỉ cho biết item guard key này chưa tồn tại tại thời điểm truy vấn.

![GetItem không tìm thấy active departure guard item](../../../../images/dynamodb-active-departure-not-found.png)

*Hình 5.3.2.10. `GetItem` nhất quán mạnh trả về `null` cho khóa `EMP#EMP-TEST-001` / `ACTIVE_DEPARTURE`.*

Một lệnh `GetItem` khác, dùng khóa từ `meta-key.json` và consistent read, đọc các thuộc tính được chọn. Kết quả hiển thị `Status=COMPLETED`, `TotalTasks=8`, `OpenCount=0` và `CompletedAt=2026-12-08T03:58:29Z`.

![GetItem đọc trạng thái departure đã hoàn tất](../../../../images/dynamodb-getitem-completed-departure.png)

*Hình 5.3.2.11. Kết quả đọc item hiển thị departure đã hoàn tất với 8 task và không còn task mở.*

## f. Query dữ liệu và audit items

Trong **Explore items**, truy vấn theo partition key `PK=DEP#dep_b1ca8378b201431bb04cbf00eadc269e` trả về **14 item**: 14 item được scan, hiệu suất 100% và 2,5 RCU được tiêu thụ.

![Query các item theo departure partition key](../../../../images/dynamodb-query-departure-items.png)

*Hình 5.3.2.12. Query theo partition key của departure trả về 14 item với hiệu suất 100%.*

Một truy vấn khác dùng cùng partition key và điều kiện sort key **begins with `AUDIT#`** để lọc các audit items.

![Điều kiện query audit theo sort key prefix](../../../../images/dynamodb-query-audit-prefix.png)

*Hình 5.3.2.13. Điều kiện truy vấn dùng prefix `AUDIT#` cho sort key `SK`.*

Kết quả chụp lúc 10:10:20 hiển thị **4 audit items**; ảnh chụp lúc 10:33:13 hiển thị **5**. Hai kết quả đều báo 100% efficiency và 0,5 RCU. Bảng kết quả hiển thị các trường `action`, `actorRole` và `actorSub`; số item khác nhau giữa hai ảnh phù hợp với hai lần truy vấn ở thời điểm khác nhau.

![Kết quả audit query với bốn item](../../../../images/dynamodb-audit-query-four-items.png)

*Hình 5.3.2.14. Truy vấn audit lúc 10:10:20 trả về bốn item.*

![Kết quả audit query với năm item](../../../../images/dynamodb-audit-query-five-items.png)

*Hình 5.3.2.15. Truy vấn audit lúc 10:33:13 trả về năm item.*

## g. Kết quả kiểm tra request liên quan đến trạng thái dữ liệu

Các ảnh terminal sau ghi lại response từ API ứng dụng, không phải kết quả trực tiếp của lệnh DynamoDB. Khi gửi lại request tạo departure trùng, API trả về HTTP **409** với thông báo `A record with one of these keys already exists.`

![API từ chối request tạo departure trùng](../../../../images/dynamodb-api-duplicate-conflict.png)

*Hình 5.3.2.16. Request tạo departure trùng nhận HTTP 409.*

Một request hoàn tất task `conduct_exit_interview` nhận HTTP **409** với thông báo `Only OPEN tasks can be completed.` Ảnh xác nhận API đã từ chối request; riêng ảnh này không cho biết trạng thái hiện tại của task trong bảng.

![Response API khi gửi request complete task](../../../../images/dynamodb-api-completion-conflict.png)

*Hình 5.3.2.17. Request complete task nhận HTTP 409; response nêu chỉ task OPEN mới có thể được hoàn tất.*

Request waive task `confirm_knowledge_handover` với `reason` rỗng nhận HTTP **400** và thông báo `reason must not be empty.` Lần GET tiếp theo trong ảnh vẫn hiển thị departure `OPEN`, `openCount=4` và task `OPEN`.

![API từ chối waive khi reason rỗng](../../../../images/dynamodb-api-empty-waive-rejected.png)

*Hình 5.3.2.18. API trả HTTP 400 khi `reason` rỗng.*

![Trạng thái departure và task sau request waive bị từ chối](../../../../images/dynamodb-state-after-empty-waive.png)

*Hình 5.3.2.19. Sau request bị từ chối, kết quả GET vẫn hiển thị departure OPEN, bốn task mở và task được kiểm tra OPEN.*

## h. Tổng hợp kết quả và phạm vi minh chứng

| Hạng mục | Cấu hình/kết quả thể hiện trong ảnh |
|---|---|
| Bảng | `offboarding-gatekeeper-dev`, trạng thái **Active** |
| Khóa chính | `PK` (String) là partition key; `SK` (String) là sort key |
| Lớp bảng và capacity mode | DynamoDB Standard; On-demand |
| Warm throughput | Giữ mặc định; 12.000 read units/second và 4.000 write units/second trong wizard |
| Global secondary index | `OpenTasksDueIndex`; `gsi1pk` (String), `gsi1sk` (String); projection All; trạng thái **Active** sau khi tạo |
| Vector index | Không có |
| Replication và bảo vệ xóa | 0 replication regions; deletion protection Off |
| Tag nhập trong wizard | `Project=Offboarding-Gatekeeper`, `Environment=dev`, `ManagedBy=AWS-Console` |
| Trạng thái bảng ở ảnh runtime | Active, On-demand; item count 0 và PITR Off tại thời điểm chụp; các ảnh sau ghi nhận item đã được đọc/truy vấn |
| Đọc/query item | Guard key `EMP#EMP-TEST-001` / `ACTIVE_DEPARTURE` trả `null`; một departure item được đọc với `COMPLETED`, 8 task và `OpenCount=0`; query theo PK trả 14 item |
| Audit items | Query theo `SK begins with AUDIT#` trả 4 item ở ảnh 10:10:20 và 5 item ở ảnh 10:33:13 |
| Kết quả request ứng dụng | Request tạo trùng trả 409; request complete task bị từ chối với thông báo chỉ task OPEN mới được hoàn tất; waive với reason rỗng trả 400 và ảnh GET sau đó vẫn hiển thị trạng thái OPEN |

Các ảnh cho thấy bảng được tạo, item được đọc/query và audit items xuất hiện trong kết quả. Các response 400/409 là kết quả từ API ứng dụng; ảnh không hiển thị lệnh `UpdateItem` hay điều kiện ghi cụ thể, nên báo cáo không suy diễn chi tiết triển khai bên trong DynamoDB từ các response đó.
