# Docker-first Laravel Notes

วันที่: 10 กรกฎาคม 2026

## ประเด็น: `docker compose run --rm app composer create-project laravel/laravel .` ใช้ได้ไหม

คำตอบคือ: ใช้ได้เฉพาะบางเงื่อนไข

## 1. `app` container มี Composer ไหม

ในโปรเจกต์นี้ `app` container มี Composer เพราะ `Dockerfile` มีบรรทัดนี้:

```dockerfile
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
```

ความหมาย:

- `composer:2` คือ Docker image ที่มี Composer อยู่แล้ว
- `COPY --from=composer:2` คือคัดลอกไฟล์ Composer จาก image นั้น
- `/usr/bin/composer` คือ path ของคำสั่ง composer ใน container

ดังนั้นคำสั่งนี้จึงมีโอกาสรันได้:

```bash
docker compose run --rm app composer --version
```

ถ้าคำสั่งนี้แสดง version แปลว่า `app` container มี Composer จริง

## 2. แล้วทำไม `composer create-project laravel/laravel .` อาจพัง

ปัญหาไม่ได้อยู่ที่ Composer อย่างเดียว แต่อยู่ที่จุด `.` ท้ายคำสั่ง

```bash
composer create-project laravel/laravel .
```

`.` หมายถึง "สร้าง Laravel ลงในโฟลเดอร์ปัจจุบัน"

แต่ตอนนี้โฟลเดอร์โปรเจกต์มีไฟล์อยู่แล้ว เช่น:

- `Dockerfile`
- `docker-compose.yml`
- `.dockerignore`
- `.env.example`
- `docs/`

Composer มักต้องการสร้าง project ใน directory ที่ว่าง ถ้า directory ไม่ว่าง อาจเจอ error ว่า directory ไม่ว่าง

## 3. วิธีที่ปลอดภัยกว่า

ทางเลือกที่แนะนำสำหรับ Docker-first workflow คือสร้าง Laravel ในโฟลเดอร์ชั่วคราวก่อน แล้วค่อยย้ายไฟล์ออกมา

แนวคิด:

```text
1. ใช้ container สร้าง Laravel ใน /tmp/salesflow
2. copy ไฟล์ Laravel กลับมาที่ /var/www/html
3. ระวังไม่ทับ Dockerfile, docker-compose.yml, docs
```

หรืออีกวิธีคือสร้าง Laravel ใน subfolder เช่น `src/` แล้วค่อยตัดสินใจว่าจะให้ project root เป็นแบบไหน

## 4. สิ่งที่ควรตรวจทุกครั้งก่อนเชื่อคำสั่ง AI

ถามตัวเอง 3 ข้อ:

1. service ที่เรียกมี command นั้นจริงไหม เช่น `composer`, `php`, `npm`
2. working directory ถูกไหม
3. คำสั่งนั้นต้องการ directory ว่างหรือไม่

## 5. ภาษาสัมภาษณ์

```text
I verified that Composer exists inside the app container before using it. I also avoided running create-project directly into a non-empty directory because Composer expects a clean target directory.
```

## 6. เพิ่ม Node สำหรับ Laravel + Inertia/Vue

Laravel + Jetstream + Inertia/Vue ต้องใช้ Node/NPM เพื่อจัดการ frontend assets เช่น Vue, Tailwind และ Vite

ในโปรเจกต์นี้เราเพิ่ม Node สองจุด:

1. ใน `Dockerfile`
2. ใน `docker-compose.yml`

### 6.1 Node ใน `Dockerfile`

```dockerfile
COPY --from=node:22-bookworm /usr/local/bin/node /usr/local/bin/node
COPY --from=node:22-bookworm /usr/local/lib/node_modules /usr/local/lib/node_modules

RUN ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx
```

ความหมาย:

- ดึง `node` จาก official Node image
- ดึง npm packages หลักของ Node มาด้วย
- สร้าง shortcut ให้เรียก `npm` และ `npx` ได้ใน `app` container

ใช้ตรวจได้ด้วยคำสั่ง:

```bash
docker compose build app
docker compose run --rm app node --version
docker compose run --rm app npm --version
```

### 6.2 Node service ใน `docker-compose.yml`

```yaml
node:
  image: node:22-bookworm
  working_dir: /var/www/html
  volumes:
    - ./src:/var/www/html
  ports:
    - "5173:5173"
  command: sh -c "npm install && npm run dev -- --host 0.0.0.0"
```

ความหมาย:

- `node` service ใช้รัน Vite dev server
- port `5173` คือ port ปกติของ Vite
- `--host 0.0.0.0` ทำให้ Vite เปิดให้เครื่อง host เข้าถึงได้
- mount `./src` เหมือน `app` เพื่อให้ PHP และ Node เห็น Laravel project ชุดเดียวกัน

### 6.3 ทำไมมี Node ทั้งใน `app` และ `node` service

เหตุผล:

- `app` มี `node/npm` เพื่อให้รันคำสั่งสั้น ๆ ได้ เช่น `npm install`, `npm run build`
- `node` service ใช้สำหรับรัน dev server ระหว่างพัฒนา เช่น `npm run dev`

ถ้าในอนาคตอยากลดความซ้ำซ้อน สามารถเลือกใช้แบบใดแบบหนึ่งได้ แต่ช่วงเรียนและพัฒนา MVP วิธีนี้อ่านง่ายและแยกหน้าที่ชัดเจน

