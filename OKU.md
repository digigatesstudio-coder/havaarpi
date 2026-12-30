# Hava Arpı (iOS) - kurulum

## Apple tarafı
1. Apple Developer Program üyeliği alın.
2. developer.apple.com > Identifiers: bir Bundle ID kaydedin. `com.havaarpi.instrument` alınmışsa
   kendinize ait bir ad seçin ve `project.yml` ile `codemagic.yaml` içinde değiştirin.
3. App Store Connect > Apps: bu Bundle ID ile yeni uygulama kaydı açın.
4. App Store Connect > Users and Access > Integrations: "App Manager" yetkili bir API anahtarı oluşturun.

## Codemagic tarafı
1. Bu klasörün içindekileri bir Git deposuna yükleyin (codemagic.yaml en üst dizinde olmalı).
2. Team settings > Integrations: API anahtarını `HavaArpiKey` adıyla ekleyin.
3. Team settings > codemagic.yaml settings > Code signing identities:
   bir "Apple Distribution" sertifikası oluşturun veya yükleyin, ardından App Store
   provisioning profile ekleyin (profil yoksa önce developer.apple.com > Profiles'ta oluşturun).
4. Uygulamayı ekleyip "Hava Arpi iOS" iş akışını başlatın.

## Deneme ve yayın
- App Store Connect > TestFlight'ta kendinizi iç test kullanıcısı yapın, iPhone'a TestFlight ile kurun.
- Yayın için ekran görüntüleri, açıklama ve gizlilik politikası adresi gerekir.
