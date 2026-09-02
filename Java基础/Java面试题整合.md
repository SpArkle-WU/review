# Java 面试题大全（2026 深度图解版）

> 说明：本面试题覆盖 Java 全技术栈核心考点，对 JVM 内存模型、HashMap 底层树结构、MySQL B+ 树索引、Spring 循环依赖等高阶知识点做了原理解析与结构化图解，新增 JDK 21 新特性、场景化深挖、线上故障排查、MVCC、缓存一致性及 AI 工程化等前沿内容，适配初中高级 Java 开发面试场景。

---

## 一、Java 基础核心

### 1. Java 基本数据类型有哪些？默认值是什么？

Java 数据类型分为 **基本数据类型** 和 **引用数据类型** 两大类。

**8 种基本数据类型：**

| 类型       | 关键字  | 占用字节 | 默认值        | 取值范围       |
| :--------- | :------ | :------- | :------------ | :------------- |
| 字节型     | byte    | 1        | 0             | -128 ~ 127     |
| 短整型     | short   | 2        | 0             | -32768 ~ 32767 |
| 整型       | int     | 4        | 0             | -2^31 ~ 2^31-1 |
| 长整型     | long    | 8        | 0L            | -2^63 ~ 2^63-1 |
| 单精度浮点 | float   | 4        | 0.0f          | 科学计数法表示 |
| 双精度浮点 | double  | 8        | 0.0d          | 精度高于 float |
| 字符型     | char    | 2        | '\u0000' (空) | 0 ~ 65535      |
| 布尔型     | boolean | 1        | false         | true / false   |

**引用数据类型**：类、接口、数组、枚举等，默认值为 `null`。

---

### 2. `&` 和 `&&` 的区别

- **`&&`（短路与）**：左侧为 `false` 时，右侧不再执行，直接返回 `false`，效率更高。
- **`&`（逻辑与 / 按位与）**：
  - 逻辑运算时，两侧都会执行。
  - 位运算时，对两个整数按二进制位进行与运算。

> 布尔判断推荐 `&&`。

---

### 3. 重载（Overload）和重写（Override）的区别？底层原理是什么？

| 对比项     | 方法重载 Overload          | 方法重写 Override                    |
| :--------- | :------------------------- | :----------------------------------- |
| 发生位置   | 同一个类中                 | 子类继承父类 / 实现接口时            |
| 方法名     | 必须一致                   | 必须一致                             |
| 参数列表   | 必须不同（个数/类型/顺序） | 必须完全一致                         |
| 返回值     | 无要求                     | 必须与父类一致或是其子类（协变返回） |
| 访问修饰符 | 无要求                     | 不能比父类更严格                     |
| 抛出异常   | 无要求                     | 不能抛出比父类更宽泛的异常           |
| 多态类型   | 编译期多态（静态分派）     | 运行期多态（动态分派）               |

**底层原理**：
- **重载**：编译器根据方法签名（方法名+参数列表）在编译期确定调用。
- **重写**：运行期 JVM 根据对象实际类型，通过**虚方法表（vtable）**查找实现，动态分派。

---

### 4. 构造器 Constructor 是否可被重写？

**不能重写，但可以重载**。
- 构造器名必须与类名相同，子类类名不同，不满足重写前提。
- 同一个类可定义多个参数列表不同的构造器（重载）。
- 子类构造器默认调用父类无参构造器 `super()`。

---

### 5. `==` 与 `equals()` 的区别

- **`==` 是运算符**：
  - 基本类型：比较数值是否相等。
  - 引用类型：比较内存地址（是否为同一对象）。
- **`equals()` 是方法**：
  - 未重写（Object 原生）：等价于 `==`。
  - 重写后（如 String、Integer）：比较对象**内容/属性值**。

---

### 6. 为什么重写 `equals()` 时必须重写 `hashCode()`？

Java 规范约定，保证哈希表（HashMap、HashSet 等）正常工作：
1. 若 `equals()` 相等，则 `hashCode()` 必须相等。
2. 哈希表先通过 `hashCode()` 定位桶，再用 `equals()` 比较。
3. 只重写 `equals()` 会导致逻辑相等的对象哈希值不同，存到不同桶，出现重复或查找失败。

---

### 7. String 为什么是不可变的？底层如何实现？

四层设计保证：
1. **类被 `final` 修饰**，不可继承。
2. **存储数组 `byte[]` 被 `private final` 修饰**，引用不可变。
3. **不提供修改内部数据的公共方法**，`replace`、`substring` 返回新对象。
4. **构造器防御性拷贝**，传入外部数组会复制一份。

> 好处：常量池复用、线程安全、哈希值可缓存。

---

### 8. String、StringBuffer、StringBuilder 的区别

| 特性     | String               | StringBuffer                | StringBuilder  |
| :------- | :------------------- | :-------------------------- | :------------- |
| 可变性   | 不可变               | 可变                        | 可变           |
| 线程安全 | 安全（天然）         | 安全（方法加 synchronized） | 不安全         |
| 性能     | 最低（频繁创建对象） | 中等（同步开销）            | 最高（无同步） |
| 适用场景 | 少量操作、常量       | 多线程拼接                  | 单线程大量拼接 |

> 循环内拼接必须用 `StringBuilder`。

---

### 9. 接口和抽象类的区别

| 特性     | 抽象类                   | 接口                                         |
| :------- | :----------------------- | :------------------------------------------- |
| 构造器   | 可以有                   | 不能有                                       |
| 成员变量 | 普通变量、静态变量、常量 | 只能是 `public static final` 常量            |
| 方法实现 | 抽象方法 + 普通方法      | Java8 前只有抽象；Java8+ 支持 default/static |
| 继承方式 | 单继承                   | 多实现、多继承（接口间）                     |
| 设计目的 | 代码复用、模板方法       | 定义行为规范、解耦                           |

---

### 10. final、finally、finalize 的区别

- **final**：修饰符。类不可继承、变量不可改（引用地址）、方法不可重写。
- **finally**：异常处理。`try-catch` 后无论是否异常都执行（除非 JVM 退出），常用于释放资源。
- **finalize**：`Object` 方法，GC 回收前调用。JDK9 废弃，不推荐。

---

### 11. 深拷贝和浅拷贝的区别

- **浅拷贝**：复制对象本身，引用类型字段只复制地址，新旧对象共享引用数据。`Object.clone()` 默认浅拷贝。
- **深拷贝**：递归复制所有引用类型字段指向的对象，新旧对象完全独立。实现方式：重写 `clone()`、序列化反序列化、拷贝构造器。

---

## 二、Java 集合框架

### 1. List、Set、Map 三者的区别

- **List**：有序、可重复，有索引。实现：ArrayList、LinkedList。
- **Set**：无序、不可重复，无索引。实现：HashSet、TreeSet。
- **Map**：键值对，Key 唯一，Value 可重复。实现：HashMap、TreeMap。

---

### 2. ArrayList 和 LinkedList 的区别

| 对比项   | ArrayList            | LinkedList                 |
| :------- | :------------------- | :------------------------- |
| 底层结构 | 动态数组             | 双向链表                   |
| 随机访问 | O(1)                 | O(n)                       |
| 头尾增删 | 尾部 O(1)，中间 O(n) | 头尾 O(1)，中间 O(n)       |
| 内存占用 | 预留容量，可能浪费   | 每个节点存前后指针，占用多 |
| 适用场景 | 频繁随机查询         | 频繁头尾插入删除           |

---

### 3. ArrayList 扩容机制（底层原理）

1. **初始容量**：无参构造时容量为 0，**首次添加时初始化为 10**（懒加载）。
2. **扩容触发**：`size + 1 > 数组长度` 时触发。
3. **扩容规则**：新容量 = 旧容量 + 旧容量 >> 1（即 **1.5 倍**）。
4. **扩容实现**：`Arrays.copyOf()` 创建新数组并拷贝。

