<img width="1638" height="275" alt="1" src="https://github.com/user-attachments/assets/2069283b-47df-4d89-b787-6152fa9aa002" />

1. Как всегда сначало nmap, сразу хочется получить больше информации

<img width="812" height="482" alt="1" src="https://github.com/user-attachments/assets/3fd57130-2c91-46c5-b1b5-22c6e3b8f4ba" />

2. Из интересного порт 80 и 445, пробую зайти и посмотреть что там

<img width="983" height="631" alt="1" src="https://github.com/user-attachments/assets/bae4d506-a25b-4784-9375-c2cf86612992" />

3. На обоих портах стартовая страница апач
4. Поиск директорий по порту 80

<img width="841" height="443" alt="1" src="https://github.com/user-attachments/assets/c38d7338-372e-41ec-b94c-c85306e0c591" />

5. Проверка найденных директорий

<img width="661" height="155" alt="1" src="https://github.com/user-attachments/assets/bcd481a3-2ebb-4988-b476-6124a69857f4" />

<img width="880" height="82" alt="1" src="https://github.com/user-attachments/assets/7a47d6ae-7d92-4668-8a4e-ac6692b9de5a" />

ну типо это все не так просто пошел нафиг

6. Проверяю другие найденные директории

<img width="525" height="151" alt="1" src="https://github.com/user-attachments/assets/982742fa-fa2c-4312-95d1-483310de3890" />

<img width="432" height="81" alt="1" src="https://github.com/user-attachments/assets/f0c75ce1-ffb6-407b-b7d8-d1dfb2320ccb" />

на обоих страницах одинаковый текст типо ищи дальше

7. Проверяю директории на порту 445

<img width="877" height="256" alt="1" src="https://github.com/user-attachments/assets/c88eb762-1b02-4d53-aee2-77d574b30d4f" />

8. Перехожу по найденной директории

<img width="1476" height="590" alt="1" src="https://github.com/user-attachments/assets/2d40a646-f982-46c4-9968-28c57498cbfc" />

на ней лежит сайт

9. На сайте кликабельна только одна кнопка, которая ведет на страницу регистрации 

<img width="904" height="388" alt="1" src="https://github.com/user-attachments/assets/42f08118-0dc7-44fe-b7be-c2033b667558" />

10. Ищу дальше директории в /management

<img width="1061" height="603" alt="1" src="https://github.com/user-attachments/assets/6a28e643-5e58-4d9c-a965-42e1af8de49c" />

11. В директории /database нахожу файл создания базы данных в котором есть данные пользователя админ с логином и паролем

<img width="1367" height="97" alt="1" src="https://github.com/user-attachments/assets/6cba71eb-de89-46b1-8cbf-733fa723c5e3" />

12. С помощью онлайн сервиса расшифровываю пароль 

<img width="415" height="99" alt="1" src="https://github.com/user-attachments/assets/58d87e81-a6ad-49a2-b1f8-9c67788313dc" />

13. Пытаюсь ввести полученные логин а пароль на странице регистрации, но ничего не получается, после этого решил глянуть в Burp Suite что происходит с запросом 

<img width="1277" height="350" alt="1" src="https://github.com/user-attachments/assets/3b95b51b-c2ca-4acf-ae86-bc744004d1a9" />

14. Добавляю этот запрос в интрудер, в качестве аргумента перебора ставлю арнумент логина и в словари добавляю первый попавшийся словарь sql инъекций

<img width="1112" height="545" alt="1" src="https://github.com/user-attachments/assets/5d2317b6-ef1f-450e-aadb-fa24e95d7e30" />

15. Вижу что один из запросов отличается по размеру от других, копирую этот запрос и вставляю в форму регистрации в поле логин, пароль оставляю прежний в результате попадаю на страницу

<img width="1901" height="457" alt="1" src="https://github.com/user-attachments/assets/2ac5ef48-05ec-4ca4-88ce-0d1131b26cf4" />

16. Я замечаю что нахожусь на странице под именем администратора, перехожу в профиль администратора и меняю пароль 

<img width="1916" height="751" alt="1" src="https://github.com/user-attachments/assets/f8943b88-f3f8-401d-acb4-d5f318e08999" />

17. Теперь я могу попадать на страницу, просто вводя логин и пароль
18. Вижу что в настройках профиля я могу загружать файл с аватаркой, поэтому решил попробовать отправить туда файл реверс шелла
19. Генерирую файл shell.php файл с реверс шеллом используя https://www.revshells.com/

<img width="1375" height="686" alt="1" src="https://github.com/user-attachments/assets/1d1643a9-1382-4688-95a5-56691063b965" />

20. Добавляю сгенерированный файл вместо аватарки
21. У себя на машине запускаю слушатель 
21. Жму правой кнопкой на аватарку в редакторе профиля и нажимаю открыть в новой вкладке, страница подвисает, реверс шелл получен

<img width="927" height="239" alt="1" src="https://github.com/user-attachments/assets/a2dd9cb9-1408-42c4-9f34-9c132a4072f6" />

22. Реверс шелл получен проверяю кто я и вижу что я пользователь data

<img width="508" height="52" alt="1" src="https://github.com/user-attachments/assets/9eb3cedc-4b59-41a4-872d-b7394f391103" />

23. Гуляя по директориям и смотря содержимое подозрительных файтов наткнулся на файл backup.sh

<img width="657" height="129" alt="1" src="https://github.com/user-attachments/assets/8cd7c0de-2fd2-4a68-a74c-440470d6b247" />

24. Данный файл запускается от имени пользователя plot_admin, поэтому я решил попробовать добавить в него реверс шелл. Я удалил этот файл и создал новый файл с таким же именем но в файл записал реверс шелл

<img width="731" height="147" alt="1" src="https://github.com/user-attachments/assets/735c4b73-c0b1-41ce-bba3-9e0b84ce5525" />

25. После этого запустил слушатель у себя на порту 9000 и командой date запустил реверс шелл

<img width="554" height="114" alt="1" src="https://github.com/user-attachments/assets/4ce357bd-e3f4-4321-a301-a3843d3fde9a" />

26. Получил шелл проверил кто я

<img width="726" height="232" alt="1" src="https://github.com/user-attachments/assets/462a0f24-504c-4da7-9303-b0720979e1c6" />

27. Прочитал флаг пользователя

<img width="699" height="222" alt="1" src="https://github.com/user-attachments/assets/533b9e5b-315a-4f07-a1b8-90b455294cbd" />

28. Надо повышаться до root, чтобы найти последний флаг

<img width="691" height="636" alt="1" src="https://github.com/user-attachments/assets/697648e0-a711-4054-ac8c-33216f01e0b0" />

29. Нашел в просторах интернета как прочитать содержимое файла используя doas 

<img width="541" height="87" alt="1" src="https://github.com/user-attachments/assets/eb7c6583-a028-436b-9caa-32163b5805c4" />

30. Флаг найден комната пройдена

<img width="1141" height="591" alt="1" src="https://github.com/user-attachments/assets/e7fc9b39-75f6-4606-8393-a41342d78ab4" />








