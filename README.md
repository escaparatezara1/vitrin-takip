
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vitrin Takip Sistemi</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f3f4f6;
    color: #222;
}

header {
    background: #171717;
    color: white;
    padding: 25px;
    text-align: center;
}

.container {
    max-width: 700px;
    margin: 30px auto;
    padding: 20px;
}

.panel {
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 3px 12px #00000010;
}

select, button {
    width: 100%;
    padding: 14px;
    margin-top: 12px;
    border-radius: 8px;
    border: 1px solid #ddd;
    font-size: 16px;
}

button {
    background: #171717;
    color: white;
    cursor: pointer;
}

button:hover {
    background: #444;
}

.status {
    margin-top: 20px;
    padding: 15px;
    background: #f3f4f6;
    border-radius: 8px;
}
</style>
</head>

<body>

<header>
    <h1>VİTRİN TAKİP</h1>
    <p>Mağaza Yönetim Paneli</p>
</header>

<div class="container">
    <div class="panel">

        <h2>Mağaza Seçimi</h2>

        <select id="magaza">
            <option value="">Mağaza seçiniz</option>
            <option>Antalya Migros</option>
            <option>Panora</option>
            <option>Korupark</option>
            <option>Espark</option>
            <option>Mersin</option>
            <option>Gordion</option>
            <option>Bayrampaşa (İst Forum)</option>
            <option>Merter (Marmara Forum)</option>
            <option>Akbatı</option>
            <option>Meydan</option>
            <option>Samsun</option>
            <option>Adana</option>
            <option>Metromall</option>
            <option>İst Marina</option>
            <option>Galataport</option>
            <option>Suryapı</option>
        </select>

        <div id="vitrinAlani" class="status">
            Önce bir mağaza seçiniz.
        </div>

    </div>
</div>

<script>
const vitrinler = {
    "Antalya Migros": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Panora": ["Kadın", "Erkek", "Çocuk"],
    "Korupark": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Espark": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Mersin": ["Kadın"],
    "Gordion": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Bayrampaşa (İst Forum)": ["Kadın", "Erkek", "Trf"],
    "Merter (Marmara Forum)": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Akbatı": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Meydan": ["Kadın 1", "Kadın 2"],
    "Samsun": ["Kadın", "Erkek", "Çocuk"],
    "Adana": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Metromall": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "İst Marina": ["Kadın", "Erkek", "Çocuk", "Trf"],
    "Galataport": ["Kadın 1", "Kadın 2", "Erkek"],
    "Suryapı": ["Kadın", "Trf", "Erkek 1", "Erkek 2", "Çocuk 1", "Çocuk 2"]
};

document.getElementById("magaza").addEventListener("change", function() {
    const magaza = this.value;
    const alan = document.getElementById("vitrinAlani");

    if (!magaza) {
        alan.innerHTML = "Önce bir mağaza seçiniz.";
        return;
    }

    alan.innerHTML = "<h3>" + magaza + " - Vitrinler</h3>";

    vitrinler[magaza].forEach(function(vitrin) {
        alan.innerHTML += `
            <div style="background:white;padding:12px;margin:10px 0;border:1px solid #ddd;border-radius:8px;">
                <strong>${vitrin}</strong>
                <p style="color:#777;">Henüz yapılmadı</p>
            </div>
        `;
    });
});
</script>

</body>
</html>
