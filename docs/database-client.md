# Database Client Notes

วันที่: 10 กรกฎาคม 2026

## เปิด MySQL ใน Docker ด้วย DBeaver

ค่าจาก `docker-compose.yml`:

```text
Host: localhost
Port: 3306
Database: salesflow
Username: salesflow
Password: password
```

ก่อนเชื่อมต่อ ให้เปิด MySQL container:

```bash
docker compose up -d db
```

## Error: Public Key Retrieval is not allowed

ถ้า DBeaver แจ้ง:

```text
Public Key Retrieval is not allowed
```

สาเหตุโดยย่อ:

- MySQL 8 ใช้ authentication ที่ต้องแลก public key ในบางกรณี
- MySQL driver ของ client ไม่อนุญาตให้ดึง public key อัตโนมัติโดย default
- ใน local Docker สามารถแก้ด้วย connection property ได้

## วิธีแก้ใน DBeaver

ไปที่ connection settings ของ MySQL:

1. คลิกขวา connection
2. เลือก `Edit Connection`
3. ไปที่แท็บ `Driver properties`
4. เพิ่มหรือแก้ค่า:

```text
allowPublicKeyRetrieval = true
useSSL = false
```

แล้วกด test connection ใหม่

## ทำไมใช้ `useSSL=false`

สำหรับ local Docker development เราไม่ได้ตั้ง SSL certificate ระหว่างเครื่องกับ MySQL container

ดังนั้นใช้:

```text
useSSL=false
```

เพื่อบอก client ว่า connection นี้เป็น local dev ไม่ต้องพยายามใช้ SSL

## ข้อควรระวัง

ค่าพวกนี้เหมาะกับ local development เท่านั้น

ใน production ไม่ควรเปิด connection แบบง่าย ๆ โดยไม่คิดเรื่อง SSL, network access, password และ secret management

## ภาษาสัมภาษณ์

```text
For local Docker development, I connect to MySQL through localhost because port 3306 is mapped from the container. When using MySQL 8 with DBeaver, I enabled allowPublicKeyRetrieval for local authentication and disabled SSL because this is only a local development setup.
```

## Laravel ใน container ต้องใช้ `DB_HOST=db`

ถ้ารันคำสั่งนี้:

```bash
docker compose run --rm app php artisan migrate
```

คำสั่ง `php artisan migrate` ทำงานอยู่ข้างใน `app` container

ดังนั้นถ้า `.env` เขียนว่า:

```env
DB_HOST=localhost
```

Laravel จะพยายามหา MySQL ใน container เดียวกันกับ `app` ซึ่งไม่มี MySQL อยู่ จึงอาจเจอ error เช่น:

```text
SQLSTATE[HY000] [2002] No such file or directory
```

ใน Docker Compose ให้ใช้ชื่อ service เป็น host:

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=salesflow
DB_USERNAME=salesflow
DB_PASSWORD=password
```

เหตุผล:

- `db` คือชื่อ service ใน `docker-compose.yml`
- Docker Compose สร้าง internal network ให้ service คุยกันด้วยชื่อ service ได้
- `localhost` จากใน container หมายถึง container ตัวเอง ไม่ใช่เครื่อง host และไม่ใช่ MySQL container

อีกจุดที่ต้องเช็กคือชื่อ database/user ต้องสะกดตรงกับ `docker-compose.yml`

```yaml
MYSQL_DATABASE: salesflow
MYSQL_USER: salesflow
MYSQL_PASSWORD: password
```

จำง่าย:

```text
จาก DBeaver บนเครื่องเรา: Host = localhost
จาก Laravel ใน container: DB_HOST = db
```

## Error: `getaddrinfo for db failed`

ถ้าเจอ error แบบนี้:

```text
php_network_getaddresses: getaddrinfo for db failed: Name or service not known
```

ความหมายคือ `app` container resolve ชื่อ service `db` ไม่ได้

ปกติใน Docker Compose ถ้า `app` และ `db` อยู่ใน project/network เดียวกัน ชื่อ `db` ต้อง resolve ได้

ให้ตรวจตามลำดับนี้:

```bash
docker compose ps -a
docker network ls --filter name=resume
docker compose config
```

ตรวจ DNS จากใน `app` container:

```bash
docker compose run --rm app getent hosts db
docker compose run --rm app php -r "echo gethostbyname('db'), PHP_EOL;"
```

ถ้าปกติควรเห็น IP เช่น:

```text
172.x.x.x db
```

ถ้ายังไม่ได้ ให้ reset compose state:

```bash
docker compose down --remove-orphans
docker compose up -d db
docker compose run --rm app php artisan migrate
```

ข้อควรจำ:

- ต้องรันคำสั่งจากโฟลเดอร์ที่มี `docker-compose.yml`
- อย่ารัน `docker run` แยกเองถ้าต้องการให้ container เห็น service `db`
- service name ใน `.env` ต้องตรงกับชื่อใน `docker-compose.yml`
- ถ้าเปลี่ยน compose/network แล้วแปลก ๆ ให้ `docker compose down --remove-orphans` ก่อนลองใหม่
