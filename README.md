# 🔍 Log Sysmon – Phân Tích Tấn Công Trên Hệ Điều Hành Windows

[![Labtainers](https://img.shields.io/badge/Labtainers-NSM--Sysmon--Analysis-blue)](https://github.com/Lab-SOC-Analysis)

## 📖 Giới Thiệu

Chào mừng bạn đến với bài thực hành **"Log Sysmon – Phân tích tấn công trên hệ điều hành Windows"**! Bài lab này được thiết kế để giúp bạn làm quen và thành thạo việc phân tích log endpoint bằng Sysmon – công cụ giám sát hệ thống miễn phí mạnh nhất của Microsoft. Đồng thời, bạn sẽ hiểu rõ hệ thống open-source ELK Stack và bản chất của hai công cụ này.

Bạn sẽ làm việc trực tiếp với file log Sysmon thực tế (`sysmon-analyst.ndjson`) thu thập từ máy trạm Windows 10 trong vụ tấn công năm 2021. Toàn bộ dấu vết attacker đều nằm trong log: từ tải file độc hại, thực thi mã độc, leo quyền, đến kết nối ra ngoài.

**Mục tiêu chính**:
- ✅ Hiểu cách đọc và liên kết Event ID quan trọng của Sysmon (1, 3, 7, 11, 15, 22, ...)
- 📊 Hiểu luồng phân tích log qua giao diện Kibana để trực quan hóa
- 🔍 Nhận diện kỹ thuật tấn công phổ biến trên Windows: upload file, malware
- 🧠 Rèn luyện tư duy phân tích luồng tấn công, hành vi attacker và mã độc
- 💼 Hiểu bản chất của nhà phân tích mạng và quy trình giám sát an ninh thực tế

Bài thực hành mô phỏng quy trình thực tế khi chỉ có log EDR/Sysmon để điều tra máy nghi nhiễm.

## 🎯 Mục Đích

Giúp bạn hiểu sâu và nắm vững kỹ năng phân tích log Sysmon bằng Kibana/ELK Stack để truy vết chuỗi tấn công từ endpoint Windows, hiểu luồng tấn công, và rèn luyện tư duy SOC Analyst.

Sau bài lab, bạn sẽ có khả năng:
- Đọc, lọc và liên kết Event ID Sysmon để tái hiện timeline tấn công hoàn chỉnh
- Phát hiện IoC: file độc hại, tiến trình sinh ra, command line, kết nối mạng
- Nhận diện kỹ thuật tấn công phổ biến trên Windows
- Hunt threat và viết query hiệu quả trên Kibana

## 📋 Yêu Cầu Đối Với Sinh Viên

Để hoàn thành bài lab hiệu quả, bạn cần kiến thức cơ bản sau:

- 🪟 Kiến thức nền tảng Windows: Hiểu tiến trình hệ thống (chrome.exe, mshta.exe, powershell.exe, cmd.exe, conhost.exe, svchost.exe...)
- 📋 Kiến thức cơ bản về Sysmon và Event ID chính:
  - **Event ID 1**: Process creation
  - **Event ID 3**: Network connection
  - **Event ID 7**: Image loaded
  - **Event ID 11**: File creation
  - **Event ID 15**: Alternate Data Stream
  - **Event ID 22**: DNS query
- 🔍 Hiểu các trường quan trọng: ProcessGuid, Image, CommandLine, ParentImage, Hashes, User, DestinationIp, DestinationPort...
- 📊 Kỹ năng sử dụng Kibana: Import file NDJSON vào Elasticsearch
- ⚔️ Kiến thức cơ bản về kỹ thuật tấn công Windows phổ biến

## 🚀 Khởi Động Bài Lab

1. **Tải bài lab**:
   ```bash
   imodule https://github.com/Lab-SOC-Analysis/lab-nsm-sysmon-analysis/raw/refs/heads/master/imodule.tar
   ```

2. **Chạy bài lab**:
   ```bash
   labtainer -r nsm-sysmon-analysis
   ```
   > 💡 **Lưu ý**: Khi được yêu cầu nhập email, sử dụng mã sinh viên của bạn để phục vụ chấm điểm.

Sau khi khởi động, hai terminal ảo sẽ xuất hiện:
- **siem-elk**: Máy chủ ELK (SIEM)
- **soc**: Máy phân tích (SOC Analyst)

Kiểm tra IP của máy:
```bash
ifconfig
```

## 🛠️ Nội Dung Thực Hành

### Task 1: Khởi Động ELK Stack Trên Máy Chủ

Trên máy **siem-elk**, khởi động các dịch vụ:

1. **Elasticsearch**:
   ```bash
   sudo systemctl start elasticsearch
   sudo systemctl enable elasticsearch
   sudo systemctl status elasticsearch
   ```
   Kiểm tra: `curl http://<IP máy chủ>:9200` hoặc truy cập bằng Firefox.

2. **Kibana**:
   ```bash
   sudo systemctl start kibana
   sudo systemctl enable kibana
   sudo systemctl status kibana
   ```

3. **Logstash**:
   ```bash
   sudo -u logstash /usr/share/logstash/bin/logstash --path.settings /etc/logstash -t
   sudo systemctl restart logstash
   sudo systemctl status logstash
   sudo systemctl enable logstash
   ```

### Task 2: Phân Tích File Sysmon Log Trên Máy ELK

1. Trên máy **soc**, mở Firefox và truy cập ELK: `http://<IP máy chủ>:5601`
   ```bash
   firefox &
   ```

2. Trên máy **siem-elk**, upload file sysmon-analyst.ndjson:
   - Vào Kibana > Analytics > Discover > Upload a file
   - Chọn file sysmon-analyst.ndjson > Import > Đặt tên data (theo MSV)

3. Trong Discover, query thời gian: May 7, 2021 @ 12:00:00.000 đến May 8, 2021 @ 00:00:00.000

### Giao Diện ELK Stack

Bài lab tạo sẵn file `Q_A_form` với chuỗi ngẫu nhiên để chống sao chép. Đọc câu hỏi, phân tích log, điền vào form, và export bản ghi để checkwork.

**Playbook**: Phân tích theo Event ID từ quan trọng đến các trường liên quan như ProcessID, Image,...

## 🏁 Kết Thúc Bài Lab

Trên terminal đầu tiên:
```bash
stoplab nsm-sysmon-analysis
```

File zip kết quả sẽ được tạo và lưu tại vị trí hiển thị.

**Khởi động lại** (nếu cần):
```bash
labtainer -r nsm-sysmon-analysis
```

## 🏗️ Thiết Kế Bài Thực Hành

- **Môi trường**: 2 container Docker trên Ubuntu:
  - **siem-elk** (172.5.0.3): Máy chủ SIEM
  - **soc** (172.5.0.2): Máy phân tích
- **Mạng**: LAN 172.5.0.0/24, Gateway 172.5.0.1
- **Files**: sysmon-analyst.ndjson (log cần phân tích), Q_A_form (form trả lời)

**Nhiệm vụ chính** (dựa trên Q_A_form):
- **Task 1**: Tìm tệp tin tải về và cấp quyền cho attacker
- **Task 2**: Tìm log kích hoạt tệp, thực thi qua PowerShell, file tải về qua cổng/IP nào
- **Task 3**: Hiểu cách file độc hại thực thi sử dụng biến môi trường gì
- **Task 4**: Tìm tiến trình LOLBIN thực hiện lệnh độc hại
- **Task 5**: Tìm tiến trình thực thi các lệnh
- **Task 6**: Tìm việc malware tải tool và cố gắng leo thang đặc quyền
- **Task 7**: Tìm cách malware leo thang bằng tool nào
- **Task 8**: Malware sử dụng tool lấy reverse shell, hiểu tại sao attacker làm được

Symbol `PTIT` trong Q_A_form được thay thế ngẫu nhiên. Đáp án được hash để bảo mật.

## 📚 Tài Liệu Tham Khảo

- [Sysmon Documentation](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [ELK Stack Documentation](https://www.elastic.co/guide/index.html)
- [Kibana User Guide](https://www.elastic.co/guide/en/kibana/current/index.html)
- [MITRE ATT&CK for Windows Attacks](https://attack.mitre.org/techniques/T1055/) (Privilege Escalation)
- [Windows Process Analysis](https://docs.microsoft.com/en-us/windows/win32/procthread/processes-and-threads)

## 🤝 Đóng Góp

Nếu bạn có góp ý hoặc cải tiến, hãy tạo issue hoặc pull request trên [GitHub](https://github.com/Lab-SOC-Analysis/lab-nsm-sysmon-analysis).

Chúc bạn hoàn thành bài lab thành công và học hỏi nhiều điều thú vị! 🚀

---

*Được phát triển bởi Vray – Bài lab cho môn An Ninh Mạng*
