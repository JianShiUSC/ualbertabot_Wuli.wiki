Welcome to the ualbertabot_Wuli wiki!
##CombatCommander

initializeSquads(): 实例化idleOrder对象, mainAttackOrder对象, enemyScoutDefense对象并初始化 (type, radius, position, status), 用于建立Squad，并把建立的Squad加入SquadData中。设置全局变量 _initialized 为 true

isSquadUpdateFrame(): 每十帧更新一次

update(): 若没初始化Squads，调用initializeSquads()初始化Squads; 若isSquadUpdateFrame()为真，调用 updateIdleSquad，updateDropSquads，updateScoutDefenseSquad，updateDefenseSquads，updateAttackSquads；更新SquadData

updateIdleSquad(): 从SquadData中获取idleSquad，对于每一个combatUnits中的unit，若这个unit没有被分配到某一个指定的部队中，把它放到优先级最低的 idleSquad 中

updateAttackSquads(): 从SquadData中获取mainAttackSquad，对于每一个combatUnits中的unit，若unit的类型为Zerg_Scourge并且Zerg_Hydralisk的数量小于30，继续搜索；若unit不是worker，并且unit的类型不为Zerg_Overlord，并且优先级低于mainAttackSquad，把unit分配到mainAttackSquad中。重新实例化mainAttackOrder对象，并设置mainAttackSquad的优先级

updateDropSquads(): 略

updateScoutDefenseSquad(): 若没有combatUnits，do nothing；获取我们基地的区域，把处于我们基地区域的敌人unit加入到enemyUnitsInRegion set中。若我们基地区域有且只有一个敌方势力，并且该unit类型为worker，布尔值assignScoutDefender置为true。从SquadData中获取scoutDefenseSquad，若当前没有scoutDefenseSquad 并且 assignScoutDefender为true，我们应该分配一个worker过去：从enemyUnitsInRegion中找到第一个unit即为enemyWorker，找到距离enemyWorker最近的我方势力，即为workerDefender，若enemyWorker和workerDefender均不为空，把 workerDefender 设为 combatWorker 并把 workerDefender 分配到 scoutDefenseSquad 中。若scoutDefenseSquad不为空 并且 assignScoutDefender为false，我们不应该分配一个工人追逐scout，所以应该把这个worker从squad中拿出来：对于scoutDefenseSquad中的每一个unit，使其停止防守工作，如果它的种类是worker，让它继续做自己的工作（采矿？），清除scoutDefenseSquad

updateDefenseSquads(): 若没有combatUnits，do nothing；获取敌方的基地位置，并获取敌方的区域。**对于我方势力所占据的每一个区域**：若我方的某个区域和敌方的某个区域重合，continue（因为我们不应该在敌军区域内部防守，会影响我们抢gas？？）；若我方势力区域的中心无效，continue；对于敌军的每一个单元，若该单元的类型为Zerg_Lord，continue，因为我们不关心他们看到了什么，不用对其进行防守；若敌军的单元落在我军的区域内，enemyUnitsInRegion set（用于记录在我军区域内部的敌方单元）加入该unit；对于enemyUnitsInRegion中的每个元素，若其类型为worker，将其从enemyUnitsInRegion set中剔除，因为我们我们默认他为scout；若enemyUnitsInRegion为空，在这个区域中没有需要防守的，若在这个区域中有一个defense squad存在，将其移除；若enemyUnitsInRegion不为空，该区域需要防守，若这个区域没有defense squad存在，建立一个；根据中心区域的横纵坐标建立每个小分队的名字，更新防守小分队的内部单元。end for。对于我们的每一个防守小分队，如果在其周围没有敌军单元，移除该小分队。

updateDefenseSquadUnits(): 获取飞行单元以及地面单元，若无需防守者则清除防守分队。当 所需的飞行单元防守者 大于 小分队中的飞行的防守者 + 加入的飞行单元防守者 时，利用findClosestDefender()函数找到最近的防守者，若找到则将其加入小分队中，否则我们将无法找到另一个防守者，退出循环。地面防守者同理。

findClosestDefender(): 对于combatUnits集合中的每一个元素，如果所需防守类型为空中防守，并且这个元素不能对空 || 所需防守类型为对地类型并且这个单元不能对地，continue；若当前元素不能被分配到防守小分队中，continue；若该单元类型为worker，并且当前不是zerglingrush，并且没有在建造rush，continue；计算每个单元的距离，更新最近的防守者。

