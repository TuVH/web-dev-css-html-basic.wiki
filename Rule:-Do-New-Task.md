_1) Trước khi làm 1 task nào đó bất kỳ. Phải hỏi để xác định sẽ làm việc dựa vào nhánh nào (vd Development)_

_2) Nên pull latest code của nhánh xác định trên về và sau đó rẽ nhánh (tạo nhánh mới) từ nhánh đó. Và bắt đầu update code._

_3) Cuối ngày, hãy commit nhánh mới của mình + code mới lên._

4) Sau khi xong task + test ok. Check 2 việc:
  - Tất cả commit trong nhánh hiện tại đã được push lên chưa. Nếu chưa thì Push commit lên server
  - Trong nhánh hiện tại có file nào đang ở trạng thái modify hay không. Nếu là file dư thừa, không cần phải commit code thì hãy revert lại.
  - Sau khi check 2 việc trên, hãy switch/checkout sang nhánh mình muốn PR vào (vd Development). Và Pull Code mới nhất từ nhánh này về.

5) Switch/checkout sang nhánh mình đang làm task. Merge code từ nhánh muốn PR vào nhánh mình trước(việc này để đảm bảo khi mình PR từ nhánh cá nhân vào trong nhánh chính sẽ không bị **"CONFLICT CODE"**). Và push code lên.

6) Tạo pull request để merge code từ nhánh đang làm việc vào lại nhánh trước đó mình đã rẽ ra( vd Development)

Ví dụ: Task: Tạo 1 folder Images, chứa tất cả hình ảnh của trang web. Và chình sửa lại link img trong file TrangChu.html để giao diện có thể hiển thị hình ảnh)
===========Các bước cần làm================
1) Tất cả task hiện tại đang làm dựa trên nhánh **"Development"**, nên đây sẽ là nhánh mà mình sẽ update code.
2) 
 - Switch/Checkout về nhánh Development và pull code (lấy code mới nhất về, vì code thể đã có PR trước đó, update lại code trên server). Pull Code về để đảm bảo là mình đang làm việc trên code mới nhất.
 - Tiến hành rẽ 1 nhánh với tên tương ứng với việc mình sẽ làm. Và nên có 1 prefix name trong branch name. Vd **task/**add-folder-images. Rule là **task/** + branch's name. Việc này sẽ giúp group các nhánh lại chung để dễ quản lý. 
     ex: Development
         task
            task-1
            task-2

3) Tiến hành làm việc trên nhánh vừa tạo, nếu task làm nhiều hơn 1 ngày. Thì cuối ngày hãy Commit code + Push code lên server => Để make sure code của mình đã được lưu trữ.

4) 
 - Sau khi xong task, bao gồm commit + push tất cả commit lên server và không còn tồn tại file đang ở dạng modify.
 - Switch/Checkout sang nhánh Development. Lại Pull code mới nhất từ nhánh Development về 1 lần nữa. Nhưng mục địch lần này là để merge code mới nhất của nhánh **Developemt **vào nhánh **task/add-folder-images**. Lưu ý đây gọi là merge branch.

5)- Switch/Checkout sang nhánh **task/add-folder-images**. Merge branch Development into **task/add-folder-images**. Sẽ phát sinh 1 commit merge code. Mình cần push commit này lên.

6) Tạo PR. từ nhánh **task/add-folder-images** vào Development
         
