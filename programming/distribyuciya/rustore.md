# RuStore

Заходим в консоль [https://console.rustore.ru/apps/2063674622/versions](https://console.rustore.ru/apps/2063674622/versions)

## Настройка подписи

Для выкладки приложения его нужно подписать (делаем это через Android Studio) — подготавливаем keystore и ключ, ставим пароли

Добавляем в RuStore подпись приложения (это специально подготовленный архив со всем необходимым): [https://www.rustore.ru/help/developers/publishing-and-verifying-apps/app-publication/new-version-app/upload-aab](https://www.rustore.ru/help/developers/publishing-and-verifying-apps/app-publication/new-version-app/upload-aab)

Примерные команды для создания архива с подписью в RuStore (нужна java 11 или новее):

```
java -jar pepk.jar --keystore todo_keystore.jks --alias todo_key --output pepk_out.zip --encryptionkey=0000709a***005a95f5 --include-cert
```

Еще нужен ключ подписи aab (pem-сертификат):

```
keytool -exportcert -alias todo_key -keystore todo_keystore.jks -rfc -file cert-upload.pem
```

## Грузим сборку

Грузим aab (app bundle), не apk.

Обязательно иконка приложения в сборке должна совпадать с той, что подкладываем в RuStore

Приложение уходит на модерацию, функциональность проверяют
