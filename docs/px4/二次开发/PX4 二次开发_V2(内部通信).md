# 伴飞无人机项目_v2



## PX4任务间通信

### 概述

> PX4 是一个多任务运行的飞控系统。不同功能由不同模块负责，例如：
>
> + `sensors`：负责传感器数据采集。
> + `vehicle_imu`：负责 IMU 数据处理。
> + `ekf2`：负责状态估计。
> + `mc_att_control`：负责多旋翼姿态控制。
> + `mc_rate_control`：负责角速度控制。
> + `mavlink`：负责与外部设备进行通信。
>
> 这些模块之间需要不断交换数据。如果没有统一的通信机制，每个模块就需要自行维护其他模块的数据地址、通信接口和同步关系。
>
> 这会带来几个问题：
>
> 1. 模块之间耦合严重，一个模块的修改可能影响其他模块。
> 2. 多个模块同时访问数据时，需要自行解决并发访问问题。
> 3. 多个消费者需要同一份数据时，数据分发会变得复杂。
> 4. 模块的启动顺序可能影响通信关系。
>
> uORB 就是为了解决这些问题而设计的。
>
> 它采用 **Publish/Subscribe（发布/订阅）模式**，通过主题（Topic）作为通信媒介。

uORB是PX4系统中一个重要的特殊模块，负责在不同模块（应用程序）之间传递数据。

> PX4系统软件架构的核心思想是模块解耦，各个任务间需要复杂的数据交互关系，而任务模块相互独立的基础就是任务间的异步通信。
>
> uORB和异步通信在uORB专栏中有详细说明

uORB 是以异步通信为原理实现的，它提供了一套“多对多”的“广播”通信机制，即一条消息可以由多个任务模块发送，也可以由多个任务模块接收。引用程序无需以任何方式与传感器驱动程序进行交互，也无需在更换主题或传感器时更新应用程序。

uORB 模块的发送源不用考虑用户是否可以收到消息或什么时刻接收到这条消息，仅仅需要通过uORB这个“广播”将最新的数据发布出去。对于uORB用户而言，最重要的是接听到的消息是最新的，对于由谁“广播”并不关心。



uORB模块采用多任务打开同一虚拟设备文件并通过改文件进行数据交互和共享，从而实现PX4 系统各独立工作模块的数据实时、高效交互。

任务通过命名的“广播”交换的消息称之为“主题”Topic。

每个任务可以“订阅（subscribe）”或者“发布（publish）”多个主题，也可以有多个模块“发布”同一主题，但始终只广播最新的一条消息。

![](./assets/软件架构.svg)



### 文件结构

```sh
PX4-Autopilot/
│
├── msg/                              # uORB 消息定义
│   ├── CMakeLists.txt
│   ├── VehicleStatus.msg
│   ├── VehicleAttitude.msg
│   ├── SensorAccel.msg
│   └── ...
│
├── platforms/
│   └── common/
│       └── uORB/                     # uORB 核心实现
│           │
│           ├── CMakeLists.txt
│           │
│           ├── uORB.h                # C 风格 uORB API
│           ├── uORB.cpp              # C API 实现入口
│           │
│           ├── uORBCommon.hpp        # 公共定义
│           ├── uORBManager.hpp       # Manager 类声明
│           ├── uORBManager.cpp       # Manager 核心实现
│           ├── uORBManagerUsr.cpp    # 用户侧 Manager 实现
│           │
│           ├── uORBDeviceMaster.hpp  # 设备主节点定义
│           ├── uORBDeviceMaster.cpp  # 设备主节点实现
│           ├── uORBDeviceNode.hpp    # Topic 设备节点定义
│           ├── uORBDeviceNode.cpp    # Topic 设备节点实现
│           │
│           ├── Publication.hpp       # 发布接口
│           ├── Publication.cpp
│           ├── PublicationMulti.hpp  # 多实例发布接口
│           │
│           ├── Subscription.hpp      # 订阅接口
│           ├── Subscription.cpp
│           ├── SubscriptionMultiArray.hpp
│           ├── SubscriptionCallback.hpp
│           ├── SubscriptionCallback.cpp
│           ├── SubscriptionInterval.hpp
│           ├── SubscriptionInterval.cpp
│           │
│           ├── ORBSet.hpp
│           ├── uORBUtils.hpp
│           ├── uORBUtils.cpp
│           ├── uORBMessageFields.hpp
│           ├── uORBMessageFields.cpp
│           ├── uORBCommunicator.hpp
│           │
│           ├── uORB_tests/           # uORB 测试
│           └── test/                 # 相关测试代码
│
├── src/
│   └── systemcmds/
│       └── uorb/                     # uorb shell 命令
│           ├── CMakeLists.txt
│           └── uorb_main.cpp
│
└── build/
    └── px4_sitl_default/
        └── uORB/
            └── topics/               # 构建生成的消息头文件
```

#### 1.**uORB API 接口层**

位置：

```sh
platforms/common/uORB/
├── uORB.h
└── uORB.cpp
```

这部分是上层 PX4 模块使用 uORB 的入口。

例如：

```
orb_advertise()
orb_publish()
orb_subscribe()
orb_copy()
orb_check()
orb_unsubscribe()
```

在 `uORB.cpp` 中，可以看到这些接口进一步调用：

