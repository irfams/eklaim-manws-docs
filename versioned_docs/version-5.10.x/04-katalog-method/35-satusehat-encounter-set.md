# 35. Set Encounter SatuSehat

Method ini digunakan untuk mengisi data Encounter SATUSEHAT pada klaim berdasarkan nomor SEP.

**Request Body:**

```json
{
  "metadata": {
    "method": "satusehat_encounter_set",
    "nomor_sep": "0301R0011117V000088"
  },
  "data": {
    "encounters": [
      "8911adc5-2d53-48e9-97ae-644f5ec33b74"
    ]
  }
}
```

**Keterangan parameter:**

- **`nomor_sep`**: nomor SEP klaim
- **`encounters`**: array berisi ID Encounter dari SATUSEHAT

**Response:**

```json
{
  "metadata": {
    "code": 200,
    "message": "Ok"
  },
  "data": [
    {
      "encounter_id": "8911adc5-2d53-48e9-97ae-644f5ec33b74",
      "valid": true,
      "data": {
        "encounter_id": "8911adc5-2d53-48e9-97ae-644f5ec33b74",
        "encounter_class": "AMB",
        "period_start": "2023-11-06T07:30:00+00:00",
        "patient_id": "100000030006",
        "patient_name": "John Smith"
      }
    }
  ]
}
```

**Keterangan response:**

- **`encounter_id`**: ID Encounter yang dikirim
- **`valid`**: status validitas Encounter
- **`data`**: ringkasan data Encounter, terdiri dari:
  - **`encounter_id`**: ID Encounter
  - **`encounter_class`**: kelas Encounter, contoh `AMB` (rawat jalan)
  - **`period_start`**: waktu mulai Encounter
  - **`patient_id`**: ID pasien
  - **`patient_name`**: nama pasien
