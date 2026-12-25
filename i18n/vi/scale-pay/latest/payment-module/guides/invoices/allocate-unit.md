---
title: "Phân bổ hóa đơn"
description: "Mỗi hóa đơn đầu vào thuộc một đơn vị, và đơn vị đó quyết định ai xem và sử dụng được hóa đơn. Đơn vị được xác định theo nguồn của hóa đơn."
id: allocate-unit
sidebar_label: Phân bổ hóa đơn
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Phân bổ hóa đơn

Mỗi hóa đơn đầu vào thuộc một đơn vị, và đơn vị đó quyết định ai xem và sử dụng được hóa đơn. Đơn vị được xác định theo nguồn của hóa đơn. Khi hòm thư hoặc tài khoản nguồn không chọn một đơn vị nhận cụ thể (**Tất cả đơn vị**), hóa đơn nằm ở **Chưa phân bổ** cho đến khi có người gán từng hóa đơn cho một đơn vị.

**Khi nào sử dụng:**

- Hóa đơn từ hòm thư hoặc tài khoản nguồn dùng chung đang nằm ở **Chưa phân bổ**.
- Hóa đơn thuộc một đơn vị khác với đơn vị đã được gán.

**Quyền cần có:** trưởng đơn vị (với các đơn vị mình làm trưởng), người vận hành hoặc quản trị viên. Thành viên xem được hóa đơn **Chưa phân bổ** nhưng không gán được.

## Đơn vị của hóa đơn

| Nguồn | Đơn vị của hóa đơn |
| --- | --- |
| **Người dùng tải lên** | Đơn vị của người tải hóa đơn lên. |
| **Email**, **AkaConnect**, **Cổng HĐĐT**, **pipeline APA** | **Đơn vị nhận** đã chọn khi thêm hòm thư, kết nối hoặc tài khoản. Nếu để trống **Đơn vị nhận** (**Tất cả đơn vị**), hóa đơn vào **Chưa phân bổ** và phải phân bổ thủ công. |

- Chỉ cần phân bổ các hóa đơn ở **Chưa phân bổ**. Hóa đơn tải lên, hóa đơn từ hòm thư và tài khoản đã có đơn vị nhận được gán tự động.
- Để chọn đơn vị nhận cho hòm thư hoặc tài khoản, xem [Email](../invoice-sources/connect-mailbox.md), [AkaConnect](../invoice-sources/connect-akaconnect.md), [Cổng hóa đơn điện tử](../invoice-sources/connect-tax-portal.md) và [Pipeline APA](../invoice-sources/connect-apa.md).

## Phân bổ hóa đơn cho đơn vị

1. Mở **Quản lý hóa đơn** ở thanh bên.
2. Mở danh sách **Chưa phân bổ**. Danh sách này gồm hóa đơn nhận qua hòm thư và tài khoản có đơn vị nhận là **Tất cả đơn vị**.
3. Chọn một hoặc nhiều hóa đơn. Nếu cần xem người mua, nhà cung cấp hoặc tệp gốc để quyết định hóa đơn thuộc đơn vị nào, hãy mở hóa đơn trước.
4. Bấm **Gán đơn vị**, chọn đơn vị rồi xác nhận.
   - Trưởng đơn vị chỉ chọn được các đơn vị mình làm trưởng.
   - Người vận hành hoặc quản trị viên chọn được mọi đơn vị.
5. Hóa đơn rời khỏi **Chưa phân bổ** và thuộc đơn vị đã chọn. Thành viên đơn vị đó, trưởng đơn vị và trưởng các đơn vị cấp trên xem được hóa đơn, và có thể đưa hóa đơn vào đề nghị thanh toán như mọi hóa đơn khác.

## Chuyển hóa đơn sang đơn vị khác

Người vận hành và quản trị viên có thể chuyển một hóa đơn đã phân bổ, kể cả hóa đơn được gán tự động nhầm đơn vị.

1. Mở hóa đơn trong **Quản lý hóa đơn**.
2. Bấm **Gán đơn vị**, chọn đơn vị mới rồi xác nhận.

Trưởng đơn vị và thành viên không chuyển được hóa đơn khi hóa đơn đã thuộc một đơn vị.

## Ai được phân bổ hóa đơn

| Việc | Thành viên | Trưởng đơn vị | Vận hành | Quản trị |
| --- | --- | --- | --- | --- |
| Xem hóa đơn **Chưa phân bổ** | ✓ (chỉ xem) | ✓ | ✓ | ✓ |
| Gán hóa đơn **Chưa phân bổ** cho một đơn vị | — | Đơn vị mình làm trưởng | Mọi đơn vị | Mọi đơn vị |
| Chuyển hóa đơn đã phân bổ sang đơn vị khác | — | — | ✓ | ✓ |

## Liên quan

- [Quyền xem hóa đơn](find-invoice.md#quyền-xem-hóa-đơn) — Ai xem được hóa đơn khi hóa đơn đã thuộc một đơn vị.
- [Đề nghị từ hóa đơn](create-request.md) — Tạo đề nghị thanh toán từ các hóa đơn Sẵn sàng đã phân bổ.
- [Vai trò và quyền](../admin/invite-user.md#vai-trò-và-quyền) — Bảng quyền đầy đủ theo vai trò.
