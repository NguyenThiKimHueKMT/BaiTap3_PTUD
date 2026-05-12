# BaiTap3_PTUD
# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421  
# NGUYỄN THỊ KIM HUỆ  
# K225480106026  
# SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE   
# BÀI LÀM 
1. Tạo Project  
- Lệnh tạo project `mkdir huek58-project`  
- Lệnh vào project `cd huek58-project`  
  <img width="780" height="459" alt="image" src="https://github.com/user-attachments/assets/2857c2c3-3cca-4cfe-aadc-473a32976246" />

  2. Tạo File Docker Compose.yml  
2.1  
- Tệp này đóng vai trò "nhạc trưởng" để điều phối container MariaDB và WordPress  
- Chạy lệnh `nano docker-compose.yml` và thêm nội dung:
<img width="780" height="390" alt="image" src="https://github.com/user-attachments/assets/3e243ad1-cf4c-4bc2-abe8-d0475c3763b3" />

2.2. Khởi chạy ứng dụng  
- Sau khi lưu, chạy lệnh sau để Docker tải ảnh và khởi động các dịch vụ: `docker-compose up -d`
<img width="780" height="481" alt="image" src="https://github.com/user-attachments/assets/eaba8bde-2b6e-48df-bc7c-725d75926d01" />
 - Lúc này, WordPress đã chạy tại localhost
   
3. Kiểm tra trạng thái Container  
- Chạy lệnh: `docker ps` hoặc `docker-compose ps`  
- Phải thấy 2 container là huek58_db và huek58_wp có trạng thái là Up (hoặc Running).
  <img width="780" height="303" alt="image" src="https://github.com/user-attachments/assets/b309c4ea-2d1f-4df5-a710-ed29fd2080be" />
  
4. Kiểm tra   
- Mở trình duyệt trên máy tính cùng mạng (hoặc chính máy đó)   
- Gõ địa chỉ: http://<địa_chỉ_ip_ubuntu>:8080  
- Lấy IP bằng lệnh `ip -4 addr`
<img width="780" height="416" alt="image" src="https://github.com/user-attachments/assets/4b7011ad-0be6-48f3-b72a-be41890b9687" />

<img width="780" height="367" alt="image" src="https://github.com/user-attachments/assets/62e189c3-b2a5-4d46-9848-830aa108ed73" />

- Sau khi chọn ngôn ngữ và tiếp tục, ta sẽ có giao diện cài đặt  
<img width="780" height="412" alt="image" src="https://github.com/user-attachments/assets/f622ffd0-a14b-46aa-95a0-04f3570f056d" />  

- Các bước cài đặt tại giao diện này  
1. Tiêu đề trang: Blog cá nhân HueK58  
2. Tên người dùng & Mật khẩu: Bạn tự đặt để lát nữa đăng nhập viết bài  
3. Cài đặt: Nhấn nút "Cài đặt WordPress".
<img width="780" height="414" alt="image" src="https://github.com/user-attachments/assets/2f1f207b-3408-49bc-b74b-cb3b092956b7" />

- Sau khi cài đặt thành công sẽ hiện thông báo “Thành công!”
<img width="780" height="414" alt="image" src="https://github.com/user-attachments/assets/22a9b975-17af-4767-82a7-a41e52fdf863" />  

V. Đăng nhập trang Admin của Wordpress  
- Có thể trực tiếp click ‘Đăng nhập’ ở đây để tiến hành login
<img width="780" height="421" alt="image" src="https://github.com/user-attachments/assets/470a669d-5804-4eea-975d-084a9202b523" />

- Hoặc truy cập địa chỉ: `http://<IP_UBUNTU>:8080/wp-admin`
<img width="780" height="414" alt="image" src="https://github.com/user-attachments/assets/5d17dbe0-e2ef-4fc8-9810-03b07a437372" />

- Kết quả sau khi login thành công: Là giao diện admin của wordpress
<img width="780" height="415" alt="image" src="https://github.com/user-attachments/assets/7e8c8ec9-cf22-48a8-be5b-24a01f7fb0ab" />

6. Cài Plugin  
- Sau khi bạn đã đăng nhập vào `http://<ip_ubuntu>:8080/wp-admin`, thực hiện cài đặt các Plugin quan trọng sau đây:  
6.1. Tại menu bên trái, chọn Plugin -> Cài mới (Add Plugin).  