```
uORB::Manager::get_instance()->orb_advertise(...)
uORB::Manager::get_instance()->orb_publish(...)
uORB::Manager::get_instance()->orb_subscribe(...)
uORB::Manager::get_instance()->orb_copy(...)
```

因此，`uORB.cpp` 可以理解为 C 风格 API 到 uORB 内部管理机制之间的接口层





#### **2. Manager 管理层**

位置：

```
platforms/common/uORB/
├── uORBManager.hpp
├── uORBManager.cpp
└── uORBManagerUsr.cpp
```

这是 uORB 的核心管理部分。

重点关注：

+ `uORBManager.hpp`：Manager 类及其接口定义。
+ `uORBManager.cpp`：Manager 的核心管理逻辑。
+ `uORBManagerUsr.cpp`：用户侧 Manager 的实现，涉及特定 NuttX 构建模式。

 `uORB::Manager` 的职责：

1. 管理 Topic 对应的设备节点。
2. 管理发布者和订阅者。
3. 处理消息发布与读取。
4. 管理 Topic 的多实例。

#### **3. 设备节点层**

位置：

```
platforms/common/uORB/
├── uORBDeviceMaster.hpp
├── uORBDeviceMaster.cpp
├── uORBDeviceNode.hpp
└── uORBDeviceNode.cpp
```

这部分与之前提出的“虚拟设备文件”问题直接相关。

| 文件               | 主要职责                          |
| ------------------ | --------------------------------- |
| `uORBDeviceMaster` | 管理 uORB 设备节点                |
| `uORBDeviceNode`   | 表示一个具体 Topic 对应的设备节点 |

例如，`sensor_accel` 这个 Topic 对应的设备节点，其发布、订阅和消息访问都与这套机制有关。

#### **4. C++ 发布与订阅封装层**

位置：

```
platforms/common/uORB/
├── Publication.hpp
├── Publication.cpp
├── PublicationMulti.hpp
├── Subscription.hpp
├── Subscription.cpp
├── SubscriptionCallback.hpp
├── SubscriptionCallback.cpp
├── SubscriptionInterval.hpp
└── SubscriptionInterval.cpp
```

这部分提供了面向 C++ 的 uORB 使用接口。



#### **5. uORB shell 命令**

位置：

```
src/systemcmds/uorb/
```

这里需要特别区分：

**它是提供给 PX4 Shell 使用的命令行工具。**

例如：

```
uorb status
uorb top
```

主要用于查看 uORB 的运行状态、Topic 发布情况和统计信息。

详细内容见uORB专栏







### 模块使用

#### 基本接口

发布者发布uORB 主题数据需要的操作有：

1. 公布uORB主题
2. 填充数据结构体
3. 发布uORB数据

接收者接收uORB主题数据需要的操作有：

1. 订阅uORB主题
2. 检查订阅主题数据是否更新
3. 将订阅数据拷贝到本地缓存

相关源码路径：`platforms/common/uORB/uORB.h`,此文件给出了uORB模块使用基本接口，典型接口说明如下：

##### 1. 公布主题

```c++
orb_advert_t orb_advertise(const struct orb_metadata *meta, const void *data)
```

- 功能：公布uORB主题，在发布主题之前必须先公布主题，仅需调用一次。
- 参数：**meta 为uORB主题句柄，一般通过宏“ORB_ID(主题名)”给出；**data为指向待公布的原始数据的指针。
- 返回值：uORB 主题公告句柄



##### 2. 发布主题

```c++
int orb_publish(const struct orb_metadata *meta, orb_advert_t handle, const void *data)
```

- 功能：发布uORB主题。可以在系统的任何位置调用此接口，包括中断服务函数。
- 参数：handle为uORB主题公告接口返回的句柄；data为指向待发布数据的指针。
- 返回值：正常返回0



##### 3. 订阅主题

```c++
orb_sub_t orb_subscribe(const struct orb_metadata *meta)
```

- 功能：订阅uORB主题。在拷主题数据前必须先订阅主题，仅需调用一次。即使订阅的主题没有被公告，也能订阅成功，但无法获取uORb数据，直到主题被公布
- 返回值：uORB主题订阅地址



#####  4.检查主题更新

```c++
int orb_check(orb_sub_t handle, bool *updated)
```

- 功能：检查uORB主题是否发生更新
- 参数：handle 为uORB 主题订阅返回的句柄；updated 为主题是否更新标志，通常用作输出
- 返回值：正常返回值为0



##### 5.拷贝主题数据

```c++
int orb_copy(const struct orb_metadata *meta, orb_sub_t handle, void *buffer)
```

- 功能：拷贝uORB 主题数据，在拷贝主题数据前必须先订阅该主题，订阅接口仅需要调用一次。
- 参数：buffer为主题数据接口提变量指针，从uORB主题拷贝的数据将放到buffer指向的内存中。
- 返回值：正常返回0



#### 使用示例

##### 1.添加新的uORB主题

PX4 系统定义了大量默认的uORB主题，应用程序可以使用这些系统自带的主题，也可以自定义新的uORB主题。自定义的新uORB主题需要在`./msg`目录中创建新的`.msg`文件,并将文件名添加到./msg/CMakeLists.txt的set列表中。

编写一个测试有用的消息文件：TestTopic.msg

