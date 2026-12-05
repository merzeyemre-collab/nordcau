TAKI VİTRİN WEB SİTESİ — HIZLI KULLANIM KILAVUZU
================================================

1. SİTEYİ GÖRÜNTÜLEME:
   - ZIP dosyasını bir klasöre çıkarın.
   - `index.html` dosyasına çift tıklayarak tarayıcınızda (Chrome, Edge, Safari) hemen açabilirsiniz.

2. MARKA ADI VE LİNKLERİ GÜNCELLEME (Tek Yerden):
   - `index.html` dosyasını Visual Studio Code (veya Not Defteri) ile açın.
   - `SITE_CONFIG` bölümünü bulun ve şu 5 satırı kendi bilgilerinizle değiştirin:
       brandName: "MARKA ADINIZ",
       etsyShopUrl: "https://www.etsy.com/shop/...",
       instagramUrl: "https://www.instagram.com/...",
       whatsappNumber: "49170...",
       email: "info@..."
   - Kaydettiğinizde tüm 39 ürünün Etsy, Instagram ve WhatsApp (UTM takip parametreli) linkleri otomatik güncellenir.

3. AI GÖRSELLERİNİ GERÇEK FOTOĞRAFLARLA DEĞİŞTİRME:
   - `images/` klasöründe K01.jpg ... B11.jpg şeklinde 39 görsel yer alır.
   - Gerçek stüdyo fotoğrafları çekildiğinde aynı dosya adıyla (örn. K05.jpg) üzerine yazmanız yeterlidir; HTML koduna dokunmanız gerekmez.

4. ALMANYA YASAL KONTROL:
   - Siteyi canlı yayına almadan önce `index.html` içindeki Impressum ve Datenschutzerklärung (DSGVO) şablonlarındaki [...] alanlarını Almanya işletme bilgilerinizle doldurmayı unutmayın.
