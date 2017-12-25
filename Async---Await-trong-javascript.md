# 1. Xử lý đồng bộ trong javascript

### Javascript là đơn luồng
Đơn luồng nghĩa là 1 đoạn mã xử lý một nhiệm vụ sẽ chỉ chạy một lần duy nhất và nếu co lần thứ hai thì nó phải chờ lần thứ nhất kết thúc, điều này tuân thủ theo nguyên tắc hoạt động **đồng bộ** và hoạt động có thể gây phiền phức.

### Sự kiện là đa luồng
Sự kiện trong javascript đã giải quyết vấn đề đa luồng, một hành động sẽ xảy ra khi một sự kiện được kích hoạt. Ví dụ: ta viết một chương trình gửi mail và gán nó vào sự kiện click button, ta click hai lần liên tiếp thì chương trình sẽ xử lý gửi mail 2 lần cùng một thời điểm, tuy nhiên sẽ rất khó để biết được bên nào sẽ xử lý xong trước
```javascript
// Xử lý gửi email
function sendEmail()
{
    $.ajax({
        url : "some-url",
        data : {},
        success : function(result){
            alert('Send Success!');
        },
        error : function(eror){
            alert('Send Error!');
        }
    });
}
 
// Khi chưa bổ sung listener
$('#button').click(function(){
    // Tôi chả quan tâm nó làm cái gì cả
});
 
// Khi bổ sung listener
// Gán  hàm send Email vào sự kiện click
$('#button').click(function(){
    // Tôi quan tâm đến thao tác gửi email có thành công hay không?
    // Lúc này phụ thuộc vào hàm callback sendEmail
    sendEmail();
});
```
Việc xử lý các events là một hành động bất đồng bộ.
Một ví dụ khác là khi load một hình ảnh thì có sự kiện ready(), ta sẽ áp dụng event này để đổi hình mặc định nêu snhuw hình không tồn tại
```javascript
$('img').ready().then(function() {
    // loaded
}, function() {
    // failed
    $(this).attr('src', 'default.png');
});
```
# 2. Promise trong javascript - ES6
Promise sinh ra để xử lý kết quả của một hành động cụ thể, kết quả của mỗi hành động sẽ là thành công hoặc thất bại và Promise sẽ giúp giải quyết câu hỏi : thành công thì làm ji và thất bại thì làm gì.
Như ví dụ về load hình, nếu hình ảnh load không được thì sẽ thao tác bổ sung hình, đây là một callback.

Một promise gồm:
- Fullfilled : hành động xử lý xong và thành công
- Rejected : hành động xử lý xong và thất bại
- Pending : hành động đang chờ xử lý hoặc bị từ chối

### Tạo một promise
Để tạo một promise
```javascript
var promise = new Promise(callback function)
```
Trong đó callback function là một function có hai tham số truyền vào\
```javascript
var promise = new Promise(function(resolve, reject)){

)};
```
trong đó :
- **Resolve** là hàm callback xử lý cho hành động thành công.
- **Reject** là một hàm callback xử lý cho hành động thất bại.

### Thenable trong Promise
**Thenable** là một phương thức ghi nhận kết quả của trạng thái (thành công hoặc thất bại) mà ta khai báo ở *Reject* và *Resolve*. Nó có hai thanh số truyền vào là 2 callback function. Tham số thứ nhất xử lý cho Resolve và tham số thứ 2 xử lý cho Reject.

```Javascript
var promise = new Promise(function(resolve, reject){
    resolve('Success'); // tương đương return Promise.resolve('Success')
    // OR
    reject('Error'); // tương đương return Promise.reject('Error')
});
 
 
promise.then(
        function(success){
            // Success
        }, 
        function(error){
            // Error
        }
);
```

## Ví dụ Promise
```javascript
if (window.Promise) {
  console.log('Promise found');

  var promise = new Promise(function(resolve, reject) {
    var request = new XMLHttpRequest();

    request.open('GET', 'http://api.icndb.com/jokes/random');
    request.onload = function() {
      if (request.status == 200) {
        resolve(request.response); // we got data here, so resolve the Promise
      } else {
        reject(Error(request.statusText)); // status is not 200 OK, so reject
      }
    };

    request.onerror = function() {
      reject(Error('Error fetching data.')); // error occurred, reject the  Promise
    };

    request.send(); //send the request
  });

  console.log('Asynchronous request made.');

  promise.then(function(data) {
    console.log('Got data! Promise fulfilled.');
    document.getElementsByTagName('body')[0].textContent = JSON.parse(data).value.joke;
  }, function(error) {
    console.log('Promise rejected.');
    console.log(error.message);
  });
} else {
  console.log('Promise not available');
}
```
Ở đoạn code phía trên, phần khởi tạo **Promise** chứa các code bất đồng bộ dùng cho việc lấy dữ liệu từ web service thông qua API. Khi có response trả về (JSON string), nội dung của response sẽ được truyền và xử lý bởi hàm **resolve()**. Nếu có bất kỳ lỗi nào xảy ra, hàm **reject()** sẽ được gọi với input là đối tượng **Error**.
Làm sao biết khi nào dữ liệu sẵn sàng cho việc sử dụng. Hàm **Promise.then()** sẽ giải quyết nó. Hàm **then** dùng 2 tham số với ý nghĩa: một callback thành công và một callback thất bại. Các callback này sẽ được gọi khi **Promise** được xywr lý xong xuôi(thành công hoặc thất bại). Nếu gặp lỗi, callback thất bại được gọi. Bất kể thứ gì ta truyền vào **reject()** sẽ được truyền như một tham số đến callback này.