```msg
uint64 timestamp
uint64 data
uint8 TEST_CONST_DATA = 0
#TOPICS test_topic test_topic_x
```

- 每一个主题都必须添加`uint64 timestamp`，通常情况下需要在发送消息时给该成员赋值。
  - msg文件不是源文件，因此变量定义之间无须分号分隔符；
  - 变量类型是uint64，而不是C/C++中的uint64_t
  - 变量名不能以大写字母开头

- 如果在.msg文件中给数据赋值，则表示该数据为常量，在程序中不可改动，一般用于表示主题内某个变量的枚举值。例如TEST_CONST_DATA表示常量0
- 以字符串“# TOPICS” 开头表示添加数据类型相同的多个独立主题，后面以空格隔开的为主题名
  - 不添“`# TOPICS`”，系统默认生成与文件名同名的uORB主题
  - 如果添加了“`# TOPICS`”,则第一个主题必须与.msg文件同名，否则编译会报错

##### 2. 示例程序

发送程序：

```c++
void *thread_loop(void *arg)
{
	test_topic_s test_data={};	//要发布的消息
	orb_advert_t test_pub = orb_advertise(ORB_ID(test_topic_x),&test_data); //公布uORB主题
	uint64_t cnt = 0 ;
	while(!thread_should_exit)
	{
		test_data.timestamp = hrt_absolute_time();
		test_data.data = cnt;
		orb_publish(ORB_ID(test_topic_x), test_pub, &test_data);	//发布主题
		++cnt；
		px4_sleep(1);
	}
	return nullptr;
}
```





```c++
void * thread_loop_receive(void * arg)
{
	int test_sub = orb_subscribe(ORB_ID(test_topic_x));	//订阅主题
	bool updated;	//更新标志
	test_topic_s test_data = {}; //接收数据
	while(!thread_should_exit)
	{
		orb_check(test_sub,&updated); //检查是否更新
		if(updated)
		{
			orb_copy(ORB_ID(test_topic_x),test_sub,&test_data); //如果跟新就赋值消息
			
		}
		px4_sleep(1);
	}
	return nullptr;
}
```



> **tip**
>
> 使用uORB主题需包含相应的头文件`<build/px4_fmu-v5_default/uORB/topics/xxx.h>`, 这是PX4系统根据msg文件自动生成的。

<img src="./assets/image-20261128163633274.png" alt="image-20261128163633274" style="zoom: 67%;" />

### 实现原理

#### 实现概述

##### 1. 源文件概述

uORB 实际上是多个应用程序打开同一个字符驱动文件，从本质上来说，整个uORB源码就是对uORB底层字符驱动接口的多次封装，从而便于用户应用程序的使用。



uORB 的源码路径为：`platforms/common/uORB`

- `uORB（.cpp/.h）` 中定义了`uORB`使用的接口
- `uORBDeviceNode（.cpp/.h）` 定义了`DeviceNode`类
- `uORBDeviceMaster（.cpp/.h）` 定义` DeviceMaster`类
- `uORBManager（.cpp/.h）` 定义了`Manager `类

1. `Manager `类:uORB 顶层管理类。`uORB（.cpp/.h）`中声明的接口实际都是简介调用`Manager类`的方法。
2. `DeviceNode`类：继承自CDev类的uORB驱动类，是一个虚拟字符设备。每发布/订阅一个uORB主题就会创建一个字符驱动文件，也就是`DeviceNode`类对象。驱动文件支持open、close、read、write、ioct、poll等操作，应用程序之间通过驱动文件进行数据交互和共享
3. `uORBDeviceMaster（.cpp/.h）`：管理DeviceNode。负责uORB消息的创建、参数检查、记录

##### 2. uORB主题的定义与声明

系统在编译过程中会调用`Tools/msg/px_generate_uorb_topic_files.py`读取消息定义.msg文件内容，并根据预定义的模板生成与消息同名的C/C++头源文件。

- 头文件位于：`build/px4_fmu-v5_default/uORB/topics`
- 源文件位于：`build/px4_fmu-v5_default/msg/topics_sources`

以`build/px4_fmu-v5_default/uORB/topics/action_request.h`为例：

```c++
//头文件
#pragma once


#include <uORB/uORB.h>


#ifdef __cplusplus
struct __EXPORT action_request_s {
#else
struct action_request_s {
#endif
	uint64_t timestamp;
	uint8_t action;
	uint8_t source;
	uint8_t mode;
	uint8_t _padding0[5]; // required for logger

#ifdef __cplusplus
	static constexpr uint8_t ACTION_DISARM = 0;
	static constexpr uint8_t ACTION_ARM = 1;
	static constexpr uint8_t ACTION_TOGGLE_ARMING = 2;
	static constexpr uint8_t ACTION_UNKILL = 3;
	static constexpr uint8_t ACTION_KILL = 4;
	static constexpr uint8_t ACTION_SWITCH_MODE = 5;
	static constexpr uint8_t ACTION_VTOL_TRANSITION_TO_MULTICOPTER = 6;
	static constexpr uint8_t ACTION_VTOL_TRANSITION_TO_FIXEDWING = 7;
	static constexpr uint8_t ACTION_TERMINATION = 8;
	static constexpr uint8_t SOURCE_STICK_GESTURE = 0;
	static constexpr uint8_t SOURCE_RC_SWITCH = 1;
	static constexpr uint8_t SOURCE_RC_BUTTON = 2;
	static constexpr uint8_t SOURCE_RC_MODE_SLOT = 3;
	static constexpr uint8_t ORB_QUEUE_LENGTH = 4;

#endif
};

#ifdef __cplusplus
namespace px4 {
	namespace msg {
		using ActionRequest = action_request_s;
	} // namespace msg
} // namespace px4
#endif

/* register this as object request broker structure */
ORB_DECLARE(action_request);


#ifdef __cplusplus
void print_message(const orb_metadata *meta, const action_request_s& message);
#endif
```