> 优化：预知数据量时用 `ensureCapacity()` 预分配，减少扩容次数。

---

### 4. HashMap 底层实现原理（深度图解版）

#### 4.1 整体结构（JDK 1.8）

**数组 + 链表 + 红黑树**。通过哈希表快速查找，链表/红黑树解决冲突。

**结构示意图**：
```
桶数组 (Node<K,V>[] table)
 [0] → 节点1 → 节点2 → 红黑树节点
 [1] → null
 [2] → 节点A → 节点B → 节点C (链表)
 ...
 [n-1] → 节点X
```

- **数组**：通过哈希值定位下标，查询 O(1)。
- **链表**：哈希冲突时挂载，JDK1.8 采用**尾插法**。
- **红黑树**：链表长度超阈值（≥8）且数组长度≥64 时树化，查询 O(log n)。

#### 4.2 哈希计算与扰动函数

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```
- 高 16 位与低 16 位异或，让高位参与下标计算，降低碰撞。

#### 4.3 put 执行完整流程（JDK1.8）

1. 计算 key 的哈希值（扰动）。
2. `hash & (length-1)` 定位数组下标。
3. 若桶为空，直接放入。
4. 若桶不为空：
   - 比较 key，相同则覆盖 value。
   - 不同则追加到链表尾部。
5. 插入后判断是否树化。
6. 元素总数 > 阈值（容量 × 0.75）则扩容 2 倍。

#### 4.4 链表与红黑树的转换逻辑

- **树化条件**：链表长度 > 8 **且** 数组长度 ≥ 64。若数组长度不足 64，优先扩容。
- **退化条件**：红黑树节点数 ≤ 6 时退化为链表。
- **阈值设计**：泊松分布，链表长度为 8 的概率极低（千万分之一）。退化阈值 6 避免频繁转换。

#### 4.5 红黑树在 HashMap 中的实现

- 红黑树节点 `TreeNode` 保留 `prev/next` 指针，支持链表遍历。
- 插入/删除后通过**左旋、右旋、变色**维持平衡。

#### 4.6 为什么选红黑树而不是 AVL 树？

| 对比项   | 红黑树（近似平衡）  | AVL 树（严格平衡） |
| :------- | :------------------ | :----------------- |
| 平衡标准 | 黑高一致            | 左右子树高度差 ≤ 1 |
| 插入删除 | 最多 3 次旋转       | 旋转次数多，开销大 |
| 查询性能 | 略低但足够好        | 最高               |
| 适用场景 | 增删频繁（HashMap） | 查询远多于增删     |

HashMap 增删查都频繁，红黑树是折中最佳。

#### 4.7 扩容时树的拆分逻辑

扩容后，节点重新哈希到原下标 `i` 或 `i + oldCap`。红黑树按高低位拆分，拆分后若节点数 ≤ 6 则退化为链表。

---

### 5. ConcurrentHashMap 底层实现原理

- **JDK 1.7**：**分段锁（Segment）**，16 段，每段一把锁。
- **JDK 1.8**：**CAS + synchronized** 锁桶头节点，锁粒度更细。
  - 空桶时 CAS 插入。
  - 非空桶时 `synchronized` 锁头节点。
- 不允许 null 键/值。
- 迭代器弱一致性，不抛并发修改异常。

---

## 三、JVM 虚拟机（深度原理+图解）

### 1. JVM 运行时数据区域（内存分区图解）

**内存分区示意图**：
```
┌─────────────────────────────────────────────────────┐
│              JVM 运行时内存                          │
├───────────────┬─────────────────────────────────────┤
│  线程私有     │  线程共享                           │
│ ┌───────────┐ │ ┌───────────────────────────────┐  │
│ │程序计数器  │ │ │         堆 (Heap)             │  │
│ │(PC寄存器) │ │ │  新生代 | 老年代              │  │
│ └───────────┘ │ │  Eden S0 S1 | Old            │  │
│ ┌───────────┐ │ └───────────────────────────────┘  │
│ │虚拟机栈    │ │ ┌───────────────────────────────┐  │
│ │(栈帧)      │ │ │      方法区 (元空间)          │  │
│ │局部变量表  │ │ │ 类信息、常量、静态变量        │  │
│ │操作数栈    │ │ │  运行时常量池                 │  │
│ └───────────┘ │ └───────────────────────────────┘  │
│ ┌───────────┐ │                                    │
│ │本地方法栈  │ │                                    │
│ └───────────┘ │                                    │
└───────────────┴─────────────────────────────────────┘
```

#### 线程私有区域
1. **程序计数器**：记录当前线程执行地址，唯一不会 OOM。
2. **Java 虚拟机栈**：每个方法一个栈帧，含局部变量表、操作数栈、动态链接、返回地址。可能 `StackOverflowError` / OOM。
3. **本地方法栈**：为 native 方法服务。

#### 线程共享区域
1. **堆**：存储对象实例和数组，GC 主要区域，分新生代（Eden+S0+S1）和老年代。
2. **方法区**：存储类信息、常量、静态变量、JIT 编译代码。JDK8 后改为**元空间（Metaspace）**，使用本地内存。

---

### 2. 对象的创建过程

1. **类加载检查**：类未加载则先加载。
2. **分配内存**：指针碰撞（内存规整）或空闲列表（碎片化）。
3. **初始化零值**：属性设为默认值。
4. **设置对象头**：哈希码、GC 年龄、锁状态、类型指针。
5. **执行构造方法**：`<init>` 初始化。

---

### 3. 如何判断对象是否死亡？

- **引用计数法**：循环引用问题，JVM 未采用。
- **可达性分析算法**：从 **GC Roots** 向下搜索，不可达则死亡。GC Roots 包括：虚拟机栈引用、静态变量/常量引用、JNI 引用等。

---

### 4. 常见垃圾回收算法

1. **标记-清除**：标记存活 → 清除未标记。缺点：碎片。
2. **复制算法**：分两块，存活复制到另一块。缺点：利用率 50%。用于新生代（Eden:S0:S1 = 8:1:1）。
3. **标记-整理**：标记存活 → 移动整理 → 清理边界。用于老年代。
4. **分代收集**：新生代复制，老年代标记-整理/标记-清除。

---

### 5. 类加载的过程

1. **加载**：获取字节码，生成 Class 对象。
2. **验证**：校验格式、语义、字节码、符号引用。
3. **准备**：为静态变量分配内存，设置默认零值。
4. **解析**：符号引用替换为直接引用。
5. **初始化**：执行静态代码块和静态变量赋值（`<clinit>`）。

---

### 6. 双亲委派模型

- **工作流程**：类加载请求先委派给父加载器，父加载器无法加载才自己尝试。
- **层级**：Bootstrap（核心库）→ Extension（扩展库）→ Application（classpath）→ 自定义。
- **好处**：避免重复加载，防止核心 API 被篡改。

---

## 三（增补）、JVM 垃圾收集器详解

> 垃圾收集器（GC）是 JVM 内存管理的核心实现，不同收集器针对不同场景优化。以下基于 JDK 8~17 主流收集器展开。

### 1. 垃圾收集器分类概览

| 收集器名称            | 所属代           | 算法            | 并发/并行 | 适用场景                 |
| :-------------------- | :--------------- | :-------------- | :-------- | :----------------------- |
| **Serial**            | 新生代           | 复制            | 串行      | 单核、客户端、内存小     |
| **ParNew**            | 新生代           | 复制            | 并行      | 配合 CMS 使用            |
| **Parallel Scavenge** | 新生代           | 复制            | 并行      | 高吞吐量、后台计算       |
| **Serial Old**        | 老年代           | 标记-整理       | 串行      | 单核、备选方案           |
| **Parallel Old**      | 老年代           | 标记-整理       | 并行      | 高吞吐量                 |
| **CMS**               | 老年代           | 标记-清除       | 并发      | 低延迟、Web 应用         |
| **G1**                | 全代（逻辑分代） | 复制+标记-整理  | 并发+并行 | 大堆、低延迟平衡         |
| **ZGC**               | 全代             | 染色指针+读屏障 | 并发      | 超低延迟、大堆（JDK11+） |
| **Shenandoah**        | 全代             | 并发压缩        | 并发      | 低延迟（OpenJDK 专用）   |

---

### 2. 新生代收集器详解

#### 2.1 Serial（串行收集器）
- **单线程**，GC 时会停止所有用户线程（Stop-The-World, STW）。
- **算法**：复制算法。
- **适用**：单核 CPU、客户端模式、内存较小（百 MB 内）。
- **参数**：`-XX:+UseSerialGC`。

#### 2.2 ParNew（并行收集器）
- **Serial 的多线程版本**，并行执行新生代 GC。
- **算法**：复制。
- **适用**：配合老年代 CMS 使用，多核环境。
- **参数**：`-XX:+UseParNewGC`。

#### 2.3 Parallel Scavenge（吞吐量优先收集器）
- **并行**，关注吞吐量（CPU 用于用户代码的时间比例）。
- 可自适应调节（`-XX:+UseAdaptiveSizePolicy`）。
- **算法**：复制。
- **适用**：后台计算、大数据处理等不要求低延迟的场景。
- **参数**：`-XX:+UseParallelGC`。

---

### 3. 老年代收集器详解

#### 3.1 Serial Old（串行老年代）
- **串行**，标记-整理算法。
- 作为 CMS 失败时的后备收集器。
- **参数**：`-XX:+UseSerialOldGC`。

#### 3.2 Parallel Old（并行老年代）
- **并行**，标记-整理算法。
- 与 Parallel Scavenge 组合，实现高吞吐量。
- **参数**：`-XX:+UseParallelOldGC`。

#### 3.3 CMS（Concurrent Mark Sweep，并发标记清除）
- **目标**：获取最短回收停顿时间（低延迟）。
- **算法**：标记-清除（产生碎片）。
- **工作阶段**：
  1. **初始标记**（STW，快速标记 GC Roots 直接可达对象）。
  2. **并发标记**（与用户线程并发，标记所有可达对象）。
  3. **重新标记**（STW，修正并发标记期间变化的对象）。
  4. **并发清除**（清除不可达对象，并发）。
- **缺点**：
  - 占用 CPU 资源（并发阶段）。
  - 无法处理“浮动垃圾”（并发清除时新产生的垃圾，留待下次）。
  - 碎片化，可能触发 Full GC（退化为 Serial Old）。
- **参数**：`-XX:+UseConcMarkSweepGC`。JDK9 后已废弃，JDK14 移除。

---

### 4. G1 收集器（Garbage-First）

#### 4.1 设计思想
- **全代收集**，逻辑上仍分代，物理上不连续（将堆划分为多个大小相等的 **Region**）。
- 优先回收垃圾最多的 Region（Garbage-First 名称由来）。
- 可预测的停顿时间模型（用户可指定期望停顿时间，如 `-XX:MaxGCPauseMillis=200`）。

#### 4.2 核心特点
- **并发 + 并行**。
- **算法**：整体基于复制（Region 间复制存活对象），无碎片。
- **不依赖连续内存**，适合大堆（>4GB）。

#### 4.3 工作步骤（典型 Young GC 和 Mixed GC）
1. **年轻代 GC**（STW）：Eden 区存活对象复制到 Survivor 或晋升老年代。
2. **并发标记**（并发）：扫描堆中对象，标记存活。
3. **最终标记**（STW）：处理并发标记遗留。
4. **筛选回收**（STW）：根据回收价值排序，优先回收高价值 Region。

#### 4.4 适用场景
- 堆内存 4GB~64GB（甚至更大）。
- 应用需要平衡吞吐量和延迟（低停顿，但吞吐量略低于 Parallel）。
- JDK9+ 默认收集器。

#### 4.5 参数
- `-XX:+UseG1GC`
- `-XX:MaxGCPauseMillis`（默认 200ms）
- `-XX:G1HeapRegionSize`（Region 大小，默认为堆的 1/2048）

---

### 5. ZGC（Z Garbage Collector）

#### 5.1 设计目标
- **超低延迟**，停顿时间 < 1ms（甚至 < 0.5ms），且不随堆大小增长（可支持 TB 级堆）。
- JDK11 引入（实验），JDK15 正式产品化。

#### 5.2 核心技术
- **染色指针（Colored Pointers）**：利用指针中的空闲位记录对象状态（标记、转移等），无需额外内存。
- **读屏障（Load Barrier）**：在对象引用读取时介入，保证并发转移时访问到正确对象。
- 所有阶段（除初始标记、最终标记）几乎都是并发执行，STW 极短。

#### 5.3 适用场景
- 超大堆（几十 GB ~ TB 级）。
- 对延迟极度敏感的金融、实时系统。
- 参数：`-XX:+UseZGC`（需解锁实验性参数）。

---

### 6. 收集器对比总结

| 收集器     | 吞吐量 | 延迟（STW）      | 内存占用 | 适用堆大小 | 碎片       |
| :--------- | :----- | :--------------- | :------- | :--------- | :--------- |
| Serial     | 低     | 高（STW长）      | 低       | < 1GB      | 复制无碎片 |
| Parallel   | **高** | 中等             | 中       | 1~8GB      | 复制无碎片 |
| CMS        | 中等   | 低（但不可预测） | 高       | 2~8GB      | 严重碎片   |
| G1         | 中高   | 低（可预测）     | 较高     | 4~64GB     | 几乎无碎片 |
| ZGC        | 中等   | **极低**         | 高       | TB 级      | 无碎片     |
| Shenandoah | 中等   | 极低             | 高       | 大堆       | 无碎片     |

**选择建议**：
- **响应优先、低延迟**：G1（JDK8+）或 ZGC（JDK11+）。
- **吞吐量优先**：Parallel Scavenge + Parallel Old（JDK8 默认）。
- **单核/小内存**：Serial。
- **大堆（>64GB）**：ZGC 或 Shenandoah。

---

### 7. 常用 GC 参数速查

| 参数                        | 含义                             |
| :-------------------------- | :------------------------------- |
| `-XX:+UseSerialGC`          | Serial + Serial Old              |
| `-XX:+UseParNewGC`          | ParNew + Serial Old              |
| `-XX:+UseParallelGC`        | Parallel Scavenge + Parallel Old |
| `-XX:+UseParallelOldGC`     | 同上（显式指定）                 |
| `-XX:+UseConcMarkSweepGC`   | ParNew + CMS + Serial Old 后备   |
| `-XX:+UseG1GC`              | G1（JDK9+ 默认）                 |
| `-XX:+UseZGC`               | ZGC（需解锁，JDK11+）            |
| `-XX:MaxGCPauseMillis=<n>`  | 期望最大停顿时间（G1）           |
| `-XX:G1HeapRegionSize=<n>`  | G1 Region 大小                   |
| `-XX:ParallelGCThreads=<n>` | 并行 GC 线程数                   |
| `-XX:ConcGCThreads=<n>`     | 并发 GC 线程数                   |
| `-XX:+PrintGCDetails`       | 打印 GC 详细日志                 |
| `-Xlog:gc*` (JDK9+)         | 统一日志记录                     |

---

## 四、Java 并发编程

### 1. 线程有哪几种基本状态？

Java 线程 6 种状态（`Thread.State`）：
1. **NEW**：新建，未 `start()`。
2. **RUNNABLE**：可运行（就绪/运行中）。
3. **BLOCKED**：阻塞，等待 synchronized 锁。
4. **WAITING**：无限等待，需 `notify()`/`join()` 唤醒。
5. **TIMED_WAITING**：计时等待，超时自动返回。
6. **TERMINATED**：终止。

---

### 2. sleep() 和 wait() 的区别

| 对比项   | sleep()         | wait()                      |
| :------- | :-------------- | :-------------------------- |
| 所属类   | Thread 静态方法 | Object 实例方法             |
| 锁释放   | 不释放锁        | 释放锁                      |
| 唤醒方式 | 时间到自动唤醒  | 需 `notify()`/`notifyAll()` |
| 使用位置 | 任意位置        | 必须在同步块/方法内         |

---

### 3. 线程死锁

**定义**：多线程互相持有对方所需资源且不释放，导致永久阻塞。
**四个必要条件**：互斥、请求与保持、不可剥夺、循环等待。
**避免**：一次性申请所有资源、申请失败释放已有、固定顺序申请。

---

### 4. synchronized 关键字的底层原理

基于对象监视器（Monitor）。
- 方法：`ACC_SYNCHRONIZED` 标志。
- 代码块：`monitorenter` / `monitorexit` 指令。
- **锁升级**：无锁 → 偏向锁 → 轻量级锁 → 重量级锁（JDK1.6+）。

---

### 5. volatile 关键字的作用和原理

- **保证可见性**：修改后刷新主存，读时从主存取。
- **禁止指令重排序**：通过内存屏障。
- **不保证原子性**。

---

### 6. 线程池的核心参数和工作原理

**7 个核心参数**：`corePoolSize`, `maximumPoolSize`, `keepAliveTime`, `unit`, `workQueue`, `threadFactory`, `handler`。

**工作流程**：
1. 新任务 → 核心线程。
2. 核心满 → 进队列。
3. 队列满 → 非核心线程。
4. 最大线程满 → 拒绝策略。

**拒绝策略**：AbortPolicy（抛异常）、CallerRunsPolicy（调用者执行）、DiscardPolicy（丢弃）、DiscardOldestPolicy（丢弃最老）。

---

## 五、Java Web 基础

### 1. Servlet 生命周期

1. 实例化（第一次请求）
2. 初始化 `init()`（一次）
3. 服务 `service()` → `doGet`/`doPost`（每次请求）
4. 销毁 `destroy()`（服务器关闭时）

---

### 2. 请求转发（Forward）和重定向（Redirect）的区别

| 对比项       | 请求转发     | 重定向   |
| :----------- | :----------- | :------- |
| 发生位置     | 服务器内部   | 浏览器端 |
| 请求次数     | 1 次         | 2 次     |
| 地址栏       | 不变         | 变       |
| 数据共享     | 共享 request | 不共享   |
| 访问 WEB-INF | 可以         | 不可以   |
| 性能         | 更高         | 更低     |

---

### 3. Cookie 和 Session 的区别

| 对比项   | Cookie     | Session            |
| :------- | :--------- | :----------------- |
| 存储位置 | 浏览器端   | 服务器端           |
| 数据类型 | 只能字符串 | 任意对象           |
| 大小限制 | ~4KB       | 无严格限制         |
| 安全性   | 较低       | 较高               |
| 生命周期 | 可设置过期 | 会话（默认30分钟） |

---

## 六、MyBatis 框架

### 1. `#{}` 和 `${}` 的区别

