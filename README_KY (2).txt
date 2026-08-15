from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse
from pathlib import Path
import sqlite3, json, os

HOST = "127.0.0.1"
PORT = 5000
BASE_DIR = Path(__file__).resolve().parent
DB = BASE_DIR / "zaman_shamy.db"

TABLES = {
    "students": ["full_name", "course", "phone", "parent_info"],
    "teachers": ["full_name", "position", "phone"],
    "applications": ["full_name", "phone", "birth_date", "parent_info", "course"],
    "documents": ["title", "category", "file_url"],
}
REQUIRED = {
    "students": ["full_name", "course"],
    "teachers": ["full_name"],
    "applications": ["full_name", "phone"],
    "documents": ["title", "category"],
}


def get_db():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    return conn


def init_db():
    conn = get_db()
    conn.executescript("""
    CREATE TABLE IF NOT EXISTS students (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        full_name TEXT NOT NULL,
        course TEXT NOT NULL,
        phone TEXT DEFAULT '',
        parent_info TEXT DEFAULT ''
    );
    CREATE TABLE IF NOT EXISTS teachers (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        full_name TEXT NOT NULL,
        position TEXT DEFAULT '',
        phone TEXT DEFAULT ''
    );
    CREATE TABLE IF NOT EXISTS applications (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        full_name TEXT NOT NULL,
        phone TEXT NOT NULL,
        birth_date TEXT DEFAULT '',
        parent_info TEXT DEFAULT '',
        course TEXT DEFAULT ''
    );
    CREATE TABLE IF NOT EXISTS documents (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT NOT NULL,
        category TEXT NOT NULL,
        file_url TEXT DEFAULT ''
    );
    """)
    conn.commit()
    conn.close()


def row_to_dict(row):
    return dict(row) if row else None


def send_json(handler, status, payload):
    raw = json.dumps(payload, ensure_ascii=False).encode("utf-8")
    handler.send_response(status)
    handler.send_header("Content-Type", "application/json; charset=utf-8")
    handler.send_header("Access-Control-Allow-Origin", "*")
    handler.send_header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
    handler.send_header("Access-Control-Allow-Headers", "Content-Type")
    handler.send_header("Content-Length", str(len(raw)))
    handler.end_headers()
    handler.wfile.write(raw)


def send_file(handler, path):
    raw = path.read_bytes()
    handler.send_response(200)
    handler.send_header("Content-Type", "text/html; charset=utf-8")
    handler.send_header("Access-Control-Allow-Origin", "*")
    handler.send_header("Content-Length", str(len(raw)))
    handler.end_headers()
    handler.wfile.write(raw)


def read_json(handler):
    try:
        length = int(handler.headers.get("Content-Length", "0"))
        if length == 0:
            return {}
        raw = handler.rfile.read(length)
        data = json.loads(raw.decode("utf-8"))
        return data if isinstance(data, dict) else None
    except (ValueError, json.JSONDecodeError, UnicodeDecodeError):
        return None


class APIHandler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        print(fmt % args)

    def do_OPTIONS(self):
        self.send_response(204)
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        self.send_header("Access-Control-Allow-Headers", "Content-Type")
        self.end_headers()

    def route(self):
        parts = [x for x in urlparse(self.path).path.strip("/").split("/") if x]
        if len(parts) == 2 and parts[0] == "api" and parts[1] in TABLES:
            return parts[1], None
        if len(parts) == 3 and parts[0] == "api" and parts[1] in TABLES and parts[2].isdigit():
            return parts[1], int(parts[2])
        return None, None

    def do_GET(self):
        path = urlparse(self.path).path
        if path in ("", "/"):
            index = BASE_DIR / "static" / "index.html"
            if index.exists():
                return send_file(self, index)
            return send_json(self, 200, {"name": "Zaman Shamy API", "status": "ok"})
        if path == "/api/health":
            return send_json(self, 200, {"status": "ok", "database": str(DB.name)})

        table, ident = self.route()
        if not table:
            return send_json(self, 404, {"error": "Route табылган жок"})

        conn = get_db()
        try:
            if ident is None:
                rows = conn.execute(f"SELECT * FROM {table} ORDER BY id DESC").fetchall()
                return send_json(self, 200, [row_to_dict(r) for r in rows])
            row = conn.execute(f"SELECT * FROM {table} WHERE id = ?", (ident,)).fetchone()
            if not row:
                return send_json(self, 404, {"error": f"{table} ичинде ID={ident} табылган жок"})
            return send_json(self, 200, row_to_dict(row))
        finally:
            conn.close()

    def do_POST(self):
        table, ident = self.route()
        if not table or ident is not None:
            return send_json(self, 404, {"error": "POST үчүн /api/<table> колдон"})

        data = read_json(self)
        if data is None:
            return send_json(self, 400, {"error": "JSON туура эмес"})
        missing = [field for field in REQUIRED[table] if not str(data.get(field, "")).strip()]
        if missing:
            return send_json(self, 400, {"error": "Милдеттүү талаалар бош", "missing": missing})

        fields = TABLES[table]
        values = [data.get(field, "") for field in fields]
        placeholders = ",".join("?" for _ in fields)
        conn = get_db()
        try:
            cur = conn.execute(
                f"INSERT INTO {table} ({','.join(fields)}) VALUES ({placeholders})",
                values,
            )
            conn.commit()
            row = conn.execute(f"SELECT * FROM {table} WHERE id = ?", (cur.lastrowid,)).fetchone()
            return send_json(self, 201, row_to_dict(row))
        finally:
            conn.close()

    def do_PUT(self):
        table, ident = self.route()
        if not table or ident is None:
            return send_json(self, 404, {"error": "PUT үчүн /api/<table>/<id> колдон"})

        data = read_json(self)
        if data is None:
            return send_json(self, 400, {"error": "JSON туура эмес"})
        missing = [field for field in REQUIRED[table] if not str(data.get(field, "")).strip()]
        if missing:
            return send_json(self, 400, {"error": "Милдеттүү талаалар бош", "missing": missing})

        fields = TABLES[table]
        assignments = ", ".join(f"{field} = ?" for field in fields)
        values = [data.get(field, "") for field in fields] + [ident]
        conn = get_db()
        try:
            cur = conn.execute(f"UPDATE {table} SET {assignments} WHERE id = ?", values)
            conn.commit()
            if cur.rowcount == 0:
                return send_json(self, 404, {"error": f"{table} ичинде ID={ident} табылган жок"})
            row = conn.execute(f"SELECT * FROM {table} WHERE id = ?", (ident,)).fetchone()
            return send_json(self, 200, row_to_dict(row))
        finally:
            conn.close()

    def do_DELETE(self):
        table, ident = self.route()
        if not table or ident is None:
            return send_json(self, 404, {"error": "DELETE үчүн /api/<table>/<id> колдон"})

        conn = get_db()
        try:
            cur = conn.execute(f"DELETE FROM {table} WHERE id = ?", (ident,))
            conn.commit()
            if cur.rowcount == 0:
                return send_json(self, 404, {"error": f"{table} ичинде ID={ident} табылган жок"})
            return send_json(self, 200, {"message": "Ийгиликтүү өчүрүлдү", "id": ident})
        finally:
            conn.close()


if __name__ == "__main__":
    init_db()
    print(f"Zaman Shamy API иштеп жатат: http://{HOST}:{PORT}")
    ThreadingHTTPServer((HOST, PORT), APIHandler).serve_forever()