```c++
//源文件
static_assert(static_cast<orb_id_size_t>(ORB_ID::action_request) == 0, "ORB_ID index mismatch");
ORB_DEFINE(action_request, struct action_request_s, 11, 2458920293u, static_cast<orb_id_size_t>(ORB_ID::action_request), 4);


void print_message(const orb_metadata *meta, const action_request_s& message)
{
	if (sizeof(message) != meta->o_size) {
		printf("unexpected message size for %s: %zu != %i\n", meta->o_name, sizeof(message), meta->o_size);
		return;
	}
	orb_print_message_internal(meta, &message, true);
}

```



1. 对于每一个uORB主题，头文件中会自动生成名为“.msg文件名 + _s”的结构体，结构体中的数据即.msg文件中定义的数据，包括变量和常量。
2. 宏`ORB_DECLARE`用于申明一个uORB主题，每一个声明对应于.msg文件以`“#TOPICS”`开头的一个主题
3. 宏`ORB_DEFINE`用于定义一个uORB主题，定义只能定义一次。
   - uORB主题就是`orb_metadata `类型的结构体变量
4. 宏`ORB_ID`用来获取uORB主题的句柄

uORB主题是通过`ORB_DEFINE`定义，通过宏`ORB_DECLARE`声明,这两个宏在文件uORB.h 中给出，uORB主题实际是`orb_metadata `类型的结构体变量。uORB主题句柄是`orb_metadata` 类型变量的首地址，uORB 的订阅、发布、拷等操作接口均依赖于uORB主题句柄，其也在文件`uORB.h`中通过宏`ORB_ID`进行封装。



```c++
//主题结构体
struct orb_metadata {
	const char    *o_name;              //主题名字符串
	const uint16_t o_size;              //主题数据长度
	const uint16_t o_size_no_padding;   //占位符
	uint32_t message_hash;				//对所有字段进行哈希计算，以进行消息兼容性检查
	orb_id_size_t  o_id;                //主题序列号，该变量为枚举值。PX4系统会自动统计系统中的uorb主题，按字母顺序自动生成主题对应的枚举值
	uint8_t o_queue;					//队列长度

};

//获取主题句柄
#define ORB_ID(_name)		&__orb_##_name

//定义主题
#define ORB_DEFINE(_name, _struct, _size_no_padding, _message_hash, _orb_id_enum, _queue_size)               \
	const struct orb_metadata __orb_##_name = {     \
		#_name,                                 \
		sizeof(_struct),                \
		_size_no_padding,                       \
		_message_hash,                          \
		_orb_id_enum,                           \
		_queue_size                             \
	}; struct hack
```



> **主题序列号，该变量为枚举值。PX4系统会自动统计系统中的uorb主题，按字母顺序自动生成主题对应的枚举值**
>
> build/px4_fmu-v5_default/uORB/topics/uORBTopics.hpp 
>
> ```c++
> enum class ORB_ID : orb_id_size_t {
> 	action_request = 0,
> 	actuator_armed = 1,
> 	actuator_controls_status_0 = 2,
> 	actuator_controls_status_1 = 3,
> 	actuator_motors = 4,
> 	actuator_outputs = 5,
> 	actuator_outputs_debug = 6,
> 	...
> }
> ```
>
> 





##### 3.模块启动

在系统启动过程中会调用`uORB.h`文件中的`uorb_start`启动`uORB`模块 。下面给出函数uorb_start的源码（函数源码清单除了略去错误处理等内容外，还略去于功能实现不想关的代码）

**启动函数的主要工作是分别实例化两个顶层管理类Manager类和DeviceMaster类对象，这两个类在系统中是唯一的。**

```c++
int uorb_start(void)
{
	uORB::Manager::initialize()；
	/* create the driver */
	g_dev = uORB::Manager::get_instance()->get_device_master();
	return OK;
}
```

1. 创建`Manager` 类实例，指向实例的指针为`_Instance`,`Manager` 类是uORB外部接口的管理器

2. 创建 `DecviceMaster`类实例，指向实例的指针为`_device_master`， `DecviceMaster`类是uORB内部驱动节点的管理器。
3. `_Instance`和`_device_master`在系统中都是唯一的





#### 基本接口的实现原理

![image-20261128172534799](./assets/image-20261128172534799.png)



##### 1. **公告主题**

PX4 中常见的 C 风格接口：

```c++
#include <uORB/uORB.h>
#include <uORB/topics/vehicle_attitude.h>

struct vehicle_attitude_s attitude{};

orb_advert_t attitude_pub =
    orb_advertise(
        ORB_ID(vehicle_attitude),
        &attitude
    );
```