- **`#{}`**：预编译，`PreparedStatement` 占位符，防 SQL 注入。用于传值。
- **`${}`**：字符串拼接，有 SQL 注入风险。用于表名、列名、排序字段。

---

### 2. MyBatis 一级缓存和二级缓存

- **一级缓存（SqlSession 级）**：默认开启，同会话内相同查询复用。增删改或关闭会话清空。
- **二级缓存（Mapper 级）**：需手动开启，同 namespace 下多会话共享。增删改清空对应缓存。

---

### 3. MyBatis 动态 SQL 常用标签

- `<if>`、`<where>`、`<set>`、`<foreach>`、`<choose>/<when>/<otherwise>`。

---

## 七、Spring 核心框架（深度原理）

### 1. IOC 和 DI

- **IOC（控制反转）**：对象创建、依赖管理控制权交给容器。
- **DI（依赖注入）**：IOC 的具体实现，运行时注入依赖。
- 三种注入：构造器（推荐）、Setter、字段（`@Autowired`）。

---

### 2. Bean 的生命周期

1. 实例化（构造方法）
2. 依赖注入
3. BeanPostProcessor 前置
4. 初始化（`@PostConstruct` / init-method）
5. BeanPostProcessor 后置（AOP 代理）
6. 正常使用
7. 销毁（`@PreDestroy` / destroy-method）

