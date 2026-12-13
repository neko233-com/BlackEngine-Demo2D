import "spell.wang" as fx; @version("1")
每组仅导出 pub fn step(f: fx.Field) 、pub fn title(id: int64) -> string 和 pub fn hint(id: int64) -> string (标题、提示分别最多8字符，仅大写A-Z，独特可辨认，不用数字符号)。所有 ID 首轮敌人静止在(玩家x+16,y)时应能造成伤害，或明确告知例外。测试用 wang test tests/xxx.test.wang ，CLI 在 D:/Code/Wang-Projects/wang/target/release/wang.exe。
我实现 src/spell.wang ：fx.Field 字段下列标注有效：
id,rank,age: int64 (age=1 开始，最多60 tick，60 后自动清场，下次敌人进入64范围且冷却结束后自动开启新一轮。提前结束直接 f.age=0，末帧视效下帧清除)
px,py: float64 玩家每帧坐标；ox,oy: float64 开局玩家坐标；tx,ty: float64 首帧最近敌人锁定位置
x,y,vx,vy: float64 自定义状态，初值x,y=ox,oy，vx,vy 是指向tx,ty的单位向量（重合时1,0）
mode,timer: int64 默认0，data: List<float64> 和 marks: List<int64> 自定义状态，每轮开始清空。
foes: List<fx.Foe> 每帧刷新，只含活怪 (x,y: float64 可写位移会自动限制场地；uid,hp,dmg: int64，uid稳定，dmg 初值0，累加本帧伤害，hp 是本帧开始血量，禁止改 hp)。
fx.dist(x,y,tx,ty) -> float64 欧式距离；fx.near(f,x,y,radius) -> int32 最近活敌索引或 -1；fx.blast(f,x,y,radius,power) -> int64 对圆内活敌造成power(int64)伤害，返回命中数量；fx.dot(f,x,y,size,kind) 画单个粒子，kind int64 0主色实心 1白芯 2半透明尾迹 3火花；fx.ring(f,x,y,radius,kind) 12点环；fx.line(f,x,y,tx,ty,kind) 画线。每帧最多96个绘制指令。其余几何输入均为float64。无随机、别导入main。
测试构造：let f = fx.begin(id,rank,px,py,tx,ty); f.foes.Push(fx.foe(uid,x,y,hp)); step(f); 每下一帧手动 f.age += 1; f.dots.Clear(); 循环清零每个 foe.dmg。