<img width="780" height="415" alt="image" src="https://github.com/user-attachments/assets/45a0f697-900e-47ae-8dde-3b7bcbd2d314" />  

6.2. Gõ tên `Elementor` vào ô tìm kiếm ở góc trên bên phải.   
<img width="780" height="407" alt="image" src="https://github.com/user-attachments/assets/757eef2a-d559-4533-bdba-fa1f4a791fb9" />  

6.3. Nhấn ‘Cài đặt’ và ‘Kích hoạt’ plugin Elementor Website Builder.  
<img width="673" height="321" alt="image" src="https://github.com/user-attachments/assets/824901c1-8fee-4317-8fca-aa4ec8f24a91" />  

- (Tùy chọn) Bạn có thể cài thêm plugin ‘Essential Addons for Elementor’ để có thêm nhiều mẫu (widget) đẹp như bảng giá, timeline...
  

7. Tạo 2 bài viết bằng Elementor  
7.1. Bài 1: Giới thiệu thông tin cá nhân
<img width="780" height="408" alt="image" src="https://github.com/user-attachments/assets/0bc72b66-d4ca-4de8-849a-c94f3fe9cbfd" />

7.2. Bài 2: Giới thiệu ngành học yêu thích
<img width="780" height="417" alt="image" src="https://github.com/user-attachments/assets/6de0e898-3dbb-4c3b-894c-f7deeded46d4" />  

8. Public Website  
Bước 1: Truy cập vào claudfared   
<img width="780" height="422" alt="image" src="https://github.com/user-attachments/assets/7a0872fc-5c3d-4a93-8ff2-fecd446e3375" />

Bước 2: Chọn “Networking “ -> Tunnel -> Create Tunnel  
<img width="780" height="422" alt="image" src="https://github.com/user-attachments/assets/b2f2a069-0d56-4fc6-aa44-22d94baadaba" />  


Bước 3: Đặt tên Tunnel và chọn Hệ điều hành  
- Tunnel name: Tên này giúp phân biệt với các tunnel khác nếu sau này có nhiều dự án
- Setup Environment: Chọn hệ điều hành là Debian và kiến trúc 64-bit. Đây là lựa chọn chính xác cho máy ảo Ubuntu trên Hyper-V
<img width="780" height="417" alt="image" src="https://github.com/user-attachments/assets/3eb66489-f31c-4add-8339-3d2551d311ee" />  

Bước 4: Cài đặt Token   
- Lệnh ` sudo cloudflared service install   eyJhIjoiMWY0MWQ2MTA1NTVlNGRlYjZiZGZkZTZkYmI2NTg1OTciLCJ0IjoiODA2ZDQ2N2UtMTdkZi00MzUyLWFmMjctYWM5MmU4MDEwNDYwIiwicyI6Ik5qbGhNVGhsTnpRdE1XSm1ZeTAwTURkaExXRTJZMlF0TXpReFkyRTNNVEV4TURCaCJ9`  
<img width="780" height="447" alt="image" src="https://github.com/user-attachments/assets/d55b0ef6-2edb-4113-8d06-f228bfa4d7ae" />

- Sau khi lệnh chạy thành công, trong claudfared sẽ có thông báo ( Tunnel được tạo thành công)
<img width="780" height="416" alt="image" src="https://github.com/user-attachments/assets/ffab20e8-544b-4e02-afb4-04c1aaaef07c" />

- Bước 5: Kiểm tra trạng thái Tunnel, Nếu ‘status là Healthy’ thì đã thành công
<img width="780" height="407" alt="image" src="https://github.com/user-attachments/assets/6ec4930d-9369-47ef-88fa-942d5626b716" />

- Bước 6: Tiến hành Edit Route
<img width="780" height="822" alt="image" src="https://github.com/user-attachments/assets/8bd264c1-6f71-4821-9f16-6b1fb2c14d98" />

9. Kiểm tra   
- Truy cập: https://wp.huek58.io.vn/
<img width="780" height="413" alt="image" src="https://github.com/user-attachments/assets/39ccb8cf-07f8-4899-a656-743b0c2460a6" />

