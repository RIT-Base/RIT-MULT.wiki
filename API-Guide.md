# Guide Documentation

Dokumentasi ini membantu kamu buat mulai kontribusi di **RIT Multi-Utility Tools.**
Ikuti step by step ya, nggak usah buru-buru (*ᴗ͈ˬᴗ͈)ꕤ*.ﾟ

## 1. Getting Started

**Requirements:**
- Python ≥ 3.9
- Git sudah terinstall
- Text editor (VSCode)

**Langkah awal:**
```bash
#clone repo
git clone https://github.com/RIT-Base/RIT-MULT.git
```

## 2. Git & Github flow (Branching)

Kita pakai alur branch sederhana.

- `main` -> branch utama (jangan langsung push disini yah ᕙ(  •̀ ᗜ •́  )ᕗ).
- `feature/nama_tool` -> branch tempat kamu kerja.

```bash
#Contoh
git checkout -b feature/reverse_text
```

Kalo udah selesai coding -> commit -> push -> pull request.

## 3. Struktur Projek
```
project-root/
│
├── main.py          	# Gateway utama
├── tools/           	# Folder isi semua tools
│   ├── _template.py 	# Template bikin tool baru
│   ├── reverse_text.py  # Contoh tool
│   └── ...
├── requirements.txt 	# List library
└── README.md
```

## 4. Virtual Environment

Biar dependency nggak berantakan, aktifkan venv ദ്ദി(˵ •̀ ᴗ - ˵ ) ✧

```py
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate  	# Windows
```

## 5. Menjalankan Server API + Swagger UI

Install dependency:

```bash
pip install -r requirements.txt
```

Jalankan server:
```bash
uvicorn main:app --reload
```

Cek di browser:
```
http://127.0.0.1:8000/docs
```

## 6. Menulis Tool Pertama Kamu

Copy template: 
```bash
cp tools/_template.py tools/reverse_text.py
```

Atau, kamu juga bisa langsung duplikat filenya di VsCode (˶˃ ᵕ ˂˶), nah maksud command ini tuh biar gak usah rename lagi, jadi `template.py` di copy dan ganti nama jadi `reverse_text.py`

Edit isi `reverse_text.py`

```py
#Example
from fastapi import APIRouter
from pydantic import BaseModel

router = APIRouter()

class Input(BaseModel):
	text: str
@router.post("/reverse")
async def reverse_text(payload: Input):
	return {"result": payload.text[::-1]}
```

## 7. Plug & Play (Include Router)

Buka `main.py`, tambahkan:

```py
from tools import reverse_text
app.include_router(reverse_text.router, prefix="/text_tools", tags=["Text Tools"])
```

## 8. Test Aplikasimu
✨ Via Swagger UI
- Buka /docs, cari endpoint baru /text_tools/reverse.
- Klik → Coba masukkan input.

✨ Via curl
```bash
curl -X POST "http://127.0.0.1:8000/text_tools/reverse" \
-H "Content-Type: application/json" \
-d '{"text": "halo"}'
```

Output:
`{"result": "olah"}`

## 9. Update requirements.txt

Kalau kamu menambah library baru, jangan lupa update:
```py
pip freeze > requirements.txt
```

## 10. Code Style / Naming Convention
```bash
1. Nama file tool: snake_case (contoh: qr_generator.py)
2. Prefix endpoint jelas (contoh: /text_tools, /image_tools).
3. Jangan numpuk semua di [main.py](http://main.py/). (¬`‸´¬)
```

## 11. Troubleshooting (FAQ)
**Q: Error** `ModuleNotFoundError: No module named ...`

A: Pastikan venv aktif dan `pip install -r requirements.txt` sudah dijalankan.

**Q: Error** `Address already in use`

A: Server sebelumnya masih jalan -> matikan dulu (Ctrl+C), atau ganti port:

```bash
uvicorn masin:app --reload --port 8001
```

## 12. Pull Request
1. Commit perubahanmu:

Bisa lewat CLI.

```bash
git add .
git commit -m "Add reverse text tool"
git push origin feature/reverse_text
```

Atau lewat VsCode source control (GUI).

2. Buka Github -> buat Pull Request ke branch `main`

3. Tunggu review, lalu merge!