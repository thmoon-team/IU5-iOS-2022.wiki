
## Товарищи, привет!
Как правильно делать fork.
1. Откройте https://github.com/thmoon-team/IU5-iOS-2022
2. 
![image](https://user-images.githubusercontent.com/26798867/154855239-76c250b6-0465-402d-a18f-b62e2605639e.png)
Нажмите на кнопку Fork   
3. После того как форк будет завершен откроется репозиторий в вашем окружении  
4. Склонируйте репозиторий из вашего окружения через `git clone <ссылка на репозиторий в вашем окружении>`  
5. После клонирования исполните команду `git remote add upstream https://github.com/thmoon-team/IU5-iOS-2022.git`  
6. Чтобы убедиться, что все ОК, исполните команду `git remote -v`, у вас должно быть примерно такой вывод   
![image](https://user-images.githubusercontent.com/26798867/154855442-a79407aa-a8bf-4001-92bd-023b581b61ea.png)

##  Важно!  
Когда приступаете выполнению новой лабы убедитесь что вы находитесь на `main` ветке.
Когда убедитесь что находитесь на `main` ветке, не забудьте подлить изменения из корневого репозитория. `git pull upstream`.
Создайте новую ветку `git checkout -b LAB_*`.
Добавьте созданную ветку в ваш origin `git push origin LAB_*`.
Приступайте к выполнению ЛАБЫ.
Чтобы закомитить изменения делаем:
1. git add .
2. git commit -m "я молодец я сделал лабу" 
3. git push 

##  ОЧЕНЬ ВАЖНО!  
Как делать pull request.
1. Жменте на кнопку New pull request 
![image](https://user-images.githubusercontent.com/26798867/154855980-12deb2a9-34c7-4291-9c93-1ce4cdd2c9cf.png)
2. Выбираете ветку в которой вы работали
![image](https://user-images.githubusercontent.com/26798867/154856014-94005e4c-4abd-44ec-ac34-efa16a617074.png)
3. Выбираете ветку куда хотите слить. Должен быть выставлен master и ваше локально окружение, не thmoon! (в моем случае MrOcumare)
![image](https://user-images.githubusercontent.com/26798867/154856105-e2e7e06d-a515-45ee-a605-ec02c400d2fe.png)
4. Если вы все сделали правильно, увидите что-то подобное. 
![image](https://user-images.githubusercontent.com/26798867/154856139-44ca4532-3f9a-4180-8c7b-dcb336e6f9c3.png)
Жмите 
![image](https://user-images.githubusercontent.com/26798867/154856179-ae015e6c-966e-4be5-bd8d-d54b5009bf69.png)

## Не забудьте заполнить отчет по лабе через google форму!

 