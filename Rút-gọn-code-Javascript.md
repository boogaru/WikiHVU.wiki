Để giảm lượng code đáng kể, bên cạnh cách code chính quy, có những cách rút gọn khác.

## 1. Ternary operator (toán tử 3 ngôi)
Rút gọn **`if...else`** thành 1 dòng. Thay vì 
```javascript
const x = 100;
let result;
if (x < 1000) {
  result = "nhỏ hơn 1000";
} else {
  result = "lớn hơn hoặc bằng 1000";
}
```
thì
```javascript
const x = 100;
const result = (x < 1000) ? "nhỏ hơn 1000" :  "lớn hơn hoặc bằng 1000";
```
## 2. Shorthand evaluate
Khi gán giá trị của biến cho biến khác, chúng ta thường muốn đảm bảo giá trị biến đó không **`null`**, không **`undefineded`** hoặc rỗng, vì vậy cần phải viết một loạt điều kiện để ktra:
```javascript
let variable2;
if (variable1 !== null || variable1 !== undefined || variable1 !== '') {
     variable2 = variable1;
} else {
    variable2 = "";
}
```
Có thể rút ngắn thành:
```javascript
const variable2 = variable1  || "";
```
## 3. Khai báo biến
Nên khai báo vào đầu function và gộp lại cho gọn
```javascript
let x,y,z = 3;
```
## 4. Bỏ qua toán tử so sánh bằng trong if
```javascript
if (isGuy) // nghĩa là nếu isGuy === true
if (!isGuy) // nghĩa là nếu isGuy === false
```
## 5. Vòng lặp for
thay vì :
```javascript
for (let i = 0; i < sampleArr.length; i++)
```
thành:
```javascript
for (let item in sampleArr)
```

# 6. Decimal base exponents
Để biểu diễn số hàng triệu, hàng tỷ, thay vì viết một loạt số 0 thì ta có thể dùng kiểu số thực dấu phẩy động (float type). Thay vì
```javascript
for (let i = 0; i < 100000; i++) {}
```
thì ta viết
```javascript
for (let i = 0; i < 1e5; i++) {}
```
