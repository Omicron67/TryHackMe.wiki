<img width="1596" height="260" alt="1" src="https://github.com/user-attachments/assets/f9f3ac85-59be-41e3-bdef-014c5668d015" />

1. Сканирование nmap

<img width="805" height="411" alt="1" src="https://github.com/user-attachments/assets/eda58918-2ef4-46bc-a32f-429cf28f2bf2" />

2. Смотрю, что есть на 80 порту

<img width="898" height="530" alt="1" src="https://github.com/user-attachments/assets/fc70a248-d7cc-49bc-8c24-a111fcdc5f42" />

3. Поиск директорий

<img width="881" height="459" alt="1" src="https://github.com/user-attachments/assets/6432d341-5d30-4c56-8463-aff697b841b6" />

4. В директории app нахожу страницу, где нажимаю на admin 

<img width="427" height="135" alt="1" src="https://github.com/user-attachments/assets/106c1c86-a560-47bf-824d-1d8295a225fc" />

5. Вижу форму ввода пароля

<img width="728" height="188" alt="1" src="https://github.com/user-attachments/assets/eae4d54b-d40b-426d-817e-39bbc733ac43" />

6. Пароля для входа у меня нет, поэтому пробую распространные пароли и пароль password подходит

<img width="959" height="624" alt="1" src="https://github.com/user-attachments/assets/22fdf09d-0309-4843-891a-7777eefb128e" />

7. После этого решаю попробовать эксплоиты для этой CMS

<img width="1895" height="399" alt="1" src="https://github.com/user-attachments/assets/3e413807-5b5a-4f62-9bd7-9f3d7c6dd0e8" />

<img width="703" height="156" alt="1" src="https://github.com/user-attachments/assets/a1cf31bd-7df5-4e1a-9451-9db64823a59f" />

8. Захожу в файл эксплоита и вношу необходимые правки

<img width="546" height="141" alt="1" src="https://github.com/user-attachments/assets/e8ba9e61-a5ae-48a5-9f10-a8987da0f1ad" />

9. Запускаю эксплоит

<img width="814" height="119" alt="1" src="https://github.com/user-attachments/assets/fcbfadc3-ddfc-41b3-8111-4530e76073d6" />

10. Вижу что эксплоит находится в файле с расширением .phar
11. Создаю файл реверс шелла php и меняю его расширение на .phar

12. Захожу в редактор файлов и загружаю файл реверс шелла
<img width="983" height="422" alt="1" src="https://github.com/user-attachments/assets/a9d65225-10f3-4847-ac93-f42f84e27010" />

13. Включаю прослушиватель и нажимаю на лупу возлу имени файла

<img width="1102" height="261" alt="1" src="https://github.com/user-attachments/assets/682455b5-90ad-402a-9cbb-c6db5ce1c8b9" />

14. Реверс получен
15. Проверив кто я проверяю какие пользователи еще есть на машине

<img width="445" height="104" alt="1" src="https://github.com/user-attachments/assets/0f564e70-089c-4387-9f61-c671c9891ce3" />

16. Вижу пользователя root, lucien, death, morpheus, ubuntu
17. Начинаю искать интересные файлы на машине и в папке /opt нахожу файл test.py, прочитав который вижу пароль от пользователя lucien

<img width="679" height="342" alt="1" src="https://github.com/user-attachments/assets/d9cee652-ee01-49c6-929e-ef1eb6882e63" />

18. Зная имя пользователя и пароль подключаюсь к нему по ssh

<img width="739" height="627" alt="1" src="https://github.com/user-attachments/assets/c50787b4-b391-4698-8cc7-e03c02a55807" />

19. В домашней директории нахожу флаг пользователя lucien

<img width="454" height="84" alt="1" src="https://github.com/user-attachments/assets/a0b3bacc-c73d-4628-a99f-1718b2cd1544" />

20. В домашней директории пользователя lucien нахожу файл .bash_history прочитав который вижу что данный пользователь заходил в базу mysql и вводил логин и пароль

<img width="713" height="503" alt="1" src="https://github.com/user-attachments/assets/360ce8aa-5fbd-4d28-a75f-647983dba893" />

21. Повторяю команду 

<img width="736" height="245" alt="1" src="https://github.com/user-attachments/assets/443e6322-e422-407d-a43a-4c9d8f6edcd2" />

22. Смотрю что есть в базе данных 

<img width="299" height="183" alt="1" src="https://github.com/user-attachments/assets/b1de83eb-df80-4081-bd8f-2ce17762bfad" />
<img width="590" height="271" alt="1" src="https://github.com/user-attachments/assets/e43e1589-19e7-43e8-b9f0-af75f1b3a6ea" />
<img width="457" height="168" alt="1" src="https://github.com/user-attachments/assets/3ba7fb6e-d011-4b64-a4f8-1ffdc90e24e9" />

23. Вижу что в таблице усть две колонки dreamer и dream, пытаюсь туда записать реверс шелл

<img width="1298" height="228" alt="1" src="https://github.com/user-attachments/assets/50eb2c7d-6b5a-49c2-b378-3a2aeb3d8e5a" />

24. Включаю слушатель и пытаюсь запустить внесенные в таблицу изменения

<img width="531" height="125" alt="1" src="https://github.com/user-attachments/assets/abb2394f-d4e9-4045-9731-aaad2ec7c731" />

<img width="832" height="147" alt="1" src="https://github.com/user-attachments/assets/01cdd6b3-f020-4168-8864-9f75e2696992" />

<img width="562" height="155" alt="1" src="https://github.com/user-attachments/assets/67c0f92a-a62a-4f87-9e79-150472584a9c" />

25. Проверяю что я пользователь death, читаю флаг пользователя

<img width="583" height="455" alt="1" src="https://github.com/user-attachments/assets/fce33bb1-e1eb-469a-b2f2-95d6d777116c" />

26. Командой find / -type f -not -path "/proc/*" -not -path "/sys/*" -not -path "/home/death/*" -writable 2>/dev/null проверяю в какие файлы я могу вносить изменения как данный пользователь

<img width="964" height="204" alt="1" src="https://github.com/user-attachments/assets/5e7007a3-3436-4eb6-a94f-9ecdd8e5f278" />

27. Осталось найти последний флаг от пользователя morpheus, поэтому решил посмотреть что находится у него в домашнем каталоге

<img width="581" height="223" alt="1" src="https://github.com/user-attachments/assets/ebd58f6d-3dd9-4e03-8c51-8351c3f16a69" />

28. Пробежавшись по файлам домашней директории морфиуса нашел интересный файл скрип на питоне, который выгружаем бэкапы

<img width="430" height="157" alt="1" src="https://github.com/user-attachments/assets/adef2331-c957-4da9-82e8-a46a2fb85116" />

29. В сам файл записать я ничего не могу, но вижу, что он использует библиотеку shutil с которой что то подгружает, а как я выяснил ранее в shutil я могу вносить изменения

<img width="894" height="307" alt="1" src="https://github.com/user-attachments/assets/d058b220-bd45-4b67-8a57-960380d78dd5" />

30. Добавляю строку реверс шелла в shutil

<img width="1042" height="47" alt="1" src="https://github.com/user-attachments/assets/ccc5dfed-2b60-4216-93d4-8e56690e3b90" />

31. Запускаю слушатель и жду, через некоторое время реверс шелл сработал

<img width="706" height="181" alt="1" src="https://github.com/user-attachments/assets/cbbaaacd-f890-4db1-a2ec-5e8ab81f5e02" />

32. В домашней директории читаю флаг, машина решенаэ






