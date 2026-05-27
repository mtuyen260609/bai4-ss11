# Phan tich tac dong cua cac loai do phu ma nguon

## Boi canh

Trong du an "He thong Quan ly Don hang", doi phat trien bao cao dat 90% Line Coverage. Day la mot chi so tot vi cho thay phan lon dong code da duoc chay khi thuc thi test. Tuy nhien, Line Coverage cao khong dong nghia voi viec logic nghiep vu da duoc kiem thu day du. Nhieu loi logic van co the lot len moi truong staging neu bo test chi tap trung vao viec "chay qua dong code" ma khong kiem tra day du cac nhanh dieu kien, cac truong hop that bai va cac tinh huong ngoai le.

## Phan 1 - Phan tich logic

### 1. Vi sao Line Coverage cao van co the tiem an nhieu bug logic?

Line Coverage cho biet ty le dong code duoc thuc thi khi chay test. Vi du, neu du an co 1.000 dong code va bo test chay qua 900 dong, du an dat 90% Line Coverage.

Tuy nhien, chi so nay chi tra loi cau hoi: "Dong code nay da tung duoc chay hay chua?". No khong tra loi cac cau hoi quan trong hon ve chat luong kiem thu, chang han:

- Dieu kien trong cau lenh `if/else` da duoc kiem thu ca hai ket qua `true` va `false` chua?
- Kich ban thanh cong va kich ban that bai cua mot tinh nang da duoc kiem tra day du chua?
- Cac truong hop bien nhu gia tri rong, gia tri am, du lieu sai dinh dang, het hang, thanh toan that bai co duoc test khong?
- Cac khoi xu ly ngoai le nhu `try/catch` da tung duoc kich hoat chua?
- Vong lap da duoc kiem tra voi cac truong hop 0 phan tu, 1 phan tu va nhieu phan tu chua?

Vi vay, mot du an co the dat Line Coverage rat cao nhung van bo sot nhieu loi logic. Nguyen nhan la test co the chi chay qua cac dong code theo mot duong di pho bien, thuong la duong di thanh cong, trong khi cac duong di that bai hoac bat thuong chua duoc kiem tra.

Trong he thong quan ly don hang, cac loi logic thuong xuat hien o nhung tinh huong nhu:

- Don hang chua thanh toan nhung van duoc cho phep giao hang.
- Ma giam gia het han nhung van duoc ap dung.
- Don hang da huy nhung van duoc hoan tien nhieu lan.
- So luong ton kho bang 0 nhung he thong van cho dat hang.
- Thanh toan that bai nhung trang thai don hang van bi cap nhat thanh da thanh toan.

Nhung loi nay khong nhat thiet bi phat hien boi Line Coverage, vi cac dong code lien quan co the da duoc chay trong mot kich ban khac, nhung chua duoc chay voi dung nhanh logic gay loi.

### 2. Phan biet Line Coverage va Branch Coverage

| Tieu chi | Line Coverage | Branch Coverage |
| --- | --- | --- |
| Muc tieu do | Do bao nhieu dong code da duoc thuc thi | Do bao nhieu nhanh logic da duoc thuc thi |
| Don vi quan tam | Dong lenh | Duong di logic, nhanh `true/false`, `case`, `catch` |
| Phu hop de phat hien | Code chua tung duoc chay | Nhanh dieu kien chua tung duoc kiem thu |
| Vi du | Dong `if` da duoc chay | Ca nhanh dung va nhanh sai cua `if` da duoc chay |
| Han che | Khong biet logic da duoc kiem tra du chua | Kho dat cao hon, nhung phan anh tot hon chat luong test logic |

Vi du:

```javascript
if (status === "PAID") {
    shipOrder();
} else {
    cancelOrder();
}
```

Neu test chi dung `status = "PAID"`, dong `if` va ham `shipOrder()` da duoc chay. Line Coverage co the ghi nhan rang cac dong quan trong da duoc thuc thi.

Nhung Branch Coverage se chi ra rang:

- Nhanh `true` cua dieu kien `status === "PAID"` da duoc test.
- Nhanh `false` chua duoc test.

Dieu nay co nghia la truong hop don hang chua thanh toan, thanh toan that bai hoac bi huy chua duoc kiem tra.

### 3. Vi sao Branch Coverage quan trong hon de tim loi logic tiem an?

Branch Coverage quan trong hon trong boi canh nay vi no tap trung vao cac duong di logic cua chuong trinh, khong chi tap trung vao viec dong code co duoc chay hay khong.

Trong cac he thong nghiep vu nhu quan ly don hang, loi thuong nam o cac quyet dinh logic:

- Neu don hang da thanh toan thi cho giao hang, nguoc lai khong cho giao.
- Neu ton kho du thi cho dat hang, nguoc lai bao het hang.
- Neu ma giam gia hop le thi ap dung, nguoc lai giu nguyen tong tien.
- Neu nguoi dung co quyen thi cho phep thao tac, nguoc lai tu choi.
- Neu thanh toan that bai thi khong cap nhat trang thai don hang thanh da thanh toan.

Moi cau lenh dieu kien nhu vay tao ra it nhat hai nhanh logic. Neu bo test chi chay nhanh thanh cong, Line Coverage van co the cao, nhung nhanh that bai se khong duoc kiem tra. Day chinh la ly do cac loi logic nho van lien tuc lot len staging.

Theo quy tac nghiep vu cua du an, moi tinh nang quan trong phai duoc kiem thu day du ca kich ban thanh cong va that bai. Branch Coverage ho tro truc tiep muc tieu nay vi no giup QA nhin thay nhanh nao da duoc test va nhanh nao con bi bo sot.

