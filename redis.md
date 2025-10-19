# redis

## redis的数据类型

![](E:\photo\edge\Snipaste_2025-10-06_10-50-54.jpg)

### 通用命令

![](assets/Snipaste_2025-10-06_10-54-02.jpg)

![](assets/Snipaste_2025-10-06_10-58-51.jpg)

TTL(time to live)

### String类型常用命令

![](assets/Snipaste_2025-10-06_10-55-42.jpg)

![nipaste_2025-10-06_10-59-0](assets/Snipaste_2025-10-06_10-59-01.jpg)

### key的层级格式

![](assets/Snipaste_2025-10-06_11-03-48.jpg)

### Hash类型

![](assets/Snipaste_2025-10-06_11-06-18.jpg)

![](assets/Snipaste_2025-10-06_11-12-12.jpg)

![](assets/Snipaste_2025-10-06_11-06-26.jpg)

![](assets/Snipaste_2025-10-06_11-08-09.jpg)

### List类型

![](assets/Snipaste_2025-10-06_11-09-22.jpg)

![nipaste_2025-10-06_11-09-5](assets/Snipaste_2025-10-06_11-09-52.jpg)

![](assets/Snipaste_2025-10-06_11-14-04.jpg)

### Set类型

![](assets/Snipaste_2025-10-06_11-13-51.jpg)

![](assets/Snipaste_2025-10-06_11-15-50.jpg)

### SortSet

![](assets/Snipaste_2025-10-06_11-16-48.jpg)

![nipaste_2025-10-06_11-17-1](assets/Snipaste_2025-10-06_11-17-10.jpg)

![](assets/Snipaste_2025-10-06_11-18-49.jpg)

## redis的数据结构

### 动态字符串（SDS，simple dynamic string）

![](assets/Snipaste_2025-10-06_13-10-14.jpg)

c语言中字符串实际是char数组，且最后有\0表示结束

获取字符串长度困难，因为要获取只能通过遍历还要减去最后\0，要进行运算

非二级制安全，如果字符串中有\0，就提前结束了（而“二进制安全”是指能安全地存储**任何数据**（包括含有0的图片、视频、加密数据等），不会因为数据内容里有0就出错

不可修改，因为这样的字符串是在内存中常量池里

![](assets/Snipaste_2025-10-06_13-28-18.jpg)

len是8bit，最大是255，他表示的是字符串字节数就是char的个数，len是8，就表示字符串占8个字节

allocate是请求存储char数组的字节大小，这个u开头就是unsigned无符号的意思

flags就是不同的SDS的头类型，因为有很多的SDS

![](assets/Snipaste_2025-10-06_13-26-42.jpg)

![](assets/Snipaste_2025-10-06_13-45-08.jpg)

如果需要更多的空间，会预分配更大的空间，假设原本len是2，加上，Amy，变成需要6，实际就会分配新字符串的两倍加上1，就是13，这样做是因为避免刚好满足又要扩容，切换到内核态分配内存，消耗很大，

sds动态扩容，我的理解就是封装了insert方法，里面有预分配的逻辑，c语言没有

这里的二进制安全原因是sds有len，会按照len读，不会遇到\0就停止

### IntSet

![](assets/Snipaste_2025-10-06_13-48-44.jpg)

encoding就是表示支持数字的范围，采用不同的编码方式，范围也不同

contents数组实际存的是地址，所以才是1字节大小

![](assets/Snipaste_2025-10-06_13-55-36.jpg)

因为编码采取2字节，所以每个contents实际占2字节，为什么5很小，还要占两字节呢？方便寻址，可以直接计算得到索引下标对应的实际地址，如果2字节不够怎么办？看下面

### intset升级

![](assets/Snipaste_2025-10-06_14-00-12.jpg)

当要插入50000时，超了原本的2字节，就会先升级编码到int32，如果存储空间不够，就会申请新空间

先将50000通过索引下标算出int32编码后的地址，倒序依次算出20，10，5，放到正确位置，

然后再添加新增的元素，

最后修改头部

![](assets/Snipaste_2025-10-06_14-11-12.jpg)

这个扩容是数组扩容不是申请新的内存空间，编查（是否超出编码，利用二分查找当前有无相同元素，应该插入的位置）

![nipaste_2025-10-06_14-11-2](assets/Snipaste_2025-10-06_14-11-28.jpg)

![](assets/Snipaste_2025-10-06_14-12-29.jpg)

### DICT

![](assets/Snipaste_2025-10-06_15-24-29.jpg)

这个table就是指向这个entry数组的指针，size就是数组大小，一般是2的整数倍，used就是总共entry个数

这个dictEntry的union就相当于枚举，val是指向任意的指针，可以指向字符串，其他就是数值

![](assets/Snipaste_2025-10-06_15-35-01.jpg)

size必须是2的整数倍，这样减一后，就都变成了1，再和size进行与运算，刚好能得到余数

当两个哈希冲突时，会把数组中entry的指针指向k2的entry，再修改k2的entry的next指向k1

![](assets/Snipaste_2025-10-06_15-38-00.jpg)

### DICT的渐进式rehash

![](assets/Snipaste_2025-10-06_15-42-13.jpg)

Dict每次 插入新元素时都会检查负载因子，如果一开始为空就初始化，不是满足条件就扩容

![](assets/Snipaste_2025-10-06_15-46-32.jpg)

三种情况调用expand，插入元素要进行扩容时，一开始创建时，删除一个entry时

 DICT的rehash

![](assets/Snipaste_2025-10-06_15-54-07.jpg)

rehash就是哈希表扩容时，先将新的哈希表给ht1，然后取出ht0的entry重新计算插入新哈希表1，因为每次取都要计算，如果不重新计算，新哈希表找不到插入的数据

步骤图片展示

![](assets/Snipaste_2025-10-06_15-58-43.jpg)

![nipaste_2025-10-06_15-58-5](assets/Snipaste_2025-10-06_15-58-58.jpg)

![nipaste_2025-10-06_15-59-1](assets/Snipaste_2025-10-06_15-59-10.jpg)

![nipaste_2025-10-06_15-59-2](assets/Snipaste_2025-10-06_15-59-26.jpg)

![](assets/Snipaste_2025-10-06_16-03-10.jpg)

渐进式hash发生在增删改查时是不是要将ht0迁到ht1，如果是的再一个节点一个节点地迁移，不会一下子迁移，一下子迁移会堵塞主进程

### ZipList

dict由于要存储指针，会占用大量内存，加上是离散存储，会有大量的内存碎片，zipList就是节省内存来的

ziplist不是双端链表，只是具有他的特性，因为双端链表要存储两个指针，反而更消耗内存了

![](assets/Snipaste_2025-10-06_16-13-18.jpg)

​	![](assets/Snipaste_2025-10-06_16-15-41.jpg)

既违背了链表的遍历方式因为entry没有指针，又违背了数组的遍历方式因为每个entry不定长，具体怎么遍历看下面

![](assets/Snipaste_2025-10-06_16-22-10.jpg)

记录前一个节点的长度，当前的编码方式，要算前一个就可以用当前节点地址减去前一个节点长度

![](assets/Snipaste_2025-10-06_16-28-26.jpg)

如果存ab，每个1字节总共两字节所以用第一种编码方式，encoding就是开头两个0，剩下6位表示2，同时没有前一个节点所以都是0，内容就是二级制对应的ascl码，用16进制记，更紧凑点

![](assets/Snipaste_2025-10-06_16-35-26.jpg)

![](assets/Snipaste_2025-10-06_16-39-53.jpg)

没听懂，略

### ZipList的连锁更新问题

![](assets/Snipaste_2025-10-06_16-48-38.jpg)

如果一开始zipList每个entry都是250，这时只要一个字节就可以记录前面一个entry的大小，这时突然在最开头插入一个254的entry刚好超过1个字节表示的最大长度，就会用5字节表示，导致原本的第一个pre_len由原本的1字节变成了5字节，整个entry长度变成了254字节也刚好超过，导致原本的第二个1字节记录前面的长度也要改成5字节，这个概率很低，因为要满足一段连续的entry都在250-253字节之间

![](assets/Snipaste_2025-10-06_16-50-35.jpg)

### quciklist

![](assets/Snipaste_2025-10-06_16-53-28.jpg)

如果此时内存连续空间不多，ziplist又要连续空间只能限制ziplist的长度和entry的大小，但又要用ziplist存储大量的数据，只能分片管理，由此引入quicklist

![](assets/Snipaste_2025-10-06_16-56-34.jpg)

![nipaste_2025-10-06_16-57-3](assets/Snipaste_2025-10-06_16-57-34.jpg)

![nipaste_2025-10-06_16-59-1](assets/Snipaste_2025-10-06_16-59-16.jpg)

![nipaste_2025-10-06_17-00-1](assets/Snipaste_2025-10-06_17-00-13.jpg)

![nipaste_2025-10-06_17-00-4](assets/Snipaste_2025-10-06_17-00-42.jpg)

### skipList

![](assets/Snipaste_2025-10-06_17-46-33.jpg)

![](assets/Snipaste_2025-10-06_17-49-14.jpg)

![](assets/Snipaste_2025-10-06_17-51-34.jpg)

![](assets/Snipaste_2025-10-06_17-52-00.jpg)

### redisobject

![](assets/Snipaste_2025-10-06_19-36-28.jpg)

![nipaste_2025-10-06_19-37-4](assets/Snipaste_2025-10-06_19-37-44.jpg)

![nipaste_2025-10-06_19-38-2](assets/Snipaste_2025-10-06_19-38-28.jpg)

## 数据结构-五种数据类型

### String

![](assets/Snipaste_2025-10-06_19-36-28-1759751226446.jpg)

![nipaste_2025-10-06_19-37-4](assets/Snipaste_2025-10-06_19-37-44-1759751226446.jpg)

![nipaste_2025-10-06_19-38-2](assets/Snipaste_2025-10-06_19-38-28-1759751226446.jpg)

![nipaste_2025-10-06_19-42-1](assets/Snipaste_2025-10-06_19-42-13.jpg)

![](assets/Snipaste_2025-10-06_20-03-32.jpg)

![](assets/Snipaste_2025-10-06_20-03-00.jpg)

![](assets/Snipaste_2025-10-06_20-05-03.jpg)

第一个要申请两次内存分配

第二个只要一次

第三个也只要一次且内存空间更新，因为ptr就是8字节、

用的话最好不要超过44字节，编码是embstr，如果全是数字就是int编码

### List（有序，可从两端增删数据）

![](assets/Snipaste_2025-10-06_20-20-53.jpg)

![](assets/Snipaste_2025-10-06_20-28-43.jpg)

![nipaste_2025-10-06_20-29-0](assets/Snipaste_2025-10-06_20-29-09.jpg)

### Set（无序，不能重复的集合）

![](assets/Snipaste_2025-10-06_20-32-33.jpg)

![nipaste_2025-10-06_20-38-5](assets/Snipaste_2025-10-06_20-38-56.jpg)

![nipaste_2025-10-06_20-39-0](assets/Snipaste_2025-10-06_20-39-04.jpg)

![nipaste_2025-10-06_20-40-1](assets/Snipaste_2025-10-06_20-40-11.jpg)

Redis 中这类带 enc（encoding，编码）的函数，通常用于对不同长度的整数进行编码存储，目的是根据整数的实际大小选择更紧凑的存储方式，以节省内存（比如小整数用 16 位存储，比默认的 64 位长整数更省空间）

也可以存字符串，采用的就是raw或embstr编码了

### Zset（带 “分数” 的 Set，按分数排序且不重复）

![](assets/Snipaste_2025-10-06_21-21-35.jpg)

![nipaste_2025-10-06_21-23-4](assets/Snipaste_2025-10-06_21-23-48.jpg)

![nipaste_2025-10-06_21-24-4](assets/Snipaste_2025-10-06_21-24-47.jpg)

### Hash

hash和zset基本一样，只需要干掉排序相关就可以实现

![](assets/Snipaste_2025-10-06_21-28-51.jpg)

![nipaste_2025-10-06_21-31-1](assets/Snipaste_2025-10-06_21-31-17.jpg)

![nipaste_2025-10-06_21-31-4](assets/Snipaste_2025-10-06_21-31-40.jpg)

![nipaste_2025-10-06_21-34-5](assets/Snipaste_2025-10-06_21-34-53.jpg)

![nipaste_2025-10-06_21-37-1](assets/Snipaste_2025-10-06_21-37-18.jpg)

![nipaste_2025-10-06_21-39-0](assets/Snipaste_2025-10-06_21-39-04.jpg)

![nipaste_2025-10-06_21-39-2](assets/Snipaste_2025-10-06_21-39-26.jpg)

## redis的java客户端

### springdataredis

![](assets/Snipaste_2025-10-09_20-52-20.jpg)

![nipaste_2025-10-09_20-52-3](assets/Snipaste_2025-10-09_20-52-39.jpg)

### springdataredis快速入门

![](assets/Snipaste_2025-10-09_20-53-30.jpg)

springdataredis和jedis底层连接池都是基于commons实现的

