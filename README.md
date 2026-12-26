# Muhasip Claude eklentisi

Bu eklenti, altı Türkçe muhasebe becerisini ve Muhasip bağdaştırıcısını bir araya getirir. Claude’da günlük finans sorularını sormak, gider değişimlerini incelemek ve bir faturanın ya da fişin incelemeye hazır taslağını oluşturmak için kullanabilirsiniz. Her beceri hangi bilgilerin doğrulanacağını ve sonucun nasıl sunulacağını açıklar.

| Beceri | Kullanım amacı |
| --- | --- |
| [Fatura ve fiş işleme](skills/invoice-intake/SKILL.md) | Belgedeki bilgileri oku, eksikleri belirle ve incelemeye hazır bir taslak oluştur. |
| [Alacakların vade analizi](skills/receivables-aging/SKILL.md) | Açık müşteri alacaklarını vadelerine göre göster ve toplamları ilgili kayıtlara bağla. |
| [Borçların vade analizi](skills/payables-aging/SKILL.md) | Geciken, yakında vadesi gelecek ve vadesi belirtilmemiş tedarikçi borçlarını belirle. |
| [Nakit akışı incelemesi](skills/cash-flow-review/SKILL.md) | Güncel bakiyeyi, gerçekleşen hareketleri ve beklenen nakit akışını döviz bazında incele. |
| [Gider karşılaştırması](skills/expense-variance-review/SKILL.md) | Karşılaştırılabilir dönemlerde gideri değiştiren kategori ve belgeleri bul. |
| [Cari hesap özeti](skills/customer-account-review/SKILL.md) | Bakiye, son hareket, açık belge ve ödeme planını bir cari için özetle. |

## Claude’da kullanım

1. Eklentiyi Claude’a ekleyin ve **Bağdaştırıcılar** bölümünden Muhasip’i bağlayın.
2. Muhasip hesabınızla oturum açın ve erişim vermek istediğiniz firmayı seçin.
3. Sohbette “Vadesi geçmiş alacaklarım nedir?” veya “Bu ay giderlerim geçen aya göre nasıl değişti?” diye sorun.

Sonuçlar seçtiğiniz firmanın, şubenin ve kullanıcının yetkilerine göre döner. Belgeden hazırlanan taslağı Muhasip’te açıp inceleyebilirsiniz. Kayıt, uygulamadaki **Kaydet** adımında onaylanır. Örnekler kurgusaldır.

[Muhasip’in Claude Dizinindeki bağdaştırıcısı](https://claude.ai/directory/muhasip) · [Kullanım kılavuzu](https://muhasip.tr/asistan) · [Gizlilik](https://muhasip.tr/privacy-policy) · [Destek](https://muhasip.tr/iletisim)

Bu depodaki beceriler ve eklenti yapılandırması [MIT lisansı](LICENSE) ile yayımlanır.
