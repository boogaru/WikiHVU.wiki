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
