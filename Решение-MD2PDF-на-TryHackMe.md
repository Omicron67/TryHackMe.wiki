<img width="1529" height="276" alt="1" src="https://github.com/user-attachments/assets/e81ec93f-4b34-4bd3-b1ce-eb3a8cd80580" />

1. Сканирование nmap показало три открытых порта

<img width="917" height="244" alt="2" src="https://github.com/user-attachments/assets/c0b6d09c-3c1c-479e-8bed-d72d03653cca" />

2. На 80 порта находится страница преобразующая введенный текст в формат pdf

<img width="1381" height="463" alt="1" src="https://github.com/user-attachments/assets/c67118c0-7dff-4858-be53-b45ca7c217ac" />

3. Поиск других директорий

<img width="773" height="450" alt="1" src="https://github.com/user-attachments/assets/1b5a2167-20d8-4302-af9f-be3226209095" />

4. При переходе на директорию /admin появляется что возможен вход только через локальную сеть по порту 5000

<img width="901" height="175" alt="1" src="https://github.com/user-attachments/assets/ce48a4d7-6e23-4947-acab-2e4e47524383" />

5. Переход по второй найденной директории /convert результатов не дал страница отображается с ошибкой
6. Возвращаюсь на страницу введения текста и пробую вводить туда различные варианты HTML инъекций, если они отображаются, значит возможно их использовать

<img width="1369" height="461" alt="1" src="https://github.com/user-attachments/assets/ab45375e-2b5f-4c48-b390-1fce692a7697" />

<img width="1053" height="306" alt="2" src="https://github.com/user-attachments/assets/ae1b530d-20c2-4e17-8888-723e5c04b6ef" />

7. В результате ссылка сохранилась в документе и кликабельна
8. Пробую посмотреть содержимое страницы /admin создав ссылку захода с локального хоста по порту 5000

<img width="1353" height="421" alt="1" src="https://github.com/user-attachments/assets/a6eee190-9a0e-47b4-8540-8e18d3f7c5e4" />

9. В результате получен флаг 

<img width="562" height="273" alt="1" src="https://github.com/user-attachments/assets/751a7fef-74ec-49b1-b137-5e705c9a10e0" />

10. Комната решена

<img width="1178" height="439" alt="1" src="https://github.com/user-attachments/assets/6ec23d61-f475-4aa7-8f30-231c084c9202" />