![](assets/Snipaste_2025-10-09_20-55-12.jpg)

![nipaste_2025-10-09_20-55-3](assets/Snipaste_2025-10-09_20-55-39.jpg)

### springdataredis的序列化方式

![](assets/Snipaste_2025-10-09_20-58-55.jpg)

底层其实调用的是jdk的序列化方式，调用objectoutputstream，将对象进行序列化，序列化就是数据库中不好直接存的数据转成好存的格式本质就是两层映射，通过汉字找到对应的unicode，再通过unicode映射成二进制，

![](assets/Snipaste_2025-10-10_13-41-44.jpg)

序列化就是转格式（不一定是二进制），像这种就是先转成json格式字符串（转成对应格式），再转成二进制（文字编码为二进制，数据库存时），显示的时候再反编码

![nipaste_2025-10-09_20-59-4](assets/Snipaste_2025-10-09_20-59-42.jpg)

缺点就是看不懂，还有一个name存这么长

![](assets/Snipaste_2025-10-09_21-07-25.jpg)

因为redils里面实际存的都是字节，只不过编码方式不同，实际只要调用string.getbytes就能将字符串存进redis

json序列化对象的原因是能将对象转成json字符串存到redis，取的时候还能还原回来，不然只能存字符串

![](assets/Snipaste_2025-10-09_21-13-03.jpg)

多了一个class，内存开销大，不推荐

![nipaste_2025-10-09_21-14-2](assets/Snipaste_2025-10-09_21-14-23.jpg)

解决上面问题统一采用string序列化（json序列化多加了一个@class），因为对象转json格式的字符串好转，存进去的时候也没有@class,只要之前之后手动调用一些就行了（没有办法将.tostring格式的字符串反序列，toString()生成的字符串是**非结构化的自定义格式**，序列化反序列化的本质是**编码（对象→可存储 / 传输格式）和解码（格式→对象）**）

![nipaste_2025-10-09_21-17-5](assets/Snipaste_2025-10-09_21-17-58.jpg)

```JAVA
// 转换时将所有值转为字符串,不然会出现下面的错误，因为必须要string类型，但id是long，所以出错，不是toString格式本身能反序列化，而是这里的字符串被存成了 “键值对结构化数据”，且有工具帮你做类型转换
Map<String, Object> map = BeanUtil.beanToMap(userDTO, new HashMap<>(), 
    CopyOptions.create()
        .setIgnoreNullValue(true)
        .setFieldValueEditor((fieldName, fieldValue) -> fieldValue.toString()));

stringRedisTemplate.opsForHash().putAll(RedisConstants.LOGIN_USER_KEY + token, map);
```

```JAVA
java.lang.ClassCastException: class java.lang.Long cannot be cast to class java.lang.String 
```



![nipaste_2025-10-09_21-19-1](assets/Snipaste_2025-10-09_21-19-11.jpg)

# 黑马点评

![](assets/Snipaste_2025-10-07_17-01-30.jpg)

启动redis不知道redis文件在哪可以用sudo find / -name "redis.conf"

我的设计

短信登录，用户表

商户查询缓存，商品表

优惠券秒杀，优惠券表

附近商户，同用户表

uv统计，

用户签到，同用户表

好友关注，同用户表

达人探店，同用户表

## 短信登录

总结：

疑问1：未登录用户原先也是分配session的，这里未登录用户就没有分配token了，为什么？没登录的用户访问不需要登录的页面随意访问，因为用不到用户的信息，没必要分配token

### 基于session实现

![](assets/Snipaste_2025-10-07_20-34-59.jpg)

这是个很好的思考方式，分成3条线，1是前端，2是登录，3是访问其他页面的状态校验，对第三个图，如果用户存在，就先把用户缓存起来，方便后面使用

没理解用户信息保存到局部变量存在多线程安全问题

```java
// 错误示例：用户信息保存在类成员变量中
class UserService {
    private User currentUser; // 类成员变量，所有线程共享

    public void setUser(User user) {
        currentUser = user; // 共享变量
    }

    public User getCurrentUser() {
        return currentUser;
    }
}

// 多线程场景
UserService service = new UserService();
new Thread(() -> {
    service.setUser(new User("Alice"));
    try { Thread.sleep(1000); } catch (InterruptedException e) {}
    System.out.println("Thread 1: " + service.getCurrentUser().getName());
}).start();

new Thread(() -> {
    service.setUser(new User("Bob"));
    System.out.println("Thread 2: " + service.getCurrentUser().getName());
}).start();
```

当多个线程操作**同一个 UserService 实例**时：

1.**成员变量 currentUser存储在堆内存中**

2.**所有线程共享堆内存中的这个对象**

3.**线程通过引用访问同一个物理内存地址**

![](assets/Snipaste_2025-10-19_13-50-13.jpg)

![](assets/Snipaste_2025-10-07_20-39-52.jpg)

```java
//正确做法
class UserService {
    private ThreadLocal<User> currentUser = new ThreadLocal<>(); // 每个线程独立副本

    public void setUser(User user) {
        currentUser.set(user);
    }

    public User getCurrentUser() {
        return currentUser.get();
    }
}
```

- 第一种方式看似运行时和第二种没有区别，但是在高并发的时候，由于 USER_ID 的值的设置和 USER_ID 的值的获取是两次操作，那么很显然设置和获取不是一个原子性的操作，这时候肯定会发生并发问题，即：A 刚设置了值，还没有等到 A 取值，B 就将这个 String 类型的 USER_ID 设置成了自己的信息。这时候 A 再进行取值，取到的就是 B 的值。
- 第二种方式的话，很显然就解决了这个问题，因为他们都是操作的自己线程内的 USRE_ID，各个线程之间互不影响，所以这个时候，完全不会混乱



![](assets/Snipaste_2025-10-07_21-20-40.jpg)

好习惯，先写注释再写代码，具体实现后面写

![](assets/Snipaste_2025-10-07_21-22-20.jpg)

常用的正则表达式包装成一个abstract类，static final标记不可变且可直接调用

![](assets/Snipaste_2025-10-07_21-24-36.jpg)

好习惯，常用的正则验证封装成工具类，时刻可以调用

![](assets/Snipaste_2025-10-07_21-26-16.jpg)

好习惯，具体实现先写注释，返回信息统一格式，可以先用log.debug模拟发送了验证码

![](assets/Snipaste_2025-10-07_21-45-41.jpg)

实现功能时可以先用浏览器模拟，看看会发送什么数据

### 实现短信验证码登录和注册功能

![](assets/Snipaste_2025-10-07_21-52-30.jpg)

由于前端发送的是json格式字符串，可以加个DTO（data transfer object），这以前没学过

![](assets/Snipaste_2025-10-07_22-09-35.jpg)

区别取名，用户发来的叫code，自己保存的叫cachecode

复杂逻辑先写方法，同时登录和创建用户分离开

### 实现登录校验拦截器

![](assets/Snipaste_2025-10-07_22-46-47.jpg)

将threadlocal写进一个类里，封装方法，方便随时能调用

![](assets/Snipaste_2025-10-07_22-48-16.jpg)

避免多次登录校验使用拦截器，拦截器要实现HandlerInterceptor，叫处理器拦截器，专门拦截处理器的，也就是controller里面的方法，感觉这些方法又叫handler

![](assets/Snipaste_2025-10-07_22-53-58.jpg)

```java
request.getSession()//不会返回null(除非括号里填的是false)，没有会话就创建会话，新回话里是没有user的，一个线程服务一个请求，一个请求结束后就会回到线程池
```

![](assets/Snipaste_2025-10-07_23-34-29.jpg)

config里面分类了，有mvcconfig，有mybatis的，exception也在这里面

### 隐藏用户敏感信息



![](assets/Snipaste_2025-10-07_23-52-41.jpg)

不需要返回所有用户信息，容易造成隐私泄露，而且信息都存在session里也有很大压力，可以写个类里面只有简单的user信息，名字叫UserDTO

风险：

- •**前端显示不当**：可能意外将手机号展示给其他用户。
- •**网络窃听**：如果HTTP未加密，敏感信息在传输中可能被截获。

![](assets/Snipaste_2025-10-07_23-58-45.jpg)

可以将User当作数据源，将User类型转换成UserDTO

session机制

![](assets/Snipaste_2025-10-08_22-05-36.jpg)

### session共享的问题分析

![](assets/Snipaste_2025-10-08_22-26-01.jpg)

如果一个请求发过去通过nginx负载均衡到不同的tomcat服务器，这些服务器不会session共享，同一个sessionid另一个tomcat容器的session列表里没有，早期解决办法是互相拷贝数据，但这样有一些缺点：拷贝占内存，其次拷贝需要时间，如果在拷贝过程中访问携带sessionid依然会报错

![](assets/Snipaste_2025-10-08_22-31-20.jpg)

解决办法，把user信息存到redis中，让redis代替session

### 基于redis实现短信登录

![](assets/Snipaste_2025-10-09_16-55-07.jpg)

很经典的逻辑，没想到，想生成key，再生成value，还要设置过期时间，还要对方访问时重置

![](assets/Snipaste_2025-10-09_19-19-23.jpg)

不理解为什么要自己new

![](assets/Snipaste_2025-10-09_22-05-11.jpg)

典型的代替session存储，phone为key存验证码，token的key为UUID随机字符串，value就是用户对象

### 解决状态登录刷新问题

![](assets/Snipaste_2025-10-09_22-21-01.jpg)

之前有个问题，就是用户登录了访问不需要登录的页面也需要重新设置过期时间，部分页面是不用拦截的，解决方案：

第一个拦截器拦截所有，核心作用就是保存登录者信息，刷新redis中登录者的过期时间（因为这是一次请求，后面可能会用到用户的一些信息），没登录也没关系，也放行，访问要登录的页面时，再加一个拦截器看threadlocal里面能不能拿到用户，不能就拦截

![](assets/Snipaste_2025-10-09_22-47-49.jpg)

越小优先级越高

### 总结

登录功能实现主要解决登录问题和访问其他业务时校验登录状态

发送的验证码key用前缀+手机号，未登录就创建用户，登录之后保存用户信息进redis，不是session，解决多台tomcat不共享session问题

校验登录状态加了两层拦截器，第一个是对所有页面的拦截，主要作用是保存登录者信息进threadlocal（不是存进局部防止高并发覆盖，一个线程处理一次请求，请求完成后释放），刷新redis中用户会话时间（相当于session），不要登录的页面也要对redis中用户过期时间进行刷新，第二个拦截器作用是拦截用户没登录访问要登录的页面

## 商品查询缓存

### 什么是缓存

![](assets/Snipaste_2025-10-10_12-52-44.jpg)

![](assets/Snipaste_2025-10-10_12-58-54.jpg)

redis中缓存可能和数据库里的数据不一样，这可能会造成一些损失，为了解决缓存一致性问题，代码逻辑变得复杂很多，代码维护成本高，为了不让缓存雪崩等往往需要搭建集群模式，而集群模式的维护可能需要一些额外的人去维护，这时运维成本

### 添加redis缓存

![](assets/Snipaste_2025-10-10_13-07-13.jpg)

![nipaste_2025-10-10_14-45-0](assets/Snipaste_2025-10-10_14-45-07.jpg)

逻辑清楚明了，唯一疑惑的是为什么返回的是java对象，不是json格式字符串，存redis要转json格式字符串是因为用的是redis中str类型存的,至于为什么返回java对象，因为

**Spring框架的“消息转换器”会自动完成转换**。

- •在Spring MVC框架（包括SpringBoot）中，有一个强大的机制叫 **HttpMessageConverter**。
- •当您的方法返回一个Java对象时（比如 Result对象，里面包含了 Shop数据），Spring框架会拦截这个返回值。
- •消息转换器会自动判断前端的请求头（Accept），默认情况下，它会将这个Java对象**序列化成JSON字符串**。
- •最后，框架将这个JSON字符串设置到HTTP响应的Body中，并设置正确的Content-Type: application/json头发送给前端（如浏览器或Postman）。

### 缓存更新策略

![](assets/Snipaste_2025-10-10_15-44-44.jpg)

使用redis自己的内存淘汰策略，只有当内存不足时才会淘汰一部分数据，如果这时缓存没命中，刚好可以从数据库中读取数据，这不是我们控制的，淘汰的是那部分数据，什么时候淘汰我们都不知道，如果很长一段时间内存充足都不会淘汰，那么数据就一直无法更新，但维护成本低，扔给redis自己就行了

超时剔除，就是给数据设置一个ttl时间，超出时间就删除，然后重新从数据库中查询，一致性强弱取决与ttl时间的长短，如果时间短，一致性一般，好于redis自己的内存淘汰策略，维护成本也比较低

主动更新就是每次修改数据库时主动更新缓存，这肯定需要自己编码，维护难度大

![](assets/Snipaste_2025-10-10_15-56-41.jpg)

第一种，开发者更新数据库的时候，编码更新缓存，维护难度大

第二种，去市面上这有关服务，只需调用这个服务，缓存一致性由服务做

