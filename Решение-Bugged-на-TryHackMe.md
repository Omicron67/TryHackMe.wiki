<img width="1534" height="277" alt="1" src="https://github.com/user-attachments/assets/211b5e84-92d8-479d-973a-91a415bd4d8a" />

1. Провожу разведку

<img width="1221" height="417" alt="1" src="https://github.com/user-attachments/assets/06ce426c-fdd6-45d5-a0e5-a1a212d7213a" />

2. Обнаружен порт 1883 с работающей mosquitto version 2.0.14, изучив в просторах интернета понимаю, что на этом порту распологается программа позволяющая общаться между собой бытовым устройствам в сети типо умный дом
3. С помощью команды sudo apt install mosquitto mosquitto-clients установил утилиту, позволяющуй взаимодействовать с этим протоколом

<img width="1517" height="365" alt="2" src="https://github.com/user-attachments/assets/5b5a5d43-cdd4-440a-a0c3-4e31724e069e" />

4. Теперь надо разбираться. Как я понял MQTT — это механизм очереди сообщений. Поэтому надо узнать что там за сообщения передаются. Поэтому я могу использовать команду mosquitto_sub с флагом -h для указания хоста, -t для указания тем, а -v обеспечивает подробные сообщения. Вы можете видеть, что я использовал # для обозначения темы. # — это подстановочный знак, показывает сообщения по любым темам. Согласно https://mosquitto.org/man/mqtt-7.html о флаге -t: Клиенты могут получать сообщения, создавая подписки. Подписка может быть на явную тему, в этом случае будут приниматься только сообщения по этой теме, или она может включать подстановочные знаки. Доступны два подстановочных знака: + или #.
<img width="1510" height="369" alt="1" src="https://github.com/user-attachments/assets/84c7aea5-7866-46ad-8cff-68dcaf59ead2" />

5. В списке сообщений видно что устройства обмениваются смежду собой информацией о температуре, цвете, статусе и т.д. и только одно сообщение выглядит подозрительно, очень напоминает кодировку base64 или что то подобное. Поток сообщений можно остановить, так как он будет идти циклично.
7. Сообщение выглядит следующим образом -
yR3gPp0r8Y/AGlaMxmHJe/qV66JF5qmH/config eyJpZCI6ImNkZDFiMWMwLTFjNDAtNGIwZi04ZTIyLTYxYjM1NzU0OGI3ZCIsInJlZ2lzdGVyZWRfY29tbWFuZHMiOlsiSEVMUCIsIkNNRCIsIlNZUyJdLCJwdWJfdG9waWMiOiJVNHZ5cU5sUXRmLzB2b3ptYVp5TFQvMTVIOVRGNkNIZy9wdWIiLCJzdWJfdG9waWMiOiJYRDJyZlI5QmV6L0dxTXBSU0VvYmgvVHZMUWVoTWcwRS9zdWIifQ==
причем первая часть сообщения содержит путь к группе а вторая часть само сообщение, которое я попробовал расшифровать

<img width="1513" height="105" alt="1" src="https://github.com/user-attachments/assets/07e70b8f-45a5-4a6a-9397-182bab73d532" />

8. После расшифровки становится понятно что это сообщение типа json в котором содержится id, команды доступные для пользователя, путь к папке pub (на которую, как я понял, необходимо быть подписаным, что бы видеть сообщения опубликованные в ней) и путь к папке sub в которой как я понял публикуют сообщения.

9. Что бы видеть новые сообщения надо подписаться на папку pub, что я и сделал с помощью команды mosquitto_sub -h 10.10.198.186 -t "U4vyqNlQtf/0vozmaZyLT/15H9TF6CHg/pub", после чего в терминале видно что я ушел как бы в решим слушателя и готов принимать сообщения

<img width="806" height="61" alt="1" src="https://github.com/user-attachments/assets/ffe39869-622e-45f2-ba33-606b95671cd4" />

10. Во втором терминале я запускаю команду mosquitto_pub -h 10.10.198.186 -t "XD2rfR9Bez/GqMpRSEobh/TvLQehMg0E/sub" -m "test", в качестве текста указываю просто test что бы проверить свои догадки

<img width="791" height="53" alt="1" src="https://github.com/user-attachments/assets/fc7f828c-1e83-4e5f-af4b-dd3d6e21004d" />

11. В терминале со слушателем вижу что мне пришло зашифрованное сообщение 

<img width="1176" height="108" alt="1" src="https://github.com/user-attachments/assets/b6c658d7-8daf-4601-a0e0-2b8004e0bba9" />

12. Расшифровываю полученное сообщение и вижу что полученна ошибка в которой указывается формат правильного сообщения

<img width="1351" height="73" alt="1" src="https://github.com/user-attachments/assets/899d67a5-74fe-463b-af9d-8130c25c3199" />

13. Я вижу что команда должана быть формата {"id": "<backdoor id>", "cmd": "<command>", "arg": "<argument>"}, зашифрованная в формат base64 поэтому я попытаюсь создать эту команду к качестве id укажу рандомный текст, в качестве команды укажу cmd, аргумент cmd укажу команду whoami 

<img width="594" height="59" alt="1" src="https://github.com/user-attachments/assets/4483d60c-fc31-4788-8101-ae3da17a0ce5" />

14. После этого публикую это сообщение

<img width="1223" height="54" alt="1" src="https://github.com/user-attachments/assets/a53eb23d-d211-4f96-93bc-5002295a1a23" />

15. Вижу в слушателе опять пришло зашифрованноле сообщение, которое я расшифровал

<img width="1027" height="73" alt="1" src="https://github.com/user-attachments/assets/78fdb12c-a8e7-4645-a2c8-bf8d759b3ee0" />

16. Я не понимаю что от меня хочет машина, поэтому решил попробовать в качестве аргумента отправить другую команду, напримел ls

<img width="1210" height="113" alt="1" src="https://github.com/user-attachments/assets/18559b57-b7b5-4725-9cc2-e14d0ae1e2f9" />

17. Получаю ответ и расшифровываю 

<img width="1002" height="74" alt="1" src="https://github.com/user-attachments/assets/5256d0e2-f24a-4155-9526-691b9656fd78" />

18. Вижу что команда отработала и в каталоге находится файл flag.txt, влияет ли параметр id на получение ответа я так и не понял, поэтому решил попробовать прочитать файл с флагом закодировав команду cat flag.txt

<img width="1349" height="117" alt="1" src="https://github.com/user-attachments/assets/949c4cf8-ea4a-4667-95b1-dc895a4b095e" />

19. Расшифровываю полученное сообщение получаю флаг

<img width="1321" height="66" alt="1" src="https://github.com/user-attachments/assets/421d9ae0-d237-4cc7-bd3e-1c1f409a4367" />

Задание решено

<img width="1272" height="462" alt="1" src="https://github.com/user-attachments/assets/c700613d-b22a-4fe2-9fcf-bf75ab9f1bc3" />






