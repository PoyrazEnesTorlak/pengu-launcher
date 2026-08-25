# Pengu Launcher

PengusCraft Minecraft sunucusu için resmî launcher. Electron ile yazılmıştır;
sunucuya tek tıkla bağlanma, mod/kaynak paketi yönetimi, skin yükleme ve
arkadaşlık/sohbet/sesli görüşme özelliklerini içerir.

## Geliştirme

```
npm install
npm start
```

## Kurulum dosyası oluşturma

```
npm run build
```

`dist/` klasöründe imzasız bir `.exe` üretir.

## Kod imzalama (SignPath)

Bu repo, [SignPath](https://signpath.io) üzerinden ücretsiz açık kaynak kod
imzalama için hazırlanmış bir GitHub Actions iş akışı içerir
(`.github/workflows/build-and-sign.yml`). Kurulum:

1. [signpath.io](https://about.signpath.io/product/open-source) üzerinden
   açık kaynak programına başvur (SignPath Foundation onaylıyor, ücretsiz).
2. Onaylandıktan sonra SignPath panelinde bir proje ve imzalama politikası
   oluştur.
3. `.github/workflows/build-and-sign.yml` içindeki `SIGNPATH_ORG_ID`,
   `SIGNPATH_PROJECT_SLUG`, `SIGNPATH_POLICY_SLUG` değerlerini kendi
   SignPath projenle değiştir.
4. GitHub reposunun **Settings → Secrets and variables → Actions**
   bölümünden `SIGNPATH_API_TOKEN` adında bir gizli değer ekle (SignPath
   panelinden alınan API token).
5. `v` ile başlayan bir tag push'ladığında (örn. `v2.0.0`) veya Actions
   sekmesinden elle tetiklediğinde iş akışı otomatik derleyip imzalar.

## Lisans

MIT
