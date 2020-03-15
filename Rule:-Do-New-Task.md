1) Trước khi làm 1 task nào đó bất kỳ. Phải hỏi để xác định sẽ làm việc dựa vào nhánh nào (vd Development)

2) Nên pull latest code của nhánh xác định trên về và sau đó rẽ nhánh (tạo nhánh mới) từ nhánh đó. Và bắt đầu update code.

3) Cuối ngày, hãy commit nhánh mới của mình + code mới lên.

4) Sau khi xong task + test ok. Check 2 việc:
  - Tất cả commit trong nhánh hiện tại đã được push lên chưa. Nếu chưa thì Push commit lên server
  - Trong nhánh hiện tại có file nào đang ở trạng thái modify hay không. Nếu là file dư thừa, không cần phải commit code thì hãy revert lại.
  - Sau khi check 2 việc trên, hãy switch/checkout sang nhánh mình muốn PR vào (vd Development). Và Pull Code mới nhất từ nhánh này về.

5) Switch/checkout sang nhánh mình đang làm task. Merge code từ nhánh muốn PR vào nhánh mình trước(việc này để đảm bảo khi mình PR từ nhánh cá nhân vào trong nhánh chính sẽ không bị **"CONFLICT CODE"**)
5) Tạo pull request để merge code từ nhánh đang làm việc vào lại nhánh trước đó mình đã rẽ ra( vd Development)