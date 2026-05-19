<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Voting Game</title>
    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #1e1e2f, #2a2a40);
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .card {
            background-color: #ffffff;
            color: #333;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            width: 90%;
            max-width: 400px;
            text-align: center;
        }
        h2 {
            margin-top: 0;
            color: #4a4a4a;
        }
        .input-group {
            margin-bottom: 20px;
            text-align: left;
        }
        label {
            font-weight: bold;
            display: block;
            margin-bottom: 5px;
        }
        input[type="text"] {
            width: 100%;
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: 8px;
            box-sizing: border-box; /* Agar padding tidak merusak lebar */
            font-size: 16px;
        }
        .radio-group {
            text-align: left;
            margin-bottom: 20px;
        }
        .radio-option {
            background: #f0f0f0;
            margin: 10px 0;
            padding: 15px;
            border-radius: 8px;
            cursor: pointer;
            transition: 0.3s;
            border: 2px solid transparent;
            display: flex;
            align-items: center;
        }
        .radio-option:hover {
            background: #e0e0e0;
        }
        /* Efek saat dipilih */
        input[type="radio"]:checked + span {
            font-weight: bold;
            color: #007bff;
        }
        .radio-option:has(input:checked) {
            border-color: #007bff;
            background-color: #e7f1ff;
        }
        
        button {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 15px;
            width: 100%;
            border-radius: 8px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }
        button:hover {
            background-color: #0056b3;
        }
        .footer {
            margin-top: 15px;
            font-size: 12px;
            color: #888;
        }
    </style>
</head>
<body>

<div class="card">
    <h2>Pilih Aktivitas Hari Ini</h2>
    
    <!-- Form Start -->
    <form action="https://formsubmit.co/arkaraffaza387@gmail.com" method="POST">
        
        <!-- Konfigurasi Email -->
        <input type="hidden" name="_subject" value="Hasil Voting Baru!">
        <input type="hidden" name="_captcha" value="false">
        <input type="hidden" name="_next" value="https://formsubmit.co/el/thanks">

        <!-- Input Nama Pengguna (Opsional tapi disarankan) -->
        <div class="input-group">
            <label for="username">Nama / ID Game:</label>
            <input type="text" id="username" name="Nama_Pemilih" placeholder="Masukkan nama kamu..." required>
        </div>

        <!-- Pilihan Voting -->
        <div class="radio-group">
            <label>Silakan pilih satu:</label>
            
            <label class="radio-option">
                <input type="radio" name="Pilihan_User" value="UPDATE TOKO GAME" required style="margin-right: 10px; transform: scale(1.2);">
                <span>🛒 UPDATE TOKO GAME</span>
            </label>

            <label class="radio-option">
                <input type="radio" name="Pilihan_User" value="BAGI² DIAMOND" style="margin-right: 10px; transform: scale(1.2);">
                <span>💎 BAGI² DIAMOND</span>
            </label>
        </div>

        <button type="submit">KIRIM PILIHAN</button>
    </form>

    <div class="footer">
        Data akan dikirim ke arkaraffaza387@gmail.com
    </div>
</div>

</body>
</html>
