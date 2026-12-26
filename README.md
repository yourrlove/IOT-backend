<p align="center">
  <img src="assets/card.svg" alt="IOT-Mobile + IOT-backend — IoT face registration" width="100%">
</p>

# IOT-backend

Backend for the IoT face-registration system. An Express API stores accounts,
registered faces and history in SQLite; a Python worker using `face_recognition`
crops faces, computes embeddings and compares them; an MQTT broker (Mosquitto) is
included for the IoT side.

## Features

- JWT authentication and role-based accounts (admin, manager and staff in the mobile app)
- Face registration: upload an image, crop the face and store its embedding
- Face detection / embedding endpoints for matching new captures against registered faces
- Registration history and face-registration statistics
- Serves original uploads, processed face crops and history images statically
- Docker Compose setup with the API and an Eclipse Mosquitto broker (port 1883)

## Tech stack

Node.js · Express 4 · SQLite (`sqlite3`) · Python 3 (`face_recognition`, OpenCV,
Pillow, NumPy) · JWT · Multer · Docker Compose · Mosquitto

## API

Routes are mounted at the root in `app.js`:

| Router | Endpoints (examples) |
|---|---|
| `routes/auth.js` | login / authentication |
| `routes/accounts.js` | account management |
| `routes/regisImage.js` | `POST /register-face`, `POST /detect-face`, `DELETE /delete-face/:id`, `GET /getimagebyID/:accountId`, `GET /getAllDataWithUsername`, `GET /getFaceRegistrationStats` |
| `routes/histories.js` | history records |

Static files: `/uploads`, `/histories`, `/process`.

## Getting started

```bash
npm install

# Python dependencies for the face worker
pip install face_recognition opencv-python pillow numpy

# .env: PORT, JWT_SECRET_KEY (the DB_* entries are unused — SQLite path is fixed below)
docker compose up -d --build
# or: node app.js
```

The SQLite file is created at `config/database.db` (tables are created on startup in
`config/database.js`).

## Project layout

```
app.js                    Express entry point, static routes, SQLite ping
config/                   database.js (SQLite), viewEngine.js
controller/               accounts, authentication, histories, regisImage
routes/                   auth, accounts, regisImage, histories
model/face_crop.py        face detection, cropping and embedding worker
mosquitto/                Mosquitto broker config for the MQTT side
public/                   uploaded, processed and history images
Dockerfile / docker-compose.yaml
```

## Notes

- `controller/regisImageController.js` shells out to the Python script using a
  hard-coded Windows path (`E:\.kltn\source_code\backend\model\face_crop.py`); update it
  for your machine before running face detection.
- The repository contains a committed `.env` file — rotate those credentials and
  move secrets out of version control.

## License

MIT