---

### 3. AOP 面向切面编程

**核心术语**：切面（Aspect）、切点（Pointcut）、通知（Advice）、织入（Weaving）。

**五种通知**：`@Before`, `@Around`, `@AfterReturning`, `@AfterThrowing`, `@After`。

**底层动态代理**：
- JDK 动态代理：目标类需实现接口。
- CGLIB 动态代理：通过子类实现，无需接口。不能代理 final 类/方法。

---

### 4. Spring 循环依赖底层原理（深度图解）

#### 4.1 什么是循环依赖
A 依赖 B，B 依赖 A。

#### 4.2 Spring 解决前提
- 单例 Bean
- setter/字段注入（构造器注入无法解决）

#### 4.3 三级缓存机制

| 缓存层级 | 名称                  | 存储内容                   | 作用             |
| :------- | :-------------------- | :------------------------- | :--------------- |
| 一级     | singletonObjects      | 完整初始化 Bean            | 成品             |
| 二级     | earlySingletonObjects | 实例化但未初始化（半成品） | 提前暴露原始对象 |
| 三级     | singletonFactories    | ObjectFactory（对象工厂）  | 延迟生成代理对象 |

#### 4.4 完整解决流程（图解）
```
创建A → 实例化A → 放入三级缓存 → 注入B
                ↓
          发现B不存在 → 创建B → 实例化B → 放入三级缓存 → 注入A
                                                          ↓
                                         从三级缓存取A工厂 → 生成早期引用（可能代理）
                                         放入二级缓存，删除三级缓存
                                                          ↓
                                    B初始化完成 → 放入一级缓存 → 返回给A
                ↓
A 获取完整B → 初始化完成 → 从二级缓存移入一级缓存
```

#### 4.5 为什么需要三级缓存？
为了延迟生成 AOP 代理对象——只有发生循环依赖时才提前生成，否则在初始化后通过 BeanPostProcessor 正常生成，符合生命周期设计。

#### 4.6 无法解决的循环依赖
- 原型（prototype）Bean
- 构造器注入（可通过 `@Lazy` 绕过）
- 多例、异步等非单例场景

---

### 5. Spring 事务的传播行为和隔离级别

**7 种传播行为**（核心掌握 3 种）：
- `REQUIRED`（默认）：有事务加入，无则新建。
- `REQUIRES_NEW`：挂起当前，新建独立事务。
- `SUPPORTS`：有则加入，无则非事务。
- `MANDATORY`、`NOT_SUPPORTED`、`NEVER`、`NESTED`。

**4 种隔离级别**：

| 隔离级别                     | 脏读 | 不可重复读 | 幻读 |
| :--------------------------- | :--: | :--------: | :--: |
| 读未提交（READ_UNCOMMITTED） |  ✅   |     ✅      |  ✅   |
| 读已提交（READ_COMMITTED）   |  ❌   |     ✅      |  ✅   |
| 可重复读（REPEATABLE_READ）  |  ❌   |     ❌      |  ✅   |
| 串行化（SERIALIZABLE）       |  ❌   |     ❌      |  ❌   |

