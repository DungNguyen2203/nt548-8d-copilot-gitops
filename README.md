# 8D Copilot · NT548 GitOps

Nhánh `gitops-demo` chứa cấu hình triển khai 8D Copilot. Kustomize kết hợp frontend, SAP CAP backend, PostgreSQL, dịch vụ gợi ý nhóm lỗi, Prometheus và Grafana. Repo ứng dụng kiểm thử và phát hành image. Repo hạ tầng tạo cụm K3s.

```bash
kubectl kustomize ops/k8s
```

Thay đổi workload hoặc giám sát qua pull request và kiểm tra kết quả render. Các manifest tham chiếu Secret tạo trên cụm. Xem `ops/MULTIREPO.md` trong repo ứng dụng để chọn giữa quy trình Academy và quy trình triển khai trực tiếp bằng Argo CD.

Với AWS Academy, pipeline lấy manifest từ nhánh này và ghi revision triển khai kèm image đã kiểm thử vào repo Git nội bộ trên EC2. Với quy trình phát hành qua OIDC, Argo CD theo dõi trực tiếp nhánh này và pipeline ghi digest cùng commit hoàn tác vào đây.

Snapshot gốc từ repo ứng dụng ở commit `078feaa5bd0179aeb1f84feb8a342d4ccc3a169a`.
