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
# 7. Object property
ES cung cấp khả năng gán property cho object dễ dàng hơn. Nếu **Tên key trùng luôn tên biến** thì thay vì:
```javascript
const x = 1, y = 2;
const obj = { x: x, y: y };
```
thì có thể viết:
```javascript
const x = 1, y = 2;
const obj = { x, y };
```

# 8. Rút gọn khai báo function
Khai báo function kiểu cũ thì dễ gọi và dễ viết, nhưng sẽ trở nên rắc rối khi nằm chung với những lời gọi hàm khác. Ví dụ, thay vì:
```javascript
function sayHello(name) {
  console.log('Hello', name);
}

setTimeout(function() {
  console.log('Loaded')
}, 2000);

list.forEach(function(item) {
  console.log(item);
});
```
Có thể dùng cú pháp **arrow** để khai báo function:
```javascript
sayHello = name => console.log('Hello', name);

setTimeout(() => console.log('Loaded'), 2000);

list.forEach(item => console.log(item));
```

## 9. Implicit return
Thường ta dùng **return** để trả về kết quả cuối cùng của function. Tuy nhiên trong **arrow function** thì việc return kết quả là implicit:
Thay vì:
```javascript
function getValue(ratio) {
  return ratio * 6.9;
}
```
Có thể ngắn gọn hơn:
```javascript
getValue = ratio => ratio * 6.9
```

## 10. Giá trị default cho params của function
Có thể dùng **if** để gán giá trị default cho params của function trong trường hợp cần thiết. Tuy nhiên từ ES6, ta có thể gán giát trị default cho params ngay khi khai báo hàm. Thay vì:
```javascript
function getValue(a, b, c) {
  if (a === undefined)
    a = 3;
  if (b === undefined)
    b = 4;
  return a * b + c;
}
```
thành :
```javascript
getValue = (a, b = 3, c = 4 ) => (a * b + c);
```

## 11. Template literals
Mệt mỏi vì dùng toán tử **+** để cộng biến chuỗi. Từ ES6 trở đi, ta có giải pháp khác ngắn gọi hơn và trực quan hơn bằng cách sử dụng **${}** trong cặp nháy backtick ``:
Thay vì :
```javascript
const welcome = 'You have logged in as ' + first + ' ' + last + '.';
```
Thay bằng:
```javascript
const welcome = `You have logged in as ${first} ${last} .`;
```

## 12. Destructuring assignment
Nếu đã làm việc với các framework js, ta sẽ ko lạ ji việc truyền các data dưới dạng object giữa các component với nhau. Khi data object được truyền tới nơi thì ta cần **unpack** nó
Thay vì:
```javascript
const action = require('lib/action')
const service = require('lib/service')

const form = this.props.form;
const errors = this.props.errors;
const entity = this.props.entity;
const controller = this.props.controller;
const component = this.props.component;
```
Thì rút gọn thành:
```javascript
import { action, service } from 'lib';

const { form, errors, entity, controller, component } = this.props;
```
## 13. Multi-line string
Để gán giá trị cho một chuỗi nhiều dòng, thay vì:
```javascript
const lorem = 'Lorem ipsum dolor sit amet, consectetur\n\t'
    + 'adipisicing elit, sed do eiusmod tempor incididunt\n\t'
    + 'ut labore et dolore magna aliqua. Ut enim ad minim\n\t'
    + 'veniam, quis nostrud exercitation ullamco laboris\n\t'
    + 'nisi ut aliquip ex ea commodo consequat. Duis aute\n\t'
    + 'irure dolor in reprehenderit in voluptate velit esse.\n\t'
```
Đơn giản ta wrap tất cả text trong cặp backtick ``
```javascript
const lorem = `Lorem ipsum dolor sit amet, consectetur
    adipisicing elit, sed do eiusmod tempor incididunt
    ut labore et dolore magna aliqua. Ut enim ad minim
    veniam, quis nostrud exercitation ullamco laboris
    nisi ut aliquip ex ea commodo consequat. Duis aute
    irure dolor in reprehenderit in voluptate velit esse.`
```
## 14. Spread operator
Trong ES6 có spread operator. Nó cho phép chuyển đổi một chuỗi thành  nhiều argument (trong trường hợp gọi với hàm) hoặc thành  nhiều phần tử (cho array). Thêm vào nữa là nó cũng cho phép làm nhiệm vụ destructure. Operator này có syntax là 3 dấu chấm
Thay vì:
```javascript
// joining arrays
const odd = [1, 3, 5];
const nums = [2 ,4 , 6].concat(odd);

// cloning arrays
const arr = [1, 2, 3, 4];
const arr2 = arr.slice()
```
Ngắn gọn hơn:
```javascript
// joining arrays
const odd = [1, 3, 5 ];
const nums = [2 ,4 , 6, ...odd];

// cloning arrays
const arr = [1, 2, 3, 4];
const arr2 = [...arr];
```
Còn với gọi hàm thì sao:
Nếu có 1 hàm như sau:
```javascript
function sayHello(firstName, lastName, nickName){}
```
Và array chứa thông tin sẽ dùng làm tham số truyền vào:
```javascript
var names = ['Vu', 'Hiep', 'Ai'];
```
Để truyền tham số vào hàm thì cần làm như sau:
```javascript
sayHello(names[0], names[1], names[2])
```
Hoặc có cách khác nếu không biết rõ biến **names** dài bao nhiêu với **function.prototype.apply**
```javascript
sayhello.apply(null, names)
```
Với ES6, có thể áp dụng **spread operator** như sau :
```javascript
sayhello(...names)
```

## 15. Ràng buộc params
Mặc định thì Javascript sẽ set parameters là **undefined** nếu không có value được truyền vào function. Ở một số ngôn ngữ khác, nó ném ra exception hoặc warning nếu không truyền đủ params. Để làm điều tương tự với javascript thì ta có thể xét ràng buộc :
```javascript
function sample(param1) {
  if (param1 === undefined) {
     throw new Error('Thiếu tham số!');
  } 
  return param1;
}
```
Hoặc viết ngắn gọn hơn bằng cách dùng **Mandatory parameter**
```javascript
mandatory = () => { throw new Error('Thiếu tham số!'); }

sample = (param1 = mandatory()) => param1
```

## 16. Array.find
Với javascript thuần, ta sẽ phải dùng vòng lặp for lặp qua từng phần tử để ktra điều kiện tìm kiếm. Tuy nhiên, với ES6, function **find** của array sẽ làm ngắn gọn hơn
Ví dụ, thông thường thì:
```javascript
const employees = [
  { name: 'Emp A', age: 25 },
  { name: 'Emp B', age: 28 },
  { name: 'Emp C', age: 35 }
]

function findEmp(name) {
  for(let i = 0; i<employees.length; ++i) {
    if(employees[i].name === name) {
      return employees[i];
    }
  }
}

const name = 'Emp A'
emp = findEmp(name)
```
Thì sẽ ngắn gọn hơn :
```javascript
const name = 'Emp A'
emp = employees.find(item => item.name === name)
```

## 17. Toán tử bitwise NOT Double
Double bitwise NOT (2 lần phủ định) có thể dùng thay thế cho hàm làm tròn xuống **Math.floor()**
Ví dụ:
```javascript
Math.floor(6.9) === 6 //trả về true
~~6.9 === 6 //trả về true
```