Пример:

`{
  "Messages": {
    "Info": true,
    "Socket": true,
    "GetWeapon": true,
    "GiveWeapon": true,
    "BuyWeapon": true,
    "Timer": true,
    "Error": true
  },
  "SteamLogin": "",
  "SteamPassword": "",
  "SteamMachineAuth": "",
  "SteamApiKey": "",
  "key": "",
  "price": 20,
  "discount": 7.18,
  "Itimer": 300,
  "UpdatePriceTimerTime": 4.0,
  "PingPongTimerTime": 0.5,
  "MassUpdate": true
}`

**Messages** - сообщения, которые будут выводиться в консоль  
(значения true или false, если хотите получать или не получать сообщения):
* Info - информационные сообщения
* Socket - предметы, которые не были куплены
* GetWeapon - "Забрать вещи"
* GiveWeapon - "Передать вещи"
* BuyWeapon - покупка предмета
* Timer - завершении работы таймера
* Error - ошибки

**SteamLogin**- логин steam аккаунта для получения предметов  
**SteamPassword**- пароль steam аккаунта  
**SteamMachineAuth**- не заполняется(заполнится автоматически, в случае необходимости)  
**SteamApiKey**- api ключ steam(можно не заполнять)  

**key** - api ключ площадки  
**price** - прибыль с предмета в копейках  
**discount** - скидка на площадка(заполняется автоматически)  
**Itimer** - время ожидания при переходах между предметами (миллисекунды. Меньше лучше не делать)  
**UpdatePriceTimerTime** - частота обновления цен (минуты)  
**PingPongTimerTime** - частота проверки списка быстрых покупок (минуты)  
**MassUpdate** - режим массового обновления цен на предметы  