## Nối nhiều Promise
Sẽ có nhiều lúc ta muốn nối các promises với nhau. Ví dụ, bạn có thể có nhiều thao tác bất đồng bộ cần xử lý. Khi một thao tác trả về dữ liệu, bạn sẽ bắt đầu một xử lý bất đồng bộ khác sử dụng một phần dữ liệu từ thao tác trước đó, và cứ tiếp tục như vậy. Promise hỗ trợ việc nối các promise với nhau
```javascript
function getPromise(url) {
  // trả về một Promise ở ddây
  // gửi một request lấy dữ liệu từ một url (request bất đồng bộ)
  // sau khi lấy về kết quả, xử lý promise với dữ liệu nhận được
}

var promise = getPromise('some url here');

promise.then(function(result) {
  //chúng ta có dữ liệu của url 'some url here' ở đây
  return getPromise(result); //và trả về một promise khác
}).then(function(result) {
  //ở đây chứa kết quả promise vừa trả về ở trên và logic để xử lý dữ liệu cuối cùng
});
```
Lưu ý: khi một giá trị thong thườn được trả về trong hàm then() đầu tiên, hàm then() thứ hai sẽ thự hiện với giá trị đó. Nhưng nếu bạn trả về 1 promise ở hàm then() thứ nhất, thì hàm then() thứ hai sẽ chờ và chỉ được gọi cho đến khi promise ở hàm then() thứ nhất thực hiện xong xuôi.

## Xử lý lỗi
Hàm then() sẽ nhận 2 callback làm tham số. Hàm callback thứ 2 sẽ được gọi khi promise bị từ chối. Tuy nhiên chúng ta cũng có một cách khác, sử dụng hàm tên catch()
```promise.then(function(result) {
  console.log('Got data!', result);
}).catch(function(error) {
  console.log('Error occurred!', error);
});
```
Lưu ý nếu promise bị từ chối và hàm then() không có callback để xử lý việc này, xử lý sẽ được chuyển đến hàm xử lý lỗi của hàm then() tiếp theo hoặc hàm catch() tiếp theo. Ngoài việc dùng để xử lý promise bị lỗi, hàm callback trong catch() cũng được gọi khi có bất kỳ exception nào được bắn ra từ callback của hàm khởi tạo Promise. Vì thế bạn có thể dùng catch() cho việc lưu log. Chú ý rằng chúng ta có thể dùng try...catch để xử lý lỗi, nhưng điều đó là không cần thiết khi sử dụng Promise, vì bất kỳ exception nào cũng luôn được xử lý bởi hàm catch().

# 3. Await/Async
- Khi một hàm async được gọi, nó sẽ trả về một Promise. Khi hàm async trả về một giá trị, Promise sẽ được giải quyết(resolved) với các giá trị được trả về. Khi hàm async ném ra một ngoại lệ hoặc một số giá trị, Promise sẽ bị từ chối(rejected) với giá trị được ném ra.
- Hàm async có thể chứa một biểu thức await, mà tạm dừng việc thực hiện các hàm async và chờ đợi cho các giải quyết promised thông qua, sau đó tiếp tục thực hiện hàm async và trả về giá trị được giải quyết. Await chỉ được thự hiện bên trong async
```javascript
// cách 1: 
    function getJSON() {

        // To make the function blocking we manually create a Promise.
        return new Promise( function(resolve) {
            axios.get('https://tutorialzine.com/misc/files/example.json')
                .then( function(json) {

                    // The data from the request is available in a .then block
                    // We return the result using resolve.
                    resolve(json);
                });
        });
    }
    // cách 2:
    // Async/Await approach

    // The async keyword will automatically create a new Promise and return it.
    async function getJSONAsync() {

        // The await keyword saves us from having to write a .then() block.
        let json = await axios.get('https://tutorialzine.com/misc/files/example.json');

        // The result of the GET request is available in the json variable.
        // We return it just like in a regular synchronous function.
        return json;
    }
```
Để tránh nhiều promise phải đợi nhau thì dùng Promise.all
```javascript
  async  function  getABC () {
      let A = await getValueA(); // getValueA takes 2 second to finish
      let B = await getValueB(); // getValueB takes 4 second to finish
      let C = await getValueC(); // getValueC takes 3 second to finish

      return A*B*C;
    }
```
Để gọi hàm async:
```javascript
getJSONAsync().then( function(result) {
        // Do something with result.
    });
```
Có thể bắt lỗi bằng try catch trực tiếp
```
async function doSomethingAsync(){
        try {
            // This async call may fail.
            let result = await someAsyncCall();
        }
        catch(error) {
            // If it does we will catch the error here.
        }  
    }
```
Hoặc bắt lỗi như promise
```javascript
 // Async function without a try/catch block.
    async function doSomethingAsync(){
        // This async call may fail.
        let result = await someAsyncCall();
        return result;  
    }

    // We catch the error upon calling the function.
    doSomethingAsync().
        .then(successHandler)
        .catch(errorHandler);
```