getDefendLocation()

drawSquadInformation()

getMainAttackLocation(): 获取敌人的基地位置。四种选择：1）如果我们见到敌军单元在某区域中，攻击这个区域：若敌军基地存在，获取该区域内的所有敌军单元，若敌军基地未被探索 或者 基地区域敌军不为空，返回敌军基地位置。
2）攻击已知的敌军建筑：若类型为建筑 并且 位置存在，返回其位置
3）攻击可见的敌军单元（非overlords）
4）见不到地图，边探索边打

findClosestWorkerToTarget(): 对于每一个worker，如果他是一个free的worker，获取其距离目标的距离，更新最近距离 以及 距离最近的worker

defendWithWorkers(): this function can only be called if we have no fighters to defend with，获取home nexus的位置，对于每一个敌军单元，若其类型为Zerg_Zergling，并且其距离基地的距离小于防守半径，enemy的计数器++，返回敌人的数量。（若有敌人，则代表我们需要防守）

numZerglingsInOurBase(): 对于敌军的每一个单元，若其类型不是Zerg_Zergling，continue；否则若其距离基地的距离小于一定范围，Zergling计数增加，返回Zergling数量

beingBuildingRushed(): 对于敌军的每一个单元，若其类型为建筑物，返回true，否则返回false

##Squad

update(): Call updateUnits() to update all necessary unit information within this squad. Bool needToRegroup to determine whether or not we should regroup. If we need to regroup, get regroup position, regroup meleeManager, rangedManager, tankManager and medicManager. Otherwise, execute micro order.

isEmpty()

getPriority()

setPriority()

updateUnits(): call setAllUnits(), setNearEnemyUnits(), addUnitsToMicroManagers();

setAllUnits(): 更新units集合，对于units集合中的每个元素，若 unit 处于完成状态 && unit的血量大于0 && unit存在 && unit的位置是有效的 && unit的类型不是未知，向新的units集合中加入该unit

setNearEnemyUnits()

addUnitsToMicroManagers(): 对于每一个units中的单元，如果它是completed状态，血量大于0，并且存在的话：若其类型为Terran_Medic，向medicUnits中加入unit；若其类型为Terran_Siege_Tank_Siege_Mode || Terran_Siege_Tank_Tank_Mode，向tankUnits中加入unit；若其类型isDetector，并且其类型不是building，向detectorUnits中加入unit；若其类型为Protoss_Shuttle || Terran_Dropship，向transportUnits中加入unit；若其地面武器攻击距离大于32 || 其类型为Protoss_Reaver || 其类型为Zerg_Scourge，向rangedUnits中加入unit；若其地面武器攻击距离小于等于32，向meleeUnits中加入unit

needsToRegroup(): 若UseSparcraftSimulation，返回false；若units集合为空 || 命令不为攻击，返回false（if we are not attacking, never regroup）；若没有距离敌人最近的单元，返回false；对于我方军队的每个单元，判断其是否在敌人的攻击范围内，若不在攻击范围内，返回false；some simulation process；若我们在DT_RUSH 并且 DT 死亡的数量为0，返回false；布尔值retreat取决于score是否小于0，若小于零则撤退；若不撤退 并且 当前的时间减去上次撤退的时间 小于 switchTime，waiting；否则设置当前的撤退时间为当前时间

setSquadOrder()

containsUnit()

clear(): 对于每个我方单元，若其类型为worker，让其继续worker的工作

unitNearEnemy(): 返回是否有我方unit在敌军unit附近

calcCenter(): 计算units的平均中心位置

calcRegroupPosition(): 对于每一个不在敌军附近的单元，获取其与敌人的距离的最小值，设为regroup的位置

unitClosestToEnemy(): 对于我方的每一个非Protoss_Observer单位，获取单元和order间的距离，找到最近的unit和距离。若没有最近的单元，对于我方的每一个非Protoss_Observer单位，获取单元和敌军基地的距离，找到最近的unit和距离，返回最近的unit

SquadUnitsNear(): 返回距离某个指定位置在一定范围内的我军unit个数

getUnits()

