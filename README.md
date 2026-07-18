<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menabung Dua Kolom + Target Gabungan (Mulai Nol)</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
        }

        body {
            background: #f2f0f5;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 24px;
        }

        .app-wrapper {
            max-width: 1100px;
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        /* ============================================================
               BAGIAN TARGET GABUNGAN
            ============================================================ */
        .target-union {
            background: #ffffffcc;
            backdrop-filter: blur(6px);
            -webkit-backdrop-filter: blur(6px);
            border-radius: 40px;
            padding: 24px 28px;
            box-shadow: 0 8px 28px rgba(0, 0, 0, 0.06);
            border: 1px solid rgba(255, 255, 255, 0.6);
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 16px 20px;
        }

        .target-union .total-area {
            display: flex;
            flex-direction: column;
            gap: 2px;
        }

        .target-union .total-label {
            font-size: 14px;
            font-weight: 500;
            color: #4a5a7a;
            letter-spacing: 0.3px;
        }

        .target-union .total-nominal {
            font-size: 32px;
            font-weight: 700;
            color: #0b1e33;
            line-height: 1.2;
        }

        .target-union .total-nominal small {
            font-size: 18px;
            font-weight: 400;
            color: #6a7a9a;
            margin-left: 8px;
        }

        .target-union .target-control {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .target-union .target-control label {
            font-size: 14px;
            font-weight: 600;
            color: #1a2b4a;
        }

        .target-union .target-control input {
            padding: 10px 16px;
            border: 1.5px solid #d0daea;
            border-radius: 40px;
            font-size: 15px;
            font-weight: 500;
            width: 150px;
            outline: none;
            background: white;
            transition: 0.2s;
        }

        .target-union .target-control input:focus {
            border-color: #2a7de1;
            box-shadow: 0 0 0 4px rgba(42, 125, 225, 0.10);
        }

        .btn-target {
            background: #2a7de1;
            color: white;
            border: none;
            padding: 10px 22px;
            border-radius: 40px;
            font-weight: 700;
            font-size: 14px;
            cursor: pointer;
            transition: 0.12s;
            box-shadow: 0 6px 14px -4px rgba(42, 125, 225, 0.30);
        }

        .btn-target:hover {
            background: #1b6ac9;
            transform: scale(0.97);
        }

        .btn-target-outline {
            background: transparent;
            color: #1a2b4a;
            border: 1.5px solid #d0daea;
            box-shadow: none;
        }

        .btn-target-outline:hover {
            background: #eef4fc;
            border-color: #b2c6df;
            transform: scale(0.97);
        }

        .progress-wrap {
            width: 100%;
            margin-top: 8px;
        }

        .progress-bar-bg {
            width: 100%;
            height: 12px;
            background: #e4eaf2;
            border-radius: 30px;
            overflow: hidden;
            box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.06);
        }

        .progress-bar-fill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #f473b0, #e85f9c);
            border-radius: 30px;
            transition: width 0.25s ease;
        }

        .progress-text {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            color: #3d5a78;
            margin-top: 4px;
        }

        .progress-text .cap {
            font-weight: 600;
            color: #0b1e33;
        }

        /* ============================================================
               DUA KOLOM
            ============================================================ */
        .cols-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 24px;
        }

        /* ---------- KOLOM ANIME (pink) ---------- */
        .col-anime {
            background: #fff5f9;
            border-radius: 40px;
            padding: 28px 24px;
            box-shadow: 0 16px 40px rgba(255, 105, 180, 0.15), 0 6px 20px rgba(255, 20, 100, 0.08);
            border: 1px solid #ffd9e8;
            position: relative;
            overflow: hidden;
        }

        .col-anime::before {
            content: "🌸";
            position: absolute;
            font-size: 70px;
            right: -10px;
            bottom: -10px;
            opacity: 0.10;
            transform: rotate(-10deg);
            pointer-events: none;
        }

        .anime-header {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 6px;
        }

        .anime-header h2 {
            font-size: 26px;
            font-weight: 700;
            color: #a1346b;
        }

        .anime-header span {
            font-size: 22px;
            margin-left: auto;
            opacity: 0.7;
        }

        .sub-anime {
            font-size: 14px;
            color: #b85c86;
            background: #ffe2ef;
            display: inline-block;
            padding: 2px 16px;
            border-radius: 40px;
            margin-bottom: 20px;
            font-weight: 500;
        }

        .saldo-anime {
            background: linear-gradient(145deg, #ffd9e8, #ffc0d6);
            border-radius: 28px;
            padding: 22px 24px;
            margin-bottom: 24px;
            box-shadow: inset 0 1px 0 #fff6fa, 0 8px 18px rgba(255, 80, 140, 0.10);
            color: #4d1f32;
        }

        .saldo-anime .label {
            font-size: 14px;
            font-weight: 500;
            opacity: 0.7;
            display: flex;
            justify-content: space-between;
        }

        .saldo-anime .nominal {
            font-size: 38px;
            font-weight: 700;
            letter-spacing: -0.5px;
            word-break: break-word;
        }

        .saldo-anime .nominal small {
            font-size: 18px;
            font-weight: 400;
            opacity: 0.6;
            margin-left: 6px;
        }

        .form-anime {
            display: flex;
            flex-direction: column;
            gap: 6px;
            margin-bottom: 14px;
        }

        .form-anime label {
            font-size: 14px;
            font-weight: 600;
            color: #a1346b;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .form-anime label i {
            font-style: normal;
            background: #ffd9e8;
            padding: 0 10px;
            border-radius: 30px;
            font-size: 11px;
            color: #7d2b4f;
        }

        .input-row-anime {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .input-row-anime input {
            flex: 2;
            min-width: 110px;
            padding: 14px 18px;
            border: 1.5px solid #fbc4db;
            border-radius: 30px;
            font-size: 16px;
            font-weight: 500;
            background: white;
            transition: 0.2s;
            outline: none;
            color: #2d1a22;
        }

        .input-row-anime input:focus {
            border-color: #e85f9c;
            box-shadow: 0 0 0 4px rgba(232, 95, 156, 0.15);
        }

        .btn-group-anime {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .btn-anime {
            flex: 1;
            min-width: 80px;
            padding: 14px 12px;
            border: none;
            border-radius: 40px;
            font-weight: 700;
            font-size: 15px;
            cursor: pointer;
            transition: 0.12s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .btn-setor-anime {
            background: #e85f9c;
            color: white;
            box-shadow: 0 8px 16px -6px rgba(232, 95, 156, 0.35);
        }
        .btn-setor-anime:hover {
            background: #d14a84;
            transform: scale(0.97);
        }

        .btn-tarik-anime {
            background: #b34a6e;
            color: white;
            box-shadow: 0 8px 16px -6px rgba(179, 74, 110, 0.30);
        }
        .btn-tarik-anime:hover {
            background: #9d3d5d;
            transform: scale(0.97);
        }

        .btn-reset-anime {
            background: #ffe2ef;
            color: #7d2b4f;
            border: 1px solid #fbc4db;
            flex: 0.5;
            min-width: 60px;
        }
        .btn-reset-anime:hover {
            background: #fbc4db;
        }

        .riwayat-anime {
            margin-top: 24px;
        }
        .riwayat-anime .head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
        }
        .riwayat-anime .head h3 {
            font-size: 17px;
            color: #a1346b;
        }
        .riwayat-anime .head span {
            font-size: 13px;
            color: #b85c86;
            background: #ffd9e8;
            padding: 0 14px;
            border-radius: 30px;
        }

        .list-anime {
            background: rgba(255, 240, 245, 0.6);
            border-radius: 24px;
            padding: 2px 0;
            max-height: 200px;
            overflow-y: auto;
            border: 1px solid #ffd9e8;
        }

        .item-anime {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 18px;
            border-bottom: 1px solid rgba(255, 200, 214, 0.3);
        }
        .item-anime:last-child {
            border-bottom: none;
        }
        .item-anime .left .tipe {
            font-weight: 600;
            font-size: 14px;
        }
        .item-anime .left .tipe.setoran {
            color: #1d7a3e;
        }
        .item-anime .left .tipe.penarikan {
            color: #b34a6e;
        }
        .item-anime .left .waktu {
            font-size: 11px;
            color: #ad7e92;
        }
        .item-anime .nom {
            font-weight: 700;
            font-size: 15px;
        }
        .item-anime .nom.setoran {
            color: #1d7a3e;
        }
        .item-anime .nom.penarikan {
            color: #b34a6e;
        }

        .empty-anime {
            text-align: center;
            padding: 24px 10px;
            color: #b85c86;
            font-size: 14px;
        }
        .empty-anime i {
            display: block;
            font-size: 30px;
            margin-bottom: 6px;
            opacity: 0.4;
        }

        .clear-anime {
            background: transparent;
            border: none;
            color: #b85c86;
            font-size: 12px;
            text-decoration: underline dotted;
            cursor: pointer;
            padding: 4px 10px;
            border-radius: 30px;
            margin-top: 6px;
        }
        .clear-anime:hover {
            background: #ffd9e8;
            color: #7d2b4f;
        }

        /* ---------- KOLOM USA ---------- */
        .col-usa {
            background: #f5f8fe;
            border-radius: 40px;
            padding: 28px 24px;
            box-shadow: 0 16px 40px rgba(10, 30, 90, 0.12), 0 6px 20px rgba(0, 20, 60, 0.06);
            border: 1px solid #d4dff5;
            position: relative;
            overflow: hidden;
        }

        .col-usa::before {
            content: "⭐";
            position: absolute;
            font-size: 70px;
            right: -10px;
            bottom: -10px;
            opacity: 0.08;
            transform: rotate(10deg);
            pointer-events: none;
        }

        .usa-header {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 6px;
        }
        .usa-header h2 {
            font-size: 26px;
            font-weight: 700;
            color: #1a2b5e;
        }
        .usa-header span {
            font-size: 22px;
            margin-left: auto;
        }

        .sub-usa {
            font-size: 14px;
            color: #2c4a7c;
            background: #dce6f5;
            display: inline-block;
            padding: 2px 16px;
            border-radius: 40px;
            margin-bottom: 20px;
            font-weight: 500;
        }

        .saldo-usa {
            background: linear-gradient(145deg, #dce6f5, #c0d0ea);
            border-radius: 28px;
            padding: 22px 24px;
            margin-bottom: 24px;
            box-shadow: inset 0 1px 0 #ffffff, 0 8px 18px rgba(20, 50, 120, 0.10);
            color: #0b1e3a;
        }
        .saldo-usa .label {
            font-size: 14px;
            font-weight: 500;
            opacity: 0.7;
            display: flex;
            justify-content: space-between;
        }
        .saldo-usa .nominal {
            font-size: 38px;
            font-weight: 700;
            letter-spacing: -0.5px;
            word-break: break-word;
        }
        .saldo-usa .nominal small {
            font-size: 18px;
            font-weight: 400;
            opacity: 0.6;
            margin-left: 6px;
        }

        .form-usa {
            display: flex;
            flex-direction: column;
            gap: 6px;
            margin-bottom: 14px;
        }
        .form-usa label {
            font-size: 14px;
            font-weight: 600;
            color: #1a2b5e;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .form-usa label i {
            font-style: normal;
            background: #dce6f5;
            padding: 0 10px;
            border-radius: 30px;
            font-size: 11px;
            color: #1a2b5e;
        }

        .input-row-usa {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        .input-row-usa input {
            flex: 2;
            min-width: 110px;
            padding: 14px 18px;
            border: 1.5px solid #b8cbe5;
            border-radius: 30px;
            font-size: 16px;
            font-weight: 500;
            background: white;
            transition: 0.2s;
            outline: none;
            color: #0b1e3a;
        }
        .input-row-usa input:focus {
            border-color: #2a4a8a;
            box-shadow: 0 0 0 4px rgba(42, 74, 138, 0.12);
        }

        .btn-group-usa {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .btn-usa {
            flex: 1;
            min-width: 80px;
            padding: 14px 12px;
            border: none;
            border-radius: 40px;
            font-weight: 700;
            font-size: 15px;
            cursor: pointer;
            transition: 0.12s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .btn-setor-usa {
            background: #1a3a7a;
            color: white;
            box-shadow: 0 8px 16px -6px rgba(26, 58, 122, 0.35);
        }
        .btn-setor-usa:hover {
            background: #112b5e;
            transform: scale(0.97);
        }

        .btn-tarik-usa {
            background: #b22234;
            color: white;
            box-shadow: 0 8px 16px -6px rgba(178, 34, 52, 0.30);
        }
        .btn-tarik-usa:hover {
            background: #8f1a28;
            transform: scale(0.97);
        }

        .btn-reset-usa {
            background: #dce6f5;
            color: #1a2b5e;
            border: 1px solid #b8cbe5;
            flex: 0.5;
            min-width: 60px;
        }
        .btn-reset-usa:hover {
            background: #b8cbe5;
        }

        .riwayat-usa {
            margin-top: 24px;
        }
        .riwayat-usa .head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
        }
        .riwayat-usa .head h3 {
            font-size: 17px;
            color: #1a2b5e;
        }
        .riwayat-usa .head span {
            font-size: 13px;
            color: #2c4a7c;
            background: #dce6f5;
            padding: 0 14px;
            border-radius: 30px;
        }

        .list-usa {
            background: rgba(220, 230, 245, 0.4);
            border-radius: 24px;
            padding: 2px 0;
            max-height: 200px;
            overflow-y: auto;
            border: 1px solid #b8cbe5;
        }

        .item-usa {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 18px;
            border-bottom: 1px solid rgba(0, 0, 0, 0.04);
        }
        .item-usa:last-child {
            border-bottom: none;
        }
        .item-usa .left .tipe {
            font-weight: 600;
            font-size: 14px;
        }
        .item-usa .left .tipe.setoran {
            color: #1d7a3e;
        }
        .item-usa .left .tipe.penarikan {
            color: #b22234;
        }
        .item-usa .left .waktu {
            font-size: 11px;
            color: #4a6a92;
        }
        .item-usa .nom {
            font-weight: 700;
            font-size: 15px;
        }
        .item-usa .nom.setoran {
            color: #1d7a3e;
        }
        .item-usa .nom.penarikan {
            color: #b22234;
        }

        .empty-usa {
            text-align: center;
            padding: 24px 10px;
            color: #4a6a92;
            font-size: 14px;
        }
        .empty-usa i {
            display: block;
            font-size: 30px;
            margin-bottom: 6px;
            opacity: 0.4;
        }

        .clear-usa {
            background: transparent;
            border: none;
            color: #4a6a92;
            font-size: 12px;
            text-decoration: underline dotted;
            cursor: pointer;
            padding: 4px 10px;
            border-radius: 30px;
            margin-top: 6px;
        }
        .clear-usa:hover {
            background: #dce6f5;
            color: #0b1e3a;
        }

        /* scroll */
        .list-anime::-webkit-scrollbar,
        .list-usa::-webkit-scrollbar {
            width: 4px;
        }
        .list-anime::-webkit-scrollbar-thumb {
            background: #f5a0c0;
            border-radius: 12px;
        }
        .list-usa::-webkit-scrollbar-thumb {
            background: #8aa3c9;
            border-radius: 12px;
        }

        /* responsive */
        @media (max-width: 760px) {
            .cols-grid {
                grid-template-columns: 1fr;
                gap: 30px;
            }
            .target-union {
                flex-direction: column;
                align-items: stretch;
            }
            .target-union .target-control {
                width: 100%;
                justify-content: stretch;
            }
            .target-union .target-control input {
         
