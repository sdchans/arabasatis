<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <title>OtoPazar - Araba Satış Platformu</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      margin: 0;
      padding: 0;
    }

    header {
      background-color: #003366;
      color: white;
      padding: 20px;
      text-align: center;
    }

    .container {
      max-width: 1000px;
      margin: 20px auto;
      padding: 20px;
    }

    .form-section {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }

    .form-section h2 {
      margin-bottom: 15px;
    }

    .form-section input,
    .form-section textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 12px;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 14px;
    }

    .form-section button {
      background-color: #003366;
      color: white;
      border: none;
      padding: 12px 20px;
      border-radius: 6px;
      cursor: pointer;
    }

    .form-section button:hover {
      background-color: #005599;
    }

    .car-list {
      margin-top: 40px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }

    .car-card {
      background: white;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    .car-card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 8px;
    }

    .car-info h3 {
      margin: 10px 0 5px;
    }

    .car-info p {
      margin: 5px 0;
      color: #555;
    }

    footer {
      background: #ffd900;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Hammud araba sat</h1>
    <p>Arabanı sat, kolayca ilanını oluştur!</p>
  </header>

  <div class="container">

    <div class="form-section">
      <h2>Araba Ekle</h2>
      <form id="carForm">
        <input type="text" id="brandModel" placeholder="Marka ve Model (örnek: Renault Megane)" required>
        <input type="text" id="yearKm" placeholder="Yıl ve KM (örnek: 2021 - 30.000 KM)" required>
        <input type="text" id="price" placeholder="Fiyat (₺)" required>
        <textarea id="description" placeholder="Açıklama (örnek: Değişen parça yok, ilk sahibinden...)" rows="4" required></textarea>
        <input type="file" id="imageUpload" accept="image/*" required>
        <button type="submit">İlanı Oluştur</button>
      </form>
    </div>

    <div class="car-list" id="carList">
      <!-- Araç kartları burada oluşturulacak -->
    </div>

  </div>

  <footer>
    <p>&copy; 2025 OtoPazar</p>
  </footer>

  <script>
    const carForm = document.getElementById("carForm");
    const carList = document.getElementById("carList");

    carForm.addEventListener("submit", function(event) {
      event.preventDefault();

      const brandModel = document.getElementById("brandModel").value;
      const yearKm = document.getElementById("yearKm").value;
      const price = document.getElementById("price").value;
      const description = document.getElementById("description").value;
      const imageFile = document.getElementById("imageUpload").files[0];

      if (!imageFile) {
        alert("Lütfen bir resim yükleyin.");
        return;
      }

      const reader = new FileReader();
      reader.onload = function(e) {
        const imageUrl = e.target.result;

        const card = document.createElement("div");
        card.classList.add("car-card");

        card.innerHTML = `
          <img src="${imageUrl}" alt="Araç Resmi">
          <div class="car-info">
            <h3>${brandModel}</h3>
            <p>${yearKm}</p>
            <p><strong>${price} ₺</strong></p>
            <p>${description}</p>
          </div>
        `;

        carList.prepend(card);
        carForm.reset();
      };

      reader.readAsDataURL(imageFile);
    });
  </script>

</body>
</html>
