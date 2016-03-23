Welcome to the ualbertabot_Wuli wiki!
##CombatCommander

initializeSquads(): 实例化idleOrder对象, mainAttackOrder对象, enemyScoutDefense对象并初始化 (type, radius, position, status), 用于建立Squad，并把建立的Squad加入SquadData中。设置全局变量 _initialized 为 true

isSquadUpdateFrame(): 每十帧更新一次

update(): 若没初始化Squads，调用initializeSquads()初始化Squads; 若isSquadUpdateFrame()为真，调用 updateIdleSquad，updateDropSquads，updateScoutDefenseSquad，updateDefenseSquads，updateAttackSquads；更新SquadData

updateIdleSquad(): 从SquadData中获取idleSquad，对于每一个combatUnits中的unit，若这个unit没有被分配到某一个指定的部队中，把它放到优先级最低的 idleSquad 中

updateAttackSquads(): 从SquadData中获取mainAttackSquad，对于每一个combatUnits中的unit，若unit的类型为Zerg_Scourge并且Zerg_Hydralisk的数量小于30，继续搜索；若unit不是worker，并且unit的类型不为Zerg_Overlord，并且优先级低于mainAttackSquad，把unit分配到mainAttackSquad中。重新实例化mainAttackOrder对象，并设置mainAttackSquad的优先级

updateDropSquads(): 略

updateScoutDefenseSquad(): 若没有combatUnits，do nothing；