Neu du an dat 90% Line Coverage nhung Branch Coverage thap, dieu do cho thay bo test dang chay qua nhieu dong code nhung chua bao phu du cac quyet dinh logic. Khi do, muc tieu chat luong "duoi 2 loi nghiem trong moi thang tren staging" se kho dat duoc, vi cac loi trong nhanh phu, nhanh that bai hoac nhanh ngoai le van co kha nang bi bo sot.

## 4. Vi du minh hoa

### Vi du 1: Xu ly trang thai don hang

```javascript
function processOrder(order) {
    if (order.status === "PAID") {
        return "Shipping order";
    } else {
        return "Cannot ship unpaid order";
    }
}
```

Test hien tai:

```javascript
test("should ship paid order", () => {
    const order = { status: "PAID" };

    const result = processOrder(order);

    expect(result).toBe("Shipping order");
});
```

Phan tich:

Test tren chi kiem tra truong hop don hang da thanh toan. Khi chay test, ham `processOrder` duoc goi, dieu kien `order.status === "PAID"` duoc danh gia, va nhanh `true` duoc thuc thi.

Neu file chi co mot so it dong code, Line Coverage co the rat cao vi nhieu dong da duoc chay. Tuy nhien, bo test van chua kiem tra nhanh `else`, tuc la truong hop don hang chua thanh toan, thanh toan that bai hoac bi huy.

Thieu sot cua Line Coverage:

- Line Coverage cho thay dong `if` da duoc chay.
- Nhung no khong bat buoc dieu kien phai duoc kiem tra voi ket qua `false`.
- Neu logic trong nhanh `else` bi sai, bo test hien tai khong phat hien duoc.

Branch Coverage se phat hien:

- Nhanh `true`: da duoc test.
- Nhanh `false`: chua duoc test.

Test nen bo sung:

```javascript
test("should not ship unpaid order", () => {
    const order = { status: "PENDING" };

    const result = processOrder(order);

    expect(result).toBe("Cannot ship unpaid order");
});
```

Y nghia:

Khi bo sung test nay, Branch Coverage tang len vi ca hai nhanh cua cau lenh `if/else` deu da duoc kiem tra. Neu he thong xu ly sai don hang chua thanh toan, test se that bai va loi duoc phat hien som hon.

### Vi du 2: Tinh tong tien va ap dung ma giam gia

```python
def calculate_total(amount, coupon_code):
    total = amount

    if coupon_code == "SALE10":
        total = amount * 0.9

    if total < 0:
        total = 0

    return total
```

Test hien tai:

```python
def test_calculate_total_with_valid_coupon():
    result = calculate_total(1000, "SALE10")
    assert result == 900
```

Phan tich:

Test nay chay qua nhieu dong code:

- Gan `total = amount`.
- Kiem tra dieu kien `coupon_code == "SALE10"`.
- Thuc thi nhanh dung va gan `total = amount * 0.9`.
- Kiem tra dieu kien `total < 0`.
- Tra ve `total`.

Do do, Line Coverage co the cao. Tuy nhien, cac truong hop quan trong van chua duoc kiem tra:

- Khong co ma giam gia.
- Ma giam gia sai.
- Tong tien am.
- Nhanh `true` cua dieu kien `total < 0`.

Thieu sot cua Line Coverage:

- Dong `if total < 0:` da duoc chay, nhung chi voi ket qua `false`.
- Line Coverage khong yeu cau test phai lam cho dieu kien nay thanh `true`.
- Neu xu ly tong tien am bi sai, test hien tai khong phat hien duoc.

Branch Coverage se phat hien:

- Dieu kien `coupon_code == "SALE10"`:
  - Nhanh `true`: da test.
  - Nhanh `false`: chua test.
- Dieu kien `total < 0`:
  - Nhanh `true`: chua test.
  - Nhanh `false`: da test.

Test nen bo sung:

```python
def test_calculate_total_without_coupon():
    result = calculate_total(1000, None)
    assert result == 1000


def test_calculate_total_with_invalid_coupon():
    result = calculate_total(1000, "INVALID")
    assert result == 1000


def test_calculate_total_with_negative_amount():
    result = calculate_total(-100, None)
    assert result == 0
```

Y nghia:

Sau khi bo sung cac test tren, bo test khong chi chay qua dong code ma con kiem tra du cac nhanh logic quan trong. Neu xu ly ma giam gia sai, bo qua truong hop khong co ma, hoac tinh sai voi gia tri am, test se co kha nang phat hien loi som hon.

## Ket luan

Line Coverage cao la mot tin hieu tot, nhung khong du de danh gia chat luong bo test. No chi cho biet dong code da duoc thuc thi, khong cho biet cac luong logic da duoc kiem thu day du hay chua.

Voi du an "He thong Quan ly Don hang", QA khong nen chi dua vao con so 90% Line Coverage. Can theo doi them Branch Coverage de dam bao cac cau lenh dieu kien, vong lap va khoi xu ly ngoai le deu duoc kiem tra o nhieu huong khac nhau. Dac biet, cac tinh nang nhu thanh toan, giam gia, huy don, hoan tien, cap nhat ton kho va giao hang can duoc test day du ca kich ban thanh cong lan that bai.

Branch Coverage giup phat hien cac nhanh logic bi bo sot, tu do giam nguy co loi nghiem trong lot len staging va ho tro muc tieu chat luong cua du an la co it hon 2 loi nghiem trong moi thang tren moi truong staging.

## Phan 2 - Thuc thi

