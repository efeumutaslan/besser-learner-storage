# BesserLernen Storage

[BesserLernen](https://github.com/efeumutaslan/besser-learner) uygulamasinin medya depolama reposu. Kullanicilarin kartlarina yukledigi resimler burada saklanir ve GitHub CDN (`raw.githubusercontent.com`) uzerinden sunulur.

## Nasil Calisiyor?

1. Kullanici BesserLernen'de bir karta resim yukler
2. Uygulama, resmi GitHub API uzerinden bu repoya commit eder
3. Resim `raw.githubusercontent.com` uzerinden CDN olarak sunulur
4. Harici depolama servisi (S3, R2 vb.) gerektirmez

## Klasor Yapisi

```
besser-learner-storage/
└── cards/
    ├── abc123-foto.jpg
    ├── def456-resim.png
    └── ...
```

Dosyalar `cards/` klasoru altinda, benzersiz isimlerle saklanir.

## Kurulum

Bu repo dogrudan kullanilmaz. BesserLernen uygulamasindan otomatik olarak yonetilir.

Uygulamada GitHub Storage'i aktif etmek icin `.env` dosyasina asagidaki degiskenleri ekle:

```env
GITHUB_STORAGE_TOKEN="ghp_..."      # GitHub Personal Access Token (repo yetkisi)
GITHUB_STORAGE_OWNER="efeumutaslan" # Bu reponun sahibi
GITHUB_STORAGE_REPO="besser-learner-storage"  # Bu reponun adi
```

### GitHub Token Olusturma

1. GitHub > Settings > Developer Settings > Personal Access Tokens > Fine-grained tokens
2. Yeni token olustur
3. Bu repoya `Contents: Read and write` yetkisi ver
4. Token'i `.env` dosyasina yapistir

> **Not:** GitHub Storage yapilandirmazsan, resimler sunucunun `public/uploads/` klasorune local olarak kaydedilir.

## Iliskili Repolar

| Repo | Aciklama |
|------|----------|
| [besser-learner](https://github.com/efeumutaslan/besser-learner) | Ana uygulama |
| [besserlernen-decks](https://github.com/efeumutaslan/besserlernen-decks) | Deste Marketi |
| [besser-learner-storage](https://github.com/efeumutaslan/besser-learner-storage) | Resim depolama (bu repo) |