第三种，增删改查只在缓存做，过一段时间将缓存里的数据持久化进磁盘里，其实就是异步机制，安排一个线程检测缓存有没有变化，有再将缓存里的数据写进数据库里，这个写是异步的（“改缓存” 和 “写数据库” 不同步），隔一段时间执行，这样做如果处在间隔，操作了数据库很多次，但只有最后一次是有效的，只要把最后一次写进数据库即可

缺点是维护这样异步的任务比较复杂，其次如果我们已经在缓存改了上百次了，但还是没有触发写进数据库，这段时间内缓存和数据库是不一致的，而且这段时间宕机也容易数据丢失

![](assets/Snipaste_2025-10-10_16-07-51.jpg)

更新缓存就是每次数据更改都去修改缓存，如果一段时间内改了数据，再去修改缓存，但缓存没人查，这就没意义了，删除缓存就是每次更新时，删除掉相关的缓存，真正需要了再把最新的数据写进缓存

更新缓存和数据库要同时成功或失败，不然数据库改了，缓存没改，那么主动更新策略就没意义了

![](assets/Snipaste_2025-10-10_16-08-54.jpg)

![nipaste_2025-10-10_16-09-4](assets/Snipaste_2025-10-10_16-09-48.jpg)

错误的情况，删除缓存时由于更新数据库逻辑过于复杂还没执行完，此时线程2看缓存中没有，查数据库，此时查到的还是旧的值，然后还把旧的值写进了缓存，这时线程1更新数据更新完了，就会出现，缓存和数据库数据不一致的情况，这种情况发生概率挺高，因为写数据库时间比较久，查的话很快，还有写的是缓存也很快

![](assets/Snipaste_2025-10-10_16-45-56.jpg)

![nipaste_2025-10-10_16-46-0](assets/Snipaste_2025-10-10_16-46-05.jpg)

查询数据库没有命中查数据库，此时另一个线程进行数据库更新，删除缓存，然后第一个线程已经读完并写好了旧的数据进缓存，数据不一致，这种情况呢，要发生在缓存未命中，且未命中的前提下到写进缓存的这段微妙的时间里，来了另一个线程更新数据库（删除缓存感觉不用，缓存都没命中），这个可能性就不高，万一发生了加个ttl就行了（第一个是删缓存改数据库的间隙，第二个是查数据库，写缓存的间隙，读耗时一般在 **1–5 毫秒**，**更新数据库（写操作）**：涉及事务日志写入、索引维护、锁机制（如行锁）、事务提交等流程，耗时通常在 **5–20 毫秒**）

![](assets/Snipaste_2025-10-10_16-31-18.jpg)

### 实现商品缓存与数据库一致

![](assets/Snipaste_2025-10-10_19-41-59.jpg)

@Transcational简单口诀（接代目，火影的几代目，一个借口，一个代理类，一个目标类），具体看总结

必须先更新数据库再删除缓存，且这两个方法必须加事务，这样能尽量避免缓存和数据库不一致的情况

![](assets/Snipaste_2025-10-10_19-44-40.jpg)

由于改数据要再管理端，但我们只有服务端，可以借助postman

### 缓存穿透

![](assets/Snipaste_2025-10-10_20-27-04.jpg)

缓存穿透其实就是未命中缓存直达服务器，如果大量攻击的id都是瞎编的，都会直达数据库，会对数据库造成很大压力

两种解决办法，

第一种在redis中将对应的id，缓存，value是null，两个缺点：会额外的内存消耗，但可通过ttl解决，第二个就是短期数据不一致，如果此时id我缓存设置成null，但我就在这时数据库真的插入了一个这个id的数据

第二种就是布隆过滤器

### 编码解决缓存穿透

![](assets/Snipaste_2025-10-10_20-28-38.jpg)

两个地方需要改变，一个是返回404改成将空值写进缓存，第二个就是命中的时候要判断是不是空值

![](assets/Snipaste_2025-10-10_21-00-14.jpg)

![](assets/Snipaste_2025-10-10_21-02-30.jpg)

### 缓存雪崩

![](assets/Snipaste_2025-10-10_21-11-42.jpg)

如果一时间大量的key同时过期了，许多数据就会全部到数据库

解决方案

第一种我们写进redis的时候可能是一时批量导入并且ttl时间还相同，批量导入的时候可以在ttl后加上个随机数，让过期时间在30-35分钟间

### 缓存击穿![](assets/Snipaste_2025-10-10_21-16-32.jpg)

高并发访问（如一个正在活动的商品），同时这个key可能要用多个数据去计算，业务逻辑整个比较复杂

 ![](assets/Snipaste_2025-10-10_21-21-56.jpg)

用互斥锁的话，其他线程抢不到锁就只能等待，如果这个查数据库的过程比较久，那么这个性能就不太行

第二种就是设置逻辑过期时间，不是真的过期，可以返回旧的数据

![](assets/Snipaste_2025-10-10_21-28-11.jpg)

互斥锁的强一致性，如果没获取到锁，会等到锁被释放，这时数据库已经修改，可以直接拿新数据，缺点：死锁，假设一个业务有对多个缓存锁的需求，另一个业务也是，这时后可能就会相互等待，第一种方案更看重一致性，第二种方案更看重可用性

### 利用互斥锁解决缓存击穿

![](assets/Snipaste_2025-10-10_21-38-32.jpg)

传统的syn，lock，得不到锁就会一直等待，这段逻辑是休息，不同，所以不能用，得自定义，

![](assets/Snipaste_2025-10-10_21-39-06.jpg)

实现互斥锁，可以用setnx实现获取锁，不存在才能设置成功，释放就直接删除，一种情况，如果获取锁后，程序出了问题，锁一直没变释放，所以往往会加一个有效期

![](assets/Snipaste_2025-10-10_21-42-21.jpg)

这里有个细节，stringredis返回的是Boolean是个包装类，返回值是boolean，所以会自动拆箱，如果flag是空就会报错，所以用图片中的方法

![](assets/Snipaste_2025-10-11_13-04-47.jpg)

jmeter中的软件测试这个ramp-up就是1000/5=200，每秒启动200个线程，这个5就是除数，这里是qps(query per second)

![](assets/Snipaste_2025-10-11_13-25-33.jpg)

完整代码

```java
public Shop queryWithMutex(Long id){
        //声明key，方便redis，数据库查找，放入
        String key= RedisConstants.CACHE_SHOP_KEY +id;
        //根据id查redis中缓存
        String s = stringRedisTemplate.opsForValue().get(key);

        Shop shop;
        //存在直接返回
        if(StrUtil.isNotBlank(s)){
            shop = JSONUtil.toBean(s, Shop.class);
            return null;
        }
        //1.防止穿透
        //1.1如果查询的值是空值就直接返回
        if(s!=null){
            return null;
        }
        //不存在查数据库
        //4.实现缓存重建，解决缓存击穿
        String lockKey="lock:shop:"+id;
        try {
            //4.1获取锁
            boolean b = tryLock(lockKey);
            //4.2获取失败，就休眠并重新获取
            if(!b){
                Thread.sleep(50);
                return queryWithMutex(id);
            }
            //4.3获取成功，看是否有了缓存，有了直接返回
            s = stringRedisTemplate.opsForValue().get(key);
            if(StrUtil.isNotBlank(s)){
                return BeanUtil.toBean(s,Shop.class);
            }
            //4.4操作数据库
            shop = getById(id);
            //1.2数据库中没有,将键写进redis，值为空,设置两分钟过期时间
            if(shop == null){
           stringRedisTemplate.opsForValue().set(key,"",RedisConstants.CACHE_NULL_TTL,TimeUnit.MINUTES);
                return null;
            }

            //4.5命中写进redis缓存
            stringRedisTemplate.opsForValue().set(key, JSONUtil.toJsonStr(shop),RedisConstants.CACHE_SHOP_TTL, TimeUnit.MINUTES);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        } finally {
            //4.6释放锁
            unlock(lockKey);
        }

        //返回查询结果
        return shop;
    }


private boolean tryLock(String key){
        Boolean b = stringRedisTemplate.opsForValue().setIfAbsent(key, "1", 2, TimeUnit.SECONDS);
        return BooleanUtil.isTrue(b);
    }
```

为什么不是

```java
//不存在查数据库
        //4.实现缓存重建，解决缓存击穿
        String lockKey="lock:shop:"+id;
        try {
            //4.1获取锁
            boolean b = tryLock(lockKey);
            //4.2获取失败，就休眠并重新获取
            if(!b){
                Thread.sleep(50);
                return queryWithMutex(id);
            }
            //4.3获取成功，看是否有了缓存，有了直接返回
            s = stringRedisTemplate.opsForValue().get(key);
            if(StrUtil.isNotBlank(s)){
                return BeanUtil.toBean(s,Shop.class);
            }
            //4.4操作数据库
            shop = getById(id);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        } finally {
            //4.6释放锁
            unlock(lockKey);
        }
```

因为这样可能会缓存与数据库不一致，如果a刚查完没写进缓存，此时b下完单，减库存，写进缓存，a这时才写进缓存，原本的99就被100覆盖了，可能引发超卖(其实感觉不太对，因为一般买卖不走缓存，查询数量直接查数据库，缓存一般是一些信息)

ai解释：

 为什么说这是严重问题？

1. 1.**业务规则被破坏**•用户看到库存=10，实际只有9•可能造成超卖：10个用户都以为能买到，但最后1个会失败
2. 2.**缓存失去了意义**•缓存的目的是反映数据库最新状态•但您的方法让缓存可能比数据库还"旧"

### 利用逻辑过期解决缓存击穿

![](assets/Snipaste_2025-10-11_13-57-09.jpg)

！！！用逻辑过期一定要用Test预热，一般来说不会存在缓存未命中的情况，因为key是不会过期的，除非活动结束后人工删除，这些热点key都会提前写进缓存里，这个时候设置逻辑过期时间，所以如果缓存没命中说明不是热点key（就是活动中的商品）,这时候不用做缓存穿透，击穿，直接返回null

代码：

```java
public  void setWithLogicalExpire(String key,Object value, Long time, TimeUnit timeUnit){
        RedisData redisData = new RedisData();
        redisData.setData(value);
        redisData.setExpireTime(LocalDateTime.now().plusSeconds(timeUnit.toSeconds(time)));
        stringRedisTemplate.opsForValue().set(key,JSONUtil.toJsonStr(redisData));
    }
    public  <R,ID> R queryWithPassThrough(String keyPrefix, ID id, Class<R> type, Function<ID,R> function,Long time,TimeUnit timeUnit){
        //声明key，方便redis，数据库查找，放入
        String key= keyPrefix +id;
        //根据id查redis中缓存
        String s = stringRedisTemplate.opsForValue().get(key);

        R r;
        //存在直接返回
        if(StrUtil.isNotBlank(s)){
            r = JSONUtil.toBean(s, type);
            return r;
        }
        //1.防止穿透
        //1.1如果查询的值是空值就直接返回
        if(s!=null){
            return null;
        }
        //不存在查数据库
        r = function.apply(id);
        //1.2数据库中没有,将键写进redis，值为空,设置两分钟过期时间
        if(r == null){
            stringRedisTemplate.opsForValue().set(key,"",time,timeUnit);
            return null;
        }

        //命中写进redis缓存
        stringRedisTemplate.opsForValue().set(key, JSONUtil.toJsonStr(r),time, timeUnit);
        //返回查询结果
        return r;
    }
```



![](assets/Snipaste_2025-10-11_14-18-25.jpg)

过期时间原本的shop里面没有，怎么解决，两种方案，写一个数据类，让shop继承，第二种方案，写个数据类，里面有data属性，装shop数据，上图就是数据预热，提前写入redis缓存，且设置了过期时间，结果如下

![](assets/Snipaste_2025-10-11_14-19-27.jpg)

![](assets/Snipaste_2025-10-11_14-45-46.jpg)

为什么getData要转成JSONObject？

测试了，redis。getData（）虽然返回类型标的是object，但实际getclass发现是JSONObject，实际返回类型以经被包装了一层就是JSONObject

核心原因：**数据类型不同导致反序列化行为不同**

1. **expireTime**JSON中为**纯数字**（如 1728556311000）反序列化工具能**明确推断**为 Long类型 → **直接转换成功**
2. **data**JSON中为**复杂对象**（如 {"id":1, "name":"店铺"}）反序列化工具**无法自动推断**具体类型（可能是 Shop、User等）→ 保守处理为通用容器 JSONObject→ **需二次转换**指定目标类型（如 Shop.class）

**一句话总结**：简单数字类型可自动识别，复杂对象需手动指定类型。

![](assets/Snipaste_2025-10-11_16-23-41.jpg)

为什么要休眠？热点key出现的条件有两个，1是高并发，2是数据库处理时间长，现在模拟数据库延迟时间长，看这个锁是否可靠

![](assets/Snipaste_2025-10-11_17-43-12.jpg)

![nipaste_2025-10-11_17-43-1](assets/Snipaste_2025-10-11_17-43-15.jpg)

![nipaste_2025-10-11_17-43-2](assets/Snipaste_2025-10-11_17-43-25.jpg)

