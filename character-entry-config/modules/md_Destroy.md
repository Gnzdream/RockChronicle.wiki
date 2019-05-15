
# 角色销毁相关模块参数

### 实例

*	OutsideDestroyModule
	<br/>依据角色是否在房间外而进行销毁。
	<br/>默认名称：outside
	<br/>如果角色在房间外持续一段时间之后，进行销毁。

---

### 参数说明

*	destroyParam.life
	<br/>指定角色的寿命
	<br/>double
	<br/>时间间隔，单位：秒。默认 -1 表示寿命无限大。
	<br/>所有实例都有的属性

*	destroyParam.outsideTrialPeriod
	<br/>角色销毁的保护时间
	<br/>double
	<br/>时间间隔，单位：秒，默认 1 秒。在角色产生后的保护时间内，不会判断角色是否在房间外。
	<br/>拥有该属性的实例：OutsideDestroyModule

*	destroyParam.outsideDuration
	<br/>角色判断时长
	<br/>double
	<br/>时间间隔，单位：秒，默认 0 秒。在角色保护时间外，如果判断角色在房间外持续多久，进行销毁操作。
	<br/>拥有该属性的实例：OutsideDestroyModule

