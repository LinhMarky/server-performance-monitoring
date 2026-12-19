# hướng dẫn chạy demo trên thiết bị:
-> mở 3 tab powershell và chạy từng câu lệnh:

## tab1:
B1: cd C:\Users\TuHuynh\OneDrive\HocTap\Cong_Nghe_Nen_Tang
B2: C:\Windows\System32\OpenSSH\ssh.exe -i de20-server-key.pem ubuntu@3.26.226.194
B3: cd ~/server-performance-monitoring
B4: bash scripts/db.sh drop-index && bash scripts/db.sh validate

## tab2:
B5: cd C:\Users\TuHuynh\OneDrive\HocTap\Cong_Nghe_Nen_Tang
B6: C:\Windows\System32\OpenSSH\ssh.exe -i de20-server-key.pem -N -L 3001:127.0.0.1:3001 ubuntu@3.26.226.194

## tab3:
B7: cd C:\Users\TuHuynh\OneDrive\HocTap\Cong_Nghe_Nen_Tang\myRepo\server-performance-monitoring\load-test
B8: ls <kiểm tra file>
B9: k6 version <kiểm tra k6>

## Mở web và truy cập địa chỉ:
*localhost:3001
*3.26.226.194:3000

## return tab1:
B10: bash scripts/functional-check.sh

## return tab3:
B11: k6 run -e VUS=200 -e WARMUP=10s -e DURATION=40s test.js

## return tab1 agains:
B12: bash scripts/db.sh explain -v code=SV0199999
B13: bash scripts/db.sh create-index
B14: bash scripts/db.sh explain -v code=SV0199999

## return tab3 agains:
B15: chạy lại k6.