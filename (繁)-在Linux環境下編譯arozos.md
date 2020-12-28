前置條件
Linux操作系統 (本例以Ubuntu server作示範)
git
golang編譯器
最少10GB的儲存空間

1. 連接至你的伺服器 in macOS: `ssh [YOUR_IP_ADDRESS] -l [YOUR_USERNAME]`
2. `cd [DESIRED_FOLDER]` 切換目錄至你想安裝的地方
3. `git clone https://github.com/tobychui/arozos.git` 以複製此資料庫
4. `cd arozos/src`  切換目錄至src資料夾
5. `go build` 編譯arozos
6. `./arozos` 執行arozos server



