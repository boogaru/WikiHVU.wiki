Để giảm lượng code đáng kể, bên cạnh cách code chính quy, có những cách rút gọn khác.
```diff
+ this will be highlighted in green
- this will be highlighted in red
```

## 1. Ternary operator (toán tử 3 ngôi)
Rút gọn <font color="red">`if...else`</font> thành 1 dòng. Thay vì 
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
##2. Shorthand evaluate
Khi gán giá trị của biến cho biến khác, chúng ta thường muốn đảm bảo giá trị biến đó không `null`, không `undefineded` hoặc rỗng, vì vậy cần phải viết một loạt điều kiện để ktra:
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
