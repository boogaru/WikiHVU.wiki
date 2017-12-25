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

## 18. Chuyển đổi kiểu dữ liệu sang boolean dùng toán tử !!
Đôi lúc chúng ta cần kiểm tra nếu một vài biến tồn tại hoặc nếu nó có một giá trị hợp lệ hay không. Để xác nhận như vậy, bạn có thể sử dụng !! (toán tử phủ định đôi). Nó sẽ tự động chuyển đổi mọi kiểu dữ liệu về boolean và biến này sẽ trả về false chỉ khi nó có những giá trị như: 0, null, "", undefined hoặc NaN, ngược lại nó sẽ trả về true. Để hiểu hơn về cách nó hoạt động, hãy xem ví dụ đơn giản sau:
```javascript
function Account(cash) {  
    this.cash = cash;
    this.hasMoney = !!cash;
}
var account = new Account(100.50);  
console.log(account.cash); // 100.50  
console.log(account.hasMoney); // true
var emptyAccount = new Account(0);  
console.log(emptyAccount.cash); // 0  
console.log(emptyAccount.hasMoney); // false
```
Trong ví dụ trên, nếu account.cash có giá trị lớn hơn 0 thì account.hasMoney sẽ có giá trị là true.

## 19. Chuyển đổi kiểu dữ liệu sang number dùng toán tử +
Thủ thuật này rất tuyệt vời và dễ dàng để thực hiện, nhưng nó chỉ hoạt động với chuỗi những con số, ngược lại nó sẽ trả về NaN (Not a Number). Hãy nhìn ví dụ sau:
```javascript
function toNumber(strNumber) {  
    return +strNumber;
}
console.log(toNumber("1234")); // 1234  
console.log(toNumber("ACB")); // NaN
```
Thủ thuật này cũng hoạt động với cả Date và trong trường hợp này nó sẽ trả về timestamp:
```javascript
console.log(+new Date()) // 1461288164385
```

## 20. Câu điều kiện rút gọn
Nếu bạn thấy một đoạn code giống như này:
```javascript
if (connected) {  
    login();
}
```
Bạn có thể rút gọn nó bằng cách kết hợp một biến (sẽ được xác nhận) và một hàm sử dụng && (toán tử AND) ở giữa. Ví dụ, đoạn code trên có thể trở nên ngắn gọn trong một dòng:
```javascript
connected && login();
```
Bạn có thể làm tương tự để kiểm tra nếu một vài thuộc tính hay hàm tồn tại trong object. Tương tự như đoạn code dưới đây:
```javascript
user && user.login();
```
## 21. Đặt giá trị mặc định sử dụng toán tử ||
Ngày nay trong ES6 đã hỗ trợ tham số mặc định. Trong trường hợp bạn muốn giả lập tính năng này trong các trình duyệt cũ thì bạn có thể sử dụng || (toán tự OR) bằng cách chèn giá trị mặc định như là tham số thứ hai để sử dụng. Nếu tham số đầu tiên trả về false thì tham số thứ hai sẽ được sử dụng như là một giá trị mặc định. Xem ví dụ sau:
```javascript
function User(name, age) {  
    this.name = name || "Oliver Queen";
    this.age = age || 27;
}
var user1 = new User();  
console.log(user1.name); // Oliver Queen  
console.log(user1.age); // 27
var user2 = new User("Barry Allen", 25);  
console.log(user2.name); // Barry Allen  
console.log(user2.age); // 25
```

## 22. Nhận diện các thuộc tính trong một object
Thủ thuật này vô cùng hữu ích khi bạn cần kiểm tra nếu một vài thuộc tính tồn tại hay không và nó giúp tránh chạy các hàm hay thuộc tính chưa định nghĩa (undefined). Nếu bạn định viết code chạy trên đa trình duyệt thì bạn cũng có thể sử dụng kỹ thuật này. Ví dụ, hãy tưởng tượng rằng bạn cần viết code mà tương thích với IE6 và bạn muốn sử dụng document.querySelector() để lấy một vài phần tử bằng ID của chúng. Tuy nhiên, trong trình duyệt này thì hàm đó không tồn tại, vậy nên để kiểm tra xem hàm này có tồn tại không bạn có thể sử dụng toán tử in, xem ví dụ:
```javascript
if ('querySelector' in document) {  
    document.querySelector("#id");
} else {
    document.getElementById("id");
}
```

