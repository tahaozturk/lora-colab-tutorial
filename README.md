# Google Colab ile Kendi Yapay Zeka Modelini Eğit

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tahaozturk/lora-colab-tutorial/blob/main/yorum_puanlayici_lora.ipynb)

Açık kaynak **Qwen3.5-2B** modelini, Google Colab'ın ücretsiz T4 GPU'sunda **LoRA** ile eğitiyoruz. Model, Türkçe bir müşteri yorumunu okuyup kaç yıldız verildiğini tahmin etmeyi öğreniyor.

🎬 **Videolu anlatım:** https://youtu.be/RhMIh_qiJ08

## Sonuç

| | Tam isabet |
|---|---|
| Eğitimden önce | %42 |
| Eğitimden sonra | %60 |

500 yorumla eğitildi, eğitimde hiç görülmemiş ürünlerden 50 yorumla test edildi. Test seti küçük olduğu için sende sonuçlar biraz farklı çıkabilir.

## Nasıl çalıştırılır?

1. Yukarıdaki **Open In Colab** düğmesine tıkla.
2. **Runtime → Change runtime type → T4 GPU** seç.
3. Kurulum hücresini çalıştır, bitince **Runtime → Restart session** yap.
4. Sürüm kontrolü hücresinden devam edip hücreleri sırayla çalıştır.
5. "Kendi yorumunu dene" bölümünde kendi cümleni yaz.

İşin bitince **Runtime → Disconnect and delete runtime** ile GPU'yu bırak.

## Kullanılanlar

- **Model:** Qwen3.5-2B (`unsloth/Qwen3.5-2B`)
- **Eğitim:** [Unsloth](https://github.com/unslothai/unsloth) ve TRL
- **Yöntem:** LoRA (r = 16), 1 epoch

## Veri seti

[Vitamins and Supplements Customer Reviews](https://github.com/turkish-nlp-suite/Vitamins-Supplements-Reviews), Turkish NLP Suite, Duygu Altınok. Lisans: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Veri bu repoda yer almıyor, notebook onu doğrudan kaynağından indiriyor. Eğitim için her yıldızdan 100, test için 10 yorumluk dengeli bir alt küme seçiliyor.

> Altınok, D. (2023). [A Diverse Set of Freely Available Linguistic Resources for Turkish](https://aclanthology.org/2023.acl-long.768/). ACL 2023.
