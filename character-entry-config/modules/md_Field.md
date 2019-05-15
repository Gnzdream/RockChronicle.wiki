
# 场特征相关模块参数

### 实例

*	SpawnFieldModule
	<br/>生怪场。
	<br/>默认名称：spawn
	<br/>当场处于激活状态时，每过一段时间将生成一只角色。

---

### 参数说明

*	fieldParam.needTrigger
	<br/>是否需要指定角色与该场重合或者接触才能够激活这个场
	<br/>boolean
	<br/>如果设置为 true，则目标角色需要重合或者接触场，才能使场激活；如果所有目标角色都离开场，该场恢复待机状态。
	如果该值设置为 false，则只要世界加载了这个场，这个场将一直保持激活，除非其它的特殊事件引导它待机。
	<br/>所有场都有的属性

*	fieldParam.spawnDuration
	<br/>生怪的时间间隔
	<br/>double
	<br/>时间间隔，单位：秒。该值如果小于 0.1 将无效。
	<br/>拥有该属性的实例：SpawnFieldModule

*	fieldParam.firstDuration
	<br/>第一次触发时，生怪的时间间隔
	<br/>double
	<br/>时间间隔，单位：秒，默认为 0。
	<br/>拥有该属性的实例：SpawnFieldModule

*	fieldParam.spawnFoes
	<br/>生成的小怪参数
	<br/>object，必须
	<br/>拥有该属性的实例：SpawnFieldModule

*	fieldParam.spawnFoes.name
	<br/>生成的小怪的名称
	<br/>string，必须
	<br/>拥有该属性的实例：SpawnFieldModule

*	fieldParam.spawnFoes.param
	<br/>生成的小怪的参数数据
	<br/>object
	<br/>拥有该属性的实例：SpawnFieldModule

