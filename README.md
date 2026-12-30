# Android Kotlin Coursework

Mobil uygulama geliştirme dersi (2024) kapsamında yazılan iki küçük Kotlin projesi.

| Klasör | Proje | Konular |
|---|---|---|
| [`todo-list/`](todo-list) | Başlık ve açıklamayla görev ekleyip silen Android uygulaması | Fragment, Navigation Component, RecyclerView, View Binding |
| [`shopping-list/`](shopping-list) | Yiyecek ve giyim ürünleri için konsol alışveriş listesi | Sınıflar ve kalıtım, koleksiyonlar, girdi doğrulama |

## Çalıştırma

**Görev listesi:** `todo-list/` klasörünü Android Studio ile açın, Gradle eşitlemesi bitince SDK 24 veya üstü bir cihazda çalıştırın. Görevler bellekte tutulur, uygulama kapanınca silinir.

**Alışveriş listesi:** Kotlin derleyicisi ve Java ile:

```bash
cd shopping-list
kotlinc ShoppingList.kt -include-runtime -d shopping-list.jar
java -jar shopping-list.jar
```

## Lisans

[MIT](LICENSE)