---

## 八、Spring MVC

### 1. Spring MVC 完整执行流程

1. 请求 → **DispatcherServlet**。
2. 调用 **HandlerMapping**，返回处理器执行链（含拦截器）。
3. 找到 **HandlerAdapter**。
4. 执行拦截器 `preHandle`。
5. HandlerAdapter 调用 **Controller**，返回 ModelAndView。
6. 执行拦截器 `postHandle`。
7. **ViewResolver** 解析视图。
8. 渲染视图（数据填充）。
9. 执行拦截器 `afterCompletion`，返回响应。

**简图**：
```
请求 → DispatcherServlet → HandlerMapping → HandlerAdapter → Controller
                                                              ↓
响应 ← 视图渲染 ← ViewResolver ← ModelAndView ← 拦截器后置
```

---

### 2. 常用注解

- `@Controller` / `@RestController`（含 `@ResponseBody`）
- `@RequestMapping` / `@GetMapping` / `@PostMapping`
- `@RequestParam`、`@PathVariable`、`@RequestBody`、`@ResponseBody`
- `@ControllerAdvice` + `@ExceptionHandler`（全局异常）

---

## 九、Spring Boot

### 1. Spring Boot 自动装配原理

**核心**：`@SpringBootApplication` → `@EnableAutoConfiguration` → 读取 `META-INF/spring/...AutoConfiguration.imports` 文件，结合 `@Conditional` 条件注解按需创建 Bean。

**6 步流程**：
1. 启动类标注 `@SpringBootApplication`。
2. `@EnableAutoConfiguration` 导入 `AutoConfigurationImportSelector`。
3. 读取自动配置类清单。
4. 条件注解判断是否生效。
5. 生效的配置类通过 `@Bean` 注册对象。
6. 开发者直接 `@Autowired` 使用。

**常用条件注解**：`@ConditionalOnClass`、`@ConditionalOnMissingBean`、`@ConditionalOnProperty`、`@ConditionalOnWebApplication`。

---

### 2. 配置加载优先级（从高到低）

1. 命令行参数
2. Java 系统属性（`-D`）
3. 操作系统环境变量
4. `application-{profile}.yml/properties`
5. `application.yml/properties`（默认）
6. Spring Boot 默认配置

---

## 十、微服务与 Spring Cloud

### 1. 主流微服务技术栈

| 功能     | Spring Cloud Netflix | Spring Cloud Alibaba      |
| :------- | :------------------- | :------------------------ |
| 注册中心 | Eureka               | Nacos                     |
| 配置中心 | Spring Cloud Config  | Nacos                     |
| 熔断降级 | Hystrix              | Sentinel                  |
| 服务调用 | Feign                | OpenFeign                 |
| API 网关 | Zuul                 | Spring Cloud Gateway      |
| 负载均衡 | Ribbon               | Spring Cloud LoadBalancer |

---

### 2. CAP 原则

分布式系统 **C（一致性）、A（可用性）、P（分区容错性）** 三者不可兼得，P 是前提，在 CP 和 AP 间权衡：
- **Eureka**：AP，优先可用性。
- **Zookeeper**：CP，优先一致性。
- **Nacos**：支持 AP/CP 动态切换，默认 AP。

---

### 3. 缓存三大经典问题

| 问题         | 现象                               | 解决方案                                 |
| :----------- | :--------------------------------- | :--------------------------------------- |
| **缓存雪崩** | 大量 Key 同时过期，穿透 DB         | 过期时间加随机偏移、互斥锁、热点永不过期 |
| **缓存穿透** | 查询不存在数据，缓存和 DB 都查不到 | 缓存空值（短过期）、布隆过滤器           |
| **缓存击穿** | 单个热点 Key 失效，大量并发打 DB   | 热点永不过期、分布式互斥锁               |

---

## 十一、Redis 核心原理

### 1. 五大核心数据结构与应用场景

| 数据结构 | 底层实现          | 典型应用场景                    |
| :------- | :---------------- | :------------------------------ |
| String   | 简单动态字符串    | 缓存、计数器、分布式锁、Session |
| Hash     | 哈希表/压缩列表   | 存储对象（用户、商品）          |
| List     | 双向链表/压缩列表 | 消息队列、最新列表、排行榜      |
| Set      | 哈希表            | 去重、共同好友、标签、点赞      |
| ZSet     | 跳表+哈希表       | 排行榜、延时队列、权重排序      |

---

### 2. 持久化机制

- **RDB**：快照（定时生成 .rdb），文件小、恢复快，但可能丢失间隔数据。
- **AOF**：追加写命令，`everysec` 默认，最多丢 1 秒数据，文件大、恢复慢。
- **混合持久化（4.0+）**：AOF 重写时先 RDB 全量，再 AOF 增量，兼顾恢复速度和安全性。

---

### 3. BigKey 问题

- **判定**：String > 10KB，集合元素 > 5000。
- **危害**：网络阻塞、操作阻塞、数据倾斜、删除卡顿。
- **处理**：使用 `UNLINK` 异步删除、拆分 key、压缩数据。

---

## 十二、MySQL 数据库（深度图解版）

### 1. 索引底层：为什么用 B+ 树？

#### 1.1 为什么不用二叉树/红黑树？
- 二叉查找树可能退化为链表，树高 O(n)。
- 红黑树每个节点仅存 1 个键，千万级数据树高约 24，IO 次数多。
- B+ 树多路平衡，树高极低（2~3 层）。

#### 1.2 B 树的局限
非叶子节点也存数据，导致节点存储键少，树高增大，且范围查询需回溯。

#### 1.3 B+ 树结构与优势
```
               [10|20|30]          ← 非叶子（仅索引）
              /    |    \
        [1|5|9] [11|15|19] [21|25|29]  ← 非叶子
          ↓       ↓         ↓
       叶子(数据) → 叶子 → 叶子 → ...  ← 双向链表
```
**优势**：
1. 树高更低（非叶子只存键，一页存更多键，3 层可存约 2000 万数据）。
2. 查询稳定（所有数据在叶子，IO 次数固定）。
3. 范围查询高效（叶子链表遍历，无需回溯）。

---

### 2. 聚簇索引 vs 非聚簇索引（回表原理）

- **聚簇索引（主键）**：叶子节点存整行数据，查询直接拿到数据，无需回表。
- **非聚簇索引（二级索引）**：叶子节点存主键值，查询需先查二级索引再回主键索引取数据，称为**回表**。
- **覆盖索引**：查询字段全在二级索引中，无需回表，性能最优。

---

### 3. 页分裂与页合并

- **页分裂**：数据页写满后插入，会分裂为新页（约一半数据迁移）。自增主键顺序追加，仅最后页分裂，性能好；UUID 随机插入频繁分裂，性能差。
- **页合并**：相邻页数据少时合并，节约空间。
> 推荐自增 ID 主键，减少碎片。

---

### 4. 事务 ACID 特性

- **原子性**：全成功或全回滚。
- **一致性**：约束不被破坏。
- **隔离性**：并发事务互不干扰。
- **持久性**：提交后永久生效。

---

### 5. 数据库三大范式

- **1NF**：列不可再分。
- **2NF**：非主键列完全依赖主键（不能部分依赖）。
- **3NF**：非主键列直接依赖主键（无传递依赖）。

---

## 十三、Linux 与运维

### 1. 文件查看常用命令

| 命令   | 说明                    |
| :----- | :---------------------- |
| `cat`  | 一次性显示全部          |
| `more` | 分页，仅下翻            |
| `less` | 分页，上下翻、搜索      |
| `head` | 前 10 行                |
| `tail` | 后 10 行，`-f` 实时跟踪 |
| `grep` | 搜索关键字行            |