getSquadOrder()

addUnit()

removeUnit()

getName()

##ScoutManager

update(): 计算敌人区域的顶点，移动scouts，drawScoutInformation()

setWorkerScout(): 如果我们之前有一个工人探路，则把它分配给WorkerManager；否则新建一个workerScout用于分配给WorkerManager

drawScoutInformation()

moveScouts(): 若没有workerScout，返回；计算scout的血量，调用gasSteal() 函数，计算敌人基地的位置；根据worker是否是idle状态，或者worker是否携带gas判断gassteal过程是否完成。若还处于偷气的过程中，则返回。   **如果我们知道了敌人的区域 以及 我们的scout的位置**，计算scout距离敌人的距离 以及 scout是否在敌人的攻击区域内。我们只关心我们的scout是否在敌人的区域内被攻击，若血量比之前少，则被攻击；若未被攻击且enemyworker不在半径区域内，则未被攻击；**若scout在敌人的区域内**，获取距离最近的敌人worker，**若scout未被攻击**，**若有敌人的worker在附近**，不断骚扰他，**否则无worker在附近**，向着敌军基地移动；**否则若scout被攻击**，更新状态，followPerimeter；**否则若scout不在敌人的区域内**，更新状态，followPerimeter；否则更新状态，followPerimeter；若没有敌人的基地信息，则对于敌人基地的每一个起始位置tile，派一个zergling去寻路

followPerimeter(): 安排逃跑的方向

gasSteal(): 若策略不是GasStealWithScout，更新GasSteal的状态，返回；若在偷气，返回；若worker没有去寻路，更新GasSteal状态，返回；若无敌人基地位置，更新GasSteal状态，返回；若无敌人的geyser位置，更新GasSteal状态，返回；若没有在偷气，使工人去偷气，更新GasSteal状态

closestEnemyWorker(): 对于敌军的所有unit，如果其类型为worker并且正在建造，返回该unit；对于敌军所有unit，若其类型为worker，计算他距离geyser的距离，更新最大距离以及敌方工人

getEnemyGeyser()

enemyWorkerInRadius(): worker && 距离小于300，true

immediateThreat(): 对于敌军的每个单元，若其为worker并且在攻击，将该单元加入enemyAttackingWorkers集合；若scout在被攻击，return true；若有敌军的攻击单元距离scout一定距离内，返回true；否则返回false

getClosestVertexIndex(): 获取距离某个unit最近的顶点的index

getFleePosition(): 获取敌人的基地位置，若这是第一次flee，我们没有之前的周长索引：获取多边形中最近的位置，若没有最近的位置，返回基地起始位置，否则返回index对应的点；若我们依旧在从之前的frame逃跑，获取下一个离我们最近的位置，返回该index对应的位置

calculateEnemyRegionVertices(): 若没有敌军基地位置 或 敌军区域，直接返回；。。。。。未完待续

##MicroManager


##CombatCommander  
void Micro::SmarterKiteTarget(BWAPI::Unit rangedUnit, BWAPI::Unit target, BWAPI::Unit Closest, const BWAPI::Unitset& targets, BWAPI::Unit attackee)  
开始用断言式确保 rangedUnit 和 target 存在；取得 rangedUnit 的攻击距离存入 range 变量中；若 rangedUnit 为 dragoon 并且 升级龙骑的速度，龙骑的攻击距离 range 提升为 6 * 32；布尔变量kitelonger决定rangedUnit是否可以放风筝，若rangedUnit不可以放风筝 并且 rangedUnit 的攻击范围小于等于 攻击目标的攻击距离（we can't kite it），调用 SmartAttackUnit。  

布尔变量 kite 初始值为 true；double dist初始值为rangedUnit到target的距离；double speed初始值为target的速度。if the target can't attack back don't kite；if the target is building don't kite；获取距离Closest最近的zealot并返回；  
if we can't shoot, run away：如果在放风筝 && （rangedUnit的武器还没有冷却||Closest和target的距离小于64）&& rangedUnit不在移动，设置布尔变量found来判断是否找到了fleePosition；若升级龙骑速度，整形变量longer = 8，否则longer = 6；调用GetKiteVector获取逃跑的方向flee，通过flee计算出逃跑的位置fleePosition

else we can shoot, fight with attackee
