# BİLGEM 9B - Türk Kültürü Hikaye Üreticisi

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Model-BILGEM--AI%2FBilge--9B--base-yellow?logo=huggingface)
![Gradio](https://img.shields.io/badge/Arayüz-Gradio-orange)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab%20T4%20GPU-green?logo=googlecolab)

Bu proje, **TÜBİTAK BİLGEM** tarafından geliştirilen açık kaynaklı Türkçe büyük dil modeli **`BILGEM-AI/Bilge-9B-base`** kullanılarak geliştirilmiş, Türk kültürüne özgü temalarda hikaye ve diyalog tamamlayan yapay zeka uygulamasıdır.

## Uygulama Ekran Görüntüsü
![Uygulama Arayüzü](arayuz.png)

## Öne Çıkan Teknik Özellikler
* **4-Bit Quantization (NF4):** 9 milyar parametreli model, `bitsandbytes` kütüphanesi ile 4-bit sıkıştırılarak Google Colab'ın ücretsiz 15 GB T4 GPU belleğine sığdırılmıştır.
* **Few-Shot Prompting:** Temel (`base`) modelin doğrudan hikaye ve diyalog üretebilmesi için Karagöz-Hacivat ve Nasreddin Hoca örnekleriyle bağlamsal yönlendirme (In-Context Learning) uygulanmıştır.
* **İnteraktif Web Arayüzü:** Gradio kütüphanesi ile kültürel tema seçimi, hikaye başlangıcı, üretim kapasitesi (`max_new_tokens`) ve yaratıcılık (`temperature`) ayarları dinamik hale getirilmiştir.

## Kullanılan Kütüphaneler
* `torch` — GPU hızlandırma ve tensör işlemleri
* `transformers` — Model ve tokenizer yükleme
* `bitsandbytes` — 4-bit (NF4) kuantizasyon
* `accelerate` — Otomatik cihaz/bellek yönetimi
* `huggingface_hub` — Model erişimi ve kimlik doğrulama
* `gradio` — İnteraktif web arayüzü

Tüm kütüphaneler tek komutla `pip install -r requirements.txt` şeklinde kurulabilir (Colab notebook ilk hücresinde otomatik kurulmaktadır).

## Kurulum ve Çalıştırma
![İndirme Arayüzü](İndirme.png)

1. Hugging Face üzerinden `BILGEM-AI/Bilge-9B-base` modelinin lisans sözleşmesini onaylayın ve bir **Read** token oluşturun.
2. Repodaki `.ipynb` dosyasını **Google Colab** üzerinde açın.
3. Üst menüden **Çalışma Zamanı > Çalışma zamanı türünü değiştir > T4 GPU** seçeneğini aktif edin.
4. Kod içerisindeki `login(token="...")` alanına kendi Hugging Face token'ınızı yapıştırıp hücreyi çalıştırın.

---
**Hazırlayan:** Ömer Arda Akkuş  
**Okul No:** 2025688002  
**Bölüm:** Çukurova Üniversitesi - Kozan Meslek Yüksekokulu / Bilgisayar Programcılığı  
**Ders:** BL237 - Yapay Zeka Uygulamaları
