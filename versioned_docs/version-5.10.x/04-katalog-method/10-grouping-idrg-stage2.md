# 10. Grouping iDRG Stage 2

**Request Body:**

```json
{
  "metadata": {
    "method": "grouper",
    "stage": "2",
    "grouper": "idrg"
  },
  "data": {
    "nomor_sep": "000R222TEST",
    "topup_codes": "13031"
  }
}
```

**Keterangan parameter:**

- **`stage`**: diisi "2" (dua)
- **`topup_codes`**: diisi dengan code yang diperoleh dari grouping stage 1 pada segment `topup_options`. Untuk mengisi lebih dari satu pilihan top up, code-nya dijoin dengan tanda `#`. Jika batal top up maka diisi dengan # saja

**Response sukses:**

```json
{
  "metadata": {
      "code": 200,
      "message": "Ok"
  },
  "response_idrg": {
      "mdc_number": "18",
      "mdc_description": "Diseases and Disorders of the Musculoskeletal System and Connective Tissue",
      "drg_code": "1807119",
      "drg_description": "Hip Revision Proc.",
      "script_version": "1.0.33",
      "logic_version": "0.2.1831.202606291712",
      "cost_weight": "5.14",
      "kris_cost_weight": "0.08746979616924686",
      "sub_acute_weight": "0.00",
      "chronic_weight": "0.00",
      "nbr": "8037060",
      "topup": [
          {
              "code": "13031",
              "description": "Hip Implant",
              "type": "prosthesis",
              "qty": "1",
              "cost_weight": "1.97019644",
              "tariff": "15834587"
          }
      ],
      "total_cost_weight": "7.1976662361692",
      "total_tarif": "57848075",
      "topup_options": [
          {
              "code": "13031",
              "description": "Hip Implant",
              "type": "prosthesis",
              "qty": "1",
              "cost_weight": "1.97019644",
              "tariff": "15834587"
          }
      ],
      "status_cd": "normal"
  }
}
```

**Response jika top up yang dipilih tidak sesuai:**

```json
{
  "metadata": {
      "code": 400,
      "message": "Kode topup tidak sesuai",
      "error_no": "E2110"
  },
  "topup_error": [
      {
          "code": "1303ss1",
          "error": "Kode tidak ditemukan atau tidak digunakan atau tidak berlaku"
      }
  ]
}
```

Jika dari hasil grouper stage 1 tidak muncul parameter `topup_options`, maka tidak perlu melakukan grouper stage 2.

Referensi kode error idrg dapat dilihat pada [daftar kode ungroupable and unrelated](../06-daftar-ungroupable/index.md).
