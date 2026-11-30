# UORB

## uORB Messaging

1. **发布-订阅（Publish-Subscribe）机制**：一种通用的软件设计模式，广泛应用于操作系统、机器人系统和分布式系统。
2. **uORB（Micro Object Request Broker）**：PX4 对发布-订阅机制的一种具体实现。

### 引言



**uORB 是一种异步的发布/订阅消息 API，用于线程之间和进程之间的通信。**

> uORB的异步通信主要体现在：不同的通信模块之间不需要直接调用对方的函数。它强调的是数据发布和数据获取在时间上相互独立。订阅者可以在自己的执行周期中检查是否有新数据，也可以使用回调或其他通知机制。

+ uORB 由 `uorb` 模块实现。
+ PX4 启动过程中会自动启动 uORB。
+ 启动命令为 `uorb start`。
+ uORB 在 PX4 启动早期运行，因为许多应用程序依赖它。
+ 可以通过 `uorb_tests` 运行单元测试



以下是 PX4-Autopilot 中值得重点关注的目录和文件：

| 路径                                            | 学习内容                                 |
| ----------------------------------------------- | ---------------------------------------- |
| `msg/`                                          | uORB 消息定义                            |
| `platforms/common/uORB/`                        | uORB 核心实现                            |
| `platforms/common/uORB/uORB/`                   | uORB 相关实现代码                        |
| `platforms/common/uORB/uORBDeviceMaster.cpp` 等 | 底层节点管理相关实现，具体以当前分支为准 |
| `src/modules/`                                  | 各个 PX4 模块如何使用 uORB               |
| `Tools/`                                        | 消息生成及相关构建工具                   |

最核心的四个概念：

| 概念       | 含义                                         |
| ---------- | -------------------------------------------- |
| Message    | 消息的数据结构，例如传感器数据结构           |
| Topic      | 消息通信所使用的主题，例如 `sensor_combined` |
| Publisher  | 消息发布者                                   |
| Subscriber | 消息订阅者                                   |

> Topic 和 Message 不是同一个概念。Message 定义数据结构，Topic 是这类数据在 uORB 中进行通信时使用的主题。

本文档介绍如何添加 uORB 消息定义及其对应的主题，如何在代码中引用主题，以及如何查看 PX4 中随时间变化的主题。《第一个应用教程（Hello Sky）》提供了更全面的 C++ 主题使用指南。
![image-20261127123643132](./assets/image-20261127123643132.png)





### **添加新的 uORB Topic**

官方文档指出，可以在 PX4 主仓库中添加消息定义，也可以通过仓库外部的消息定义（Out-of-tree Message Definition（https://docs.px4.io/main/en/advanced/out_of_tree_modules#out-of-tree-uorb-message-definitions））扩展消息。

> 关于仓库外部的消息定义可见：补充说明/仓库外部的消息定义



#### 什么是topic

+ Message：消息的数据结构。
+ Topic：系统中用于发布和订阅消息的数据主题。

假设有下面的消息，他们的文件名和默认的Topic名称应该如下：

| 文件名（CamelCase）   | Topic 名称（snake_case） |
| --------------------- | ------------------------ |
| `VehicleAttitude.msg` | `vehicle_attitude`       |
| `SensorCombined.msg`  | `sensor_combined`        |
| `VehicleStatus.msg`   | `vehicle_status`         |

> 注意：一个 `.msg` 文件也可以定义多个 Topic，这属于后面介绍的 Multi-Topic Messages。



####  **添加新的 Topic**

要添加新主题，需要创建一个名为 CamelCase 格式的 .msg “消息定义文件”。该文件应添加到 msg/ 目录中（如果需要版本控制，则应添加到 msg/versioned 中），然后在 msg/CMakeLists.txt 文件中列出。

消息定义文件可以定义一个或多个主题，这些主题具有相同的字段和结构。默认情况下，定义映射到一个主题，该主题的名称使用消息定义文件名的蛇形命名法（例如，TopicName.msg 将定义名为 topic_name 的主题）。你也可以指定消息定义要创建多个主题，这在需要多个具有相同字段和结构的主题时非常有用（参见下文“多主题消息”部分）。
	下方的“消息定义”部分描述了消息格式。

根据消息定义，系统会自动生成所需的 C/C++ 代码。

要在代码中使用该主题，首先需要包含生成的头文件，其名称将采用驼峰命名法（CamelCase）消息定义文件名的蛇形命名法（snake_case）。例如，对于名为 VelocityLimits 的消息，应包含 velocity_limits.h。

> CamelCase，中文通常叫作**驼峰命名法**：多个单词连接在一起，每个单词的首字母大写，单词之间不使用下划线。

如下所示：

假设我们希望为无人机无线供电项目添加一个自定义消息，用于记录无线能量接收端的功率信息。

```sh
WirelessPowerStatus.msg
```

可以定义为：

```msg
uint64 timestamp 	#消息时间戳。
float32 voltage 	#接收端电压。
float32 current		#接收端电流。
float32 power		#接收端功率。
bool charging		#是否正在充电。
```

1. **创建消息定义文件.msg**

   > ```sh
   > PX4-Autopilot/
   > └── msg/
   >     └── WirelessPowerStatus.msg
   > ```