<img width="780" height="411" alt="image" src="https://github.com/user-attachments/assets/c7687d1a-f198-4251-9918-a764dc1b9e51" />

<img width="780" height="418" alt="image" src="https://github.com/user-attachments/assets/e09f7f51-751c-45cd-9010-2cfba00593b1" />  

<img width="780" height="417" alt="image" src="https://github.com/user-attachments/assets/4dad6bba-96ce-4c93-9bd9-8457ab487f49" />  


- Kiểm tra trên 1 thiết bị khác   
<img width="572" height="1238" alt="image" src="https://github.com/user-attachments/assets/a42d814a-952c-4641-8124-57053f8302a8" />

<img width="572" height="1238" alt="image" src="https://github.com/user-attachments/assets/b0c11058-148d-4bb9-8f7e-8a4636c87819" />  

10. Nhận xét  
10.1. Về công sức triển khai (Effort)  
-Tốc độ cực nhanh: Thay vì mất hàng tuần để code giao diện và hệ thống quản lý bài viết, WordPress cho phép dựng khung website hoàn chỉnh chỉ trong 15 - 30 phút.  
-Không cần code nhiều: Nhờ các trình dựng trang như Elementor, việc thiết kế 2 bài giới thiệu (Cá nhân & Ngành học) hoàn toàn là thao tác kéo thả, giúp tiết kiệm tối đa thời gian dàn trang.  
-Tích hợp Docker dễ dàng: Công sức bỏ ra chủ yếu nằm ở việc cấu hình tệp docker-compose.yml ban đầu. Sau đó, việc triển khai lên bất kỳ máy chủ nào khác chỉ mất vài giây với một câu lệnh.  
10.2. Độ khó và khả năng sử dụng (Ease of Use)  
-Dễ tiếp cận (Low Barrier to Entry): Với người mới bắt đầu, giao diện quản trị (Dashboard) rất trực quan. Việc cài đặt plugin hay thay đổi giao diện chỉ cần vài cú click chuột.  
-Cộng đồng hỗ trợ khổng lồ: Vì là mã nguồn mở phổ biến nhất thế giới, bất kỳ lỗi nào (như lỗi 502, lỗi URL...) đều có sẵn hướng dẫn khắc phục trên mạng.
-Khó ở phần tối ưu: WordPress dễ dùng nhưng để làm cho nó chạy nhanh và bảo mật thì cần người dùng có kiến thức về cấu hình máy chủ, SSL (như cách dùng Cloudflare Tunnel) và tối ưu hóa database MariaDB.  
10.3. Tiêu tốn tài nguyên máy chủ (Resources)  
So với các web tĩnh (HTML/CSS thuần), WordPress tiêu tốn tài nguyên đáng kể do chạy trên nền stack PHP & MariaDB:  
-RAM: * Mức tối thiểu: 512MB (chỉ đủ để chạy web cơ bản).  
oMức khuyến nghị: 1GB - 2GB. Khi cài các plugin nặng như Elementor, RAM sẽ bị chiếm dụng nhiều để xử lý các trình soạn thảo trực quan.  
-CPU: * Mỗi khi người dùng truy cập, PHP phải xử lý các đoạn mã và truy vấn vào MariaDB, gây tốn CPU hơn so với web tĩnh. Trong quá trình thiết kế bài viết bằng Elementor, bạn sẽ thấy CPU của máy ảo Hyper-V tăng cao rõ rệt.  
-Dung lượng lưu trữ (Disk Space): * Mã nguồn WordPress khoảng 200MB - 300MB, nhưng dung lượng sẽ tăng nhanh khi bạn tải lên hình ảnh cho bài viết và dữ liệu phát sinh trong Database MariaDB.  
10.4. Đánh giá về tính kinh tế và hiệu quả  
-Chi phí: Gần như bằng 0 về mặt bản quyền (vì WordPress, MariaDB, Docker và Cloudflare Tunnel đều có bản miễn phí).  
-Tính linh hoạt: Rất cao. Bạn có thể dễ dàng chuyển đổi từ một trang blog cá nhân sang một trang tin tức chuyên nghiệp hoặc cửa hàng mà không cần đập đi xây lại từ đầu.




  
