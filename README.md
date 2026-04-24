# Mksvt-HACKath0n 2026 — Best Lviv 2026

Цей репозиторій містить рішення двох завдань, виконаних під час хакатону **Best Lviv 2026**:

- `competition/` — **GPS-denied INS + BARO навігація**: реконструкція 3D траєкторії \(`timestamp, x, y, z`\) з асинхронних IMU + барометрів (GPS використовується лише для пост-оцінки якості).
- `test-task/` — **UAV telemetry analysis + 3D візуалізація**: завантаження ArduPilot `.BIN`, парсинг телеметрії (GPS/IMU/ATT), розрахунок метрик і 3D-візуалізація польоту (Cesium/Three.js) з дашбордом.

## Структура репозиторію

```text
.
├── competition/          # Основне змагання: INS+BARO, GPS-denied
│   ├── backend/          # Python (INS pipeline + тести/нотатки)
│   └── frontend/         # React + Vite (3D viewer + графіки)
└── test-task/            # Тестове завдання: аналіз телеметрії БПЛА
    ├── backend/          # FastAPI + парсер .BIN + метрики
    └── frontend/         # Next.js (Cesium/Three.js) + дашборд
```

## `competition/` — INS + BARO Navigation (GPS-denied)

**Ідея:** відновити безперервну траєкторію у локальному ENU \(`x`=East, `y`=North, `z`=Up\) з кількох IMU та двох барометрів. **GPS не використовується** для фільтрації/злиття/корекції стану — лише в модулі оцінки після завершення побудови траєкторії.

### Запуск backend (Python)

```bash
cd competition/backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# приклад запуску (див. competition/README.md для повного переліку параметрів)
python -m src.main \
  --imu data/raw/imu.csv \
  --baro data/raw/baro.csv \
  --out data/outputs \
  --config config/default.yaml \
  --timestamp-unit us
```

### Запуск frontend (React + Vite)

Frontend очікує API на `:8000` і проксіть `/api/*` на бекенд.

```bash
# API
cd competition/backend/ins_backend
uvicorn api.server:app --reload --port 8000

# UI (в іншому терміналі)
cd competition/frontend
npm install
npm run dev
```

Деталі, контракти вводу/виводу та тести: `competition/README.md`, `competition/backend/ins_backend/README.md`.

## `test-task/` — UAV Telemetry Analysis & 3D Visualization

**Ідея:** завантажити ArduPilot `.BIN`, витягнути GPS/IMU/ATT, привести GPS до локальної ENU, порахувати метрики/аналіз, і відобразити політ у 3D та на графіках у веб-інтерфейсі.

### Локальний запуск (без Docker)

#### Backend (FastAPI)

```bash
cd test-task
python -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
uvicorn app.main:app --reload --app-dir backend
```

#### Frontend (Next.js)

```bash
cd test-task/frontend
npm install --legacy-peer-deps
npm run dev
```

Опційно можна задати змінні середовища (якщо API/ресурси не дефолтні):

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_CESIUM_BASE_URL=https://cdn.jsdelivr.net/npm/cesium@1.120.0/Build/Cesium/
```

### Запуск через Docker Compose

```bash
cd test-task
docker compose up -d --build
```

Деталі архітектури та реалізації: `test-task/README.md`, `test-task/ARCHITECTURE.md`, `test-task/IMPLEMENTATION_SUMMARY.md`.

## Тести

- `competition/backend`:

```bash
cd competition/backend
pytest -q
```

- `test-task/backend`:

```bash
cd test-task
pytest backend/tests
```

## Нотатки

- Обидві частини — це **окремі міні-проєкти** з власними залежностями та інструкціями запуску.
- Якщо потрібно оформити репозиторій під демо (скріншоти, one-liner запуск, опис API, приклади файлів), скажи — додам секцію “Demo” і приклади.

