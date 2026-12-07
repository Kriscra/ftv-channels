# FTV Cloud — GitHub Kanal Listesi & Uzaktan Yönetim Paneli

Bu klasör doğrudan yeni bir GitHub reposuna yüklenmek için hazırdır.

## 2 Dakikada Kurulum

1. **GitHub'da Yeni Repo Oluşturun** (ör. `ftv-channels`, Public veya Private olabilir; GitHub Pages için Public önerilir).
2. Bu klasördeki `channels.m3u` ve `index.html` dosyalarını repoya yükleyin (veya `git push` yapın).
3. **GitHub Pages'i Açın:** Repo → **Settings → Pages → Branch: `main` / `(root)` → Save**.
   - Panel adresiniz hazır: `https://<KULLANICI_ADINIZ>.github.io/ftv-channels/`
4. **Özel Token Oluşturun (Sadece bu repo için):**
   - GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
   - **Repository access:** `Only select repositories` → `ftv-channels`
   - **Permissions → Repository permissions → Contents:** `Read and write`
   - Token'ı kopyalayın.
5. **TV'ye Bağlayın:**
   - FTV uygulamasında **Kontrol Merkezi → ☁️ GitHub Bulut Bağlantısı** menüsüne girip GitHub kullanıcı adınızı ve repo adınızı yazın (repo Private ise Token'ı da yazın) ve **"Bağla & Senkronize Et"** butonuna basın.
   - Ekranda oluşan **QR kodu** telefonunuzdan okutun, token'ı bir kez girin — artık dünyanın her yerinden (aynı Wi-Fi'de olmasanız bile!) kanal sıranızı düzenleyip kaydedebilirsiniz!