为什么一开始可以查到，第2个和后面几个查不到，后面又能查到了，排查了半天！！！

原因是锁写错了，释放锁和抢夺锁不是同一个，第一个线程执行完后，能先查到id=2的redis缓存，但释放锁是删除了id=2的键，导致后面查不到为null，之后呢，新开的线程执行完了写入redis的逻辑，id=2的键又有了



### 总结：

缓存击穿要先预热（假设前提是热点key提前存在redis了），解决热点key被频繁访问，且更新数据库时间长，这段时间所有请求全打到服务器

缓存穿透解决数据既不在redis也不在数据库中，一次发送大量这样的数据全打到数据库

## 优惠券秒杀

### 全局唯一ID

![](assets/Snipaste_2025-10-12_13-55-03.jpg)

id规律性太明显：这里没有用自增长，因为订单号是暴露给用户的，规律明显会被用户猜到一些信息，比如我第一天下单id=10，第二天相同时间下单是100，那么一天时间就卖了90单

受单表数据量的限制，假设用户是100万，没人每天产生1个订单，订单量迅速增加，一年下来就可能数十亿了，如果两年，三年呢，单张表保存不了如此多的数据？如果不能就要保存到多张表，如果多张表都采用自增长，那么就会有重复id，如果一个用户订单出了问题，将来拿来问我们，这不就会出现问题吗，所以从业务角度订单id是不应该重复的

![](assets/Snipaste_2025-10-12_14-00-18.jpg)

唯一性：订单ID唯一

高可用：确保我任何时候来找你都有用，不然你挂了，其他业务没法展开

高性能：生成ID快，不然一个id几秒钟，整个业务都会被拖慢

递增性：整体是增长的，方便数据库做索引查询

安全性：不能有规律让用户猜到从而暴露出一些信息

![](assets/Snipaste_2025-10-12_14-08-07.jpg)

第一位是符号位，31位是时间戳，可以约定一个时间，从现在到那个时间的秒数就是时间戳，31位大概21亿秒多，能用69年左右，序列号就是redis自增的值了

首先这样肯定是唯一的，第一个时间不同，第二个时间相同，序列化不同，整体是单调递增的，因为时间越来越大，序列号也越来越大，安全性也能得到保障，规律不明显

### redis实现全局唯一ID

时间戳就用2022到UTC的秒数和now到UTC的秒数的差，是增长的，序列号就是从1开始自增，也是增长的

![](assets/Snipaste_2025-10-12_14-34-01.jpg)

不能这样写，因为这个业务过了5年，10年，这个key格式都不会变，第二个，序列号只有32位，自增到超过32位是有可能的，2的64次方大概是2万亿亿，2的32次方是40亿左右，所以不能永远使用同一个key，解决方案如下

![](assets/Snipaste_2025-10-12_14-40-42.jpg)

这样key每天不同，还能做统计

![](assets/Snipaste_2025-10-12_14-57-09.jpg)

补充：自增长那如果redis中没有就会创建，初始为1

代码

```java
package com.hmdp.utils;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.time.ZoneOffset;
import java.time.format.DateTimeFormatter;
@Component
public class RedisIdWorker {
    /**
     * 开始时间戳
     */
    public static final long BEGIN_TIMESTAMP=1640995200L;
    /**
     * 序列号位数
     */
    public static final int COUNT_BITS=32;
    private StringRedisTemplate stringRedisTemplate;
    public RedisIdWorker(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }
    public long nextId(String keyPrefix){
        //生成时间戳
        long nowSecond = LocalDateTime.now().toEpochSecond(ZoneOffset.UTC);
        //从1970-01-01 00:00:00 UTC到现在的总秒数
        long timestamp=-nowSecond-BEGIN_TIMESTAMP;
    
        //生成序列号
        String date = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy:MM:dd"));
        Long count = stringRedisTemplate.opsForValue().increment("icr:" + keyPrefix + ":" + date);
        //拼接
        return timestamp<<COUNT_BITS | count;
    }


}

```



拼接返回tiemstamp左移32位后，与count进行或运算，32位就变成了count的值

```java
void testIdWorker() throws InterruptedException {
        //300倒计时
        CountDownLatch countDownLatch = new CountDownLatch(300);
        //线程要执行的逻辑
        Runnable runnable=()->{
            for(int i=0;i<100;i++){
                long order = redisIdWorker.nextId("order");
                System.out.println(order);
            }
            //一个线程执行完后减一
            countDownLatch.countDown();
        };
        //开始时间
        long begin = System.currentTimeMillis();
        //将这个任务交给线程池中300个线程抢夺执行300次
        for(int i=0;i<300;i++){
            es.execute(runnable);
        }
        //没执行完就阻塞，直到300次执行完
        countDownLatch.await();
        //结束时间
        long end = System.currentTimeMillis();
        System.out.println(begin-end);
    }
```

测试逻辑

![](assets/Snipaste_2025-10-12_15-55-24.jpg)

UUID返回16进制的字符串，不具备单调性

刚才说的数据库自增不行是指多个表自己自增，这是一张表专门自增id，

### 实现优惠券秒杀下单

![](assets/Snipaste_2025-10-12_16-54-44.jpg)

![](assets/Snipaste_2025-10-12_19-16-05.jpg)

没写这个401，排查半天！！！401是未授权，指的是用户还未登录

### 库存超卖

![](assets/Snipaste_2025-10-12_19-31-13.jpg)

200个人抢一百张票，理论应该是50%，实际不到



![](assets/Snipaste_2025-10-12_19-31-27.jpg)

余额是负数

![](assets/Snipaste_2025-10-12_19-35-04.jpg)

正常情况下还剩1个库存，线程1查完扣减，线程2再查没剩的，但实际情况线程可能交叉执行

![](assets/Snipaste_2025-10-12_19-37-48.jpg)

线程1执行扣减之前，有很多线程也执行查询，就会出现超卖的情况，其实就是操作资源的代码有好几行，几个线程穿插执行

![](assets/Snipaste_2025-10-12_19-42-23.jpg)

乐观锁就是改数据库之前看有没有其他人改了，数据有没有变化，悲观锁性能不是很好，一般用乐观锁，所以怎么判断数据是否修改是关键

![](assets/Snipaste_2025-10-12_19-49-14.jpg)

版本号法，每次修改都会增加版本号，要判断有没有修改，只需要判断版本号即可

线程1先查库存和版本号，这时线程2也会查，同样会记录，线程1要修改时，检查库存发现大于1，要执行扣减操作，扣减之前会先看版本号符不符合，和原先一样符合，则进行扣减，线程2再扣减，再检查版本号，发现变化，则不进行扣减，执行扣减的逻辑就像图片的伪代码

![](assets/Snipaste_2025-10-12_19-53-03.jpg)

cas（compare and switch）法，查询库存同时查询版本号，更新库存也要更新版本号，这两个其实是1个事情，可以在修改前，查询stock是不是跟先前一样再修改

### 乐观锁解决超卖

![nipaste_2025-10-12_19-55-5](assets/Snipaste_2025-10-12_19-55-56.jpg)

第一次用乐观锁解决

![nipaste_2025-10-12_19-56-1](../../../../photo/edge/Snipaste_2025-10-12_19-56-11.jpg)

出现异常很高

![](assets/Snipaste_2025-10-12_19-55-37.jpg)

但没有超卖，安全问题解决了，为什么会出现这么多失败的情况

![](assets/Snipaste_2025-10-12_19-59-35.jpg)

原因是存货是100，线程1，2，3查的是100，1执行完后stock变成了99，其他线程执行时发现不是100，都操作失败了，其实没必要，没必要每次修改都看，只要最后一次就行了

![](assets/Snipaste_2025-10-12_20-02-59.jpg)

修改成大于0就行了，最后也是成功了，成功率有50%，完美符合预期

怎么在jemter里加token？

![](assets/Snipaste_2025-10-12_20-39-40.jpg)

先在浏览器登录一次，在复制reids的login:user的value值，粘贴到jmeter里的这里

navicat全删除只需要点一下上面的表格上后ctrl+a，就可以全选所有记录

![](assets/Snipaste_2025-10-12_20-52-07.jpg)

代码：

```java
 @Override
    public Result seckillVoucher(Long voucherId) {
        //查询优惠券
        SeckillVoucher voucher = seckillVoucherService.getById(voucherId);
        //秒杀活动是否开启
        if(voucher.getBeginTime().isAfter(LocalDateTime.now())){
            return Result.fail("秒杀活动未开启");
        }
        if(voucher.getEndTime().isBefore(LocalDateTime.now())){
            return Result.fail("秒杀活动已经结束");
        }
        //开启了，查询库存是否足够
        Integer stock = voucher.getStock();
        if(stock < 1){
            return Result.fail("库存不足");
        }
        Long userId = UserHolder.getUser().getId();
        synchronized (userId.toString().intern()){
        //库存不足，返回
            IVoucherOrderService aop =(IVoucherOrderService) AopContext.currentProxy();
            return aop.createVoucherOrder(voucherId);
        }
    }

 @Transactional
    public Result createVoucherOrder(Long voucherId) {
        Long userId = UserHolder.getUser().getId();



        //一人一单
        //查看用户是否已经下单
        int count = query().eq("user_id", userId).
                eq("voucher_id", voucherId).count();
        //如果下过单
        if(count > 0){
            return Result.fail("每人只能限购一次");
        }
        //足够，减库存
        boolean success=seckillVoucherService.update().setSql("stock=stock-1")
                .eq("voucher_id",voucherId).gt("stock",0).update();
        if(!success){
            return Result.fail("库存不足");
        }
        // 创建订单,查询数据库发现只要有3个id，其他不用我们管
        VoucherOrder voucherOrder = new VoucherOrder();
        //代金券id
        voucherOrder.setVoucherId(voucherId);
        //用户id
        voucherOrder.setUserId(UserHolder.getUser().getId());
        //订单id
        long orderId = redisIdWorker.nextId("order");
        voucherOrder.setId(orderId);
        //保存订单进数据库
        save(voucherOrder);
        return Result.ok(voucherOrder);

    }
```



### 实现一人一单功能

![](assets/Snipaste_2025-10-12_21-04-10.jpg)

一开始是这样实现的，但出现了下面的状况

![](assets/Snipaste_2025-10-12_20-58-18.jpg)

一个人买了10次，因为是判断存不存在，不是有没有修改过，只能用悲观锁方案

```java
 @Transactional
    public Result createVoucherOrder(Long voucherId) {
        Long userId = UserHolder.getUser().getId();



        //一人一单
        //查看用户是否已经下单
        int count = query().eq("user_id", userId).
                eq("voucher_id", voucherId).count();
        //如果下过单
        if(count > 0){
            return Result.fail("每人只能限购一次");
        }
        //足够，减库存
        boolean success=seckillVoucherService.update().setSql("stock=stock-1")
                .eq("voucher_id",voucherId).gt("stock",0).update();
        if(!success){
            return Result.fail("库存不足");
        }
        // 创建订单,查询数据库发现只要有3个id，其他不用我们管
        VoucherOrder voucherOrder = new VoucherOrder();
        //代金券id
        voucherOrder.setVoucherId(voucherId);
        //用户id
        voucherOrder.setUserId(UserHolder.getUser().getId());
        //订单id
        long orderId = redisIdWorker.nextId("order");
        voucherOrder.setId(orderId);
        //保存订单进数据库
        save(voucherOrder);
        return Result.ok(voucherOrder);

    }    }
```

![](assets/Snipaste_2025-10-12_21-52-59.jpg)

锁为什么是userid？

因为我们要防止的是不同线程获得相同用户id，执行一人一单时，一个查完发现没抢准备抢的时候，另一个也在查

为什么要加锁是userId.toString().intern()

因为tostring会new一个新对象，这样每次线程执行得到相同id后都会new一个新对象，那么显然就算id值的字符串是一样的也不会互斥，所以必须要加intern，使锁加在相同id值的同一个string对象上

为什么syrncronize要加在return方法上？

因为如果只加在方法内，那么在函数执行完之前，spring还没将事物提交，如果这时候有其他线程获得了锁，此时函数的逻辑还未写进数据库，其他线程获得锁在写入数据库之前查，依然会存在并发安全问题

为什么这里要加事务？

我的理解是确保优惠券减少和订单创立要么同时成功要么同时失败

注意：这里的调用这个createVoucherOrder函数是在外面这个大函数里面调用的，他实际是这个大函数的这个对象调用的，但事务想生效必须是代理对象对用，所以如果这里不是代理对象调用，是没有事务功能的

解决方案：1.获取当前代理对象，让当前接口实现create这个方法

![](assets/Snipaste_2025-10-12_22-03-51.jpg)

2.添加aspectj依赖

![](assets/Snipaste_2025-10-12_22-03-20.jpg)

为什么要添加依赖，原因如下（类似）：

 代码例子：调用MySQL但没装驱动

这是最常见的“编译过、运行错”场景，和你之前的问题逻辑完全一样：