2. **修改消息 CMakeLists**

   > 打开：
   >
   > ```
   > msg/CMakeLists.txt
   > ```
   >
   > 将新消息加入消息列表。

3. **重新构建 PX4**

   > PX4 会根据消息定义自动生成所需的 C/C++ 代码。

4. **在 C++ 代码中引用**

   > ```c++
   > #include <uORB/topics/wireless_power_status.h>
   > ```
   >
   > 通过：
   >
   > ```
   > ORB_ID(wireless_power_status)
   > ```
   >
   > 引用对应的 Topic。



#### **Message Definitions：消息定义语法**

`.msg` 文件不是普通的 C++ 头文件，而是一种专门用于描述消息结构的定义文件。

官方示例

```msg
# Velocity and yaw rate limits for a multicopter position slow mode only

uint64 timestamp # [us] Time since system start.

# absolute speeds, NAN means use default limit
float32 horizontal_velocity # [m/s] Horizontal velocity.
float32 vertical_velocity # [m/s] Vertical velocity.
float32 yaw_rate # [rad/s] Yaw rate.
```

| 语法        | 含义                         |
| ----------- | ---------------------------- |
| `#`         | 注释                         |
| `uint64`    | 64 位无符号整数              |
| `float32`   | 32 位浮点数                  |
| `timestamp` | 字段名称                     |
| `[us]`      | 单位为微秒                   |
| `NAN`       | 非数值，用于表示未指定的数值 |

> 官方特别强调：**所有消息定义都必须包含** `uint64 timestamp` **字段，并且发布消息时应该填写时间戳。**
>
> 原因是 PX4 的日志系统需要利用时间戳记录 uORB 消息，便于后续分析飞行数据。

> `.msg` 中的 `uint64` 并不意味着你需要在 C++ 代码里手动定义一个对应结构体。
>
> PX4 会自动生成对应的 C/C++ 代码，最终生成的结构体可以在 C++ 中直接使用。



#### **Multi-Topic Messages：一个消息定义生成多个 Topic**

官方文档介绍了一个比较特殊的功能：**一个 `.msg` 文件可以定义多个 Topic。**

例如：

```
# TOPICS actuator_outputs actuator_outputs_sim actuator_outputs_debug
```

这意味着同一份消息定义可以生成三个 Topic：

+ `actuator_outputs`
+ `actuator_outputs_sim`
+ `actuator_outputs_debug`

它们使用相同的数据结构，但是 Topic 名称不同。

> **为什么需要这种设计？**
>
> 例如，PX4 需要同时处理真实执行器输出、仿真执行器输出以及调试输出。
>
> 这些数据结构可能完全一致，但是它们代表不同的数据来源或用途。
>
> 因此，不需要为每个 Topic 单独编写一份 `.msg` 文件。



#### **Nested Messages：嵌套消息**

这实际上就是 C++ 中结构体嵌套的思想。

例如：

```msg
# PositionSetpointTriplet.msg

uint64 timestamp

PositionSetpoint previous
PositionSetpoint current
PositionSetpoint next
```

这里的 `PositionSetpoint` 是另一个消息定义。

可以理解为生成了类似下面的 C++ 结构：

```c++
struct PositionSetpointTriplet {
    uint64_t timestamp;

    PositionSetpoint previous;
    PositionSetpoint current;
    PositionSetpoint next;
};
```

这样就可以通过多个已有消息组合成一个更复杂的数据结构。

例如，无人机航迹规划可能需要同时保存：

+ 上一个航点。
+ 当前航点。
+ 下一个航点。

这就是嵌套消息的实际用途。



#### **uORB Buffer Length：消息缓冲区长度**

> **这是理解 uORB 消息传输机制时必须掌握的内容。**

官方文档指出：**uORB 默认只保存一条消息。**

假设发布者以 100 Hz 的频率发布消息：

| **1**    | **2**    | **3**    | **4**        |
| -------- | -------- | -------- | ------------ |
| 历史数据 | 历史数据 | 历史数据 | **当前数据** |

>  **示意：新消息覆盖之前保存的消息，实际缓冲区只保留最新一条。**
>
> 假设：
>
> + 发布者发布消息 A。
> + 订阅者还没有读取 A。
> + 发布者又发布消息 B。
> + 随后发布消息 C。
>
> 默认缓冲区中最终只保留 C。
>
> A 和 B 都可能被覆盖。
>
> 

这意味着：**默认情况下，订阅者通常获取的是最新消息，而不是每一条历史消息。**

这对于传感器数据非常合理。

例如，姿态估计模块更关心最新的陀螺仪数据，而不是几毫秒前已经过时的数据。

但是，对于某些数据，例如飞行命令，我们可能不希望消息被覆盖。

因此，PX4 提供了 `ORB_QUEUE_LENGTH`。

例如：

```msg
uint64 timestamp

uint8 ORB_QUEUE_LENGTH = 4
```

这样就可以为消息设置长度为 4 的缓冲队列。

需要注意：

1. 队列长度必须是 2 的幂次方，例如 2、4、8、16。
2. 订阅者必须及时读取消息。
3. 当队列已满时，新消息仍可能导致旧消息丢失。

> 这里有一个很重要的设计思想：
>
> + 对于传感器数据，通常优先考虑获取最新数据。
> + 对于不能轻易丢失的事件类数据，则可能需要队列缓冲。



