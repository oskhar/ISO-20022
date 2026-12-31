---
tags:
  - cbpr/backend
edisi: "SR 2026"
---

# Praktikum backend

**Tiga latihan Python 3.10+** dengan data rekaan dan pustaka standar. Salin setiap blok Python secara utuh ke berkas sementara berbeda lalu jalankan misalnya `python3 latihan.py`. Gunakan mode normal supaya assertion aktif. Contoh tidak mengirim pesan ke jaringan. Angka, nama dan kebijakan lokal di sini semata untuk menguji konsep.

## 1 · Pilih profil sebelum membaca instruksi

Dua layanan memakai definisi sama di [[Sumber head.001#H0034|h. 34]]. Pengolah yang hanya membaca jenis pesan tidak bisa membedakannya. Data berikut merupakan potongan objek internal sesudah pembacaan, bukan XML lengkap atau pengganti XSD.

```python
from decimal import Decimal

profiles = {
    ("pacs.008.001.08", "swift.cbprplus.04"): "customer",
    ("pacs.008.001.08", "swift.cbprplus.stp.04"): "stp",
    ("pacs.009.001.08", "swift.cbprplus.04"): "core",
    ("pacs.009.001.08", "swift.cbprplus.cov.04"): "cov",
    ("pacs.009.001.08", "swift.cbprplus.adv.04"): "adv",
}

def check(m):
    kind = profiles.get((m["definition"], m["service"]))
    if kind is None:
        return "unknown-profile"
    if m["definition"] != m["document_type"] or m["biz_id"] != m["msg_id"]:
        return "header-conflict"
    if kind == "cov":
        required = {"Dbtr", "DbtrAgt", "CdtrAgt", "Cdtr"}
        if not required.issubset(m.get("underlying", set())):
            return "missing-underlying-party"
    if kind in ("customer", "stp"):
        if m.get("instructed") is None:
            return "missing-amount"
        if m["currency"] != m["settlement_currency"] and m.get("rate") is None:
            return "missing-rate"
        if kind == "stp" and not m.get("creditor_account"):
            return "missing-account"
    return kind

x = dict(definition="pacs.008.001.08", document_type="pacs.008.001.08",
         service="swift.cbprplus.04", biz_id="M1", msg_id="M1",
         instructed=Decimal("100.00"), currency="CAD",
         settlement_currency="USD", rate=Decimal("0.83"))
assert check(x) == "customer"
assert check(dict(x, service="unknown")) == "unknown-profile"
assert check(dict(x, msg_id="M2")) == "header-conflict"
assert check(dict(x, instructed=None)) == "missing-amount"
assert check(dict(x, rate=None)) == "missing-rate"
assert check(dict(x, service="swift.cbprplus.stp.04")) == "missing-account"
cov = dict(x, definition="pacs.009.001.08", document_type="pacs.009.001.08",
           service="swift.cbprplus.cov.04")
assert check(cov) == "missing-underlying-party"
assert check(dict(cov, underlying={"Dbtr","DbtrAgt","CdtrAgt","Cdtr"})) == "cov"
print("OK profil")
```

Hasil `OK profil`. Fungsi ini memeriksa beberapa aturan saja. Misalnya keberadaan kunci empat pihak tidak membuktikan identitas valid atau kecocokan dengan instruksi dasar. Tambahkan uji instruksi bebas STP sesuai [[Sumber pacs.008 STP#H0259|h. 259]].

## 2 · Dua pengembalian dan satu kiriman ulang

Pokok disimpan sebagai sen USD. Pembatasan contoh hanya transaksi satu mata uang, tanpa biaya, satu basis data dan pengembalian yang sudah disetujui. Nomor tindakan lokal berasal dari proses bisnis yang sudah menentukan identitas pengembalian. Jangan menggantinya dengan UETR asli.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE principal(id TEXT PRIMARY KEY, remaining INTEGER NOT NULL CHECK(remaining>=0));
CREATE TABLE effects(id TEXT PRIMARY KEY, payment TEXT NOT NULL, cents INTEGER NOT NULL);
CREATE TABLE outbox(id TEXT PRIMARY KEY, body TEXT NOT NULL);
INSERT INTO principal VALUES ('U1',10000);
""")

def apply_return(action, payment, cents):
    if type(cents) is not int or cents <= 0:
        raise ValueError("invalid-amount")
    with db:
        created = db.execute(
            "INSERT INTO effects VALUES (?,?,?) ON CONFLICT(id) DO NOTHING",
            (action, payment, cents))
        if created.rowcount == 0:
            old = db.execute("SELECT payment,cents FROM effects WHERE id=?",
                             (action,)).fetchone()
            if old != (payment, cents):
                raise ValueError("conflict")
            return "replay"
        changed = db.execute(
            "UPDATE principal SET remaining=remaining-? WHERE id=? AND remaining>=?",
            (cents, payment, cents))
        if changed.rowcount != 1:
            raise ValueError("unknown-or-over-limit")
        db.execute("INSERT INTO outbox VALUES (?,?)", (action, "return-recorded"))
    return "applied"

assert apply_return("R1","U1",3500) == "applied"
assert apply_return("R1","U1",3500) == "replay"
assert apply_return("R2","U1",4000) == "applied"
for key, amount, reason in [("R1",3600,"conflict"), ("R3",4000,"unknown-or-over-limit")]:
    try:
        apply_return(key,"U1",amount)
    except ValueError as e:
        assert str(e) == reason
    else:
        raise AssertionError("unexpected success")
assert db.execute("SELECT remaining FROM principal").fetchone() == (2500,)
for name in ("effects","outbox"):
    assert db.execute("SELECT COUNT(*) FROM "+name).fetchone() == (2,)
print("OK sisa USD 25.00")
db.close()
```

Hasil `OK sisa USD 25.00`. Jika batas terlampaui, pengecualian menyebabkan rollback sehingga efek R3 tidak tersimpan. Ini menguji pemutaran ulang berurutan dan pembaruan bersyarat. Belum menyimulasikan dua koneksi serentak, jurnal akuntansi penuh atau pengiriman lintas sistem. Hubungkan dengan [[Sumber pacs.004#H0416|h. 416]], [[Sumber pacs.004#H0437|h. 437]] dan [[Sumber pacs.004#H0441|h. 441]].

## 3 · Halaman rekening koran datang acak

Input disederhanakan menjadi satu rekening, satu mata uang, satu periode dan entri BOOK. Kolom berurutan adalah nomor halaman, penanda terakhir, saldo awal, daftar entri dan saldo penutup. Tiap entri berisi arah, nominal dan penanda pembalikan.

```python
def reconcile(pages):
    by_no = {}
    for page in pages:
        n = page[0]
        if n in by_no and by_no[n] != page:
            return "conflict"
        by_no[n] = page
    ends = [n for n,p in by_no.items() if p[1]]
    if len(ends) != 1 or ends[0] < 1 or set(by_no) != set(range(1, ends[0]+1)):
        return "incomplete"
    last = None
    for n in sorted(by_no):
        _, _, opening, entries, closing = by_no[n]
        if last is not None and last != opening:
            return "gap"
        amount = opening
        for direction, value, reversal in entries:
            assert value >= 0 and direction in ("CRDT", "DBIT")
            amount += value if direction == "CRDT" else -value
        if amount != closing:
            return "mismatch"
        last = closing
    return last

a = (1,False,1000,[("CRDT",120,False)],1120)
b = (2,False,1120,[("DBIT",40,False)],1080)
c = (3,True,1080,[("DBIT",120,True)],960)
assert reconcile([c,a]) == "incomplete"
assert reconcile([c,b,a,b]) == 960
assert reconcile([a,b,c,(2,False,1120,[],1120)]) == "conflict"
assert reconcile([a,b,(3,True,1081,[],1081)]) == "gap"
assert reconcile([a,b,(3,True,1080,[],960)]) == "mismatch"
print("OK saldo EUR 960")
```

Hasil `OK saldo EUR 960`. Penanda reversal tidak membalik arah kedua kali. Program belum memeriksa keberadaan entri asal yang dibalik. Periksa [[Sumber camt.053#H0610|h. 610]], [[Sumber camt.054#H0676|h. 676]] dan [[Rekonsiliasi]].

**Tugas lanjutan** · Hubungkan hasil ke [[Jurnal belajar]]. Jelaskan perbedaan hasil “incomplete” dengan saldo yang benar-benar salah. Gunakan [[Kamus backend]] bila ada istilah yang belum jelas.