---

### 2. 进程与端口

```bash
ps -ef | grep 进程名
ps aux | grep 进程名
netstat -anp | grep 端口号
lsof -i:端口号
ss -tlnp | grep 端口号
kill -9 PID
```

---

### 3. 系统资源查看

```bash
free -h        # 内存
top            # CPU/进程
df -h          # 磁盘
```

---

## 十四、算法与数据结构（手写实现专区）

### 1. 十大排序算法核心对比

| 排序算法 | 平均时间复杂度 | 最坏时间复杂度 | 空间复杂度 | 稳定性 |
| :------- | :------------: | :------------: | :--------: | :----: |
| 冒泡排序 |     O(n²)      |     O(n²)      |    O(1)    |  稳定  |
| 选择排序 |     O(n²)      |     O(n²)      |    O(1)    | 不稳定 |
| 插入排序 |     O(n²)      |     O(n²)      |    O(1)    |  稳定  |
| 希尔排序 |    O(n^1.3)    |     O(n²)      |    O(1)    | 不稳定 |
| 归并排序 |    O(nlogn)    |    O(nlogn)    |    O(n)    |  稳定  |
| 快速排序 |    O(nlogn)    |     O(n²)      |  O(logn)   | 不稳定 |
| 堆排序   |    O(nlogn)    |    O(nlogn)    |    O(1)    | 不稳定 |
| 计数排序 |     O(n+k)     |     O(n+k)     |    O(k)    |  稳定  |
| 桶排序   |     O(n+k)     |     O(n²)      |   O(n+k)   |  稳定  |
| 基数排序 |     O(d*n)     |     O(d*n)     |   O(n+k)   |  稳定  |

---

### 2. 高频手写算法题 Java 实现

#### （1）快速排序
```java
public void quickSort(int[] arr) {
    if (arr == null || arr.length <= 1) return;
    quickSort(arr, 0, arr.length - 1);
}
private void quickSort(int[] arr, int left, int right) {
    if (left >= right) return;
    int pivot = partition(arr, left, right);
    quickSort(arr, left, pivot - 1);
    quickSort(arr, pivot + 1, right);
}
private int partition(int[] arr, int left, int right) {
    int pivotVal = arr[right];
    int i = left - 1;
    for (int j = left; j < right; j++) {
        if (arr[j] <= pivotVal) {
            i++;
            swap(arr, i, j);
        }
    }
    swap(arr, i + 1, right);
    return i + 1;
}
private void swap(int[] arr, int a, int b) {
    int temp = arr[a]; arr[a] = arr[b]; arr[b] = temp;
}
```

#### （2）归并排序
```java
public void mergeSort(int[] arr) {
    if (arr == null || arr.length <= 1) return;
    int[] temp = new int[arr.length];
    mergeSort(arr, 0, arr.length - 1, temp);
}
private void mergeSort(int[] arr, int left, int right, int[] temp) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid, temp);
    mergeSort(arr, mid + 1, right, temp);
    merge(arr, left, mid, right, temp);
}
private void merge(int[] arr, int left, int mid, int right, int[] temp) {
    int i = left, j = mid + 1, k = left;
    while (i <= mid && j <= right) {
        temp[k++] = arr[i] <= arr[j] ? arr[i++] : arr[j++];
    }
    while (i <= mid) temp[k++] = arr[i++];
    while (j <= right) temp[k++] = arr[j++];
    for (i = left; i <= right; i++) arr[i] = temp[i];
}
```

#### （3）反转链表
```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

#### （4）二分查找
```java
public int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

#### （5）二叉树层序遍历（BFS）
```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        res.add(level);
    }
    return res;
}
```

#### （6）两数之和
```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[]{map.get(complement), i};
        }
        map.put(nums[i], i);
    }
    return new int[0];
}
```

#### （7）有效的括号
```java
public boolean isValid(String s) {
    Deque<Character> stack = new LinkedList<>();
    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '[') stack.push(']');
        else if (c == '{') stack.push('}');
        else {
            if (stack.isEmpty() || stack.pop() != c) return false;
        }
    }
    return stack.isEmpty();
}
```

#### （8）爬楼梯（动态规划）
```java
public int climbStairs(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) {
        int c = a + b;
        a = b;
        b = c;
    }
    return b;
}
```

---

## 十五、JDK 17 / 21 核心新特性（2026 面试必考）

### 1. Record（记录类）—— 替代传统 POJO

**传统问题**：写一个 POJO 需要定义字段、构造器、getter、setter、`equals()`、`hashCode()`，代码冗长。

**Record 解决方案**：本质是一个**不可变数据载体**，自动生成构造器、访问器、`equals()`、`hashCode()` 和 `toString()`。

```java
public record User(Long id, String name, Integer age) {}

User user = new User(1L, "张三", 25);
System.out.println(user.id()); // 访问器直接字段名()
```

**面试深挖**：
- Record 是类吗？—— 是，它最终继承 `java.lang.Record`，且是 `final` 的。
- 能否有额外实例字段？—— 不能，所有字段必须在头部声明。
- 适用场景：DTO 传输对象、API 响应封装、值对象（VO）。

### 2. Switch 模式匹配（Pattern Matching for Switch）

```java
String result = switch (obj) {
    case String s  -> "字符串: " + s;
    case Integer i -> "整数: " + i;
    case Long l    -> "长整: " + l;
    case null      -> "空值";
    default        -> "未知类型";
};
```

**面试重点**：**穷尽性检查** —— 编译器会检查是否覆盖所有可能类型，避免运行时错误。

### 3. 文本块（Text Blocks）

```java
String json = """
    {
        "name": "%s",
        "age": %d
    }
    """.formatted(name, age);
```

解决了长字符串拼接的痛点，缩进由末尾三引号的位置决定。

### 4. 虚拟线程（Virtual Threads）—— 2026 年最大的面试分水岭

这是 Java 19 引入、Java 21 正式落地的**革命性特性**，已经彻底改变了高并发编程模型。

#### （1）传统线程池的痛点（Platform Threads）
- 每个请求对应一个 OS 线程，内存占用大（默认 1MB 栈空间）。
- 线程切换依赖操作系统调度，CPU 上下文切换开销高。
- 面对 I/O 密集型场景（数据库查询、RPC 调用、Redis 操作），大量线程处于阻塞等待状态，资源利用率极低。

#### （2）虚拟线程原理：M : N 调度模型
- **平台线程（载体线程）** 数量固定（如 CPU 核心数）。
- **虚拟线程** 是轻量级用户态线程，由 JVM 管理，栈空间仅 KB 级。
- 当虚拟线程执行 I/O 阻塞时，JVM 会将其从载体线程上卸载，载体线程立即去执行另一个就绪的虚拟线程。
- 阻塞结束后，虚拟线程重新挂载到某个空闲的载体线程上继续执行。

**简单类比**：平台线程 = 餐厅固定数量的厨师（昂贵），虚拟线程 = 外卖订单（轻量），厨师在等餐（I/O）时直接去做下一单。

#### （3）核心优势
- **超高吞吐量**：轻松创建数十万虚拟线程，相比传统线程池，I/O 密集型任务吞吐量可提升 10~100 倍。
- **编程模型简化**：用同步阻塞写法（如 `RestTemplate`、`JDBC`）就能获得异步非阻塞的效果，无需学习 `CompletableFuture` 或 Reactor 的复杂 API。