#### **Message/Field Deprecation：消息和字段弃用**

**这一节主要涉及软件兼容性。**

假设一个已经使用的消息定义为：

```msg
uint64 timestamp
float32 voltage
float32 current
```

后来你发现字段 `current` 的设计需要修改。

如果直接删除或者重命名字段，可能导致：

+ 其他 PX4 模块无法正常编译。
+ 外部日志分析工具无法识别旧数据。
+ 其他依赖该消息的系统出现兼容问题。

因此，PX4 对消息和字段的弃用有相应规范。

例如：

```msg
uint64 timestamp
float32 voltage
# DEPRECATED: float32 current
float32 current_a
```

这里的 `current` 不再作为有效字段使用，而是通过弃用标记保留历史信息。

如果是消息整体删除或重命名，则需要在 `msg/CMakeLists.txt` 中的 `deprecated_msgs` 列表登记，并删除原消息文件。

如果字段语义发生变化，例如单位由度变为弧度，也应该重命名字段并弃用旧字段，而不是直接沿用原字段名称。



### **Message Versioning：消息版本管理**

这一节与 PX4 和 ROS 2 的通信关系密切。

> 为什么需要消息版本管理？
>
> 假设：
>
> + PX4 使用版本 A 的消息定义。
> + 伴随计算机上的 ROS 2 程序使用版本 B 的消息定义。
>
> 如果两边消息结构不一致，就可能出现数据解析和兼容问题。

PX4 从 v1.16 开始引入了可选的消息版本管理机制。

版本化消息需要增加：

```
uint32 MESSAGE_VERSION = 1
```

其中 `1` 表示当前消息版本号。

官方将消息定义分为两类：

| 类型           | 目录                             |
| -------------- | -------------------------------- |
| 非版本化消息   | `msg/`                           |
| 当前版本化消息 | `msg/versioned/`                 |
| 历史版本化消息 | `msg/px4_msgs_old/` 下的对应目录 |

这里需要注意：不是所有 uORB 消息都必须进行版本管理。

当消息需要暴露给 ROS 2，并且需要跨 PX4 和 ROS 2 不同版本维持兼容性时，版本管理就尤其重要。

PX4 还提供 ROS 2 Message Translation Node，用于在不同版本消息之间进行转换。



### **Publishing：消息发布**

官方文档中写了：**uORB 消息可以在系统的不同执行上下文中发布，包括中断上下文。**但是有一个**前提：必须先在非中断上下文中完成 Topic 的 advertise 和至少一次 publish，之后才能在中断上下文中发布。**

> + **Advertise**：声明某个 Topic 的发布者，使对应 Topic 实例建立起来。
> + **Publish**：真正发布消息数据。





### **Multi-instance：多实例机制**

为什么需要多实例？

假设无人机安装了两个加速度计：

+ 加速度计 A。
+ 加速度计 B。

它们的数据结构相同，都是 `sensor_accel`。

但是我们不能简单地认为它们发布的是同一份数据。

PX4 为此提供了多实例机制。

![image-20261127122729816](./assets/image-20261127122729816.png)

官方介绍了两种对应的接口：

| 功能             | 接口                  |
| ---------------- | --------------------- |
| 创建多实例发布者 | `orb_advertise_multi` |
| 订阅指定实例     | `orb_subscribe_multi` |
| 普通订阅         | `orb_subscribe`       |

其中，普通订阅默认订阅第一个实例。

官方还特别提醒：同一个 Topic 不要混用 `orb_advertise_multi` 和 `orb_advertise`。

> 这里有两个概念一定不要混淆：
>
> **Multi-Topic Messages 与 Multi-instance 是两回事。**
>
> | 对比       | Multi-Topic              | Multi-instance    |
> | ---------- | ------------------------ | ----------------- |
> | 消息结构   | 相同                     | 相同              |
> | Topic 名称 | 不同                     | 相同              |
> | 实例编号   | 各自独立                 | 同一 Topic 下编号 |
> | 典型用途   | 仿真、真实输出、调试输出 | 多个同类型传感器  |





### **查看和监听 Topic**

这一节主要介绍 uORB 的调试工具。

1. `ls /obj`**：查看所有 Topic**

   > 在 PX4 控制台执行：
   >
   > ```
   > ls /obj
   > ```
   >
   > 可以查看系统中注册的 uORB Topic 对应的对象文件。
   >
   > 这里需要理解：PX4 的 uORB 底层使用对象节点管理 Topic，`/obj` 是这些对象节点在系统中的可见位置。

2. `listener`**：监听指定 Topic**

   > 例如：
   >
   > ```
   > listener sensor_accel 5
   > ```
   >
   > 含义：
   >
   > + `sensor_accel`：需要监听的 Topic。
   > + `5`：读取并显示 5 条消息。
   >
   > > 官方示例中会显示：
   > >
   > > ```
   > > TOPIC: sensor_accel #3
   > > timestamp: 84978861
   > > integral_dt: 4044
   > > error_count: 0
   > > x: -1
   > > y: 2
   > > z: 100
   > > temperature: 46
   > > ```
   > >
   > > 其中 `#3` 表示该 Topic 的实例编号。
   > >
   > > 注意，具体能够监听哪些 Topic，取决于系统中是否存在对应的发布者，以及当前固件是否包含 `listener` 命令。**一个实用技巧：**
   > >
   > > 官方文档指出，在 NuttX 系统上，可以通过 QGC 的 MAVLink Console 执行 `listener`。
   > >
   > > 也就是说，即使无人机通过无线链路连接地面站，也可以直接查看飞控内部的 uORB 数据。

