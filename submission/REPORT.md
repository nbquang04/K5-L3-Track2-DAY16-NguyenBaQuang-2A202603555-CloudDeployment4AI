# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Bá Quang — 2A202603555 |
| Ngày thực hiện | 30/11/2026 |
| Cloud và cách triển khai | AWS cá nhân, Terraform qua `aws/lab.sh` |
| Tên lab và Region | `day16-2a202603555-tf`, `us-east-1` (N. Virginia) |
| Release, provider và model | `v1`, `openrouter`, `openai/gpt-4o-mini` |
| Image digest | `sha256:f74330f19f5382e0b4692ef829e7119b5cd7efaad8080d700e47d055dfa7181e` |
| Danh tính triển khai | IAM user `day16-lab`, AWS CLI profile `day16-personal` |

## Deploy và kiểm chứng API

Tôi tự tạo secret từ key OpenRouter trong `.env`, sau đó triển khai bằng Terraform:

```bash
export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"
./aws/lab.sh deploy-tf v1
./aws/lab.sh verify
./aws/lab.sh logs
```

Image được lưu trong ECR repository `day16-2a202603555-tf`. ECS service `chatbot` chạy container trên Fargate và sử dụng image theo digest ở bảng trên. Dòng xác nhận được chép từ ảnh terminal mới cung cấp vào [deploy.txt](deploy.txt); digest khớp bằng chứng Terraform.

```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
Deployed v1 (sha256:f74330f19f5382e0b4692ef829e7119b5cd7efaad8080d700e47d055dfa7181e). Run aws/lab.sh endpoint to get the task URL.
```

Đây là lần apply triển khai service sau bước tạo hạ tầng nền, thêm 3 tài nguyên ở lần apply này.

Kết quả `DAY16_SMOKE` được lưu trong [bản chép từ ảnh terminal](verify.txt):

| Trường | Kết quả |
| --- | --- |
| `status` | `ok` |
| `version` | `v1` |
| `provider` | `openrouter` |
| `model` | `openai/gpt-4o-mini` |
| `request_id` | `71ecf521ebdf419281a5dc70c670d63b` |

Chatbot trả lời thật bằng tiếng Việt, mô tả ECR lưu image, ECS lập lịch dịch vụ, Fargate cung cấp tài nguyên tính toán và CloudWatch nhận log; đồng thời giải thích luồng Google Cloud và cách cung cấp secret khi container khởi động. Nội dung phản hồi được chép từ ảnh vào `verify.txt`.

CloudWatch ghi nhận `/healthz`, `/version` và `/chat` đều trả HTTP 200. Đối chiếu [verify.txt](verify.txt) và [cloudwatch.log](cloudwatch.log) bằng cùng `request_id`.

## Đối chiếu log

Nguồn: [cloudwatch.log](cloudwatch.log), log group `/ecs/day16-2a202603555-tf`.

```text
2026-11-30T10:04:26.966000+00:00 agent_ready version=v1 provider=openrouter model=openai/gpt-4o-mini
2026-11-30T10:08:20.576000+00:00 chat_ok request_id=71ecf521ebdf419281a5dc70c670d63b version=v1 latency_ms=6630 tool_calls=4
```

Các dòng trích trên lược bỏ tiền tố log stream và mức log để dễ đọc; file đính kèm chỉ thay Account ID và IP công khai bằng nhãn che thông tin. `request_id` và release khớp kết quả verify. Request mất 6.630 ms (6,63 giây), thực hiện 4 tool calls. Sau dòng `chat_ok`, access log ghi `POST /chat HTTP/1.1` trả `200 OK`.

## Danh tính, đường request và secret

**Danh tính deploy.** IAM user `day16-lab` được cấu hình qua AWS CLI profile `day16-personal`. AWS CLI và Terraform dùng cùng profile để tạo tài nguyên, đẩy image và truy xuất log. User được cấp quyền quản trị phục vụ triển khai lab trên tài khoản cá nhân.

**Danh tính runtime.** ECS sử dụng task execution role `day16-2a202603555-tf-execution` để kéo image từ ECR, ghi CloudWatch Logs và đọc đúng secret chứa API key. Role này được ECS sử dụng ở thời điểm khởi động task; ứng dụng không cần task role để gọi AWS API vì chỉ gọi OpenRouter qua HTTPS.

**Đường request.** Máy cá nhân gọi HTTP tới public IPv4 của Fargate task, cổng 8080. Task nằm trong public subnet có route tới Internet Gateway. Security group chỉ cho phép inbound TCP 8080 từ IPv4 `/32` của máy thực hiện lab và outbound HTTPS cổng 443. FastAPI xử lý `/chat`, agent gọi tool ghi chú lab và gửi yêu cầu tới OpenRouter; kết quả trả về có release, provider, model và `request_id`. Log ứng dụng được chuyển tới CloudWatch qua driver `awslogs`.

**Secret.** Tôi tạo AWS Secrets Manager secret có tên `day16/day16-2a202603555-tf/llm-api-key/openrouter` trong cùng account và Region. Terraform chỉ tham chiếu ARN của secret. Khi task khởi động, ECS inject giá trị vào biến môi trường `LLM_API_KEY`; provider và model được cấu hình bằng `LLM_PROVIDER` và `LLM_MODEL`. Key không được đưa vào Docker image hoặc báo cáo.

## Dọn tài nguyên

Sau khi lưu bằng chứng, tôi chạy:

```bash
./aws/lab.sh destroy-tf
```

[cleanup.log](cleanup.log) ghi nhận:

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603555-tf
```

Terraform đã thu hồi tài nguyên lab, gồm ECS service/task definition/cluster, ECR repository, CloudWatch log group, execution role và policy, security group, subnet, route table, Internet Gateway và VPC.

Secret tự tạo nằm ngoài Terraform nên được lên lịch xóa riêng:

```bash
aws secretsmanager delete-secret \
  --region "$AWS_REGION" \
  --secret-id "$AWS_LLM_SECRET_ARN"
```

Bằng chứng [secret-deletion.json](secret-deletion.json) xác nhận tên secret và thời điểm xóa:

```json
{
  "Name": "day16/day16-2a202603555-tf/llm-api-key/openrouter",
  "DeletionDate": "2026-12-30T17:15:27.578000+07:00"
}
```

Secret đã được lên lịch xóa, chưa bị xóa vĩnh viễn tại thời điểm lập báo cáo.

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện phần L4 `v1 → v2 → v1` trong lượt chạy này.

Khi tạo secret bằng Git Bash trên Windows, AWS CLI không đọc được đường dẫn tạm dạng `/tmp/...` trong tham số `file://`. Script `aws/lab.sh` đã được điều chỉnh chuyển đường dẫn file sang dạng Windows bằng `cygpath` và tránh Git Bash tự chuyển đổi các tên tài nguyên AWS dạng `/ecs/...`. Sau điều chỉnh, việc tạo secret, triển khai, verify và cleanup đã hoàn tất theo các bằng chứng trên.

## Bằng chứng dùng để công khai

Các file log và JSON đã thay Account ID bằng `ACCOUNT_ID_REDACTED` và IP công khai bằng `PUBLIC_IP_REDACTED`. Release, digest, request ID, thời gian và số tool calls giữ nguyên. Ảnh và log gốc được giữ riêng trên máy trong thư mục bị Git bỏ qua, ngoài bản nộp. `deploy.txt` và `verify.txt` là bản chép từ ảnh, không phải file stdout gốc.