#### （4）代码示例与最佳实践
```java
// 方式一：直接启动
Thread.startVirtualThread(() -> {
    // 业务逻辑，包含I/O阻塞操作
});

// 方式二：通过工厂（推荐）
ThreadFactory factory = Thread.ofVirtual().name("vt-", 1).factory();
try (var executor = Executors.newThreadPerTaskExecutor(factory)) {
    for (int i = 0; i < 100000; i++) {
        executor.submit(() -> {
            // 调用数据库或下游接口
        });
    }
} // 自动关闭等待所有任务完成

// Spring Boot 3.2+ 配置方式
@Bean
public TomcatProtocolHandlerCustomizer<?> protocolHandlerCustomizer() {
    return protocolHandler -> protocolHandler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
}
```

#### （5）面试高危陷阱
- **虚拟线程适合 CPU 密集型任务吗？**—— 不适合。计算密集型任务会长时间占用载体线程，无法发挥卸载优势，且过多的虚拟线程反而增加调度开销。
- **慎用 `synchronized`**：虚拟线程阻塞在 `synchronized` 锁上时，会**钉住（Pinned）**载体线程，导致无法卸载，严重降低吞吐量。改用 `ReentrantLock` 可完美解决。
- **`ThreadLocal` 内存泄漏**：虚拟线程数量极大，大量使用 `ThreadLocal` 会导致内存暴增，优先使用 `ScopedValue`（Java 21 引入，专为虚拟线程设计）。

---

## 十六、核心源码场景化深挖（项目实战结合）

> 这部分不是新知识，而是把原文档中的八股文**升级为面试应答话术**，让你在面试时能脱口而出项目实战案例。

### 1. HashMap：从死循环到 ConcurrentHashMap

**面试官问**：你们项目里用过 HashMap 吗？线上出过问题吗？

**标准回答框架**（背熟）：
> “我们早期订单系统的缓存模块使用了 `HashMap` 存储用户购物车数据。在 JDK 1.7 环境下，由于头插法扩容，高并发时曾出现过死循环（CPU 100%）。升级到 JDK 1.8 后，头插法改为尾插法，解决了死循环问题，但仍存在数据丢失风险。
>
> 后续我们彻底改为 `ConcurrentHashMap`，并合理设置初始容量（`expectedSize / 0.75 + 1`），减少扩容次数，性能得到显著优化。同时，我们利用 `ConcurrentHashMap` 的 `computeIfAbsent` 方法实现了本地缓存防击穿。”

### 2. synchronized 锁升级实战

**面试官问**：你遇到过 synchronized 锁升级导致性能问题吗？

**标准回答**：
> “我们用户登录接口曾用 `synchronized` 对用户 ID 加锁，防止重复登录。平时单用户访问，锁停留在**偏向锁**状态，开销极小。
>
> 某次营销活动期间，爬虫高频登录，锁竞争加剧，升级为**轻量级锁**（CAS 自旋），占用大量 CPU。
>
> 最终我们评估了业务场景，将分布式锁改为 Redis 分布式锁（Redisson），并引入本地缓存（Caffeine）缓解 DB 压力。”

### 3. 线程池动态调参与监控

**面试官问**：你们的线程池参数是怎么设置的？

**标准回答**：
> “我们在订单导出功能中使用了线程池。核心参数如下：
> - **核心线程数**：根据压测结果设定为 CPU 核心数 * 2（混合型任务）。
> - **最大线程数**：限制为 20。
> - **队列**：使用 `LinkedBlockingQueue` 并设置有界容量（1000），防止 OOM。
> - **拒绝策略**：`CallerRunsPolicy`，当队列满时由调用线程同步执行，既限流又保证数据不丢失。
>
> 我们通过 `ThreadPoolExecutor` 提供的 `setCorePoolSize()` 和 `setMaximumPoolSize()` 方法，配合监控平台（如 Prometheus + Grafana）实现线程池参数的**动态热更新**，无需重启服务。”
>
> **进阶补充**：我们开启了 `allowCoreThreadTimeOut(true)`，允许核心线程在空闲时回收，避免凌晨低峰期资源浪费。

---

## 十七、JVM 线上故障排查实战（大厂区分度核心）

> 原文档讲了理论，这里补充**排查思路**和**工具链**。

### 1. OOM（内存溢出）完整排查流程

**步骤**：
1. **定位进程**：`jps -l` 或 `ps -ef | grep java`。
2. **监控 GC**：`jstat -gcutil <pid> 1000`（每秒打印 GC 情况）。
3. **导出堆转储（Heap Dump）**：`jmap -dump:format=b,file=heap.hprof <pid>`。
4. **分析工具**：
   - **MAT（Memory Analyzer Tool）**：打开后重点看 **Leak Suspects**（泄漏嫌疑）和 **Dominator Tree**（支配树），找出占用内存最大的对象及其 GC Roots 引用链。
   - **JProfile / JVisualVM**：快速定位大对象。
5. **业务代码优化**：根据分析结果，修复内存泄漏（如未关闭的流、ThreadLocal 未清理、监听器未注销等）。

**常见 OOM 类型**：
- `Java heap space`：堆内存不足。
- `Metaspace`：元空间不足（加载了大量动态类，如 CGLIB 代理）。
- `Direct buffer memory`：NIO 堆外内存不足。

### 2. CPU 飙高（100%）排查流程

**步骤**：
1. `top -H -p <pid>` 找出 CPU 最高的线程 ID（十进制）。
2. 将线程 ID 转换为 16 进制：`printf "%x\n" <tid>`。
3. 打印堆栈：`jstack <pid> | grep -A 20 <16进制tid>`。
4. 定位到代码行（可能是死循环、频繁 GC 或锁竞争）。

**典型案例**：
- **频繁 Full GC**：内存分配不合理，导致 GC 线程占用大量 CPU。使用 `jstat -gcutil` 验证，若 FGC 次数持续增长，执行 `jmap -histo:live <pid>` 强制 Full GC 并统计存活对象，找到无法回收的大对象。
- **正则表达式回溯**：使用复杂正则匹配长字符串，导致 CPU 飙升（如 `(a+)+b` 匹配超长 `aaaa...`）。

---

## 十八、MySQL MVCC 与锁机制深入（2026 数据库必考）

> 原文档讲了 B+ 树，这里补充 InnoDB 并发控制的灵魂。

### 1. MVCC 多版本并发控制底层原理

**核心目的**：在 `READ COMMITTED` 和 `REPEATABLE READ` 隔离级别下，实现 **非阻塞读**（读不加锁，写不影响读），并解决快照读的一致性问题。

#### （1）三个隐藏字段
InnoDB 聚簇索引中，每行记录都隐藏了三个重要字段（在 `SELECT` 中不可见）：
- `DB_TRX_ID`（6字节）：最近一次修改（插入/更新/删除）该行的事务 ID。
- `DB_ROLL_PTR`（7字节）：回滚指针，指向 **undo log** 中的旧版本记录（形成版本链）。
- `DB_ROW_ID`（6字节）：隐藏主键，若表无主键则 InnoDB 自动生成。

#### （2）Read View（读视图）
事务执行快照读（普通 `SELECT`）时，生成一个 Read View，其核心包含：
- `m_ids`：当前所有未提交的活跃事务 ID 列表。
- `min_trx_id`：活跃事务中最小的 ID。
- `max_trx_id`：系统下一个要分配的事务 ID。
- `creator_trx_id`：当前事务自己的 ID。

**可见性判断逻辑（算法核心）**：
沿着 undo log 版本链，从最新记录开始向前遍历，判断 `DB_TRX_ID` 对当前 Read View 是否可见：
1. 若 `DB_TRX_ID == creator_trx_id` → 自己的修改，可见。
2. 若 `DB_TRX_ID < min_trx_id` → 事务已提交，可见。
3. 若 `DB_TRX_ID >= max_trx_id` → 事务在 Read View 之后开启，不可见，继续回溯。
4. 若 `min_trx_id <= DB_TRX_ID < max_trx_id`：
   - 若 `DB_TRX_ID` 在 `m_ids` 列表中（活跃未提交）→ 不可见，回溯。
   - 若不在列表中（已提交）→ 可见。

