<!DOCTYPE html>  
<html lang="id">  
<head>  
    <meta charset="UTF-8">  
    <title>Presensi Guru Madrasah Lergunong</title>  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <style>  
        body {  
            font-family: Arial, sans-serif;  
            background: #f2f2f2;  
            padding: 20px;  
        }  
        .box {  
            background: white;  
            max-width: 400px;  
            margin: auto;  
            padding: 20px;  
            border-radius: 10px;  
            box-shadow: 0 0 10px rgba(0,0,0,0.1);  
        }  
        h2 {  
            text-align: center;  
        }  
        label {  
            font-weight: bold;  
        }  
        input, select, button {  
            width: 100%;  
            padding: 10px;  
            margin-top: 5px;  
            margin-bottom: 15px;  
        }  
        button {  
            background: green;  
            color: white;  
            border: none;  
            border-radius: 5px;  
            font-size: 16px;  
        }  
    </style>  
</head>  
<body>  
  
<div class="box">  
    <h2>Presensi Guru<br>Madrasah Lergunong</h2>  
  
    <form>  
        <label>Nama Guru</label>  
        <input type="text" placeholder="Masukkan nama guru" required>  
  
        <label>Tanggal</label>  
        <input type="date" required>  
  
        <label>Status Kehadiran</label>  
        <select required>  
            <option value="">-- Pilih --</option>  
            <option>Hadir</option>  
            <option>Izin</option>  
            <option>Sakit</option>  
            <option>Alpha</option>  
        </select>  
  
        <button type="submit">Kirim Presensi</button>  
    </form>  
</div>  
  
</body>  
</html>  
