### Login vào server (Remote desktop)

### vào thư mục, lấy code mới nhất: 

```bash
cd C:\website\starvision-dev.oicsoft.com\source\backend
git pull origin master
```

### chạy ứng dụng (dùng cmd)

```
set PORT=3001
npm run pm2 delete starvision-dev.oicsoft.com
npm run pm2 start ./bin/www -- --name starvision-dev.oicsoft.com -i 2 -l C:/website/starvision-dev.oicsoft.com/logs/logs.txt
```

#### ghi chú:

* **KHÔNG** chạy file `deploy-dev.bat` hoặc `deploy-win.bat`!!!
* bản dev chạy trên port 3001, kết nối tới database `starvision-dev.oic.com`
* bản prod chạy trên port 3000, database `starvision.oic.com`