## 23. Lấy phần tử cuối cùng trong mảng
Array.prototype.slice(begin, end) có thể cắt mảng khi bạn đặt tham số begin và end. Nhưng nếu bạn không nhập tham số end, hàm này sẽ tự động đặt giá trị lớn nhất cho mảng. Tôi nghĩ rằng ít người biết được hàm này có thể chấp nhận giá trị âm, và nếu bạn đặt tham số begin là một số âm thì bạn sẽ lấy ra các phần tử cuối cùng từ mảng:
```javascript
var array = [1, 2, 3, 4, 5, 6];  
console.log(array.slice(-1)); // [6]  
console.log(array.slice(-2)); // [5,6]  
console.log(array.slice(-3)); // [4,5,6]
```
## 24. Cắt ngắn mảng
Kỹ thuật này có thể khóa kích cỡ mảng, điều này rất hữu ích để xóa một vài phần tử của mảng dựa trên số phần tử mà bạn muốn. Ví dụ, nếu bạn có một mảng với 10 phần tử nhưng bạn chỉ muốn lấy 5 phần tử đầu tiên thì bạn có thể cắt ngắn mảng, làm nó nhỏ hơn bằng cách đặt array.length = 5. Xem ví dụ sau:
```javascript
var array = [1, 2, 3, 4, 5, 6];  
console.log(array.length); // 6  
array.length = 3;  
console.log(array.length); // 3  
console.log(array); // [1,2,3]
```
## 25. Thay thế toàn bộ
Hàm String.replace() cho phép sử dụng String và Regex để thay thế chuỗi, nhưng hàm này chỉ thay thế các chuỗi con xuất hiện đầu tiên. Nhưng bạn có thể giả lập một hàm replaceAll() bằng cách sử dụng /g ở cuối Regex:
```javascript
var string = "john john";  
console.log(string.replace(/hn/, "ana")); // "joana john"  
console.log(string.replace(/hn/g, "ana")); // "joana joana"
```
## 26. Gộp các mảng
Nếu bạn cần gộp hai mảng thì có thể sử dụng hàm Array.concat():
```javascript
var array1 = [1, 2, 3];  
var array2 = [4, 5, 6];  
console.log(array1.concat(array2)); // [1,2,3,4,5,6];
```

Tuy nhiên, hàm này không phải là cách thích hợp nhất để gộp các mảng lớn vì nó sẽ tốn rất nhiều bộ nhớ do tạo ra một mảng mới. Trong trường hợp này, bạn có thể sử dụng Array.push.apply(arr1, arr2). Thay vì tạo ra một mảng mới thì nó sẽ gộp mảng thứ hai vào mảng thứ nhất từ đó giảm việc sử dụng bộ nhớ:
```javascript
var array1 = [1, 2, 3];  
var array2 = [4, 5, 6];  
console.log(array1.push.apply(array1, array2)); // [1,2,3,4,5,6];
```

## 27. Chuyển nodelist thành mảng
Nếu bạn chạy hàm document.querySelectorAll("p"), nó sẽ trả về một mảng chứa các phần tử DOM - NodeList object. Nhưng object này không có toàn bộ các hàm của mảng như: sort(), reduce(), map(), filter(). Trong trường hợp bạn muốn sử dụng các hàm này và nhiều hàm sẵn có khác của mảng, bạn cần chuyển NodeList thành mảng. Để thực hiện kĩ thuật này bạn chỉ cần dùng hàm: [].slice.call(elements)
```javascript
var elements = document.querySelectorAll("p"); // NodeList  
var arrayElements = [].slice.call(elements); // Now the NodeList is an array  
var arrayElements = Array.from(elements); // This is another way of converting NodeList to Array
```

## Xáo trộn các phần tử trong mảng
Để xáo trộn các phần tử của mảng mà không cần sử dụng các thư viện riêng như Lodash, bạn chỉ cần sử dụng thủ thuật sau:
```javascript
var list = [1, 2, 3];  
console.log(list.sort(function() {  
    return Math.random() - 0.5
})); // [2,1,3]
```