```java
// 代码功能：连接MySQL数据库
import java.sql.Connection;
import java.sql.DriverManager;

public class TestMysql {
    public static void main(String[] args) throws Exception {
        // 1. 尝试连接MySQL（类似调用AopContext.currentProxy()）
        Connection conn = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/test", 
            "root", 
            "123456"
        );
    }
}
```

 情况说明：

1. **编译阶段**：  
   JDK自带java.sql.Connection和DriverManager类（类似spring-aop里的AopContext），所以代码能正常编译，没任何错误。  

2. **运行阶段**：  
   执行时会直接报错：java.sql.SQLException: No suitable driver found for jdbc:mysql://localhost:3306/test  
   原因是没引入mysql-connector-java依赖（类似没引aspectjweaver）——DriverManager知道“要连接MySQL”（有方法声明），但没有MySQL驱动里的“实际连接逻辑”（缺底层实现），根本连不上数据库。


简单说：编译只看“知道要做什么”，运行得看“有东西能真的做”。缺的那个依赖，就是“真的做事的东西”。

要不要我帮你整理一份**常见的“编译通过但运行报错”的场景清单**？比如数据库驱动、第三方工具类依赖等，方便你以后快速排查问题。



3.暴露代理

![](assets/Snipaste_2025-10-12_22-03-10.jpg)

为什么要加事务？

因为涉及多表操作，要保持数据一致性，要让这几个操作具备原子性

### 集群下的线程安全并发问题

怎么启动两台服务器？

1.拷贝当前启动项

![](assets/Snipaste_2025-10-13_14-48-35.jpg)

这样idea就会给我们整两台tomcat

我的是在这里，这个edit

![](assets/Snipaste_2025-10-13_14-55-02.jpg)

然后点那个蓝色的add

![](assets/Snipaste_2025-10-13_15-02-51.jpg)

![](assets/Snipaste_2025-10-13_15-04-27.jpg)

然后点蓝色的modify options

2.配置端口号

![](assets/Snipaste_2025-10-13_14-51-30.jpg)

进行负载均衡配置

1.改nginx.conf的配置文件

![](assets/Snipaste_2025-10-13_15-09-19.jpg)

![](assets/Snipaste_2025-10-13_15-34-24.jpg)

2.nginx重载，重启2次，停止命令nginx -s stop

![nipaste_2025-10-13_15-09-3](../../../../photo/edge/Snipaste_2025-10-13_15-09-31.jpg)

进行两次访问，http://localhost:8080/api/voucher/list/1

![](assets/Snipaste_2025-10-13_15-13-28.jpg)

绷不住了！！！

端口写错了，发的一直是8081端口！！！，还有注意发的方法，是post

![](assets/Snipaste_2025-10-13_16-00-58.jpg)

两个服务均进入了syncornize

![](assets/Snipaste_2025-10-13_16-32-54.jpg)

分布式的情况下有多个jvm运行，各自有各自的堆栈，常量池，锁监视器，线程1和线程2走的是jvm1的锁监视器，但是线程3，4走的是jvm2的锁监视器，此时jvm2的锁监视器是空的，所以线程1，3能获取成功，

结论：在集群模式下，有多个jvm的存在，每个jvm都有自己的锁，导致每个锁都有1个线程可以获取，从而又有线程并行



### 分布式锁

![](assets/Snipaste_2025-10-13_16-36-34.jpg)

线程1一旦获取成功，锁会记录当前线程

![](assets/Snipaste_2025-10-13_16-40-39.jpg)

高可用，大多时候获取锁的这个动作都是成功的，不然失败会导致业务出现问题

加锁本来就影响性能，因为线程串行执行，如果获取锁的这个动作很慢

安全性，如果出现异常，这个锁没被释放怎么办

![](assets/Snipaste_2025-10-13_16-47-03.jpg)

分布式锁实现的三种方式

在我们执行写操作时mysql会自动给我们分配一个锁

mysql的锁：当我们执行业务之前可以向mysql申请一个锁，等事务提交以后再释放这个锁，出现异常就回滚并释放锁,高可用方面支持主从 

mysql系统崩溃了，连接断开以后，会自动释放锁

redis不仅支持主从模式还支持集群模式，可用性方面好

高可用” 说白了就是**系统不容易出故障，就算出了一些小故障，也能接着正常提供服务**

主从是 “一主多从”，主节点写、从节点读，主要用来备份和分担读压力；集群是多个节点一起干活，数据分片存

“高性能” 说白了就是**系统处理数据、响应请求的速度快不快，能不能扛住大量的访问压力**+

![](assets/Snipaste_2025-10-13_16-57-00.jpg)

为了防止setnx执行完的时候失效，导致没有执行expire，陷入死锁，应该让set和expire要么一起成功，要么一起失败，可以写在一条命令，jdk中提供两种机制，一种是获取锁失败会阻塞等到锁释放，还有一种是非阻塞式的获取，尝试获取锁，如果我获取失败了，立即返回一个结果

这里用非阻塞式，因为阻塞对cpu资源有点浪费，阻塞实现起来也比较麻烦

### 实现redis的分布式锁版本1

先实现ILock，为什么？

```java
public interface ILock {
    /**
     * 尝试获取锁
     * @param timeoutSec 锁的超时时间，防止服务故障未释放锁，形成死锁
     * @return 返回true，代表获取成功,返回false，代表获取失败
     */
    boolean tryLock(Long timeoutSec);
}
```

具体实现类

```java
public class SimpleRedisLock implements ILock{

    private StringRedisTemplate stringRedisTemplate;
    private String name;
    public static final String KEY_PREFIX = "lock:";

    public SimpleRedisLock(StringRedisTemplate stringRedisTemplate, String name) {
        this.stringRedisTemplate = stringRedisTemplate;
        this.name = name;
    }

    @Override
    public boolean tryLock(Long timeoutSec) {
        //获取当前线程id
        long id = Thread.currentThread().getId();
        //设置成功代表获得了锁，不然获取失败
        Boolean success = stringRedisTemplate.opsForValue().setIfAbsent(KEY_PREFIX + name, id + "", timeoutSec, TimeUnit.SECONDS);
        //返回值类型是基础类型，这里的success会发生拆箱，如果是null，就错误了，因此这样写保险点
        return Boolean.TRUE.equals(success);
    }

    @Override
    public void unlock() {
        //删除redis的这个键，代表释放锁
        stringRedisTemplate.delete(KEY_PREFIX + name);
    }
}
```

修改service里面的逻辑

```java
@Override
    public Result seckillVoucher(Long voucherId) {
        //查询优惠券
        SeckillVoucher voucher = seckillVoucherService.getById(voucherId);
        //秒杀活动是否开启
        if(voucher.getBeginTime().isAfter(LocalDateTime.now())){
            return Result.fail("秒杀活动未开启");
        }
        if(voucher.getEndTime().isBefore(LocalDateTime.now())){
            return Result.fail("秒杀活动已经结束");
        }
        //开启了，查询库存是否足够
        Integer stock = voucher.getStock();
        if(stock < 1){
            return Result.fail("库存不足");
        }
        Long userId = UserHolder.getUser().getId();
        //只要实现同一个用户不重复下单，如果是多线程抢一个用户，就只让1个成功,因此上锁的是userid
        SimpleRedisLock orderLock = new SimpleRedisLock(stringRedisTemplate, "order:" + userId);
        //这里原本是10，因为我们要测试，所以是1200
        boolean isLock = orderLock.tryLock(1200L);
        //这里最好写失败的逻辑，如果写成功还要嵌套，不够优雅
        if(!isLock){
            return Result.fail("一个人只能下单一次");
        }
        //库存不足，返回
        try {
            IVoucherOrderService aop =(IVoucherOrderService) AopContext.currentProxy();
            return aop.createVoucherOrder(voucherId);
        } finally {
            orderLock.unlock();
        }

    }
```

![](assets/Snipaste_2025-10-13_17-36-28.jpg)

可以看到8082是获取失败的，8081是获取成功的，因为两个线程都是从redis获取的，对两个线程都是可见的

### redis分布式锁的误删问题

![](assets/Snipaste_2025-10-13_17-51-43.jpg)

如果线程1获得了锁，执行一段时间超过了锁的过期时间，这时候线程2获取锁执行完，这时线程1执行完释放锁，但这时候释放的是线程2的锁，线程2业务继续执行，这时线程3获得锁也开始执行任务

解决方案：只要释放锁的时候看一下是不是自己这个线程的就行了，因此业务逻辑要改变，如下图

![](assets/Snipaste_2025-10-13_17-52-17.jpg)

### 解决redis分布式锁误删问题

![](assets/Snipaste_2025-10-14_10-27-45.jpg)

每个jvm都会为一个线程分配id，这个id是增长的，不同jvm的线程id可能一样，

代码

```java
public class SimpleRedisLock implements ILock{

    private StringRedisTemplate stringRedisTemplate;
    private String name;
    public static final String KEY_PREFIX = "lock:";
    //得到标识，解决不同jvm但线程id可能一样，这个true是去除连字符
    public static final String ID_PREFIX = UUID.randomUUID(true).toString()+"-";

    public SimpleRedisLock(StringRedisTemplate stringRedisTemplate, String name) {
        this.stringRedisTemplate = stringRedisTemplate;
        this.name = name;
    }

    @Override
    public boolean tryLock(Long timeoutSec) {
        //获取当前线程id
        //加上id_prefix,这是每个线程的唯一不重复的标识，解决分布式锁误删:1.锁加上标识2.释放锁前检查是不是自己的锁
        String threadId = ID_PREFIX+Thread.currentThread().getId();
        //设置成功代表获得了锁，不然获取失败
        Boolean success = stringRedisTemplate.opsForValue().setIfAbsent(KEY_PREFIX + name, threadId + "", timeoutSec, TimeUnit.SECONDS);
        //返回值类型是基础类型，这里的success会发生拆箱，如果是null，就错误了，因此这样写保险点
        return Boolean.TRUE.equals(success);
    }

    @Override
    public void unlock() {
        //删除之前检查是否是自己线程的这个锁
        //获取要删除锁的线程标识
        String delThreadId = stringRedisTemplate.opsForValue().get(KEY_PREFIX + name);
        if ((ID_PREFIX+Thread.currentThread().getId()).equals(delThreadId)) {
            //删除redis的这个键，代表释放锁
            stringRedisTemplate.delete(KEY_PREFIX + name);
        }

    }
}

```

测试：

1.启动两个服务2.一个服务debug到获取锁，之后在redis中删除（模拟锁过期）3.让8082这个服务执行获取锁4.让8081释放锁，发现没释放5.让8082释放，发现成功释放

### 分布式锁的原子性问题

![](assets/Snipaste_2025-10-14_10-32-59.jpg)

当线程1获取锁成功后执行一段业务，这时要释放锁，检查完发现是自己的锁即将要释放时,jvm进行full gc阻塞了，导致还没释放，阻塞的这段时间锁过期了，就在这时其他进程获取锁获取成功，执行业务然后线程1阻塞恢复过来了释放锁，线程2的锁就被线程1丢了，解决方案就是让检查锁和释放锁的两个操作保持1个原子性

### Lua脚本解决多条命令原子性问题

![](assets/Snipaste_2025-10-14_10-54-31.jpg)

redis里面的事务最后是批处理的，就是说，没法先查redis的标识，然后在java中判断是否是自己这个线程的锁，最后再在redis中释放这个锁，就没法解决上面的问题（有办法，但很麻烦）

Redis内置了Lua解释器

可以直接在Redis服务器端执行Lua脚本

为什么用lua语言写脚本？视频没说

![](assets/Snipaste_2025-10-14_11-14-40.jpg)

脚本本质上就是字符串，要用双引号括起来，0代表只有0个参数，这样拓展性不是很好，因为没法传参，可以不写那么死，允许参数传参，同时脚本（也可以看成1个函数，具有函数的功能）里面的内容可以用占位符，然后在外面传参

这个eval没有全拼

因为redis里面如mset可以设置多个键和参数，因此script后面可以跟参数，如果是2，就是参数2后面连续的两个就是key

在lua语言中数组下标是从1开始

