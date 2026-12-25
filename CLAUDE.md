# Şeker Mermer sitesi

Tek sayfalık statik site; `site/` klasörü olduğu gibi yayınlanır. Yapı, yayın ve içerik kuralları: [README.md](README.md).

- `main` dalına her push **canlıya çıkar**. Önce `npx wrangler dev` ile bak, sonra canlıda doğrula.
- Bu depo herkese açık: müşteri bilgisi, iç not ve bekleyen konu buraya yazılmaz. Kararlar özel depoda: `~/yedek/kararlar/seker-site.md`.
- Görsel adı değişirse eski ada `_redirects` ile 301 ver.
- Adresteki e-posta Cloudflare tarafından gizlenir; `curl` çıktısında görünmemesi hata değildir.
- Değişiklikten sonra telefon ve masaüstü genişliğinde ekran görüntüsüyle kontrol et (`~/.local/bin/ekran-goruntusu`).
