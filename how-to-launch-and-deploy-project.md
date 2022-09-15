# Welcome to the MeetRoom wiki!

***
#### Оглавление:
1. [Локальный запуск](#local)
2. [Запуск с помощью Visual Studio](#visualstudio)
3. [Запуск с помощью Docker](#docker)
4. [Развёртывание в производственной среде](#deploy)
5. [Баг развертывания и его решение](#deploy)

***
#### <a name="local"></a> Для запуска данного проекта необходимо в первую очередь загрузить его с помощью одной из следующих команд:
> 1. $ git clone https://github.com/dkrishen/MRA.Complete.git
> 2. $ git clone git@github.com:dkrishen/MRA.Complete.git
> 3. $ gh repo clone dkrishen/MRA.Complete

#### Далее для запуска можно пойти разными путями:
> Запуск с помощью локального отладчика VisualStudio:
>  * Для данного способа необходим запущенный в системе сервер MySql на стандартном порту.

> Запуск с помощью docker:
>  * Необходим установленный в системе docker с поддержкой docker-compose.

***

##### <a name="visualstudio"></a> Для первого способа необходимо сперва настроить решение:
1. ПКМ > set startup projects... > Multiple startp projects 
И установить следующие настройки: 
![image](https://user-images.githubusercontent.com/65085827/190344100-8d008678-99b0-4b39-bce4-ecd690abfd37.png)
2. Далее просто запускаем проект с помощью локального отладчика.

##### <a name="docker"></a> Для второго способа открываем корень решения и заходим в каталог deploy, в котором открываем терминал. Запуск проекта выполняем с помощью команды:
> $ docker-compose up -d

После выполнения будут запущены все контейнеры, и попасть в приложение можно будет по адресу http://localhost:4200

***
### <a name="deploy"></a> Для развертывания проекта в производственной среде необходимо выполнить следующие шаги:
##### 1. Изменить значение defaultConfiguration для build в файле angular.json на production;
##### 2. заменить в файле sso.config.prod.ts в проекте Angular.SPA в папке src/app значение issuer на ваш hostname;
##### 3. Заменить в файле enviroment.prod.ts в проекте Angular.SPA в папке src/enviroments значения authApi, backApi, tokenWhiteListedDomains на ваш hostname;
##### 4. Заменить в файле Configuration.cs в проекте Identity.API значения RedirectUris, PostLogoutRedirectUris, AllowedCorsOrigins для клиента MRA.Angular на ваш hostname;
##### 5. Открыть терминал в папке deploy и выполнить следующие шаги:
###### Сбилдить образы:
> 1. $ docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d

###### Подготовить их к загрузке на DockerHub:
> 1. $ docker tag identity \<your docker login>/mraidentity:\<version>
> 2. $ docker tag gateway \<your docker login>/mragateway:\<version>
> 3. $ docker tag rooms \<your docker login>/mrarooms:\<version>
> 4. $ docker tag users \<your docker login>/mrausers:\<version>
> 5. $ docker tag bookings \<your docker login>/mrabookings:\<version>
> 6. $ docker tag spa \<your docker login>/mraspa:\<version>

###### Загрузить на DockerHub:
> 1. $ docker push \<your docker login>/mraidentity:\<version>
> 2. $ docker push \<your docker login>/mragateway:\<version>
> 3. $ docker push \<your docker login>/mrarooms:\<version>
> 4. $ docker push \<your docker login>/mrausers:\<version>
> 5. $ docker push \<your docker login>/mrabookings:\<version>
> 6. $ docker push \<your docker login>/mraspa:\<version>

###### Следующим шагом необходимо в производственной среде создать volumes, выполнив следующие команды:
> 1. $ sudo docker volume create identity_data
> 2. $ sudo docker volume create room_data
> 3. $ sudo docker volume create booking_data

###### Далее нужно загрузить проект MRA.Deploy с помощью одной из следующих команд:
> 1. $ sudo git clone https://github.com/dkrishen/MRA.Deploy.git
> 2. $ sudo git clone git@github.com:dkrishen/MRA.Deploy.git
> 3. $ sudo gh repo clone dkrishen/MRA.Deploy

###### Последним шагом будет в загруженном проекте в файле docker-compose.yml указать ваши \<your docker login> и \<version>, после чего в каталоге с файлом выполнить следующую команду:
> $ sudo docker-compose up -d

После завершения выполнения команды контейнеры будут доступны по адресу http://<ваш hostname>:4200/.

***

<a name="bugfix"></a> На данный момент присутствует баг, из-за которого база данных верно конфигурируется лишь при втором запуске системы контейнеров, поэтому при возникновении проблем необходимо остановить контейнеры identity, rooms и bookings и запустить заново. Сделать это можно с помощью следующих команд:

Для остановки:
> 1. $ sudo docker stop identity
> 2. $ sudo docker stop rooms
> 3. $ sudo docker stop bookings

Для запуска:
> 1. $ sudo docler start identity
> 2. $ sudo docker start rooms
> 3. $ sudo docker start bookings