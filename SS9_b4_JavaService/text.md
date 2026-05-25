# Phan tich cau hinh Logback da moi truong

## 1. Muc tieu chung

Ung dung khi chay o cac moi truong khac nhau se co nhu cau logging khac nhau. Logback cho phep tach cau hinh theo Spring Profile de cung mot source code nhung hanh vi ghi log thay doi theo profile dang kich hoat.

Trong bai nay co hai moi truong chinh:

- `dev`: phuc vu lap trinh, debug va quan sat nhanh khi chay ung dung tren may ca nhan.
- `prod`: phuc vu van hanh that, can luu vet log lau hon va kiem soat dung luong dia cung.

## 2. Moi truong Dev

Muc dich cua Dev la giup lap trinh vien nhin thay log ngay tren terminal khi chay ung dung. Vi vay cau hinh nen uu tien:

- In log ra Console bang `ConsoleAppender`.
- Dat muc log la `DEBUG` de thay duoc thong tin chi tiet phuc vu kiem tra loi.
- Khong can ghi file bat buoc vi log tren may dev thuong chi dung tam thoi trong qua trinh chay va debug.

Cach cau hinh nay giup viec phat trien nhanh hon, nhung khong phu hop voi Production vi log chi nam tren console va co the mat khi tat ung dung.

## 3. Moi truong Prod

Muc dich cua Prod la van hanh on dinh, co kha nang truy vet loi sau khi su co xay ra va khong lam day o cung server. Vi vay cau hinh nen uu tien:

- Ghi log ra file `logs/app.log` bang `RollingFileAppender`.
- Dat muc log la `INFO` de ghi cac su kien quan trong, tranh qua nhieu log chi tiet nhu `DEBUG`.
- Cat file khi file hien tai vuot `10MB` de file log khong qua lon.
- Nen file log cu bang dinh dang `.gz` de tiet kiem dung luong.
- Giu log toi da `30` ngay bang `maxHistory`, cac log cu hon se bi xoa tu dong.

Cach cau hinh nay phu hop Production hon vi log van con sau khi ung dung tat, co the dung de dieu tra loi, dong thoi co chinh sach xoay vong de han che viec day o cung.

## 4. So sanh tom tat

| Tieu chi | Dev | Prod |
| --- | --- | --- |
| Muc dich | Debug, quan sat nhanh khi lap trinh | Van hanh, truy vet loi, kiem soat dung luong |
| Noi ghi log | Console | File `logs/app.log` |
| Appender | `ConsoleAppender` | `RollingFileAppender` |
| Muc log | `DEBUG` | `INFO` |
| Luu tru lau dai | Khong bat buoc | Co |
| Rotation | Khong can | Cat theo ngay va khi vuot `10MB` |
| Thoi gian giu log | Khong ap dung | Toi da `30` ngay |

## 5. Ket luan

Tach cau hinh Logback theo profile giup ung dung vua thuan tien khi phat trien, vua an toan hon khi dua len Production. Dev can log chi tiet va hien truc tiep tren console, con Prod can log vua du thong tin, duoc luu vao file, tu dong cat va nen de tranh mat log hoac lam day o cung.
