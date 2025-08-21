<img width="1589" height="264" alt="1" src="https://github.com/user-attachments/assets/29a11af0-232b-41a3-9cd2-a71b0b70e578" />

Сможете ли вы выполнить задания уровня 1, взломав хеши?

Уровень 1 
Вопрос 1
48bb6e862e54f2a795ffc4e541caed4d
В подсказке написано что это md5, поэтому в hashcat -m 0

hashcat -m 0 "48bb6e862e54f2a795ffc4e541caed4d" /usr/share/wordlists/rockyou.txt

<img width="1208" height="657" alt="1" src="https://github.com/user-attachments/assets/6a1ac8d1-890e-4b3b-9072-6268c632f6c2" />

Вопрос 2
CBFDAC6008F9CAB4083784CBD1874F76618D2A97 
В подсказке сказано что это sha, но неизвестна версия

Пытаюсь определить версию

<img width="1231" height="399" alt="1" src="https://github.com/user-attachments/assets/100c5e0e-a96f-46a8-a593-bf09e42d5df4" />

Вижу что скорее всего это SHA1 и метод для него 100

hashcat -m 100 "CBFDAC6008F9CAB4083784CBD1874F76618D2A97" /usr/share/wordlists/rockyou.txt

<img width="1246" height="666" alt="1" src="https://github.com/user-attachments/assets/3622b19c-1e95-456d-9196-383fbcd77796" />

Вопрос 3
1C8BFE8F801D79745C4631D09FFF36C82AA37FC4CCE4FC946683D7B336B63032

Определяю версию 

<img width="1242" height="426" alt="1" src="https://github.com/user-attachments/assets/adabf9d8-2905-4c77-bcf2-1df19421e62f" />

Показывает, что скорее всего это SHA2-256  метод 1400

<img width="1236" height="665" alt="1" src="https://github.com/user-attachments/assets/33434abd-f23a-45bc-85cf-a412fa1c36d8" />
<img width="1236" height="665" alt="1" src="https://github.com/user-attachments/assets/279c7d54-7bae-47e9-a62f-7277ed97c07e" />

Вопрос 4
$2y$12$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom
В подсказке сказано: Найдите на странице примеров hashcat (https://hashcat.net/wiki/doku.php?id=example_hashes) $2y$. Взлом такого хеша может занять очень много времени, поэтому либо используйте фильтр rockyou по четырёхбуквенным словам, либо используйте маску для четырёх строчных букв.

Пробую найти hashcat-ом, но в хэше обратным слешем комментирую спецсимволы

<img width="1225" height="349" alt="1" src="https://github.com/user-attachments/assets/71e194fd-0d7d-4912-a8c1-f6342e9afcec" />

После этого со словаря rockyou.txt ,берем все слова из 4 символов, составляем другой словарь из них и используя команду 
hashcat -m 3200 "\$2y\$12\$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom" /usr/share/wordlists/rockyou4.txt брутим хэш, этро будет очень долго, поэтому введу сюда найденный пароль bleh

Вопрос 5
279412f945939ba78ce0758d3fd83daa

Определяю метод
<img width="1243" height="415" alt="1" src="https://github.com/user-attachments/assets/220f5023-1580-41ed-91b2-42a45aab8e74" />

По словарю rockyou подобрать хэш не получилось, поэтому воспользовался онлайн дешифратором 

<img width="414" height="116" alt="1" src="https://github.com/user-attachments/assets/1f0f5e66-c8f4-456a-9e6f-3f3853e3746f" />

Задание 2

Вопрос 1

F09EDCB1FCEFC6DFB23DC3505A882655FF77375ED8AA2D1C13F640FCCC2D0C85

Смотрю чем шифровалось

<img width="1216" height="356" alt="1" src="https://github.com/user-attachments/assets/23e28c15-c63c-4337-a684-0c346be31f67" />

Расшифровываю 

<img width="1226" height="665" alt="1" src="https://github.com/user-attachments/assets/babcdd13-aca0-4404-b383-51201954f018" />

Вопрос 2 

1DFECA0C002AE40B8619ECF94819CC1B

Смотрю чем шифровалось

<img width="1267" height="424" alt="1" src="https://github.com/user-attachments/assets/fb8351ce-407b-476b-a363-7b983b2314f0" />

В подсказке сказано что это NTLM 

Расшифровываю

<img width="1211" height="663" alt="1" src="https://github.com/user-attachments/assets/45bfcb5f-e05f-4d82-b790-eed65ef7f290" />

Вопрос 3 и Вопрос 4 решал с помощью онлайн ресурса https://hashes.com/ru/decrypt/hash







