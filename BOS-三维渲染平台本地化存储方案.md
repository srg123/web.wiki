# BOS三维渲染平台本地化存储方案

##  简要：
* 储存分为对模型存储与对变更内容的存储（当前考虑模型存储）
* 请求到的模型数据在viewer加载时候本地存储一份，方便后期对模型数据操作
* 本地存储主要分为解析后的模型数据、场景配置信息，viwer初始化配置信息
## 存储方式
* 模型数据采用indexedDB，配置信息使用localStorage(后期个别考虑从buffer中读数据，速度更快)
## 存储过程
* bos平台初始化加载时候，首先读取config配置信息，未定义直接读取默认Key/value配置信息，如果定义则读取Key/value覆盖原有默认配置信息
* 本地化数据库indexedDB首次请求，检测是否有创建实例 ，初始化默认配置，包括数据库名称nam、版本号 version、IDBOpenDBRequest对象名称
### 数据库初始化过程：
* 打开一个数据库var request = indexedDB.open( myDB.name, myDB.version );
//注意点：第一次open的success事件处于version_change事务中，createObjectStore操作要在onupgradeneeded的事件中执行。
* 查看存储空间容器中是否存在名为states的对象空间，没有则创建
* 创建存储空间,并设置主键为id，也可以设置自增类型{autoIncrement:true}{keyPath:"id"}
* 数据库打开成功获得一个IDBOpenDBRequest对象
* 只加载'states'存储空间的数据，然后通过事务访问该空间，对该空间中的数据进行操作，操作方式为读写
## 数据库类主要功能(当前只考虑单个事务)
1. 初始化状态
2.获取当前事务下存储空间的Key/value
3.设置前事务下存储空间的Key/value
4.清除前事务下存储空间的Key/value
## 存储数据value大概描述
metadata: {},project: {},camera: {},scene: {},scripts: {},history: {}...

***

## 场景中模型数据的变动等状态信息，通过单例事件机制触发，保存。优点参考http://millermedeiros.github.io/js-signals/
### 主要事件大概有：
* geometryChanged
* objectAdded
* objectChanged
* objectRemoved
* materialChanged
* sceneBackgroundChanged
* sceneFogChanged
* sceneGraphChanged
* scriptChanged
* historyChanged
	
			






***
