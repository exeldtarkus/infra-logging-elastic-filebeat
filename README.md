
# 📘 Infra Logging

Konfigurasi **infrastruktur logging** berbasis **Filebeat + Docker Compose** untuk mengumpulkan log dari aplikasi/container dan mengirimkannya ke sistem observability (mis. Elasticsearch & Kibana). Repositori ini sengaja dibuat sederhana agar mudah dijalankan di lingkungan development maupun produksi kecil.

> Jika Anda baru pertama kali mengatur logging stack, fokus dulu menjalankan Filebeat-nya. Nanti bisa ditambah Elastic/Kibana/Logstash sesuai kebutuhan.

---

## 📂 Struktur Folder

```
infra-logging-elastic-filebeat/
├─ docker-compose.yml      # Docker Compose utama untuk Filebeat (opsional)
├─ filebeat.yml            # Konfigurasi Filebeat global
└─ logs/
   ├─ ms-auth.log
   └─ ms-etc.log
```

> **Catatan:** Memiliki dua set file (`root/` dan `logs/`) memudahkan eksperimen/config beragam. Pilih salah satu set yang ingin dijalankan.

---

## 🚀 Cara Menjalankan

1. **Clone & Masuk ke folder:**
   ```bash
   git clone <URL-REPO-ANDA> infra-logging-elastic-filebeat
   cd infra-logging-elastic-filebeat
   ```

2. **Jalankan layanan (pilih salah satu lokasi compose):**
   - Dari root repo:
     ```bash
     docker-compose up -d
     ```
   - Atau dari folder `logs/`:
     ```bash
     cd logs
     docker-compose up -d
     ```

3. **Verifikasi container:**
   ```bash
   docker ps
   ```

4. **Cek log Filebeat:**
   ```bash
   docker logs -f filebeat
   ```

Jika konfigurasi benar, Filebeat akan membaca log container/file sesuai `filebeat.yml` lalu mengirimnya ke output (Elasticsearch/Logstash/Kafka — tergantung konfigurasi).

---

## ⚙️ Konfigurasi Utama

### 1) Input (sumber log)
Contoh input container log:
```yaml
filebeat.inputs:
  - type: container
    paths:
      - /var/lib/docker/containers/*/*.log
    processors:
      - add_locale: ~
      - add_host_metadata: ~
```

### 2) Output (tujuan log)
Contoh output ke Elasticsearch:
```yaml
output.elasticsearch:
  hosts: ["http://elasticsearch:9200"]
  username: "${ELASTIC_USERNAME:elastic}"
  password: "${ELASTIC_PASSWORD:changeme}"
  index: "logs-%{+yyyy.MM.dd}"
setup.kibana:
  host: "http://kibana:5601"
```

> Ganti `hosts`, `username`, `password`, dan `host kibana` sesuai lingkungan Anda. Variabel dapat diatur via `.env`.

### 3) Docker Compose (ringkas)
Contoh service Filebeat minimal:
```yaml
version: "3.8"
services:
  filebeat:
    image: elastic/filebeat:8.14.3
    container_name: filebeat
    user: root
    volumes:
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
    environment:
      - ELASTIC_USERNAME=${ELASTIC_USERNAME:-elastic}
      - ELASTIC_PASSWORD=${ELASTIC_PASSWORD:-changeme}
    command: ["--strict.perms=false"]
    restart: unless-stopped
```

> `--strict.perms=false` memudahkan saat file config di-mount dari host development.

---

## 📊 Alur Data

```
[App/Container Logs] → [Filebeat] → (Elasticsearch/Logstash/Kafka) → [Kibana/Grafana/Downstream]
```

---

## 🔐 Keamanan & Praktik Baik

- Gunakan user/role khusus untuk Filebeat (hindari superuser).
- Simpan kredensial di **.env** atau secret manager.
- Batasi volume mount ke path yang diperlukan saja.
- Atur **retensi index** (ILM) di Elasticsearch agar disk tidak penuh.
- Review `processors` untuk menyaring data sensitif (PII).

---

## 🧪 Troubleshooting Singkat

- **Filebeat tidak start** → cek indentasi YAML, perizinan file, dan versi image.
- **Tidak ada data masuk ke Elasticsearch** → cek `hosts`, network, firewall; lihat `docker logs -f filebeat`.
- **Index tidak muncul** → pastikan template/ilm aktif atau buat index manual di Kibana.
- **Banyak field tidak ter-parse** → aktifkan module (nginx/mysql/dll) atau tambahkan `decode_json_fields` processor.

---

## 📜 Lisensi

Proyek ini mengikuti lisensi MIT (opsional—sesuaikan kebutuhan internal Anda).

---

## 🙌 Kontribusi

Issue/PR dipersilakan. Sertakan:
- OS + versi Docker/Compose
- Versi image Filebeat
- Potongan konfigurasi relevan (sensor data sensitif)
- Log error yang muncul
