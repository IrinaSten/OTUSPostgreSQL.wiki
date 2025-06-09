1 Выполнить pgbench -c8 -P 6 -T 60 -U postgres postgres.

![image](https://github.com/user-attachments/assets/3f935b84-e4a3-42b8-b9e0-262c6e2fc198)

2. Настроить параметры vacuum/autovacuum.

До настройки 


![image](https://github.com/user-attachments/assets/c32a10a1-03fb-4573-8d04-a0bd83da70df)


Настраиваем вакуум


![image](https://github.com/user-attachments/assets/c6be9df2-7d88-4ae5-abd3-f43cd0ab1269)


Настраиваем автовакуум


![image](https://github.com/user-attachments/assets/21afb74e-bb14-4998-8c34-b25fb6bf63b0)


Рестарт кластера

![image](https://github.com/user-attachments/assets/d97dc58f-2c61-4e65-9132-9140bcd0b41d)

Смотрим, что применилось


![image](https://github.com/user-attachments/assets/425998f1-a8a3-4ade-9071-cedf03b86133)


PostgreSQL не позволяет увеличить количество воркеров до 10, так как на машине количество ядер всего 2


![image](https://github.com/user-attachments/assets/9a116c1d-15e8-4ad9-b5ea-957ec5a4610d)

Снизим количество воркеров и опять перезагрузим кластер