| 代码                       | 含义                           |
| -------------------------- | ------------------------------ |
| `vehicle_attitude_s`       | 由 `.msg` 文件生成的消息结构体 |
| `ORB_ID(vehicle_attitude)` | 获取主题对应的标识             |
| `&attitude`                | 初始消息数据的地址             |
| `orb_advert_t`             | 发布者公告句柄类型             |
| `orb_advertise()`          | 向 uORB 公告该主题的发布者     |

函数原型：

```c++
orb_advert_t orb_advertise(const struct orb_metadata *meta, const void *data)
{
	return uORB::Manager::get_instance()->orb_advertise(meta, data);
}

```

它属于 C API 的实现入口，主要负责把应用层请求转交给 `uORB::Manager`。



```c++
class uORB::Manager
{
orb_advert_t orb_advertise(const struct orb_metadata *meta, const void *data = nullptr)
	{
		return orb_advertise_multi(meta, data, nullptr);
	}
    
orb_advert_t orb_advertise_multi(const struct orb_metadata *meta, const void *data, int *instance);
// 创建设备节点
node_open(const struct orb_metadata *meta, bool advertiser, int *instance)；
}
```



```c++
orb_advert_t uORB::Manager::orb_advertise_multi(const struct orb_metadata *meta, const void *data, int *instance)
{
	/* open the node as an advertiser */
	int fd = node_open(meta, true, instance);

	/* get the advertiser handle and close the node */
	orb_advert_t advertiser;

	int result = px4_ioctl(fd, ORBIOCGADVERTISER, (unsigned long)&advertiser);
	px4_close(fd);
    
	//初始数据的发布
	if (data != nullptr) {
		result = orb_publish(meta, advertiser, data);
	}
	return advertiser;
}
```

`orb_advertise_multi `函数中有两个非常重要的要点：

1. `node_open` 它创建了设备节点
2. `px4_ioctl `它跟返回值——主题句柄有关



1. 

   `orb_advertise_multi`函数调用了：

```C++
int fd = node_open(meta, true, instance);
```

 PX4 采用了设备文件抽象来管理主题。

>  例如：
>
> ```sh
> /obj/vehicle_attitude
> ```
>
> 可以将其理解为一个虚拟设备节点。
>
> 当发布者调用公告接口时，底层会打开对应的主题节点，并取得访问该节点的文件描述符。





```c++
int uORB::Manager::node_open(
    const struct orb_metadata *meta,
    bool advertiser,
    int *instance)
{
    // 根据主题元数据生成设备节点路径
    uORB::Utils::node_mkpath(path, meta, instance);
    // 尝试打开主题节点
    fd = px4_open(
        path,
        advertiser ? PX4_F_WRONLY : PX4_F_RDONLY
    );
    // 如果节点不存在，则通过 DeviceMaster 创建或公告节点
	ret = _device_master->advertise(meta, advertiser, instance);
    // 再次打开节点

    // 返回文件描述符
}
```

> 1. **生成主题设备路径**
>
>    > 它根据主题名称和实例编号生成设备节点路径。
>    >
>    > 例如：
>    >
>    > ```
>    > /obj/vehicle_attitude
>    > /obj/sensor_accel0
>    > /obj/sensor_accel1
>    > ```
>
> 2. **打开设备节点**
>
>    > 发布者和订阅者虽然访问同一个主题实例，但是其访问身份不同。
>    >
>    > + `PX4_F_WRONLY`：以发布者身份打开。
>    > + `PX4_F_RDONLY`：以订阅者身份打开。
>
> 3. **节点不存在时，创建节点**
>
>    > 这里调用 `DeviceMaster` 的 `advertise()`，负责创建或登记相应的 `DeviceNode`。其内部创建了`DeviceNode`实例.
>    >
>    > 每一个主题都有一个`DeviceNode`实例
>    >
>    > + `DeviceMaster`：负责管理主题设备节点。
>    > + `DeviceNode`：负责具体主题实例的数据和操作。
>
> 整体逻辑：
>
> ```Mermaid
> flowchart TD
>     Open["node_open()"] --> GenPath["根据 meta 生成设备路径"]
>     GenPath --> TryOpen["尝试 px4_open()"]
> 
>     TryOpen -- "成功" --> RetOk(["返回 fd"])
>     TryOpen -- "失败：节点可能尚未创建" --> Adv["DeviceMaster::advertise()"]
> 
>     Adv --> CreateNode["创建 DeviceNode"]
>     CreateNode --> ReOpen["再次 px4_open()"]
>     ReOpen --> RetRetry(["返回 fd"])
> ```
>
> 



2.

公告完成后会获得一个发布句柄。就可以通过这个句柄直接找到已经建立的发布端访问关系。

```c++
uORB::DeviceNode::ioctl()
{
	case ORBIOCGADVERTISER:
    *(uintptr_t *)arg = (uintptr_t)this;
    return PX4_OK;
}
```

这里的：`this` 指针就是当前 `DeviceNode` 对象的地址。

**在当前这套实现中，发布句柄本质上是一个指向 DeviceNode 对象的句柄，而不是文件描述符。**

而订阅句柄则是文件描述符。两者虽然都是句柄，但底层表示不同

> **为什么要这样设计？**
>
> 因为发布者只需要直接找到对应的 `DeviceNode`，然后调用其发布操作即可；订阅者则需要独立的文件描述符和订阅状态，以便实现多个订阅者之间的独立读取。
>
> 这是两种不同访问需求导致的设计差异。

 **普通 `orb_advertise()` 的公告过程包含初始数据的发布。**