3. `uorb top`**：查看 Topic 更新频率**

   > 官方给出的输出示例：
   >
   > ```
   > TOPIC NAME              INST #SUB #MSG #LOST #QSIZE
   > actuator_armed             0    6    4     0      1
   > battery_status             0    6  500  2694      1
   > sensor_accel               0    1  242     0      1
   > sensor_accel               1    1  249    43      1
   > sensor_combined            0    6  242   636      1
   > ```
   >
   > 每一列的含义：
   >
   > | 字段       | 含义               |
   > | ---------- | ------------------ |
   > | TOPIC NAME | Topic 名称         |
   > | INST       | 实例编号           |
   > | #SUB       | 订阅者数量         |
   > | #MSG       | 消息发布频率（Hz） |
   > | #LOST      | 每秒丢失的消息数量 |
   > | #QSIZE     | 消息队列长度       |
   >
   > 举个例子：
   >
   > ```
   > sensor_accel  0  1  242  0  1
   > ```
   >
   > 表示：
   >
   > + Topic：`sensor_accel`
   > + 实例：0
   > + 订阅者：1 个
   > + 发布频率：242 Hz
   > + 消息丢失率：0
   > + 队列长度：1
   >
   > 这里的 `#MSG` 并不是消息累计总数，而是发布频率。
   >
   > `#LOST` 也不是整个飞行过程中的累计丢失数量，而是每秒的消息丢失数量。
   >
   > 这些数据非常适合用于排查通信问题。

4. **PlotJuggler：实时绘制 Topic 数据**

   > ![Install plotjuggler on Ubuntu using the Snap Store | Snapcraft](./assets/7B7cbLJGIS6TJYNWChNLiYmJvQzFgZj84XeMmv0nRv8-4qwNHIlCu4HUYLEeVeRryf9_7fUH9sPr3Rd4rr14JbHiuqGtVNY_B6koU8pJ-jvVreQK6ruAnCSweDbDljg69DvxBkruskcJKv6oMOKELAHcDfx1gOpm4ZcjLo0f3LXG8NU3_zk7QrZzUS9D8xmN.jpeg)
   >
   > 它可以把数据随时间的变化绘制成曲线。
   >
   > 官方介绍的方案是通过 PX4 ROS 2 集成，将对应的 ROS Topic 数据交给 PlotJuggler 绘制。注意，这里绘制的是与 uORB Topic 对应的 ROS Topic，而不是 PlotJuggler 直接读取 uORB。









### 补充说明

#### **仓库外部的消息定义**

+ In-tree：在 PX4 主仓库内部。
+ Out-of-tree：在 PX4 主仓库外部。

这里的 Tree 可以理解为 Git 仓库的目录树。



1. **仓库内部定义消息**

   这是最常见的方式。

   假设你的 PX4 仓库结构如下：

   ```
   PX4-Autopilot/
   ├── msg/
   │   ├── SensorCombined.msg
   │   ├── VehicleAttitude.msg
   │   ├── VehicleStatus.msg
   │   └── CMakeLists.txt
   ├── src/
   ├── platforms/
   ├── boards/
   └── CMakeLists.txt
   ```

   如果你要添加一个无线供电状态消息：

   ```
   PX4-Autopilot/msg/WirelessPowerStatus.msg
   ```

   这就是 In-tree Message Definition。

   它的特点是：

   1. 消息定义直接放在 PX4 主仓库。
   2. 消息生成过程由 PX4 自身的构建系统管理。
   3. 其他 PX4 模块可以直接引用生成的消息头文件。
   4. 消息定义会随 PX4 仓库一起进行版本管理。

2.  **仓库外部定义消息**

   假设你正在开发一个独立的无人机应用程序，希望增加自己的 uORB 消息，但是不希望修改 PX4 官方源码。

   可以将消息定义放在另一个 Git 仓库中：

   ```
   My-UAV-Project/
   ├── PX4-Autopilot/
   │   ├── msg/
   │   ├── src/
   │   └── CMakeLists.txt
   │
   └── My-UORB-Messages/
       ├── msg/
       │   ├── WirelessPowerStatus.msg
       │   └── WirelessPowerCommand.msg
       └── CMakeLists.txt
   ```

   这里的 `My-UORB-Messages` 就是 Out-of-tree Message Definition。

   它的核心思想是：

   **将消息定义与 PX4 主仓库分离，使消息定义可以独立维护、版本管理和复用。**

   例如：

   + PX4 主仓库负责飞控本身的功能。
   + 你的消息仓库负责无线供电相关的数据定义。
   + 其他依赖该消息定义的应用也可以复用它。

3.  **PX4 使用仓库外部消息 **

PX4 使用 CMake 管理构建流程，因此外部消息定义需要通过 CMake 配置传递给 PX4 的消息生成系统。

这里需要注意：外部消息定义不是把 `.msg` 文件简单复制到 PX4 的 `msg/` 目录，而是通过 PX4 支持的外部消息集成机制参与构建。

