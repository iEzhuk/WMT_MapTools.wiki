### По-умолчанию
Даже если не поставить модуль на карту, мод отключает возможность ремонта инженерами техники всех сторон, а именно классами `B_CTRG_soldier_engineer_exp_F, B_soldier_repair_F, O_engineer_U_F, O_engineer_F, O_soldier_repair_F, O_soldierU_repair_F, I_engineer_F, I_soldier_repair_F, I_G_engineer_F, B_G_engineer_F, O_G_engineer_F, B_engineer_F, B_Story_Engineer_F`

### Полевой ремонт
Для полевого ремонта нужен 1 ToolKit (первый ремонт любой техники можно делать бесплатно). Выполнять его могут все.
Время полевого ремонта 


### Капитальный ремонт
При включении этой опции ремонтными грузовиками/ящиками/машинами могут пользоваться только следующие классы, и чинить они могут только технику относящуюся к соотв. классу. В таком случае у них появляется пункт меню "Капитальный ремонт" при использовании которого они могут за 5 мин. починить технику полностью, при этом ничего не расходуется. (для использования капитального ремонта нужно находиться не далее 15 м. от ремонтной техники)

Классы ремонтников | Классы техники 
------- | ----------
`B_CREW_F,I_CREW_F,O_CREW_F` | Car, Tank, Ship
`O_ENGINEER_F, B_ENGINEER_F, I_ENGINEER_F, B_SOLDIER_REPAIR_F, I_SOLDIER_REPAIR_F, O_SOLDIER_REPAIR_F, B_G_ENGINEER_F` | Car, Tank, Ship, Air
`O_PILOT_F, B_PILOT_F, I_PILOT_F, O_HELICREW_F, I_HELICREW_F, B_HELICREW_F, O_HELIPILOT_F, B_HELIPILOT_F, I_HELIPILOT_F` | Car, Tank, Ship, Air
`O_SOLDIER_UAV_F, I_SOLDIER_UAV_F, B_SOLDIER_UAV_F` | UGV_01_base_F, UAV_01_base_F, UAV_02_base_F


### Перетаскивание оружия
Невозможно перетаскивать оружие при нахождение в Combat Pace Mode - по нажатию "C" перейдите в обычный режим.