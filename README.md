# Lab 16: Cloud AI Environment Setup (AWS)

## 1. Giới thiệu
Bài lab thực hiện triển khai hạ tầng Cloud AI bằng công cụ Terraform trên nền tảng AWS. 

## 2. Cấu hình triển khai
Do điều kiện tài khoản và để tối ưu chi phí, em đã điều chỉnh cấu hình như sau:
* **Instance Type:** `t3.micro` (Thuộc gói Free Tier).
* **Hệ điều hành:** Ubuntu 22.04 LTS.
* **VPC:** Thiết lập mạng Private Subnet và Public Subnet an toàn.

## 3. Kết quả triển khai (Screenshots)
Dưới đây là minh chứng hệ thống đã được khởi tạo thành công bằng Terraform:

![Kết quả Terraform Apply](screenshot/result.png)

## 4. Thông số Outputs
Dựa trên kết quả thực tế từ Terminal:
* **ALB DNS:** `ai-inference-alb-cb7320d8-454575610.us-east-1.elb.amazonaws.com`
* **Bastion Public IP:** `13.219.230.238`
* **Endpoint URL:** `http://ai-inference-alb-cb7320d8-454575610.us-east-1.elb.amazonaws.com/v1/completions`

## 5. Cold Start Time
* **Thời gian triển khai:** Khoảng 12 phút (Bao gồm thời gian tạo NAT Gateway và ALB).