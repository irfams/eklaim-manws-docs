# 24. Perolehan Data Klaim

**Request Body:**

```json
{
  "metadata": {
    "method": "get_claim_data"
  },
  "data": {
    "nomor_sep": "000R000TEST"
  }
}
```

**Response:**

```json
{
  "metadata": {
      "code": 200,
      "message": "Ok"
  },
  "response": {
      "data": {
          "kode_rs": "0000000",
          "kelas_rs": "A",
          "kelas_rawat": 1,
          "kode_tarif": "AP",
          "jenis_rawat": 1,
          "tgl_masuk": "22/08/2025",
          "tgl_pulang": "29/08/2025",
          "cara_masuk": "gp",
          "tgl_lahir": "20/01/1990",
          "berat_lahir": "0",
          "gender": 1,
          "discharge_status": 1,
          "diagnosa": "S73.0#S87.0#E11.9",
          "procedure": "81.53#86.28#91.79",
          "diagnosa_inagrouper": "S73.02#S87.9#E11.9",
          "procedure_inagrouper": "81.53#86.28+2#91.799#86.28+4",
          "adl_sub_acute": 0,
          "adl_chronic": 0,
          "tarif_rs": {
              "prosedur_non_bedah": 300000,
              "prosedur_bedah": 20000000,
              "konsultasi": 300000,
              "tenaga_ahli": 200000,
              "keperawatan": 80000,
              "penunjang": 1000000,
              "radiologi": 500000,
              "laboratorium": 600000,
              "pelayanan_darah": 150000,
              "rehabilitasi": 100000,
              "kamar": 6000000,
              "rawat_intensif": 2500000,
              "obat": 100000,
              "obat_kronis": 1000000,
              "obat_kemoterapi": 5000000,
              "alkes": 4294967295,
              "bmhp": 400000,
              "sewa_alat": 210000
          },
          "sistole": "110",
          "diastole": "60",
          "los": "8",
          "icu_indikator": 0,
          "icu_los": "0",
          "ventilator_hour": "0",
          "ventilator": {
              "use_ind": "0",
              "start_dttm": "0000-00-00 00:00:00",
              "stop_dttm": "0000-00-00 00:00:00"
          },
          "upgrade_class_ind": "0",
          "upgrade_class_class": "",
          "upgrade_class_los": "0",
          "add_payment_pct": "0.0",
          "add_payment_amt": "0",
          "upgrade_class_payor": "peserta",
          "nama_pasien": "TEST-PASIEN",
          "nomor_rm": "R003333",
          "umur_tahun": 35,
          "umur_hari": "12998",
          "tarif_poli_eks": "0",
          "dializer_single_use": "1",
          "alteplase_ind": "0",
          "kantong_darah": "5",
          "nama_dokter": "DR. BUDI SANTOSO, SP.A",
          "nomor_sep": "000R222TEST",
          "nomor_kartu": "00055555",
          "payor_id": "3",
          "payor_nm": "JKN",
          "payor_cd": "JKN",
          "cob_cd": "0001",
          "nomor_kartu_t": "nik",
          "bayi_lahir_status_cd": 1,
          "apgar": {
              "menit_1": {
                  "appearance": 1,
                  "pulse": 2,
                  "grimace": 1,
                  "activity": 1,
                  "respiration": 1
              },
              "menit_5": {
                  "appearance": 2,
                  "pulse": 2,
                  "grimace": 2,
                  "activity": 2,
                  "respiration": 2
              }
          },
          "persalinan": {
              "usia_kehamilan": "22",
              "gravida": "2",
              "partus": "4",
              "abortus": "2",
              "onset_kontraksi": "induksi",
              "delivery": [
                  {
                      "delivery_sequence": "1",
                      "delivery_method": "vaginal",
                      "delivery_dttm": "2023-01-21 17:01:33",
                      "letak_janin": "kepala",
                      "kondisi": "livebirth",
                      "use_manual": "1",
                      "use_forcep": "0",
                      "use_vacuum": "1",
                      "shk_spesimen_ambil": "ya",
                      "shk_lokasi": "tumit",
                      "shk_spesimen_dttm": "2023-11-21 18:11:33"
                  },
                  {
                      "delivery_sequence": "2",
                      "delivery_method": "vaginal",
                      "delivery_dttm": "2023-01-21 17:03:49",
                      "letak_janin": "lintang",
                      "kondisi": "livebirth",
                      "use_manual": "1",
                      "use_forcep": "0",
                      "use_vacuum": "0",
                      "shk_spesimen_ambil": "tidak",
                      "shk_alasan": "akses-sulit"
                  }
              ]
          },
          "coder_nm": "INACBGS",
          "coder_nik": "00001",
          "patient_id": "2",
          "admission_id": "1",
          "hospital_admission_id": "2",
          "grouping_count": "12",
          "grouper": {
              "response_inacbg": {
                  "cbg": {
                      "code": "M-1-04-I",
                      "description": "PROSEDUR PADA SENDI TUNGKAI BAWAH (RINGAN)"
                  },
                  "base_tariff": "42178700",
                  "tariff": "73277700",
                  "special_cmg": [
                      {
                          "code": "YY-01-II",
                          "description": "HIP REPLACEMENT / KNEE REPLACEMENT",
                          "tariff": 13099000,
                          "type": "Special Procedure"
                      },
                      {
                          "code": "RR-04-III-Hip",
                          "description": "HIP IMPLANT",
                          "tariff": 18000000,
                          "type": "Special Prosthesis"
                      }
                  ],
                  "kelas": "kelas_1",
                  "inacbg_version": "5.10.8.202606251251",
                  "status_cd": "final"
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
                  "status_cd": "final"
              },
              "tarif_alt": [
                  {
                      "kelas": "kelas_1",
                      "tarif_inacbg": "42178700",
                      "tarif_sp": 13099000,
                      "tarif_sr": 18000000
                  },
                  {
                      "kelas": "kelas_2",
                      "tarif_inacbg": "36946100",
                      "tarif_sp": 13099000,
                      "tarif_sr": 18000000
                  },
                  {
                      "kelas": "kelas_3",
                      "tarif_inacbg": "31713400",
                      "tarif_sp": 13099000,
                      "tarif_sr": 18000000
                  }
              ]
          },
          "kemenkes_dc_status_cd": "unsent",
          "kemenkes_dc_sent_dttm": "-",
          "bpjs_dc_status_cd": "unsent",
          "bpjs_dc_sent_dttm": "-",
          "klaim_status_cd": "normal",
          "bpjs_klaim_status_cd": "-",
          "bpjs_klaim_status_nm": "-"
      }
  }
}
```

Format `file_teks` adalah sama dengan format txt file yang di-generate oleh aplikasi e-klaim ketika akan melakukan pengiriman klaim (kirim online / kirim file). Tujuannya adalah untuk mempermudah SIMRS untuk melakukan pengecekan data klaim.
