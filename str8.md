1.Migration (dịch là di trú cơ sở dữ liệu) là cơ chế giúp bạn quản lý sự thay đổi cấu trúc cơ sở dữ liệu (tạo bảng, thêm cột, sửa khóa ngoại…) thông qua file code thay vì viết trực tiếp lệnh SQL. Là một file code (PHP, Python, Ruby…) do framework sinh ra.

Mỗi file migration giống như một phiên bản thay đổi cơ sở dữ liệu.

Có 2 hàm chính:

up() → định nghĩa thay đổi (tạo bảng, thêm cột…).

down() → quay lại thay đổi (xóa bảng, xóa cột…).

Khi chạy migrate, framework sẽ áp dụng các thay đổi để cập nhật database.

Các migration đã chạy được lưu vào bảng migrations trong database để theo dõi. .Quản lý sự thay đổi database có lịch sử rõ ràng. .Dễ teamwork, không sợ mỗi người một cấu trúc DB khác nhau. .Dễ rollback khi sai. .Không cần viết SQL thủ công, code ngắn gọn và dễ hiểu.

id(); $table->string('name'); $table->string('email')->unique(); $table->string('password'); $table->timestamps(); }); } public function down(): void { Schema::dropIfExists('users'); } };