> 即使 `attitude` 还没有填入真实姿态数据，它也会作为初始消息参与公告过程。
>
> 这意味着订阅者可能读取到一份初始值为零的消息。
>
> 所以实际开发中应当注意：
>
> + 初始数据应该经过合理初始化。
> + 不应该默认初始数据一定代表真实有效的传感器测量结果。
> + 如果消息定义中包含有效性标志，应当正确设置。





<img src="./assets/image-20261128181632254.png" alt="image-20261128181632254" style="zoom:67%;" />



##### 2. 发布主题

主题公告建立了发布者的访问关系，发布主题才是真正的数据传输。

```c++
struct vehicle_attitude_s attitude{};

// 已经完成公告
orb_advert_t attitude_pub =
    orb_advertise(ORB_ID(vehicle_attitude), &attitude);

// 更新数据
attitude.q[0] = 1.0f;

// 发布数据
orb_publish(
    ORB_ID(vehicle_attitude),
    attitude_pub,
    &attitude
);
```

`orb_publish()` 有三个参数：

| 参数     | 作用                       |
| -------- | -------------------------- |
| `meta`   | 指定发布的主题             |
| `handle` | 已经获得的发布句柄         |
| `data`   | 本次需要发布的消息数据地址 |

> **为什么 `orb_publish()` 还要传入 `meta`？**
>
> 因为 `orb_advert_t` 已经指向对应的 `DeviceNode`，理论上通过句柄就可以找到主题。
>
> 但开发者仍然保留了 `meta` 参数，用于检查发布者传入的主题元数据与句柄对应的主题是否一致。
>
> 这是一种接口合法性检查机制。





```c++
int orb_publish(
    const struct orb_metadata *meta,
    orb_advert_t handle,
    const void *data)
{
    return uORB::Manager::get_instance()->orb_publish(
        meta,
        handle,
        data
    );
}
```

将任务转交给 Manager。

```c++
int uORB::Manager::orb_publish(
    const struct orb_metadata *meta,
    orb_advert_t handle,
    const void *data)
{
    return uORB::DeviceNode::publish(meta, handle, data);
}
```

Manager 负责统一管理和转发，DeviceNode 才是真正执行消息发布的对象。

```c++
ssize_t uORB::DeviceNode::publish(
    const orb_metadata *meta,
    orb_advert_t handle,
    const void *data)
{
    //将句柄转换为 DeviceNode 指针
    //前面已经知道，发布句柄实际上保存的是 DeviceNode 对象的地址。
    //所以这里可以将其还原为指针。
    uORB::DeviceNode *devnode = (uORB::DeviceNode *)handle;

    //设备节点是否有效。
	//主题元数据是否有效。
	//消息数据地址是否有效。
    if ((devnode == nullptr) ||
        (meta == nullptr) ||
        (data == nullptr)) {

        errno = EFAULT;
        return PX4_ERROR;
    }
	//检查主题 ID 是否一致
    if (devnode->_meta->o_id != meta->o_id) {
        errno = EINVAL;
        return PX4_ERROR;
    }

    return devnode->publish_data(data);
}
```

> **将句柄转换为 DeviceNode 指针**
>
> 前面已经知道，发布句柄实际上保存的是 `DeviceNode` 对象的地址。
>
> 所以这里可以将其还原为指针。
>
> ```c++
>     uORB::DeviceNode *devnode = (uORB::DeviceNode *)handle;
> ```
>
> 





```c++
int uORB::DeviceNode::publish_data(const void *data)
{
    const ssize_t ret = write(
        nullptr,
        (const char *)data,
        _meta->o_size
    );

    if (ret < 0) {
        errno = -ret;
        return PX4_ERROR;
    }

    if (ret != (ssize_t)_meta->o_size) {
        errno = EIO;
        return PX4_ERROR;
    }

    return PX4_OK;
}
```

> 它调用的是 `DeviceNode` 自己实现的 `write()` 方法。把消息写入 `DeviceNode` 内部维护的消息缓存。
>
> **为什么 `filp` 传入 `nullptr`？**
>
> 因为这条发布路径已经通过 `orb_advert_t` 找到了具体的 `DeviceNode`，不需要再依靠某个发布者文件对象来确定目标节点。

```c++
ssize_t uORB::DeviceNode::write(cdev::file_t *filp,const char *buffer,size_t buflen)
{
    if (nullptr == _data) 
    {
        lock();

        if (nullptr == _data) 
        {

            const size_t data_size =
                _meta->o_size * _meta->o_queue;

            uint8_t *data =
                (uint8_t *)px4_cache_aligned_alloc(data_size);

            if (data) 
            {
                memset(data, 0, data_size);
            }

            _data = data;
    	}
    	unlock();
	}
    ATOMIC_ENTER; //进入临近区
    /******************* 数据写入的核心代码 ********************/
	unsigned generation = _generation.fetch_add(1);
	const size_t offset = (_meta->o_queue > 1) ? (_meta->o_size * (generation % _meta->o_queue)) : 0;
	memcpy(_data + offset, buffer, _meta->o_size);
    
    /***************** 更新消息状态*****************************/
    _data_valid = true;
    ATOMIC_LEAVE; // 退出临近区
    /***************** 通知等待中的订阅者 ***********************/
    poll_notify(POLLIN);
    
}

```

