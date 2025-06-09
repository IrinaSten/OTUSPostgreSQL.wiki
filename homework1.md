**1 Выполнить pgbench -c8 -P 6 -T 60 -U postgres postgres.**

![image](https://github.com/user-attachments/assets/3f935b84-e4a3-42b8-b9e0-262c6e2fc198)

**2. Настроить параметры vacuum/autovacuum.**

До настройки 


![image](https://github.com/user-attachments/assets/c32a10a1-03fb-4573-8d04-a0bd83da70df)


Настраиваем вакуум


![image](https://github.com/user-attachments/assets/c6be9df2-7d88-4ae5-abd3-f43cd0ab1269)


Настраиваем автовакуум


![image](https://github.com/user-attachments/assets/21afb74e-bb14-4998-8c34-b25fb6bf63b0)


Рестарт кластера

![image](https://github.com/user-attachments/assets/d97dc58f-2c61-4e65-9132-9140bcd0b41d)

Смотрим, что применилось


![image](https://github.com/user-attachments/assets/60d84142-ec46-4928-b5ca-db32a636d408)


**3 Заново протестировать: pgbench -c8 -P 6 -T 60 -U postgres postgres и**
**сравнить результаты.**


![image](https://github.com/user-attachments/assets/1f26ca88-bc74-4a4e-a448-341dace72358)



Увеличилось latency_stddev, initial connection time, уменьшилось tps


**Создать таблицу с текстовым полем и заполнить случайными или сгенерированными данным в размере 1млн строк.**

![image](https://github.com/user-attachments/assets/191b7557-47d4-4c66-bee8-51add4ca5151)



![image](https://github.com/user-attachments/assets/d90acbd6-3b4f-4104-8a5f-93581d7cef65)



**Посмотреть размер файла с таблицей.**


![image](https://github.com/user-attachments/assets/ebbb7992-df17-45ef-a528-093d4991867a)



**5 раз обновить все строчки и добавить к каждой строчке любой символ.**


![image](https://github.com/user-attachments/assets/d779a962-1fb5-4324-8513-fb2058d219d7)


**Посмотреть количество мертвых строчек в таблице и когда последний раз**
**приходил автовакуум**.


![image](https://github.com/user-attachments/assets/180f9375-6ffe-4265-8d99-044b38d5ffb2)


**Отключить Автовакуум на таблице и опять 5 раз обновить все строки.**

Я с трудом обновила 2 раза, скорость работы уменьшилась в несколько раз, размер файлов увеличился более чем в 3 раза, так как каждый UPDATE в старой версии записи проставляет xmax=txid_current() и добавляется новая запись с xmin=txid_current() и xmax=0. "Мертвые" кортежи занимают место


![image](https://github.com/user-attachments/assets/117b8072-7ff7-4453-9f37-f418567585bf)


![image](https://github.com/user-attachments/assets/b18ccb08-9f42-4563-b00f-26134166ea9a)

![image](https://github.com/user-attachments/assets/3856b186-34fd-4d85-826f-b4c64b4a1c37)





