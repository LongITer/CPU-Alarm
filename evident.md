# Evident

## Mục tiêu
Chứng minh thiết lập cảnh báo CPU EC2 và gửi email thông qua SNS.

## Hình ảnh sử dụng
- `image/Sns.png`
- `image/Overview_Alarm.png`
- `image/Alarm_in_ec2.png`
- `image/Alarm.png`

## Nội dung chứng cứ
1. `image/Sns.png`
   - Thể hiện màn hình Amazon SNS với Topic tên `EC2-CPU-Alert-Topic`.
   - Thông tin topic bao gồm ARN `arn:aws:sns:us-west-2:810585351968:EC2-CPU-Alert-Topic`.
   - Có ít nhất một subscription email đã được xác nhận với endpoint `longiter04@gmail.com` và protocol `EMAIL`.

2. `image/Overview_Alarm.png`
   - Thể hiện trang CloudWatch Overview.
   - Hiển thị dịch vụ EC2 và bản đồ cảnh báo.
   - Hiển thị thông tin cảnh báo gần đây với tên `EC2-High-CPU-Alarm` và điều kiện `CPUUtilization > 80`.

3. `image/Alarm_in_ec2.png`
   - Thể hiện quá trình cài đặt và cấu hình agent CloudWatch trên EC2.
   - Có thông tin lỗi khi kiểm tra config file: thiếu `/usr/share/collectd/types.db`.
   - Agent status báo `stopped` và `configstatus` là `configured`.
   - Đây là bằng chứng về việc đã truy cập và cấu hình CloudWatch Agent từ EC2 instance.

4. `image/Alarm.png`
   - Thể hiện danh sách cảnh báo CloudWatch.
   - Xác nhận đã tạo cảnh báo `EC2-High-CPU-Alarm` thành công.
   - Một thông báo cho biết có một số subscription đang chờ xác nhận.

## Kết luận
Các ảnh chứng minh đã tạo:
- SNS Topic `EC2-CPU-Alert-Topic` và subscription email.
- CloudWatch alarm `EC2-High-CPU-Alarm` cho EC2 CPU > 80%.
- Quá trình cài đặt/configure CloudWatch Agent trên EC2 và xác thực trạng thái agent.
