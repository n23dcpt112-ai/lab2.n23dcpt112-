
---

````markdown
# 🏨 LAB 02 – HOTEL BOOKING SYSTEM  
## 📘 Phân tích yêu cầu & Thiết kế Use Case UML  

---

### 🎯 Mục tiêu  
Sinh viên học cách mô tả **yêu cầu phần mềm** và **thiết kế hệ thống đặt phòng khách sạn** bằng UML, thiết kế cơ sở dữ liệu (ERD), đồng thời triển khai quy trình **Agile – Scrum** trên Jira và **đồng bộ với GitHub**.  

---

## 🏗️ 1. Thiết kế Mini Project: Hotel Booking System  

### 🧩 1.1 Entity (6 bảng dữ liệu chính)  

| Entity | Mô tả |
|--------|-------|
| **Guest** | Khách hàng |
| **RoomType** | Loại phòng |
| **Room** | Phòng cụ thể |
| **Reservation** | Đặt phòng |
| **Payment** | Thanh toán |
| **Staff** | Nhân viên / Lễ tân / Quản lý |

**Mối quan hệ:**  
- Guest **1–N** Reservation  
- Reservation **1–N** Payment  
- RoomType **1–N** Room  
- Room **1–N** Reservation  
- Staff **1–N** Reservation (lễ tân quản lý)

---

### 🧠 1.2 Use Case UML  

**Các tác nhân chính (Actors):**  
- Guest (Khách hàng)  
- Receptionist (Lễ tân)  
- Manager (Quản lý)  
- Payment Gateway  
- Housekeeping (Buồng phòng)  

**Các Use Case chính:**  
- Tìm phòng, xem chi tiết phòng  
- Đặt phòng online (Booking)  
- Thanh toán online  
- Check-in / Check-out  
- Quản lý phòng & giá  
- Quản lý đặt phòng (cho lễ tân)  
- Công việc buồng phòng  
- Báo cáo doanh thu  

> Biểu đồ Use Case được vẽ bằng **PlantUML** hoặc **Draw.io** và đính kèm trên GitHub dưới dạng `.png` hoặc `.drawio`.

---

### ⚙️ 1.3 Sequence UML  

#### 🟢 a) Luồng Đặt phòng online
1. Guest chọn phòng → hệ thống giữ phòng (hold).  
2. Guest nhập thông tin và thanh toán.  
3. Cổng thanh toán trả kết quả → hệ thống xác nhận & gửi email.  

#### 🟣 b) Luồng Check-in / Check-out (Lễ tân)
1. Receptionist tra cứu mã đặt phòng.  
2. Check-in: gán phòng thực tế, cập nhật trạng thái.  
3. Check-out: tổng hợp chi phí, thu tiền, cập nhật buồng phòng.  

> Hai Sequence Diagram vẽ bằng PlantUML hoặc Draw.io, lưu cùng repo GitHub.

---

### 🗃️ 1.4 Thiết kế cơ sở dữ liệu (ERD)  

**Bảng dữ liệu chính:**  
```text
Guest(GuestID, Name, Phone, Email, Address)
RoomType(TypeID, Name, Price, Capacity, Description)
Room(RoomID, TypeID, Status, Floor)
Reservation(ResvID, GuestID, RoomID, StaffID, CheckInDate, CheckOutDate, Status)
Payment(PaymentID, ResvID, Amount, Method, Status, Date)
Staff(StaffID, Name, Role, Username, PasswordHash)
````

**Quan hệ:**

* 1–N: Guest → Reservation
* 1–N: RoomType → Room
* 1–N: Room → Reservation
* 1–N: Reservation → Payment
* 1–N: Staff → Reservation

ERD thể hiện rõ **PK, FK và các quan hệ 1–N**.
Hình ERD được vẽ và upload trong repo.

---

## 🧩 2. Triển khai chi tiết trên Jira (Agile – Scrum)

### 📦 Product Backlog (ví dụ)

* Đăng ký / Đăng nhập khách hàng
* Tìm phòng & xem chi tiết phòng
* Đặt phòng & thanh toán online
* Check-in / Check-out (Lễ tân)
* Quản lý phòng & giá (Manager)
* Báo cáo doanh thu
* Công việc buồng phòng

### 🗓️ Sprint Plan

| Sprint       | Nội dung                                |
| ------------ | --------------------------------------- |
| **Sprint 1** | Auth, tìm phòng, xem chi tiết phòng     |
| **Sprint 2** | Đặt phòng & giữ chỗ                     |
| **Sprint 3** | Thanh toán & Check-in/out               |
| **Sprint 4** | Báo cáo, housekeeping, tối ưu & release |

### 🧭 Board Workflow

`To Do → In Progress → Code Review → Testing → Done`

### 💬 Cấu trúc User Story

> **As a** [role], **I want** [function], **so that** [benefit].

**Ví dụ:**

> As a guest, I want to book a room online so that I can stay conveniently.

---

## 🔗 3. Đồng bộ GitHub

* Mỗi sinh viên tạo **repo riêng (public)**.
* Upload các artefact:

  * Use Case Diagram (`.png` hoặc `.drawio`)
  * Sequence Diagram
  * ERD
  * README.md mô tả dự án
* **Đồng bộ Jira ↔ GitHub** bằng Smart Commit (nếu có).

  * Ví dụ commit:

    ```
    #JIRA-123 Add: Booking use case diagram
    ```
* Liên kết Jira của nhóm:
  [https://student-team-tjrvokrv.atlassian.net/jira/software/projects/SC/boards/34/backlog](https://student-team-tjrvokrv.atlassian.net/jira/software/projects/SC/boards/34/backlog)

---

## 👨‍🎓 Thông tin sinh viên thực hiện

**Nguyễn Trần Quốc Tuấn**
📧 Email: [n23dcpt112-ai@ptit.edu.vn](mailto:n23dcpt112-ai@ptit.edu.vn)
🔗 GitHub: [https://github.com/n23dcpt112-ai](https://github.com/n23dcpt112-ai)
🏫 PTIT – Cơ sở Hồ Chí Minh

---

> 📘 *Môn học: Nhập môn Công nghệ Phần mềm*
> 🗓️ *Lab 02 – Phân tích & Thiết kế Use Case Hotel Booking System*
> 🧩 *Mô hình phát triển: Agile – Scrum*
> 💾 *Công cụ sử dụng: PlantUML, Draw.io, GitHub, Jira*

```

---