官方相关资料：

[PX4 uORB 官方文档](https://docs.px4.io/main/en/middleware/uorb?utm_source=chatgpt.com)





#### uORB 命名规则

##### msg命名

CamelCase，中文通常叫作**驼峰命名法**。

它的特点是：多个单词连接在一起，每个单词的首字母大写，单词之间不使用下划线。

1. **CamelCase 的两种常见形式**

| 命名形式                    | 示例              | 特点                   |
| --------------------------- | ----------------- | ---------------------- |
| UpperCamelCase / PascalCase | `VehicleAttitude` | 第一个单词首字母也大写 |
| lowerCamelCase              | `vehicleAttitude` | 第一个单词首字母小写   |

PX4 的 `.msg` 文件名使用的是第一种，即 UpperCamelCase，也常称为 PascalCase。

例如：

```
VehicleAttitude.msg
```

2. PX4 采用了一套统一的命名规范

 PX4 采用了一套统一的命名规范：

+ 消息定义文件：UpperCamelCase。
+ C++ 结构体名称：通常使用 UpperCamelCase 对应的名称。
+ Topic 名称：使用 snake_case。

例如：

```
VehicleAttitude.msg
```

生成的 C++ 结构体可以这样使用：

```
vehicle_attitude_s attitude;
```

注意这里有一个细节：

PX4 生成的结构体名称不是简单的 `VehicleAttitude`，而是 `vehicle_attitude_s`。

其中 `_s` 是 PX4 消息结构体命名约定的一部分。



##### Topic 命名

**默认情况下，一个消息定义文件对应一个 Topic，Topic 的名称是将消息定义文件名转换为 snake_case 后得到的。**

snake_case，中文通常称为**蛇形命名法**。

它的特点是：

+ 所有单词使用小写字母。
+ 不同单词之间使用下划线 `_` 连接。

例如：

```
vehicle_attitude
sensor_combined
wireless_power_status
position_setpoint
```

对比一下：

| CamelCase                 | snake_case                  |
| ------------------------- | --------------------------- |
| `VehicleAttitude`         | `vehicle_attitude`          |
| `SensorCombined`          | `sensor_combined`           |
| `WirelessPowerStatus`     | `wireless_power_status`     |
| `PositionSetpointTriplet` | `position_setpoint_triplet` |

![image-20261127125120033](./assets/image-20261127125120033.png)





## **uORB**文档注释规范

**PX4 uORB Documentation Standard**规范地为 uORB 消息编写文档注释。

官方示例：**AirspeedValidated.msg**

官方示例的核心内容如下：

```msg
# Validated airspeed
#
# Provides information about airspeed (indicated, true, calibrated) and the source of the data.
# Used by controllers, estimators and for airspeed reporting to operator.

uint32 MESSAGE_VERSION = 1

uint64 timestamp # [us] Time since system start

float32 indicated_airspeed_m_s # [m/s] [@invalid NaN] Indicated airspeed (IAS)
float32 calibrated_airspeed_m_s # [m/s] [@invalid NaN] Calibrated airspeed (CAS)
float32 true_airspeed_m_s # [m/s] [@invalid NaN] True airspeed (TAS)

int8 airspeed_source # [@enum SOURCE] Source of currently published airspeed values
int8 SOURCE_DISABLED = -1 # Disabled
int8 SOURCE_GROUND_MINUS_WIND = 0 # Ground speed minus wind
int8 SOURCE_SENSOR_1 = 1 # Sensor 1
int8 SOURCE_SENSOR_2 = 2 # Sensor 2
int8 SOURCE_SENSOR_3 = 3 # Sensor 3
int8 SOURCE_SYNTHETIC = 4 # Synthetic airspeed
```

可以把它分成四个部分：

1. 消息整体描述：说明这条消息是什么、有什么用途。
2. 消息版本：`MESSAGE_VERSION`。
3. 数据字段：定义具体的数据及其单位、无效值等。
4. 常量和枚举约定：描述字段允许表示的离散状态。

### **消息整体描述**

1.  **短描述：必须填写**

   ```
   # Validated airspeed
   ```

   这是消息的简短说明，必须存在。

   要求：

   + 简洁地说明消息的用途。
   + 通常只写一行。
   + 单行描述末尾不加句号。

   例如：

   ```
   # Wireless power transmission status
   ```

2.  **长描述：可选**

   ```
   #
   # Provides information about airspeed (indicated, true, calibrated) and the source of the data.
   # Used by controllers, estimators and for airspeed reporting to operator.
   ```

   长描述用于补充短描述无法表达的信息，例如：

   + 消息包含哪些数据。
   + 哪些模块负责发布这条消息。
   + 哪些模块会订阅这条消息。
   + 消息在哪些飞行模式或机型下使用。

   官方特别强调：如果某些使用约定无法从消息名称、字段名称和常量中推断出来，就应该写在长描述中。

   例如，准备新增一个无线供电状态消息，可以这样写：

   ```
   # Wireless power transmission status
   #
   # Provides the status of the microwave wireless power transmission system.
   # Published by the wireless power monitoring module and consumed by the
   # ground station communication module.
   ```

   这里的发布者和订阅者应根据实际工程架构填写，不能只因为计划中有这些模块就写成已经实现。

   > **短描述和长描述的区别，是通过一个单独的空注释行** `#` **分隔的。**
   >
   > ```msg
   > # Short description line 1
   > # Short description line 2
   > #
   > # Long description line 1.
   > # Long description line 2.
   > # Long description line 3.
   > 
   > uint64 timestamp # [us] Time since system start
   > ```
   >
   > 逐行解释：
   >
   > | 内容                         | 作用                 |
   > | ---------------------------- | -------------------- |
   > | `# Short description line 1` | 短描述第一行         |
   > | `# Short description line 2` | 短描述第二行         |
   > | `#`                          | 分隔短描述和长描述   |
   > | `# Long description line 1.` | 长描述第一行         |
   > | `# Long description line 2.` | 长描述第二行         |
   > | 空白行                       | 结束消息描述块       |
   > | `uint64 timestamp`           | 开始正式定义消息字段 |
   >
   > - **短描述不一定只能写一行。**
   > - **长描述也不一定必须写多行**
   > - `#` **空注释行和真正的空白行不是一回事。**
   >   - `#`：仍然是一行注释，用于分隔短描述与长描述。
   >   - 空白行：没有任何字符，用于结束消息描述块。

   

   

3. **消息描述结束标志**

   ```
   # Wireless power transmission status
   #
   # Provides the status of the wireless power transmission system.
   
   uint64 timestamp
   ```

   **消息描述块在遇到第一个非注释行时结束**。

   也就是说，`uint64 timestamp` 之后的注释不再属于消息整体描述，而是字段注释或内部注释。

   


### 字段注释

PX4 要求字段注释写在字段定义的同一行，基本格式为：

```
数据类型 字段名称 # [元数据] 字段说明
```

例如：

```
float32 indicated_airspeed_m_s # [m/s] [@invalid NaN] Indicated airspeed (IAS)
```

其中包含：

+ `[m/s]`：单位。
+ `[@invalid NaN]`：无效值约定。
+ `Indicated airspeed (IAS)`：字段说明。



> **文档元数据**：`[m/s]`、`[@range]`、`[@invalid]`、`[@frame]`、`[@enum]` 等，属于注释中的结构化信息，供文档工具识别和展示。
> 	元数据不是泛指所有注释，而是指字段注释中具有特定语法、能够被文档工具识别的信息。
>
> **主要有五类**
>
> **① 单位（Unit）**
>
> 格式：`[unit]`
>
> ```
> float32 voltage # [V] Output voltage
> ```
>
> 表示字段的物理单位。
>
> **② 枚举（@enum）**
>
> 格式：`[@enum ENUM_NAME]`
>
> ```
> int8 state # [@enum STATE] Current state
> ```
>
> 表示字段关联的常量前缀。
>
> **③ 范围（@range）**
>
> 格式：`[@range min, max]`
>
> ```
> float32 throttle # [@range 0, 1] Throttle
> ```
>
> 描述字段允许的取值范围。
>
> **④ 无效值（@invalid）**
>
> 格式：`[@invalid value description]`
>
> ```
> float32 voltage # [@invalid NaN] Output voltage
> ```
>
> 描述如何表示无效数据。
>
> **⑤ 坐标系（@frame）**
>
> 格式：`[@frame FRAME_NAME]`
>
> ```
> float32 velocity_x # [m/s] [@frame NED] North velocity
> ```
>
> 描述字段所属的坐标系。



#### **单位（Unit）**

单位使用方括号表示：

```
float32 velocity # [m/s] Velocity
float32 acceleration # [m/s^2] Acceleration
float32 yaw # [rad] Yaw angle
float32 voltage # [V] Voltage
float32 temperature # [degC] Temperature
```

官方要求：除布尔类型字段和枚举字段外，通常都应该标明单位。

如果字段没有物理单位，例如一个比例系数，可以使用：

```msg
float32 throttle # [-] Normalized throttle
```

`[-]` 表示无量纲。

注意，PX4 中很多字段采用 SI 单位，例如：

+ 长度：`m`
+ 速度：`m/s`
+ 加速度：`m/s^2`
+ 角度：`rad`
+ 角速度：`rad/s`

这对于无人机控制尤其重要。

例如，两个模块都使用 `yaw` 字段，但一个按角度传递，另一个按弧度解释，就会出现严重的数据错误。

> PX4 官方文档列出了一组允许使用的单位。文档生成工具也会检查单位是否属于允许列表，遇到未知单位会给出警告。**官方列出的单位**
>
> | 单位    | 含义         |
> | ------- | ------------ |
> | `m`     | 米           |
> | `m/s`   | 米每秒       |
> | `m/s^2` | 米每二次方秒 |
> | `rad`   | 弧度         |
> | `rad/s` | 弧度每秒     |
> | `rpm`   | 转每分钟     |
> | `V`     | 伏特         |
> | `A`     | 安培         |
> | `mA`    | 毫安         |
> | `mAh`   | 毫安时       |
> | `W`     | 瓦特         |
> | `dBm`   | 分贝毫瓦     |
> | `s`     | 秒           |
> | `ms`    | 毫秒         |
> | `us`    | 微秒         |
> | `Ohm`   | 欧姆         |
> | `MB`    | 兆字节       |
> | `Kb/s`  | 千比特每秒   |
> | `degC`  | 摄氏度       |
> | `Pa`    | 帕斯卡       |
>
> 注意，官方原文使用的是 `Allowed units include`，即列出了允许使用的单位；实际开发时应以当前 PX4 仓库中的单位检查列表为准。



####  **枚举标记（@enum）**

示例：

```
int8 airspeed_source # [@enum SOURCE] Source of currently published airspeed values

int8 SOURCE_DISABLED = -1 # Disabled
int8 SOURCE_GROUND_MINUS_WIND = 0 # Ground speed minus wind
int8 SOURCE_SENSOR_1 = 1 # Sensor 1
```

这里的：

```
[@enum SOURCE]
```

表示 `airspeed_source` 字段使用前缀为 `SOURCE` 的常量作为枚举值。

可以理解为：

| 字段取值 | 对应含义                 |
| -------- | ------------------------ |
| -1       | SOURCE_DISABLED          |
| 0        | SOURCE_GROUND_MINUS_WIND |
| 1        | SOURCE_SENSOR_1          |

**需要特别注意：uORB 的枚举在这里主要是一种命名约定，并不是像 C++** `enum class` **那样显式声明的枚举类型。**

例如：

```
int8 airspeed_source # [@enum SOURCE] Source
int8 SOURCE_DISABLED = -1 # Disabled
int8 SOURCE_SENSOR_1 = 1 # Sensor 1
```

在生成的 C++ 消息结构中，通常仍然是一个 `int8_t` 字段和若干常量，而不是自动生成一个 C++ 强类型枚举。

因此，`@enum` 的主要作用是让文档工具和开发者知道：这个字段应该与哪些常量配合使用。



#### **允许范围（@range）**

格式：

```
[@range 最小值, 最大值]
```

例如：

```
float32 throttle # [@range 0, 1] Normalized throttle
```

表示 `throttle` 的有效范围为 0 到 1。

也可以只指定一侧：

```
float32 altitude # [m] [@range 0, ] Altitude above ground
float32 temperature # [degC] [@range , 100] Temperature
```

含义分别是：

+ `[ @range 0, ]`：下限为 0，没有指定上限。
+ `[ @range , 100]`：没有指定下限，上限为 100。

这里的空白写法只是为了说明含义，实际字段中应按照文档规定使用 `[@range 0, ]` 和 `[@range , 100]`。

> **TIP：**`@range` **是文档元数据，不会自动替你完成运行时数据限幅。**
>
> 例如：
>
> ```
> msg.throttle = 1.5f;
> ```
>
> 即使 `.msg` 中声明了 `[@range 0, 1]`，也不能认为 uORB 会自动把 1.5 限制为 1。真正的限幅仍需要在业务代码中实现。

#### **无效值（@invalid）**

例如：

```
float32 indicated_airspeed_m_s # [m/s] [@invalid NaN] Indicated airspeed
```

表示当 `indicated_airspeed_m_s` 不包含有效数据时，使用 `NaN` 表示。

为什么需要无效值？

假设一个模块发布空速数据：

```
airspeed.indicated_airspeed_m_s = 12.5f;
```

但在某些时刻，空速传感器没有数据，或者数据无法通过有效性检查。

这时如果仍然发布一个普通数字，例如 `0.0f`，订阅者可能无法判断：

+ 飞机当前空速确实为 0；
+ 还是传感器没有提供有效数据。

如果约定：

```
[@invalid NaN]
```

那么订阅者就可以通过 `isfinite()` 等方式检查：

```
if (PX4_ISFINITE(airspeed.indicated_airspeed_m_s)) {
    // 数据有效，可以使用
} else {
    // 数据无效
}
```

这里的 `@invalid` 只是定义约定，发布者仍然需要主动设置无效值，订阅者也需要主动检查。



#### **坐标系（@frame）**

例如：

```
float32 x # [m] [@frame NED] Position X
```

`@frame` 用来描述字段所属的坐标系。

无人机开发中经常遇到：

+ NED：North-East-Down，北-东-地。
+ ENU：East-North-Up，东-北-上。
+ Body：机体坐标系。

假设某个消息中定义：

```
float32 velocity_x # [m/s] [@frame NED] North velocity
float32 velocity_y # [m/s] [@frame NED] East velocity
float32 velocity_z # [m/s] [@frame NED] Down velocity
```

这就明确告诉使用者：三个速度分量属于 NED 坐标系，而不是机体坐标系。

这一点对你的 PX4 控制开发尤其重要，因为控制器、状态估计器和外部控制模块之间经常需要传递位置、速度、姿态等数据。





### **常量（Constants）**

常量的基本格式：

```
数据类型 常量名称 = 常量值 # 常量说明
```

例如：

```
int8 SOURCE_DISABLED = -1 # Disabled
int8 SOURCE_SENSOR_1 = 1 # Sensor 1
int8 SOURCE_SENSOR_2 = 2 # Sensor 2
```

与字段注释不同，常量不需要单位、范围等元数据，只需要说明它代表什么。

>  **常量与字段如何关联？**
>
> 结合前面的例子：
>
> ```msg
> int8 airspeed_source # [@enum SOURCE] Source of currently published airspeed values
> 
> int8 SOURCE_DISABLED = -1 # Disabled
> int8 SOURCE_GROUND_MINUS_WIND = 0 # Ground speed minus wind
> int8 SOURCE_SENSOR_1 = 1 # Sensor 1
> ```
>
> 这里有两个层次：
>
> + `airspeed_source` 是真正存储在消息结构体中的字段。
> + `SOURCE_DISABLED`、`SOURCE_SENSOR_1` 等是用于描述字段取值含义的常量。
>
> `[@enum SOURCE]` 将两者联系起来。
>
> 官方建议：具有相同名称前缀的常量应当放在对应字段之后，作为一组枚举值进行组织。

**常量定义决定是否存在这些常量；**`@enum` **决定文档工具如何将这些常量与字段关联起来。**

#### 标准化常量

```msg
ORB_QUEUE_LENGTH
MESSAGE_VERSION
```

它们具有统一约定，因此不要求额外编写常量说明。

例如：

```
uint32 MESSAGE_VERSION = 1
```

这里不需要再写一段解释 `MESSAGE_VERSION` 是什么的注释。





### **一个消息定义多个 Topic**

官方示例：

```
# TOPICS vehicle_global_position vehicle_global_position_groundtruth external_ins_global_position
# TOPICS estimator_global_position
# TOPICS aux_global_position
```

这里的 `# TOPICS` 用于指定一个消息定义对应的多个 Topic 名称。表示这两个 Topic 使用同一份消息结构定义。

因此，它们的数据字段布局相同，但 Topic 名称不同。


### 注释标记作用

| 注释标记         | 作用                          | 是否自动约束运行时数据 |
| ---------------- | ----------------------------- | ---------------------- |
| `[m/s]`          | 说明字段单位                  | 否                     |
| `[@enum SOURCE]` | 说明字段对应的枚举常量组      | 否                     |
| `[@range 0, 1]`  | 说明字段允许范围              | 否                     |
| `[@invalid NaN]` | 说明无效值约定                | 否                     |
| `[@frame NED]`   | 说明坐标系                    | 否                     |
| `# TOPICS`       | 指定消息定义对应的 Topic 名称 | 参与消息生成           |

> **uORB 的** `.msg` **文件不仅是数据结构定义文件，也是消息接口的文档。**
>
> 其中一部分内容会参与代码生成，例如字段类型、字段名称、常量和 `# TOPICS`；另一部分内容主要用于描述接口语义，例如单位、范围、坐标系和无效值约定。







## uORB Publication/Subscription Graph

官网提供了一个uORB发布/订阅图，用于显示各模块之间的通信情况。该图基于直接从源代码中提取的信息生成。使用说明如下所示。

[uORB Publication/Subscription Graph]: https://docs.px4.io/main/en/middleware/uorb_graph#graph-properties







### uORB Message Reference

**uORB Message Reference**：展示 PX4 源码中已经定义的 uORB 消息，以及每条消息的用途、字段、数据类型、单位、枚举和版本信息。

这个页面是从 PX4 源码自动生成的，不是人工逐条维护的消息列表。它列出了 PX4 中可用的 uORB 消息，其中部分消息还会通过 PX4-ROS 2 Bridge 共享。

| 类型         | 仓库路径                         | 作用                           |
| ------------ | -------------------------------- | ------------------------------ |
| 原始消息定义 | `msg/*.msg`                      | 开发者维护的消息定义           |
| 文档生成脚本 | `Tools/msg/generate_msg_docs.py` | 解析 `.msg` 并生成 Markdown    |
| 生成后的文档 | `build/msg_docs/*.md`            | 每条消息对应一份 Markdown 文档 |

**生成后的文档文件**：供 VitePress 等文档系统展示的 Markdown 文件。

核心脚本：

```
Tools/msg/generate_msg_docs.py
```

它的工作过程可以概括为：

1. 遍历 `msg/` 及其子目录，查找 `.msg` 文件。
2. 解析消息名称、短描述和长描述。
3. 解析字段、字段类型、单位、元数据。
4. 解析常量和枚举。
5. 解析 `# TOPICS`。
6. 将解析结果组织成 Markdown。
7. 为每条消息生成独立的 `.md` 文件。
8. 生成整个 Message Reference 的 `index.md`。

这些逻辑都可以在脚本的 `UORBMessage` 类、`markdown_out()` 方法以及主程序入口中找到。

### **本地生成这些文档**

PX4 已经在根目录的 `Makefile` 中定义了一个专门的目标：

```
# Generate reference documentation for uORB messages

.PHONY: msg_docs

msg_docs:
    $(call colorecho,'Generating uORB message reference docs')
    @mkdir -p build/msg_docs
    @./Tools/msg/generate_msg_docs.py -d build/msg_docs
```

因此，不需要自己手动运行 Python 脚本。

在 WSL 中进入 PX4 仓库根目录，执行：

```
make msg_docs
```

这条命令实际上完成两件事：

```
mkdir -p build/msg_docs

./Tools/msg/generate_msg_docs.py -d build/msg_docs
```

官方 Makefile 中就是这样定义的。

生成后：

```
# 查看生成的消息文档
ls build/msg_docs/

# 查看消息索引
cat build/msg_docs/index.md

# 查看 VehicleStatus 文档
cat build/msg_docs/VehicleStatus.md
```

生成的 Markdown 内容与你在官方网页上看到的结构非常接近。