> **DeviceNode::write()：真正的数据存储位置**
>
> 这里`px4_cache_aligned_alloc `**延迟分配**:对象创建时不立即分配所有消息缓存，而是在第一次真正写入数据时再分配。(节约RAM)
>
> `_data` 是 `DeviceNode` 中保存消息数据的缓冲区指针。
>
> 
>
> 

> **环形缓冲区**
>
> 每成功进行一次发布，就会推进一次代次。（`generation`+1）
>
> `generation % _meta->o_queue` 实现环形缓冲。
>
>  **memcpy() 真正完成数据写入**

> **memcpy() 真正完成数据写入**
>
> ```c++
> memcpy(
>     _data + offset,
>     buffer,
>     _meta->o_size
> );
> ```
>
> 这才是消息数据真正写入 uORB 内部缓存的地方。
>
> 其中：
>
> + `_data + offset`：主题缓存中本次写入的目标地址。
> + `buffer`：发布者提供的消息地址。
> + `o_size`：复制的字节数。
>
> 这里发生的是一次内存复制。
>
> 所以发布者的本地变量和 uORB 的内部消息缓存是两份不同的内存。
>
> 发布者后续修改自己的变量，不会自动修改已经发布到 uORB 的消息。

> **更新消息状态**
>
> 它表示主题已经至少发布过一条有效消息。
>
> 刚创建的主题可能已经分配了缓存，但还没有真正发布过数据。
>
> 此时订阅者不能把未初始化的缓存当作有效消息。
>
> 所以需要一个状态标记，区分：
>
> + 缓存已经分配，但没有有效消息。
> + 缓存已经包含有效消息。

> ​						       **通知等待中的订阅者**
>
> ------
>
> 当订阅者通过 `poll()` 等待主题更新时，发布者完成数据写入后，就可以通知等待者。
>
> 这里的 `POLLIN` 表示设备现在具有可读取的数据事件。
>
> `poll_notify()` 并不是直接调用订阅者的函数，也不是让订阅者立即执行 `orb_copy()`。它只是通知等待机制：对应设备节点现在可能有可读取的新数据。
>
> 另外，当前实现先退出 `ATOMIC_ENTER` 临界区，再执行 `poll_notify()`。这样可以避免在关键临界区内执行可能涉及调度或其他较复杂操作的通知过程。

> **总结**
>
>  **Publish 调用链**
>
> 1. 应用层：`orb_publish(meta, handle, data)`
> 2. `uORB.cpp`：转发到 `Manager::orb_publish()`
> 3. `uORBManager.cpp`：调用 `DeviceNode::publish()`
> 4. `DeviceNode::publish()`：检查句柄、参数和主题 ID
> 5. `DeviceNode::publish_data()`：转入节点数据发布
> 6. `DeviceNode::write()`：分配缓存（首次）、推进 generation
> 7. 通过 `memcpy()` 写入消息缓存
> 8. 设置 `_data_valid`，执行回调通知
> 9. 退出临界区，通过 `poll_notify(POLLIN)` 通知等待者

##### 3. 订阅主题

```C++
//订阅vehicle_attitude主题
int attitude_sub =
    orb_subscribe(ORB_ID(vehicle_attitude));
```

该函数的作用是订阅指定主题，并获取一个能够访问该主题数据的订阅句柄

> 主题公告获得的是发布者句柄，主题订阅获得的是订阅者文件描述符。
>
> ```c++
> orb_advert_t pub;  // 发布者句柄
> orb_sub_t sub;     // 订阅者句柄
> ```

函数原型：

```C++
orb_sub_t orb_subscribe(
    const struct orb_metadata *meta)
{
    return uORB::Manager::get_instance()->orb_subscribe(meta);
}
```



```c++
orb_sub_t uORB::Manager::orb_subscribe(
    const struct orb_metadata *meta)
{
    return node_open(meta, false);
}
```

> **主题**：`node_open `的第二个参数是`false`，表示以订阅者身份打开节点 。

node_open最终调用px4_open：

```c++
uORB::Manager::node_open()
{
	fd = px4_open(
    path,
    advertiser ? PX4_F_WRONLY : PX4_F_RDONLY
	);
}
```

对于订阅者就是：

```c++
px4_open(path, PX4_F_RDONLY);
```

这会打开对应主题的设备节点，并返回一个文件描述符。

接下来进入：

```c++
uORB::DeviceNode::open()
```

其中有一段关键代码：

```c++
if (filp->f_oflags == PX4_F_RDONLY) {

    SubscriptionInterval *sd =
        new SubscriptionInterval(
            _meta,
            0,
            _instance
        );

    filp->f_priv = (void *)sd;

    return CDev::open(filp);
}
```

**DeviceNode 负责共享主题数据，SubscriptionInterval 负责维护每个订阅者独立的读取状态。**