#### （3）RC vs RR 隔离级别下的差异
- **RC（读已提交）**：**每次执行 `SELECT` 都重新生成** Read View，因此能读取到其他事务已提交的新数据（不可重复读）。
- **RR（可重复读）**：**事务内第一次 `SELECT` 时生成 Read View**，后续所有 `SELECT` 复用该 Read View，因此保证同一事务内读到的数据始终一致（可重复读）。

#### （4）MVCC 能解决幻读吗？
- **快照读（普通 SELECT）**：利用 RR 级别下的 Read View，可以保证读到的记录集不变（解决了幻读）。
- **当前读（`SELECT ... FOR UPDATE` / `UPDATE` / `DELETE`）**：读的是最新数据。InnoDB 通过 **Next-Key Lock（临键锁）** 来阻止其他事务插入数据，从而解决幻读。

### 2. InnoDB 锁机制：行锁、间隙锁、临键锁

| 锁类型                      | 说明                          | 触发条件                                    |
| :-------------------------- | :---------------------------- | :------------------------------------------ |
| **行锁（Record Lock）**     | 锁定索引记录                  | 等值查询唯一索引且命中记录                  |
| **间隙锁（Gap Lock）**      | 锁定记录之间的间隙，防止插入  | RR 隔离级别下的范围查询、等值查询未命中记录 |
| **临键锁（Next-Key Lock）** | = 行锁 + 间隙锁，左开右闭区间 | RR 隔离级别下的当前读（如范围查询）         |

**常见死锁场景示例**：
事务 A：`SELECT * FROM user WHERE id > 10 FOR UPDATE`（获取 Next-Key Lock）。
事务 B：`INSERT INTO user VALUES (11, 'x')`（等待间隙锁）。
若事务 A 再执行 `INSERT`，而事务 B 也在等待，形成死锁。

**面试深挖**：`UPDATE` 语句默认带当前读，会加行锁。若 `WHERE` 条件无索引，则会加**表锁**，导致全表阻塞，这在线上是大忌。

---

## 十九、Redis 进阶实战场景（缓存一致性 + 分布式锁）

### 1. 缓存与数据库最终一致性方案

**面试官问**：先删缓存还是先更新数据库？延时双删的时间怎么确定？

**标准回答（必背）**：
- **方案一：先更新数据库，再删缓存**（推荐）。
  - 场景：读多写少。
  - 原因：更新 DB 成功后删除缓存，下一次读请求会重建缓存，保证了最终一致性。
- **极端情况**（缓存删除失败）：引入**重试机制**（如 RocketMQ 重试）或 **Canal 监听 binlog** 异步删除。

- **延时双删**（应对读写并发竞争）：
  ```java
  public void update(String key, Object data) {
      redis.del(key);           // 1. 先删缓存
      db.update(data);          // 2. 更新数据库
      Thread.sleep(500);        // 3. 延时（确保读请求已将旧数据写入缓存）
      redis.del(key);           // 4. 再删一次
  }
  ```
  - **延时时间** = 主从同步延迟 + 读请求执行时间（通常是几百毫秒）。
  - **缺点**：强依赖睡眠时间，不易控制。

- **终极方案**：**订阅 Canal（MySQL binlog）**，由监听程序异步删除 Redis 缓存，完全解耦，保证 100% 最终一致性。

### 2. 分布式锁（Redisson + 看门狗）

**面试官问**：Redis 分布式锁怎么保证原子性？超时时间怎么设？

**标准回答**：
- **基础版（SET NX EX）**：`SET key value NX EX 30`，原子性操作。
- **Redisson 高级实现**：
  - 底层使用 **Lua 脚本**（确保原子性）。
  - **看门狗（Watchdog）** 机制：锁默认 TTL 30s，若业务未完成，看门狗每隔 10s 自动续期，避免锁提前释放。
  - **可重入性**：通过哈希结构记录 `threadId` 和重入次数。
- **问题**：看门狗续期期间，若业务节点宕机，需确保锁最终释放（超时后自动释放）。

**Redisson 代码示例**：
```java
RLock lock = redissonClient.getLock("order:" + orderId);
try {
    if (lock.tryLock(10, 30, TimeUnit.SECONDS)) {
        // 业务逻辑
    }
} finally {
    if (lock.isHeldByCurrentThread()) {
        lock.unlock();
    }
}
```

---

## 二十、云原生与 AI 工程化（拉开差距的前沿方向）

### 1. 微服务深入：分布式事务 Seata

| 模式                  | 原理                                                         | 适用场景                     | 优缺点                             |
| :-------------------- | :----------------------------------------------------------- | :--------------------------- | :--------------------------------- |
| **AT 模式**（最常用） | 两阶段提交（2PC），第一阶段执行业务 SQL + 记录 undo log，第二阶段提交或回滚 | 短事务、高一致性要求         | 无侵入业务代码，但性能受制于全局锁 |
| **TCC 模式**          | Try-Confirm-Cancel，业务手动补偿                             | 长事务、核心金融场景         | 编码侵入强，但性能好               |
| **Saga 模式**         | 长事务 + 正向补偿，依次执行子事务，失败则反向补偿            | 微服务链路长、第三方系统调用 | 不保证隔离性，需自行处理中间状态   |

### 2. Kubernetes（K8s）探针与 Java 应用

- **启动探针（Startup Probe）**：保护慢启动应用。
- **就绪探针（Readiness Probe）**：流量开关，未就绪则不接收流量（`/actuator/health/readiness`）。
- **存活探针（Liveness Probe）**：检测服务是否假死（`/actuator/health/liveness`），若失败则重启 Pod。

**Spring Boot 配置**：
```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
```

### 3. AI 工程化（2026 年 Java 工程师的加分项）

> Spring AI 已成为 Java 对接大模型的事实标准。

**Spring AI 核心组件**：
- **Model（模型）**：`ChatModel`（对话）、`EmbeddingModel`（向量化）、`ImageModel`（图片）。
- **Prompt（提示词）**：结构化封装用户指令。
- **OutputParser（输出解析器）**：将大模型返回的文本映射为 Java POJO。
- **VectorStore（向量数据库）**：存储文档嵌入，支持相似性检索。

**RAG（检索增强生成）架构在 Java 中的落地**：
```java
// 1. 加载文档并向量化存储
VectorStore vectorStore = ...;
vectorStore.add(List.of(/* Document + Embedding */));

// 2. 查询时先检索相似文档
List<Document> docs = vectorStore.similaritySearch("问题");

// 3. 拼接上下文，调用大模型
Prompt prompt = new Prompt("根据以下内容回答: " + docs.toString() + "问题");
ChatResponse response = chatModel.call(prompt);
```

**面试高频问答**：
- **Q：Java 做 AI 比 Python 差在哪？**
  - A：Python 生态（PyTorch/TensorFlow）更成熟，训练模型首选 Python。但**工程化部署**（高并发、稳定性、事务）Java 更强，适合做 **AI 应用层开发**（对外提供 API 服务）。
- **Q：你项目中怎么保护 AI 接口的稳定性？**
  - A：大模型返回不稳定，需设置超时重试、降级（返回兜底文案）、输出格式校验（正则 + JSON Schema）。

---

# 总结：2026 面试通关要点

1. **基础八股是门槛**（HashMap、JVM、MySQL B+树），必须背熟。
2. **源码 + 项目案例是区分度**（把原理结合项目故障场景讲出来）。
3. **新特性是加分项**（虚拟线程、Spring Boot 3.2+、Java 21）。
4. **前沿技术是亮点**（AI 工程化、可观测性、Service Mesh）。
