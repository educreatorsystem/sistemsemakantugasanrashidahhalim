# Sistem Semakan Penghantaran Tugasan Murid

Aplikasi web untuk merekod penghantaran buku kerja atau tugasan murid, mengira mata terkumpul dan memaparkan dashboard rekod untuk analisis serta cetakan.

## Fail dalam pakej ini

```text
.
├── index.html
├── README.md
└── apps-script
    └── Code.gs
```

## Bahagian yang perlu ditukar

### 1. Dalam `index.html`

Cari bahagian ini dan tampal pautan baharu:

```js
const STUDENT_SHEET_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vT3_fPwWem0Rxn7_h13qWgqYvP6v28T5GaeaM6c7XGv5e_-KwtYnnbSRcq9agCqSRpQI2V6RRjMShGb/pub?gid=0&single=true&output=csv";
const SUBJECT_SHEET_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vT3_fPwWem0Rxn7_h13qWgqYvP6v28T5GaeaM6c7XGv5e_-KwtYnnbSRcq9agCqSRpQI2V6RRjMShGb/pub?gid=2122786713&single=true&output=csv";
const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbxB2oX-rxxRJud4p9hCvQRzKRNAnzkkLk5ARd_nOF-6HVsiFAW2suIYL0YEtJlspq2t2g/exec";
```

### 2. Dalam `apps-script/Code.gs`

Cari bahagian ini dan tampal nilai baharu:

```js
const SPREADSHEET_ID = '1-RB9taRkKYkJC10uMJH7pFjSWWVfEYNNYc1YptdSdn0';
const STUDENT_SHEET_URL = 'https://docs.google.com/spreadsheets/d/e/2PACX-1vT3_fPwWem0Rxn7_h13qWgqYvP6v28T5GaeaM6c7XGv5e_-KwtYnnbSRcq9agCqSRpQI2V6RRjMShGb/pub?gid=0&single=true&output=csv';
const SUBJECT_SHEET_URL = 'https://docs.google.com/spreadsheets/d/e/2PACX-1vT3_fPwWem0Rxn7_h13qWgqYvP6v28T5GaeaM6c7XGv5e_-KwtYnnbSRcq9agCqSRpQI2V6RRjMShGb/pub?gid=2122786713&single=true&output=csv';
```

## Format Google Sheet sumber dropdown

### CSV nama murid

```text
KELAS,NAMA MURID
```

Contoh:

```text
4 JUPITER,ALI BIN ABU
4 JUPITER,SITI BINTI AMINAH
```

### CSV subjek

```text
BIL,SUBJEK
```

Contoh:

```text
1,BAHASA MELAYU
2,SAINS
```

## Cara setup Apps Script

1. Buka Google Sheet utama yang akan menyimpan rekod.
2. Pergi ke `Extensions > Apps Script`.
3. Padam kod sedia ada dan tampal kandungan fail `apps-script/Code.gs`.
4. Tukar `SPREADSHEET_ID`, `STUDENT_SHEET_URL` dan `SUBJECT_SHEET_URL`.
5. Klik `Save`.
6. Pergi ke `Deploy > Manage deployments`.
7. Pilih `New deployment` atau `Edit deployment`.
8. Tetapan Web App:
   - Execute as: `Me`
   - Who has access: `Anyone`
9. Salin URL Web App yang berakhir dengan `/exec`.
10. Tampal URL itu pada `APPS_SCRIPT_URL` dalam `index.html`.

## Cara publish di GitHub Pages

1. Buat repository baharu di GitHub.
2. Upload fail `index.html`, `README.md`, dan folder `apps-script`.
3. Pergi ke `Settings > Pages`.
4. Pada bahagian `Build and deployment`, pilih:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Klik `Save`.
6. Buka URL GitHub Pages yang diberikan selepas proses deploy selesai.

## Nota penting

- Selepas mengubah `Code.gs`, deploy Apps Script sebagai versi baharu.
- Selepas mendapat URL Apps Script baharu, tampal semula dalam `index.html` dan commit/update fail di GitHub.
- Pastikan Google Sheet sumber dropdown telah dipublish sebagai CSV.
- Fail `index.html` boleh terus diletakkan di root GitHub repository.