> **为什么订阅时要创建 SubscriptionInterval？**
>
> 这是订阅者状态管理的关键。
>
> 假设：
>
> ```
> Topic: vehicle_attitude
> 
> Subscriber A
> Subscriber B
> Subscriber C
> ```
>
> 三个订阅者都访问同一个主题。
>
> 但它们的读取进度可能不同：
>
> + A 已经读取到第 10 条消息。
> + B 已经读取到第 8 条消息。
> + C 已经读取到第 5 条消息。
>
> 那么，uORB 如何知道每个订阅者是否有新数据？
>
> 显然，不能只在 `DeviceNode` 中保存一个全局的 `updated` 布尔变量。
>
> 否则 A 读取后，B 和 C 也可能被错误地认为已经读取。
>
> 所以开发者为每一个订阅者创建独立的状态对象。
>
> 当前实现中，这个对象就是：
>
> ```
> SubscriptionInterval
> ```
>
> 它会保存订阅者自己的消息读取进度，以及订阅间隔等信息。
>
>  **② filp->f_priv 是什么？**
>
> 
>
> ```
> filp->f_priv = (void *)sd;
> ```
>
> `filp` 是设备驱动接口中的文件对象指针，包含当前打开操作对应的文件访问信息。
>
> 其中：
>
> ```
> f_priv
> ```
>
> 是供具体设备驱动使用的私有数据指针。
>
> uORB 将当前订阅者自己的 `SubscriptionInterval` 对象地址保存在这里。
>
> 这样，当订阅者以后执行：
>
> ```
> read()
> ioctl()
> poll()
> ```
>
> uORB 就能通过对应的 `filp` 找到这个订阅者自己的状态对象。



##### 4. 数据拷贝

```c++
struct vehicle_attitude_s attitude{};

orb_copy(
    ORB_ID(vehicle_attitude),
    attitude_sub,
    &attitude
);
```

函数原型

```c++
int orb_copy(
    const struct orb_metadata *meta,
    orb_sub_t handle,
    void *buffer)
{
    return uORB::Manager::get_instance()->orb_copy(
        meta,
        handle,
        buffer
    );
}
```

进入Manager

```c++
int uORB::Manager::orb_copy(const struct orb_metadata *meta, orb_sub_t handle, void *buffer)
{
	int ret;

	ret = px4_read(handle, buffer, meta->o_size);

	if (ret < 0) {
		return PX4_ERROR;
	}

	if (ret != (int)meta->o_size) {
		errno = EIO;
		return PX4_ERROR;
	}

	return PX4_OK;
}
```

`px4_read(handle, buffer, meta->o_size);`说明`orb_copy()` 最终会通过订阅者的文件描述符执行一次设备读取操作。

最终进入`uORB::DeviceNode::read()`

```C++
ssize_t uORB::DeviceNode::read(
    cdev::file_t *filp,
    char *buffer,
    size_t buflen)
{
    if (buflen != _meta->o_size) {
        return -EIO;
    }

    return filp_to_subscription(filp)->copy(buffer)
        ? _meta->o_size
        : 0;
}
```

`filp_to_subscription(filp)`通过 `filp->f_priv` 获取当前订阅者的 `SubscriptionInterval` 对象。

然后`copy(buffer)`完成真正的数据读取。

> **数据拷贝不是简单地从** `_data` **的起始位置复制，而是根据订阅者自己的读取进度确定应该读取哪条消息。**
>
> 这一部分的实现与发布主题的环形缓冲区和订阅主题的 **SubscriptionInterval**有关
>
> 



> **总结**
>
>  **Copy 调用链**
>
> 1. 应用层：`orb_copy(meta, handle, buffer)`
> 2. `uORB.cpp`：转发到 `Manager::orb_copy()`
> 3. `uORBManager.cpp`：调用 `px4_read(handle, buffer, meta->o_size)`
> 4. `DeviceNode::read()`：检查接收缓冲区大小
> 5. `filp_to_subscription()`：获得当前订阅者的状态对象
> 6. `SubscriptionInterval::copy()`：根据订阅者读取进度确定消息位置
> 7. `memcpy()`：将主题缓存中的消息复制到应用层缓冲区
> 8. 更新订阅者的读取进度



##### 5. 数据更新检查

```c++
bool updated = false;

orb_check(attitude_sub, &updated);

if (updated) {

    struct vehicle_attitude_s attitude{};

    orb_copy(
        ORB_ID(vehicle_attitude),
        attitude_sub,
        &attitude
    );
}
```

`orb_check()` 检查的是**当前订阅句柄是否存在尚未通过该句柄读取的新数据**，不是简单地检查整个主题是否曾经发生过更新。

函数原型

```c++
int orb_check(orb_sub_t handle, bool *updated)
{
    return uORB::Manager::get_instance()->orb_check(
        handle,
        updated
    );
}
```

进入Manager

```c++
int uORB::Manager::orb_check(
    orb_sub_t handle,
    bool *updated)
{
    *updated = false;

    return px4_ioctl(
        handle,
        ORBIOCUPDATED,
        (unsigned long)(uintptr_t)updated
    );
}
```

```c++
uORB::DeviceNode::ioctl()
{
	case ORBIOCUPDATED: {

    ATOMIC_ENTER;

    *(bool *)arg =
        filp_to_subscription(filp)->updated();

    ATOMIC_LEAVE;

    return PX4_OK;
}
}
```

所以，真正判断更新状态的不是 Manager，而是当前订阅者对应的 `SubscriptionInterval` 对象。

> **orb_check() 的底层实现保证调用orb_check() 不会更新读取进度**.
