ตรง gzip_disable "msie6"; แก้เป็น gzip_disable msie6; 

ถ้าต้องการ เกี่ยวกับภาพ image/bmp image/png image/gif image/jpeg image/jpg แต่ ไม่มีผล

หมายเหตุ อาจจะ error ตรง gzip on; ก็ #gzip on; ไปซะ 

location ~ ^/(images/|img/|javascript/|js/|css/|stylesheets/|flash/|media/|static/|robots.txt|humans.txt|favicon.ico) {
     # root /var/www; // ที่เก็บไฟล์
    }

https://www.digitalocean.com/community/tutorials/how-to-add-the-gzip-module-to-nginx-on-ubuntu-14-04