![![img](file:///E:/java/%E9%9D%A2%E8%AF%95%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE/%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE/md/assets/Snipaste_2025-10-14_11-18-03.jpg?lastModify=1760412105)](assets/Snipaste_2025-10-14_11-18-03.jpg)

点击蓝色的选择语言可以在写lua时高亮

![](assets/Snipaste_2025-10-14_11-21-28.jpg)

先想清楚再写

![](assets/Snipaste_2025-10-14_11-28-48.jpg)

### 使用lua脚本改造分布式锁

![](assets/Snipaste_2025-10-14_12-28-17.jpg)

其实都能和命令对应上

代码如下

```lua
---lua脚本
--- Generated by EmmyLua(https://github.com/EmmyLua)
--- Created by Administrator.
--- DateTime: 2025-10-14 12:38
---
---比较线程标识与锁中的标识是否一致
if(redis.call('get',KEYS[1])==ARGV[1]) then
    ---释放锁
    return redis.call('del',KEYS[1])
end
return 0
```

锁的升级如下，升级的主要是释放锁的方法

```java
package com.hmdp.utils;

import cn.hutool.core.lang.UUID;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;

import java.util.Collections;
import java.util.concurrent.TimeUnit;

public class SimpleRedisLock implements ILock{

    private StringRedisTemplate stringRedisTemplate;
    private String name;
    public static final String KEY_PREFIX = "lock:";
    //得到标识，解决不同jvm但线程id可能一样，这个true是去除连字符
    public static final String ID_PREFIX = UUID.randomUUID().toString(true)+"-";
    //主要是这个地方升级
    public static final DefaultRedisScript<Long> UNLOCK_SCRIPT;
    static {
        UNLOCK_SCRIPT = new DefaultRedisScript<>();
        UNLOCK_SCRIPT.setLocation(new ClassPathResource("unlock.lua"));
        //这个必须要有
        UNLOCK_SCRIPT.setResultType(Long.class);
    }

    public SimpleRedisLock(StringRedisTemplate stringRedisTemplate, String name) {
        this.stringRedisTemplate = stringRedisTemplate;
        this.name = name;
    }

    @Override
    public boolean tryLock(Long timeoutSec) {
        //获取当前线程id
        //加上id_prefix,这是每个线程的唯一不重复的标识，解决分布式锁误删:1.锁加上标识2.释放锁前检查是不是自己的锁
        String threadId = ID_PREFIX+Thread.currentThread().getId();
        //设置成功代表获得了锁，不然获取失败
        Boolean success = stringRedisTemplate.opsForValue().setIfAbsent(KEY_PREFIX + name, threadId + "", timeoutSec, TimeUnit.SECONDS);
        //返回值类型是基础类型，这里的success会发生拆箱，如果是null，就错误了，因此这样写保险点
        return Boolean.TRUE.equals(success);
    }

//    @Override
//    public void unlock() {
//        //删除之前检查是否是自己线程的这个锁
//        //获取要删除锁的线程标识
//        String delThreadId = stringRedisTemplate.opsForValue().get(KEY_PREFIX + name);
//        if ((ID_PREFIX+Thread.currentThread().getId()).equals(delThreadId)) {
//            //删除redis的这个键，代表释放锁
//            stringRedisTemplate.delete(KEY_PREFIX + name);
//        }
//
//    }
    @Override
    public void unlock() {
        //获取当前线程id
        //加上id_prefix,这是每个线程的唯一不重复的标识，解决分布式锁误删:1.锁加上标识2.释放锁前检查是不是自己的锁
        String threadId = ID_PREFIX+Thread.currentThread().getId();

        stringRedisTemplate.execute(UNLOCK_SCRIPT, Collections.singletonList(KEY_PREFIX+name),threadId);
        //返回值类型是基础类型，这里的success会发生拆箱，如果是null，就错误了，因此这样写保险点

    }
}

```

![](assets/Snipaste_2025-10-14_13-51-47.jpg)

### Redission功能介绍

![](assets/Snipaste_2025-10-14_14-08-06.jpg)

1.不可重入，假如a方法要抢锁调用b，b也需要这把锁，但由于a持有这把锁，且这个锁是不可重入的，b抢不到，进入等待阶段，等锁的释放，但a没执行完又释放不了进入死锁

4.主从一致性，由于主从同步存在延迟，如果主节点刚set执行完，宕机，这时从节点还没有同步这个锁，其他线程就又可以抢夺这个锁

![](assets/Snipaste_2025-10-14_14-09-09.jpg)

### redission快速入门

![nipaste_2025-10-14_14-11-0](assets/Snipaste_2025-10-14_14-11-01.jpg)

 ![nipaste_2025-10-14_14-12-2](../../../../photo/edge/Snipaste_2025-10-14_14-12-21.jpg)

```java
@Service
public class VoucherOrderServiceImpl extends ServiceImpl<VoucherOrderMapper, VoucherOrder> implements IVoucherOrderService {

    @Autowired
    private ISeckillVoucherService seckillVoucherService;
    @Autowired
    private RedisIdWorker redisIdWorker;
    @Autowired
    private StringRedisTemplate stringRedisTemplate;
    @Autowired
    private RedissonClient redissonClient;

    @Override
    public Result seckillVoucher(Long voucherId) {
        //查询优惠券
        SeckillVoucher voucher = seckillVoucherService.getById(voucherId);
        //秒杀活动是否开启
        if(voucher.getBeginTime().isAfter(LocalDateTime.now())){
            return Result.fail("秒杀活动未开启");
        }
        if(voucher.getEndTime().isBefore(LocalDateTime.now())){
            return Result.fail("秒杀活动已经结束");
        }
        //开启了，查询库存是否足够
        Integer stock = voucher.getStock();
        if(stock < 1){
            return Result.fail("库存不足");
        }
        Long userId = UserHolder.getUser().getId();
        //只要实现同一个用户不重复下单，如果是多线程抢一个用户，就只让1个成功,因此上锁的是userid
        SimpleRedisLock orderLock = new SimpleRedisLock(stringRedisTemplate, "order:" + userId);
        //这里原本是10，因为我们要测试，所以是1200
//        boolean isLock = orderLock.tryLock(1200L);
        RLock lock = redissonClient.getLock("lock:order:" + userId);
        boolean isLock = lock.tryLock();
        //这里最好写失败的逻辑，如果写成功还要嵌套，不够优雅
        if(!isLock){
            return Result.fail("一个人只能下单一次");
        }
        //库存不足，返回
        try {
            IVoucherOrderService aop =(IVoucherOrderService) AopContext.currentProxy();
            return aop.createVoucherOrder(voucherId);
        } finally {
            lock.unlock();
        }

    }
    @Transactional
    public Result createVoucherOrder(Long voucherId) {
        Long userId = UserHolder.getUser().getId();
        //一人一单
        //查看用户是否已经下单
        int count = query().eq("user_id", userId).
                eq("voucher_id", voucherId).count();
        //如果下过单
        if(count > 0){
            return Result.fail("每人只能限购一次");
        }
        //足够，减库存
        boolean success=seckillVoucherService.update().setSql("stock=stock-1")
                .eq("voucher_id",voucherId).gt("stock",0).update();
        if(!success){
            return Result.fail("库存不足");
        }
        // 创建订单,查询数据库发现只要有3个id，其他不用我们管
        VoucherOrder voucherOrder = new VoucherOrder();
        //代金券id
        voucherOrder.setVoucherId(voucherId);
        //用户id
        voucherOrder.setUserId(UserHolder.getUser().getId());
        //订单id
        long orderId = redisIdWorker.nextId("order");
        voucherOrder.setId(orderId);
        //保存订单进数据库
        save(voucherOrder);
        return Result.ok(voucherOrder);

    }
}

```

### redission的可重入原理

![](assets/Snipaste_2025-10-14_16-30-43.jpg)

按照流程图，执行method1的方法时，当获取成功时，调用method2时因为有nx，所以无法再获取锁

注意：可重入锁的原理就是获得锁的时候，会看一下这个锁是不是同一个线程的，但他还有个计数器，就是获取锁的时候会加1，release释放锁的时候计数器会减一，现在既要记录线程标识又要记录调用次数，string类型显然不行，但哈希满足，可以在key上记录线程标识，然后value记录重复次数

![](assets/Snipaste_2025-10-14_16-48-19.jpg)

因为hash中不存在nx，所以逻辑得变，先判断锁存不存在，以下是lua实现脚本

为什么需要lua脚本？因为redis事务是批处理的，假设一个业务需要锁，在释放锁的时候，为了防止锁误删，需要获取这个锁的线程标识和自己的线程标识进行比对，自己的线程标识是在java里的，就是说我们要完成查锁的线程标识，比对，释放锁一次性完成，显然只用redis基本命令是完不成的，需要用lua脚本

为什么这实现了互斥？因为会先看key，可以是一样的再看线程标识，发现不是自己的，就不能获取，逻辑类似是否存在相同的key相同的逻辑标识，如果没有也不会增加key自己的逻辑标识，而是直接返回

![](assets/Snipaste_2025-10-14_16-51-20.jpg)

![](assets/Snipaste_2025-10-14_16-56-21.jpg)

源码：

![](assets/Snipaste_2025-10-14_17-06-02.jpg)

![nipaste_2025-10-14_17-09-2](../../../../photo/edge/Snipaste_2025-10-14_17-09-29.jpg)

### redission的锁重试和watch-dog机制

![](assets/Snipaste_2025-10-14_19-46-25.jpg)

![](assets/Snipaste_2025-10-14_17-32-31.jpg)

第一个参数就是等待时间，如果第一次获取失败，在等待时间内再次获取，有了这个参数，就相当于开启了重试机制，第二个参数就是失效的时间，unit是对第一个参数的

追源码

![](assets/Snipaste_2025-10-14_17-36-11.jpg)

![nipaste_2025-10-14_17-36-4](assets/Snipaste_2025-10-14_17-36-44.jpg)

尝试获取锁

![nipaste_2025-10-14_17-36-5](assets/Snipaste_2025-10-14_17-36-55.jpg)

![nipaste_2025-10-14_17-37-3](assets/Snipaste_2025-10-14_17-37-32.jpg)

如果leaseTime不是-1，说明不开启watchdog机制，就会返回true

![nipaste_2025-10-14_17-38-4](../../../../photo/edge/Snipaste_2025-10-14_17-38-43.jpg)

注意看绿色部分，失败返回的是nil，相当于java的null，成功返回的是pttl，就是多少毫秒过期，因此上一张图片的第一个if里面返回就是pttl

![nipaste_2025-10-14_17-37-3](assets/Snipaste_2025-10-14_17-37-32.jpg)

如果leasetime不是-1，就会开启watchdog机制，这个future是因为这是一个异步的函数，执行完了没有不知道，等会回来再看

![](assets/Snipaste_2025-10-14_17-44-22.jpg)

这就是上面执行结束后返回剩余有效期

![](assets/Snipaste_2025-10-14_17-46-16.jpg)

回到这，如果ttl是null，就代表获取成功，如果不是就要判断剩余等待时间，time就是剩下的时间，判断time是否大于0，不是就返回false

![](assets/Snipaste_2025-10-14_17-49-34.jpg)

如果time>=0,就订阅并等待释放锁的信号，因为刚刚获取锁，这时候再获取大概率还是失败的，这时候就会订阅，等到执行完结束收到订阅消息了再去夺锁，因为收到的时间是不一定的，所以也是个future，await就是等待，等到剩下的时间结束取消订阅，返回false，如果收到订阅消息了，看下面

![](assets/Snipaste_2025-10-14_17-53-56.jpg)

再次计算剩余时间，如果不剩直接返回，否则就重复获取，如果获取成功返回，失败就检查是否超时，超时返回

![](assets/Snipaste_2025-10-14_17-58-23.jpg)

选择 ttl（锁自动释放时间）和 time（剩余等待时间）中**较短的一个**作为等待时间。如果锁在超时前被释放，线程会被立即唤醒。

如果还有剩余等待时间就重复上面的where逻辑

上面解决了重试问题，接下来是怎么保证超时问题

![](assets/Snipaste_2025-10-14_19-42-34.jpg)

![nipaste_2025-10-14_19-42-4](assets/Snipaste_2025-10-14_19-42-47.jpg)

![nipaste_2025-10-14_19-44-1](../../../../photo/edge/Snipaste_2025-10-14_19-44-10.jpg)

如果leasetime是-1，开启watchdog机制，上面的ttlRemainingFuture执行成功了，现在进行回调，如果获得锁成功了，更新过期时间

![](assets/Snipaste_2025-10-14_19-53-17.jpg)

![nipaste_2025-10-14_19-53-4](../../../../photo/edge/Snipaste_2025-10-14_19-53-49.jpg)

这个entryname就是id+name

接着回到上图

![](assets/Snipaste_2025-10-14_19-57-25.jpg)

这个putifabsent就是如果是新的就加进去，如果是旧的已经加过了，返回的就是旧的，保证同一个锁拿到的是同一个entry

**启动保姆**：如果这个锁是第一次需要续期，就**启动一个定时任务**（renewExpiration），这个任务会每隔一段时间就去Redis那把锁的过期时间延长。

![](assets/Snipaste_2025-10-14_20-08-25.jpg)

进入renew，执行了一个定时任务

![nipaste_2025-10-14_20-08-4](assets/Snipaste_2025-10-14_20-08-43.jpg)

更新有效期

![nipaste_2025-10-14_20-09-1](../../../../photo/edge/Snipaste_2025-10-14_20-09-17.jpg)

用redis更新有效期

![](assets/Snipaste_2025-10-14_20-11-31.jpg)

当执行renew这个函数时会开启一个任务，这个任务会在10秒钟后执行（对应internalLockLeaseTime/3）,更新完有效期就会递归调用自己renewExpiration

所以总结这个entry就是封装了一个线程id，一个定时任务

![nipaste_2025-10-14_20-17-2](assets/Snipaste_2025-10-14_20-17-27.jpg)

释放锁，首先调用cancelExpiration

![nipaste_2025-10-14_20-17-5](../../../../photo/edge/Snipaste_2025-10-14_20-17-54.jpg)

之后删除entry中的id和定时任务

看门狗简短，

*它每隔10秒（默认）** 去检查一次：•“主人，你的业务做完了吗？”•如果没做完，它就**把锁的过期时间重新刷新到30秒**。

•**直到你业务完成，手动释放锁**，看门狗才下班。

![](assets/Snipaste_2025-10-14_20-28-09.jpg)

注意流程图可能和源码顺序有所出入，这里注意结合看ttl是否为null，如果是的话，那么一定会往下面走，只要往下面走就一定会返回true，只是分情况

接下来是看门狗机制：

![76059096804](assets/1760590968042.png)

这个获取锁是异步的，如果获取成功锁，就会执行回调函数，回调函数中调用了个函数，函数功能就是定时任务，定期检查锁是否存在，充值过期时间，然后递归调用自身

代码：

```java
 private <T> RFuture<Long> tryAcquireAsync(long waitTime, long leaseTime, TimeUnit unit, long threadId) {
        if (leaseTime != -1) {
            return tryLockInnerAsync(waitTime, leaseTime, unit, threadId, RedisCommands.EVAL_LONG);
        }
        RFuture<Long> ttlRemainingFuture = tryLockInnerAsync(waitTime,
                                                commandExecutor.getConnectionManager().getCfg().getLockWatchdogTimeout(),
                                                TimeUnit.MILLISECONDS, threadId, RedisCommands.EVAL_LONG);
        ttlRemainingFuture.onComplete((ttlRemaining, e) -> {
            if (e != null) {
                return;
            }

            // lock acquired
            if (ttlRemaining == null) {
                scheduleExpirationRenewal(threadId);
            }
        });
        return ttlRemainingFuture;
    }
```



![](assets/Snipaste_2025-10-14_21-32-06.jpg)

![](assets/Snipaste_2025-10-15_12-43-38.jpg)

### redission的multilock原理

![](assets/Snipaste_2025-10-14_23-07-08.jpg)

redis有主从模式，主节点负责写，从节点负责读

当一个客户端发送写操作时，redis主节点正在写，然后进行主从同步，这时如果redis主节点故障，首先断开客户端连接，会有哨兵机制发现，并选择一个从节点作为主节点，此时锁没有写进新的主节点，因此其他线程就可以获取锁了，但原先的线程没有释放锁，这就是分布式锁主从一致性问题

![](assets/Snipaste_2025-10-14_23-11-02.jpg)

解决方案：不要主从，所有节点都是独立节点，以前是只要向master节点获取锁，现在是要获取所有节点的锁，如果嫌弃一台挂了就会少一台，可以给每个独立节点分别建立主从关系】

怎么启动多个redis实例？

1.复制1份配置文件

![](assets/Snipaste_2025-10-15_13-04-27.jpg)

2.修改配置文件中的端口号

![](assets/Snipaste_2025-10-15_13-05-42.jpg)

3.启动redis服务

![](assets/Snipaste_2025-10-15_13-06-31.jpg)

4.检查是否已经开启

![](assets/Snipaste_2025-10-15_13-07-30.jpg)

开始进行测试

@beforeEach有什么功能？

![](assets/Snipaste_2025-10-15_13-11-13.jpg)

**标记一个方法，让该方法在每个测试方法执行之前都会自动运行一次**

![](assets/Snipaste_2025-10-15_13-16-34.jpg)

*原子性获取**：尝试同时获取 lock1、lock2、lock3三个独立的锁

**全有或全无**：•**成功**：只有三个锁都获取成功时，联锁才算获取成功•**失败**：任何一个锁获取失败，整个联锁操作失败，已获取的锁会自动释放

![](assets/Snipaste_2025-10-15_13-47-18.jpg)

rumaintime就是剩余等待时间，如果有waittime就会取代remaintime，lockwaittime和remaintime一样的，锁失败是0，有什么用，等一会知道，acquirelocks是获取成功的锁，进行迭代，如果没有waittime和leasetime，只获取一次，否则会有重试机制

![](assets/Snipaste_2025-10-15_13-53-55.jpg)

如果获取锁成功就加进获取锁成功的列表里

![76050771276](assets/1760507712764.png)

如果剩余时间不是-1，remiantime减去刚刚得到锁的时间，如果现在的剩余时间小于0，就释放锁，剩下就是for循环，重复上面过程

![](assets/Snipaste_2025-10-15_14-13-42.jpg)

没看懂这段，如果获取锁失败，用锁的总数减去获取成功的锁的数量，如果等于跳出循环（就是说只有把所有锁都拿到才能跳出循环），不等于

![](assets/Snipaste_2025-10-15_14-15-11.jpg)

因为获取锁的时间不一样，过期时间就不一样，为了防止有的锁释放了，有的锁没释放，更新锁的有效期。

为什么leasetiem不是-1，因为如果leasetime是-1，就会触发看门狗机制

完整源码：

```java
@Override
    public boolean tryLock(long waitTime, long leaseTime, TimeUnit unit) throws InterruptedException {
//        try {
//            return tryLockAsync(waitTime, leaseTime, unit).get();
//        } catch (ExecutionException e) {
//            throw new IllegalStateException(e);
//        }
        long newLeaseTime = -1;
        if (leaseTime != -1) {
            if (waitTime == -1) {
                newLeaseTime = unit.toMillis(leaseTime);
            } else {
                newLeaseTime = unit.toMillis(waitTime)*2;
            }
        }
        
        long time = System.currentTimeMillis();
        long remainTime = -1;
        if (waitTime != -1) {
            remainTime = unit.toMillis(waitTime);
        }
        long lockWaitTime = calcLockWaitTime(remainTime);
        
        int failedLocksLimit = failedLocksLimit();
        List<RLock> acquiredLocks = new ArrayList<>(locks.size());
        for (ListIterator<RLock> iterator = locks.listIterator(); iterator.hasNext();) {
            RLock lock = iterator.next();
            boolean lockAcquired;
            try {
                if (waitTime == -1 && leaseTime == -1) {
                    lockAcquired = lock.tryLock();
                } else {
                    long awaitTime = Math.min(lockWaitTime, remainTime);
                    lockAcquired = lock.tryLock(awaitTime, newLeaseTime, TimeUnit.MILLISECONDS);
                }
            } catch (RedisResponseTimeoutException e) {
                unlockInner(Arrays.asList(lock));
                lockAcquired = false;
            } catch (Exception e) {
                lockAcquired = false;
            }
            
            if (lockAcquired) {
                acquiredLocks.add(lock);
            } else {
                if (locks.size() - acquiredLocks.size() == failedLocksLimit()) {
                    break;
                }

                if (failedLocksLimit == 0) {
                    unlockInner(acquiredLocks);
                    if (waitTime == -1) {
                        return false;
                    }
                    failedLocksLimit = failedLocksLimit();
                    acquiredLocks.clear();
                    // reset iterator
                    while (iterator.hasPrevious()) {
                        iterator.previous();
                    }
                } else {
                    failedLocksLimit--;
                }
            }
            
            if (remainTime != -1) {
                remainTime -= System.currentTimeMillis() - time;
                time = System.currentTimeMillis();
                if (remainTime <= 0) {
                    unlockInner(acquiredLocks);
                    return false;
                }
            }
        }

        if (leaseTime != -1) {
            List<RFuture<Boolean>> futures = new ArrayList<>(acquiredLocks.size());
            for (RLock rLock : acquiredLocks) {
                RFuture<Boolean> future = ((RedissonLock) rLock).expireAsync(unit.toMillis(leaseTime), TimeUnit.MILLISECONDS);
                futures.add(future);
            }
            
            for (RFuture<Boolean> rFuture : futures) {
                rFuture.syncUninterruptibly();
            }
        }
        
        return true;
    }
```



流程图

![76058876017](assets/1760588760172.png)

![](assets/Snipaste_2025-10-15_14-20-48.jpg)

### 异步秒杀思路

怎么让redis有那么多用户的token

解决方案：测试类查询用户就，让每个用户调用部分登录的逻辑

```java
@Test
    void testGenerateTokens(){
        ArrayList<Integer> list = new ArrayList<>();
        for(int i=0;i<1000;i++){
            list.add(i);
        }
        List<User> users = userMapper.selectBatchIds(list);
        for(User user:users){
            //生成token
            String token = UUID.randomUUID().toString();
            //将user信息转成map
            UserDTO userDTO = BeanUtil.copyProperties(user, UserDTO.class);

            Map<String, Object> map = BeanUtil.beanToMap(userDTO,new HashMap<>(), CopyOptions.create()
                    .setIgnoreNullValue(true)
                    .setFieldValueEditor((fieldName, fieldValue) -> fieldValue.toString()));
            //把用户信息保存redis中key是login:user:+token
            stringRedisTemplate.opsForHash().putAll(RedisConstants.LOGIN_USER_KEY+token,map);
            stringRedisTemplate.expire(RedisConstants.LOGIN_USER_KEY,RedisConstants.LOGIN_USER_TTL,TimeUnit.MINUTES);

        }
    }
```

用jmeter测试，怎么得到一千个token

1.修改程序，记录token，并写进一个文件里

```java
@Test
    void testGenerateTokens(){
        ArrayList<Integer> list = new ArrayList<>();
        for(int i=0;i<1000;i++){
            list.add(i);
        }
        List<User> users = userMapper.selectBatchIds(list);
        ArrayList<String> strings = new ArrayList<>();
        for(User user:users){
            //生成token
            String token = UUID.randomUUID().toString();
            strings.add(token);
            //将user信息转成map
            UserDTO userDTO = BeanUtil.copyProperties(user, UserDTO.class);

            Map<String, Object> map = BeanUtil.beanToMap(userDTO,new HashMap<>(), CopyOptions.create()
                    .setIgnoreNullValue(true)
                    .setFieldValueEditor((fieldName, fieldValue) -> fieldValue.toString()));
            //把用户信息保存redis中key是login:user:+token
            stringRedisTemplate.opsForHash().putAll(RedisConstants.LOGIN_USER_KEY+token,map);
            stringRedisTemplate.expire(RedisConstants.LOGIN_USER_KEY,RedisConstants.LOGIN_USER_TTL,TimeUnit.MINUTES);

        }
        // 2. 指定文件路径（使用正斜杠避免转义问题）
        String filePath = "E:/java/面试思维导图/思维导图/md/user-token.txt";

        // 3. 写入文件
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(filePath))) {
            for (String line : strings) {
                writer.write(line);    // 写入一行内容
                writer.newLine();      // 写入换行符
            }
            System.out.println("文件已成功写入: " + filePath);
        } catch (IOException e) {
            System.err.println("写入文件时出错: " + e.getMessage());
            e.printStackTrace();
        }
    }
```

2.修改jmeter

![](assets/Snipaste_2025-10-15_14-49-26.jpg)

![](assets/Snipaste_2025-10-15_14-52-33.jpg)

测试结果，可以看到平均500ms

![](assets/Snipaste_2025-10-15_14-56-36.jpg)



![](assets/Snipaste_2025-10-15_15-15-46.jpg)

老师的意思说整个业务流程都是串行执行的，每个请求的耗时就是每个业务的耗时之和，其中查询优惠券，查询订单，减库存，创建订单都是走的数据库，数据库并发能力本身比较差，更何况减库存和创建订单还是写操作，另外避免安全问题，在一部分上外面还加了锁

![](assets/Snipaste_2025-10-15_15-22-50.jpg)

优化思路，分成两部分，将判断秒杀库存和校验一人一单和其他分隔开，因为这两个操作用时短，主线程就判断用户的购买资格，如果有资格再开一个线程去执行，减库存，创建订单等耗时久的工作，但查询优惠券和查询订单依然要走数据库，受到数据库性能的拖累，解决方案就是让这两部分的信息放进redis中，让主线程访问redis

nginx先找redis判断用户有无资格，这里不能让redis再找tomcat了，再找又是串行执行，性能没有增加，反而降低了，应该交给一个线程去执行tomcat这部分

如何在redis中进行秒杀库存判断，和校验一人一单呢？

![](assets/Snipaste_2025-10-15_15-32-03.jpg)

要判断一人一单，如果库存很多，用户就会很多，需要满足key能存一个list，其次一人一单，用户id不能重复，用set

### 基于redis完成资格秒杀判断

![](assets/Snipaste_2025-10-15_15-44-11.jpg)

首先将优惠券信息保存到redis

![nipaste_2025-10-15_15-46-0](../../../../photo/edge/Snipaste_2025-10-15_15-46-05.jpg)

这里不用添加过期，因为需要永久保存在redis中，如果不需要，我们手动删除就可以了

第二步，写脚本,可以照这种思考模式，先写参数，再写key，最后写业务

```lua
-- 1.参数列表
-- 1.1.优惠券id
local voucherId = ARGV[1]
-- 1.2.用户id
local userId = ARGV[2]

-- 2.数据key
-- 2.1.库存key
local stockKey = 'seckill:stock:' .. voucherId
-- 2.2.订单key
local orderKey = 'seckill:order:' .. voucherId

-- 3.脚本业务
-- 3.1.判断库存是否充足 get stockKey
if(tonumber(redis.call('get', stockKey)) <= 0) then
    -- 3.2.库存不足，返回1
    return 1
end

-- 3.2.判断用户是否下单 SISMEMBER orderKey userId
if(redis.call('sismember', orderKey, userId) == 1) then
    -- 3.3.存在，说明是重复下单，返回2
    return 2
end
-- 3.4.扣库存 incrby stockKey -1
redis.call('incrby', stockKey, -1)
-- 3.5.下单（保存用户）sadd orderKey userId
redis.call('sadd', orderKey, userId)
return 0
```

代码：

```java
package com.hmdp.service.impl;

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.hmdp.dto.Result;
import com.hmdp.dto.UserDTO;
import com.hmdp.entity.SeckillVoucher;
import com.hmdp.entity.VoucherOrder;
import com.hmdp.mapper.VoucherOrderMapper;
import com.hmdp.service.ISeckillVoucherService;
import com.hmdp.service.IVoucherOrderService;
import com.hmdp.utils.RedisIdWorker;
import com.hmdp.utils.UserHolder;
import lombok.extern.slf4j.Slf4j;
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import org.springframework.aop.framework.AopContext;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import javax.annotation.PostConstruct;
import java.util.Collections;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * <p>
 *  服务实现类
 * </p>
 *
 * @author 虎哥
 * @since 2021-12-22
 */
@Slf4j
@Service
public class VoucherOrderServiceImpl extends ServiceImpl<VoucherOrderMapper, VoucherOrder> implements IVoucherOrderService {

    @Autowired
    private ISeckillVoucherService seckillVoucherService;
    @Autowired
    private RedisIdWorker redisIdWorker;
    @Autowired
    private StringRedisTemplate stringRedisTemplate;
    @Autowired
    private RedissonClient redissonClient;

    private BlockingQueue<VoucherOrder> orderTasks=new ArrayBlockingQueue<>(1024*1024);
    private static final DefaultRedisScript<Long> SECKILL_SCRIPT;
    private static final ExecutorService SECKILL_ORDER_EXECUTOR= Executors.newSingleThreadExecutor();
    private IVoucherOrderService aop;
    @PostConstruct
    private void init(){
        SECKILL_ORDER_EXECUTOR.submit(new VoucherOrderHandler());
    }
    private class VoucherOrderHandler implements Runnable{

        @Override
        public void run() {
            while (true){
                try {
                    VoucherOrder voucherOrder = orderTasks.take();
                    handlerVoucherOrder(voucherOrder);
                } catch (InterruptedException e) {
                    log.error("处理订单异常",e);
                }
            }
        }

        private void handlerVoucherOrder(VoucherOrder voucherOrder) {
            //查询优惠券
        SeckillVoucher voucher = seckillVoucherService.getById(voucherOrder.getId());
        RLock lock = redissonClient.getLock("lock:order:" + voucherOrder.getUserId());
        boolean isLock = lock.tryLock();
        //这里最好写失败的逻辑，如果写成功还要嵌套，不够优雅
        if(!isLock){
            log.error("一个人只能购买一次");
            return ;
        }
        //库存不足，返回
        try {

            aop.createVoucherOrder(voucherOrder);
        } finally {
            lock.unlock();
        }
        }
    }

    static {
        SECKILL_SCRIPT = new DefaultRedisScript();
        SECKILL_SCRIPT.setLocation(new ClassPathResource("seckill.lua"));
        SECKILL_SCRIPT.setResultType(Long.class);
    }
    @Override
    public Result seckillVoucher(Long voucherId) {
        //获取用户
        UserDTO user = UserHolder.getUser();
        //执行lua脚本
        Long execute = stringRedisTemplate.execute(SECKILL_SCRIPT, Collections.emptyList(), voucherId.toString(), user.getId().toString());
        //判断执行结果是否是0
        //如果不是0，代表没有购买资格，返回错误
        if(execute.intValue()!=0){
            return Result.fail(execute==1?"库存不足":"一人只能下一单");
        }
        //todo 如果是0,代表有购买资格，把下单信息保存到阻塞队列里
        long orderId = redisIdWorker.nextId("order");
        // 创建订单,查询数据库发现只要有3个id，其他不用我们管
        VoucherOrder voucherOrder = new VoucherOrder();
        //代金券id
        voucherOrder.setVoucherId(voucherId);
        //用户id
        voucherOrder.setUserId(UserHolder.getUser().getId());
        voucherOrder.setId(orderId);
        aop=(IVoucherOrderService) AopContext.currentProxy();
        orderTasks.add(voucherOrder);
        //返回订单id
        return Result.ok(orderId);

    }

//    @Override
//    public Result seckillVoucher(Long voucherId) {
//        //查询优惠券
//        SeckillVoucher voucher = seckillVoucherService.getById(voucherId);
//        //秒杀活动是否开启
//        if(voucher.getBeginTime().isAfter(LocalDateTime.now())){
//            return Result.fail("秒杀活动未开启");
//        }
//        if(voucher.getEndTime().isBefore(LocalDateTime.now())){
//            return Result.fail("秒杀活动已经结束");
//        }
//        //开启了，查询库存是否足够
//        Integer stock = voucher.getStock();
//        if(stock < 1){
//            return Result.fail("库存不足");
//        }
//        Long userId = UserHolder.getUser().getId();
//        //只要实现同一个用户不重复下单，如果是多线程抢一个用户，就只让1个成功,因此上锁的是userid
//        SimpleRedisLock orderLock = new SimpleRedisLock(stringRedisTemplate, "order:" + userId);
//        //这里原本是10，因为我们要测试，所以是1200
////        boolean isLock = orderLock.tryLock(1200L);
//        RLock lock = redissonClient.getLock("lock:order:" + userId);
//        boolean isLock = lock.tryLock();
//        //这里最好写失败的逻辑，如果写成功还要嵌套，不够优雅
//        if(!isLock){
//            return Result.fail("一个人只能下单一次");
//        }
//        //库存不足，返回
//        try {
//            IVoucherOrderService aop =(IVoucherOrderService) AopContext.currentProxy();
//            return aop.createVoucherOrder(voucherId);
//        } finally {
//            lock.unlock();
//        }
//
//    }
    @Transactional
    public void createVoucherOrder(VoucherOrder voucherOrder) {
        Long userId = UserHolder.getUser().getId();
        //一人一单
        //查看用户是否已经下单
        int count = query().eq("user_id", userId).
                eq("voucher_id", voucherOrder.getVoucherId()).count();
        //如果下过单
        if(count > 0){
            log.error("一人只能买一次");
            return;
        }
        //足够，减库存
        boolean success=seckillVoucherService.update().setSql("stock=stock-1")
                .eq("voucher_id",voucherOrder.getVoucherId()).gt("stock",0).update();
        if(!success){
            log.error("库存不足");
            return;
        }
        //保存订单进数据库
        save(voucherOrder);


    }
}

```

![](assets/Snipaste_2025-10-15_21-21-06.jpg)



# Hutool常用方法（包含其他工具类方法）

## 短信登录

### RandomUtil

```java
//生成验证码
String code = RandomUtil.randomNumbers(6);
```

### BeanUtil

```java
//转类型，第一个是数据源，第二个是要转的类型、
BeanUtil.copyProperties(user,UserDTO.class)
//将对象转成map形式
BeanUtil.beanToMap(userDto)
//将 entries 这个 Map 中的键值对填充到新创建的 UserDTO 对象中，且不忽略空值
UserDTO userDTO = BeanUtil.fillBeanWithMap(entries, new UserDTO(), false);
```

```java
import java.lang.reflect.Field;
import java.util.Map;
//copyProperties大概原理：1.创建目标对象2.1获取目标对象targer的所有字段进行遍历2.2遍历时对source对象反射获取值，对target进行类型转换赋值
public class BeanUtilDemo {
    public static <T> T copyProperties(Object source, Class<T> targetClass) {
        try {
            // 1. 创建目标对象实例
            T target = targetClass.getDeclaredConstructor().newInstance();
            
            // 2. 检查源对象类型
            if (source instanceof Map) {
                // 处理Map类型源
                return copyFromMap((Map<?, ?>) source, target);
            } else {
                // 处理普通JavaBean类型源
                return copyFromBean(source, target);
            }
        } catch (Exception e) {
            throw new RuntimeException("属性拷贝失败", e);
        }
    }

    // 处理Map类型源
    private static <T> T copyFromMap(Map<?, ?> source, T target) throws Exception {
        Class<?> targetClass = target.getClass();
        Field[] fields = targetClass.getDeclaredFields();
        
        for (Field field : fields) {
            field.setAccessible(true);
            String fieldName = field.getName();
            
            // 尝试不同形式的key匹配
            Object value = null;
            if (source.containsKey(fieldName)) {
                value = source.get(fieldName);
            } else if (source.containsKey(fieldName.toLowerCase())) {
                value = source.get(fieldName.toLowerCase());
            } else if (source.containsKey(fieldName.toUpperCase())) {
                value = source.get(fieldName.toUpperCase());
            }
            
            if (value != null) {
                setFieldValue(target, field, value);
            }
        }
        return target;
    }

    // 处理普通JavaBean类型源
    private static <T> T copyFromBean(Object source, T target) throws Exception {
        Class<?> sourceClass = source.getClass();
        Class<?> targetClass = target.getClass();
        Field[] targetFields = targetClass.getDeclaredFields();
        
        for (Field targetField : targetFields) {
            targetField.setAccessible(true);
            String fieldName = targetField.getName();
            
            try {
                // 在源对象中查找同名字段
                Field sourceField = sourceClass.getDeclaredField(fieldName);
                sourceField.setAccessible(true);
                Object value = sourceField.get(source);
                
                if (value != null) {
                    setFieldValue(target, targetField, value);
                }
            } catch (NoSuchFieldException e) {
                // 忽略不存在的字段
            }
        }
        return target;
    }

    // 设置字段值（带类型转换）
    private static void setFieldValue(Object target, Field field, Object value) 
            throws IllegalAccessException {
        Class<?> fieldType = field.getType();
        
        // 简单类型转换
        if (fieldType == Long.class || fieldType == long.class) {
            if (value instanceof String) {
                field.set(target, Long.parseLong((String) value));
            } else if (value instanceof Number) {
                field.set(target, ((Number) value).longValue());
            }
        } else if (fieldType == Integer.class || fieldType == int.class) {
            if (value instanceof String) {
                field.set(target, Integer.parseInt((String) value));
            } else if (value instanceof Number) {
                field.set(target, ((Number) value).intValue());
            }
        } else if (fieldType == String.class) {
            field.set(target, value.toString());
        } else {
            // 其他类型直接赋值
            if (fieldType.isInstance(value)) {
                field.set(target, value);
            }
        }
    }
}
```



### UUID

```java
//随机生成32位数字字母组合（带连字符36位）
//
String token=UUID.randomUUID().toString()
```

![](assets/Snipaste_2025-10-12_15-52-06.jpg)

### StrUtil

```java
//用于判断字符串 token 是否为 null、空字符串（""）或仅含空白字符,是则返回 true，否则 false
StrUtil.isBlank(token)
```

## 商户查询缓存

### 添加商户缓存

```java
//不是空返回true
StrUtil.isNotBlank(token)
//将Json字符串转成java对象，如果是复杂类型，他的json很复杂，反序列化工具无法判断具体类型，需要自己指定
JSONUtil.toBean(shopJson,Shop.class)
RedisData redisData=JSONUtil.toBean(redisDataJson,RedisData.class);
JsonObject jsonObject=(JsonObject)redisData.getData()
//将对象转成JSON格式字符串
JSONUtil.toJsonStr(shop)
```

### 缓存练习题

```java
//list类型的json转成java对象
JSONArray jsonArray = JSONUtil.parseArray(json);
list= jsonArray.toList(ShopType.class);
```

###  利用互斥锁解决缓存击穿问题

```java
//如果flag是Boolean类型，返回类型是flag，可以这个，不用拆箱
BooleanUtil.isTrue(flag);
```

### Collections

```java
//这里singletonList是生成只有1个元素的list类型，字符串的值就是元素的值
stringRedisTemplate.execute(UNLOCK_SCRIPT,Collections.singletonList(KEY_PREFIX+name),threadId)
```



# 时间常用方法

## after，now

```java
 LocalDateTime expireTime = redisData.getExpireTime();
        //3.1存在且逻辑没过期，直接返回,
 if (expireTime!=null&&expireTime.isAfter(LocalDateTime.now())){
   return shop;
 }
```

## plusSecond

```java
redisData.setExpireTime(LocalDateTime.now().plusSeconds(expireSeconds));
```

## of,toEpochSecond

```java
//toEpochSecond(ZoneOffset.UTC)
//UTC：世界标准时间（去掉了时区影响）
//把时间转换成从1970年1月1日0点（UTC）开始计算的秒数
LocalDateTime localDateTime = LocalDateTime.of(2022, 1, 1, 0, 0, 0);
long epochSecond = localDateTime.toEpochSecond(ZoneOffset.UTC);
```

## format

```java
//生成序列号
String date = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy:MM:dd"));
```











