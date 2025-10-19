# redis下

## 黑马点评

### 优惠券秒杀

#### redis消息队列实现异步秒杀

![](E:\photo\edge\Snipaste_2025-10-15_21-29-41.jpg)

这个message queue不是java中的阻塞队列，是独立的框架，解决了内存不足等问题

![](assets/Snipaste_2025-10-15_21-48-15.jpg)

相比于jdk的阻塞队列有什么好处呢？

1.在jvm以外独立存储，不用担心存储上限

2.安全性方面，redis会数据持久化，基本不用担心数据丢失问题

![](assets/Snipaste_2025-10-15_21-48-27.jpg)

如果从队列里拿了数据，但不做处理，结果自己挂了，消息就会丢失

而且只能有一个消费者拿，其他消费者拿不到

基于pubsub的消息队列

![](assets/Snipaste_2025-10-15_21-52-19.jpg)

![nipaste_2025-10-15_21-58-1](assets/Snipaste_2025-10-15_21-58-19.jpg)



不支持数据持久化，是因为基于list底层实际用的是redis基础数据结构存储的，是支持持久化的

基于pubsub，不支持是因为，他只负责消息的传递

消费者的缓存空间是有上限的，如果一下发了太多消息，有可能丢失

![](assets/Snipaste_2025-10-15_22-00-54.jpg)

![nipaste_2025-10-15_22-01-4](assets/Snipaste_2025-10-15_22-01-49.jpg)

![nipaste_2025-10-15_22-04-0](assets/Snipaste_2025-10-15_22-04-00.jpg)

![nipaste_2025-10-15_22-04-1](assets/Snipaste_2025-10-15_22-04-18.jpg)

![nipaste_2025-10-15_22-06-3](assets/Snipaste_2025-10-15_22-06-32.jpg)

如果刚读完消息队列里面的最新消息，此时处理业务时又来了5条最新的消息，再循环时，也只是拿到最后一条数据

![](assets/Snipaste_2025-10-15_22-07-54.jpg)

可回溯是指，消息保存在stream里，随时想看随时取

#### 消费者组

![](assets/Snipaste_2025-10-15_22-12-11.jpg)

![nipaste_2025-10-15_22-15-1](assets/Snipaste_2025-10-15_22-15-16.jpg)

s1是队列名称，g1是组，接下来想要从0，不想要就$开始

![](assets/Snipaste_2025-10-15_22-18-02.jpg)

![nipaste_2025-10-15_22-23-1](assets/Snipaste_2025-10-15_22-23-15.jpg)

创建的时候要指定stream，group，0标识从开始取

读取的时候指定stream，group，c，block的时间，count的数量

如果一个steam的消息被一个消费者组的一个消费者读取了，那么组内另一个消费者读取的时候会读取到下一个消息

其实现在这些消息都已经在pending list里面了（想象两个队列，一个是消费者队列，装的是未消费的消息，一个是pending队列，装的是消费了但未确认的消息，stream就是）

对xgroup命令创建一个名为 g1的"客服团队"来处理 s1这个"任务队列

对xreadgroup命令

XACK只做一件事**：将消息从消费者组的 **Pending 队列**移除

**消息仍永久保留在 Stream 中**•可被其他消费者组重复读取•支持数据重放/审计

分解记忆：

GROUP g1 c1= "团队g1中的员工c1"

COUNT 1= "每次只处理1个任务"

BLOCK 1000= "等活时最多发呆1秒"

STREAMS s1 >= "从队列s1接新活"

执行流程图：

![](assets/Snipaste_2025-10-16_12-10-55.jpg)

基于stream的消息队列-消费者组

![](assets/Snipaste_2025-10-16_14-34-43.jpg)

首先while（true）死循环，先监听stream消息，如果没有消息就阻塞，有消息就处理消息，如果处理消息过程中出现异常，就读取pending队列，如果没有就进入大循环，否则继续处理，如果处理过程还出现异常，就继续获取pending中的消息处理

![](assets/Snipaste_2025-10-16_14-47-08.jpg)

消息可回溯：消息在stream中不会被删除，其他人也可以来拿

多消费者争抢：同组内消费者消息进行争抢，加快消费速度

阻塞读取：可以阻塞读取，避免没有

没有消息漏读：消费者组里会标记上一次读的位置，下次接着读

有消息确认机制

![](assets/Snipaste_2025-10-16_14-49-26.jpg)

#### 基于stream消息队列实现异步秒杀

![](assets/Snipaste_2025-10-16_15-12-54.jpg)

1.创建stream类型的消息队列

![](assets/Snipaste_2025-10-16_14-54-56.jpg)

2.修改lua脚本

```lua
-- 1.参数列表
-- 1.1.优惠券id
local voucherId = ARGV[1]
-- 1.2.用户id
local userId = ARGV[2]
--1.3.订单id
local orderId = ARGV[3]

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
-- 3.6.向stream.orders中添加消息
-- xadd stream.orders * 'userId' userId 'voucherId' voucherId 'id' id
redis.call('xadd','stream.orders','userId',userId,'voucherId',voucherId,'id',orderId)
return 0
```

修改java代码

```java
@Override
    public Result seckillVoucher(Long voucherId) {
        //获取用户
        UserDTO user = UserHolder.getUser();
        // 如果是0,代表有购买资格，把下单信息保存到阻塞队列里
        long orderId = redisIdWorker.nextId("order");
        //执行lua脚本
        Long execute = stringRedisTemplate.execute(SECKILL_SCRIPT, Collections.emptyList(), voucherId.toString(), user.getId().toString(),String.valueOf(orderId));
        //判断执行结果是否是0
        //如果不是0，代表没有购买资格，返回错误
        if(execute.intValue()!=0){
            return Result.fail(execute==1?"库存不足":"一人只能下一单");
        }


        //异步线程获取不到这个aop，所以提前获取
        aop=(IVoucherOrderService) AopContext.currentProxy();
        
        //返回订单id
        return Result.ok(orderId);

    }
```

```java
package com.hmdp.service.impl;

import cn.hutool.core.bean.BeanUtil;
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
import org.springframework.data.redis.connection.stream.*;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import javax.annotation.PostConstruct;
import java.time.Duration;
import java.util.Collections;
import java.util.List;
import java.util.Map;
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
    private Long userId;
    @PostConstruct
    private void init(){
        SECKILL_ORDER_EXECUTOR.submit(new VoucherOrderHandler());
    }
    private class VoucherOrderHandler implements Runnable{
        String queueName="stream.orders";
        @Override
        public void run() {
            while (true){
                try {
                    //从消息队列中获取消息 xreadgroup group g1 c1 count1 streams stream.orders
                    List<MapRecord<String, Object, Object>> list = stringRedisTemplate.opsForStream().read(Consumer.from("g1", "c1"),
                            StreamReadOptions.empty().count(1).
                                    block(Duration.ofSeconds(2)), StreamOffset.
                                    create(queueName, ReadOffset.lastConsumed()));
                    //判断消息是否为空
                    if(list==null||list.isEmpty()){
                        continue;
                    }
                    //不为空，创建订单
                    //解析list，得到订单
                    MapRecord<String, Object, Object> record = list.get(0);
                    Map<Object, Object> values = record.getValue();
                    //{
                    //  "voucherId": "123",
                    //  "userId": "456",
                    //  "orderTime": "2023-01-01",
                    //  "extraField": "这个字段VoucherOrder类中没有"
                    //}
                    // extraField 会被自动忽略，不会报错
                    //VoucherOrder voucherOrder = BeanUtil.fillBeanWithMap(values, new VoucherOrder(), true);
                    //// 正常执行，只设置 voucherId, userId, orderTime
                    VoucherOrder voucherOrder = BeanUtil.fillBeanWithMap(values, new VoucherOrder(), true);
//                    VoucherOrder voucherOrder = orderTasks.take();
                    VoucherOrderHandler(voucherOrder);
                    //确认ack
                    //XACK streams.order g1 1640000000000-0
                    stringRedisTemplate.opsForStream().acknowledge(queueName,"g1",record.getId());
                } catch (Exception e) {
                    log.error("处理订单异常",e);
                    handlerPendingList();
                }
            }
        }

        private void handlerPendingList() {
            while (true){
                try {
                    //从消息队列中获取消息 xreadgroup group g1 c1 count1 streams stream.orders
                    List<MapRecord<String, Object, Object>> list = stringRedisTemplate.opsForStream().read(Consumer.from("g1", "c1"),
                            StreamReadOptions.empty().count(1).
                                    block(Duration.ofSeconds(2)), StreamOffset.
                                    create(queueName, ReadOffset.from("0")));
                    //判断消息是否为空
                    if(list==null||list.isEmpty()){
                        break;
                    }
                    //不为空，创建订单
                    //解析list，得到订单
                    MapRecord<String, Object, Object> record = list.get(0);
                    Map<Object, Object> values = record.getValue();
                    //{
                    //  "voucherId": "123",
                    //  "userId": "456",
                    //  "orderTime": "2023-01-01",
                    //  "extraField": "这个字段VoucherOrder类中没有"
                    //}
                    // extraField 会被自动忽略，不会报错
                    //VoucherOrder voucherOrder = BeanUtil.fillBeanWithMap(values, new VoucherOrder(), true);
                    //// 正常执行，只设置 voucherId, userId, orderTime
                    VoucherOrder voucherOrder = BeanUtil.fillBeanWithMap(values, new VoucherOrder(), true);
//                    VoucherOrder voucherOrder = orderTasks.take();
                    VoucherOrderHandler(voucherOrder);
                    //确认ack
                    //XACK streams.order g1 1640000000000-0
                    stringRedisTemplate.opsForStream().acknowledge(queueName,"g1",record.getId());
                } catch (Exception e) {
                    log.error("处理订单异常",e);
                }
            }
        }

        private void VoucherOrderHandler(VoucherOrder voucherOrder) {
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
        // 如果是0,代表有购买资格，把下单信息保存到阻塞队列里
        long orderId = redisIdWorker.nextId("order");
        //执行lua脚本
        Long execute = stringRedisTemplate.execute(SECKILL_SCRIPT, Collections.emptyList(), voucherId.toString(), user.getId().toString(),String.valueOf(orderId));
        //判断执行结果是否是0
        //如果不是0，代表没有购买资格，返回错误
        if(execute.intValue()!=0){
            return Result.fail(execute==1?"库存不足":"一人只能下一单");
        }

        userId=UserHolder.getUser().getId();
        //异步线程获取不到这个aop，所以提前获取
        aop=(IVoucherOrderService) AopContext.currentProxy();

        //返回订单id
        return Result.ok(orderId);

    }
//    @Override
//    public Result seckillVoucher(Long voucherId) {
//        //获取用户
//        UserDTO user = UserHolder.getUser();
//        //执行lua脚本
//        Long execute = stringRedisTemplate.execute(SECKILL_SCRIPT, Collections.emptyList(), voucherId.toString(), user.getId().toString());
//        //判断执行结果是否是0
//        //如果不是0，代表没有购买资格，返回错误
//        if(execute.intValue()!=0){
//            return Result.fail(execute==1?"库存不足":"一人只能下一单");
//        }
//        // 如果是0,代表有购买资格，把下单信息保存到阻塞队列里
//        long orderId = redisIdWorker.nextId("order");
//        // 创建订单,查询数据库发现只要有3个id，其他不用我们管
//        VoucherOrder voucherOrder = new VoucherOrder();
//        //代金券id
//        voucherOrder.setVoucherId(voucherId);
//        //用户id
//        voucherOrder.setUserId(UserHolder.getUser().getId());
//        voucherOrder.setId(orderId);
//        //异步线程获取不到这个aop，所以提前获取
//        aop=(IVoucherOrderService) AopContext.currentProxy();
//        orderTasks.add(voucherOrder);
//        //返回订单id
//        return Result.ok(orderId);
//
//    }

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

### 达人探店

#### 发布探店笔记

![](assets/Snipaste_2025-10-16_20-08-32.jpg)

点击上传照片后，会先发个请求先上传照片，上传之后会返回这张图片的地址

#### 点赞功能

![](assets/Snipaste_2025-10-17_13-20-42.jpg)

代码：

```java
package com.hmdp.service.impl;

import cn.hutool.core.util.BooleanUtil;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.hmdp.dto.Result;
import com.hmdp.entity.Blog;
import com.hmdp.entity.User;
import com.hmdp.mapper.BlogMapper;
import com.hmdp.service.IBlogService;
import com.hmdp.service.IUserService;
import com.hmdp.utils.SystemConstants;
import com.hmdp.utils.UserHolder;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import javax.annotation.Resource;
import java.util.List;

/**
 * <p>
 *  服务实现类
 * </p>
 *
 * @author 虎哥
 * @since 2021-12-22
 */
@Service
public class BlogServiceImpl extends ServiceImpl<BlogMapper, Blog> implements IBlogService {
    @Resource
    private IBlogService blogService;
    @Resource
    private IUserService userService;
    @Resource
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public Result queryHotBlog(Integer current) {
        // 根据用户查询
        Page<Blog> page = blogService.query()
                .orderByDesc("liked")
                .page(new Page<>(current, SystemConstants.MAX_PAGE_SIZE));
        // 获取当前页数据
        List<Blog> records = page.getRecords();
        // 查询用户
        records.forEach(blog ->{
            queryBlogUser(blog);
            isBlogLiked(blog);
        });
        return Result.ok(records);
    }

    private void isBlogLiked(Blog blog) {
        //redis内blog点赞对应的key
        String key="blog:like:"+blog.getId();
        //得到用户的id
        Long userId = UserHolder.getUser().getId();

        //判断用户是否点赞
        Boolean isMember = stringRedisTemplate.opsForSet().isMember(key, userId.toString());
        blog.setIsLike(BooleanUtil.isTrue(isMember));
    }

    private void queryBlogUser(Blog blog) {
        Long userId = blog.getUserId();
        User user = userService.getById(userId);
        blog.setName(user.getNickName());
        blog.setIcon(user.getIcon());
    }

    @Override
    public Result queryBlogById(Long id) {
       //查询blog
        Blog blog = blogService.getById(id);
        //判断是否为空
        if(blog==null){
            return Result.fail("笔记不存在");
        }
        queryBlogUser(blog);
        isBlogLiked(blog);
        return Result.ok(blog);
    }

    @Override
    public Result likeBlog(Long id) {
        //查询对应的blog
        Blog blog = blogService.getById(id);
        //redis内blog点赞对应的key
        String key="blog:like:"+blog.getId();
        //得到用户的id
        Long userId = UserHolder.getUser().getId();
        //判断用户是否点赞
        Boolean isMember = stringRedisTemplate.opsForSet().isMember(key, userId.toString());
        //如果没点赞
        if(!BooleanUtil.isTrue(isMember)){
            //数据库点赞数+1
            boolean success = update().setSql("liked=liked+1").eq("id", id).update();
            if(success){
                //将用户id保存进redis
                stringRedisTemplate.opsForSet().add(key, userId.toString());
            }

        }else {
            //如果点赞了
            //将数据库点赞数-1
            boolean success = update().setSql("liked=liked-1").eq("id", id).update();
            if(success){
                stringRedisTemplate.opsForSet().remove(key, userId.toString());
            }
        }
        return Result.ok();
    }
}

```

#### 点赞排行榜

![](assets/Snipaste_2025-10-17_13-22-26.jpg)

list不唯一，而排行榜用户是唯一的可以直接排除掉，从查找方式看，list只能按照索引，或遍历，判断存在是否，

set无法排序

因此用sortedSet

显示的顺序不对，但java里一开始给的顺序是对的，数据库查找的时候返回的结果按id排序，不是一开始我们给的点赞顺序

![nipaste_2025-10-17_14-25-5](assets/Snipaste_2025-10-17_14-25-56.jpg)

![](assets/Snipaste_2025-10-17_14-26-54.jpg)

解决方案：加上order by

![](assets/Snipaste_2025-10-17_14-28-37.jpg)

代码修改为：

```java
@Override
    public Result queryBlogLikes(Long id) {
        //根据id查找blog对应的点赞用户id
        String key= RedisConstants.BLOG_LIKED_KEY+id;
        Set<String> top5 = stringRedisTemplate.opsForZSet().range(key, 0, 4);
        if (top5 == null||top5.isEmpty()) {
            return Result.ok(Collections.emptyList());
        }
        //将string转为long
        List<Long> ids = top5.stream().map(Long::valueOf).collect(Collectors.toList());
        String idStr = StrUtil.join(",", ids);
        //where id in(1,5) order by Field(id,5,1)
        List<User> users = userService.query().in("id",ids).last("order by Field(id,"+idStr+")").list();
        List<UserDTO> userDtos = users.stream().map(user ->
                BeanUtil.copyProperties(user, UserDTO.class)
        ).collect(Collectors.toList());
        //返回
        return Result.ok(userDtos);
    }
```

达人探店完整代码

```java
package com.hmdp.service.impl;

import cn.hutool.core.bean.BeanUtil;
import cn.hutool.core.util.StrUtil;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.hmdp.dto.Result;
import com.hmdp.dto.UserDTO;
import com.hmdp.entity.Blog;
import com.hmdp.entity.User;
import com.hmdp.mapper.BlogMapper;
import com.hmdp.service.IBlogService;
import com.hmdp.service.IUserService;
import com.hmdp.utils.RedisConstants;
import com.hmdp.utils.SystemConstants;
import com.hmdp.utils.UserHolder;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import javax.annotation.Resource;
import java.util.Collections;
import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;

/**
 * <p>
 *  服务实现类
 * </p>
 *
 * @author 虎哥
 * @since 2021-12-22
 */
@Service
public class BlogServiceImpl extends ServiceImpl<BlogMapper, Blog> implements IBlogService {
    @Resource
    private IBlogService blogService;
    @Resource
    private IUserService userService;
    @Resource
    private StringRedisTemplate stringRedisTemplate;

    @Override
    public Result queryHotBlog(Integer current) {
        // 根据用户查询
        Page<Blog> page = blogService.query()
                .orderByDesc("liked")
                .page(new Page<>(current, SystemConstants.MAX_PAGE_SIZE));
        // 获取当前页数据
        List<Blog> records = page.getRecords();
        // 查询用户
        records.forEach(blog ->{
            queryBlogUser(blog);
            isBlogLiked(blog);
        });
        return Result.ok(records);
    }

    private void isBlogLiked(Blog blog) {
        //redis内blog点赞对应的key
        String key="blog:like:"+blog.getId();
        //得到用户的id
        UserDTO user = UserHolder.getUser();
        if (user == null) {
            return;
        }
        Long userId =  user.getId();

        //判断用户是否点赞
        Double score = stringRedisTemplate.opsForZSet().score(key, userId.toString());
        blog.setIsLike(score!=null);
    }

    private void queryBlogUser(Blog blog) {
        Long userId = blog.getUserId();
        User user = userService.getById(userId);
        blog.setName(user.getNickName());
        blog.setIcon(user.getIcon());
    }

    @Override
    public Result queryBlogById(Long id) {
       //查询blog
        Blog blog = blogService.getById(id);
        //判断是否为空
        if(blog==null){
            return Result.fail("笔记不存在");
        }
        queryBlogUser(blog);
        isBlogLiked(blog);
        return Result.ok(blog);
    }

    @Override
    public Result likeBlog(Long id) {
        //查询对应的blog
        Blog blog = blogService.getById(id);
        //redis内blog点赞对应的key
        String key="blog:like:"+blog.getId();
        //得到用户的id
        UserDTO user = UserHolder.getUser();
        if(user==null){
            return Result.fail("用户未登录");
        }
        Long userId =  user.getId();

        //判断用户是否点赞
        Double score = stringRedisTemplate.opsForZSet().score(key, userId.toString());
        //如果没点赞
        if(score==null){
            //数据库点赞数+1
            boolean success = update().setSql("liked=liked+1").eq("id", id).update();
            if(success){
                //将用户id保存进redis
                stringRedisTemplate.opsForZSet().add(key, userId.toString(),System.currentTimeMillis());
            }

        }else {
            //如果点赞了
            //将数据库点赞数-1
            boolean success = update().setSql("liked=liked-1").eq("id", id).update();
            if(success){
                stringRedisTemplate.opsForZSet().remove(key, userId.toString(),String.valueOf(System.currentTimeMillis()));
            }
        }
        return Result.ok();
    }

    @Override
    public Result queryBlogLikes(Long id) {
        //根据id查找blog对应的点赞用户id
        String key= RedisConstants.BLOG_LIKED_KEY+id;
        Set<String> top5 = stringRedisTemplate.opsForZSet().range(key, 0, 4);
        if (top5 == null||top5.isEmpty()) {
            return Result.ok(Collections.emptyList());
        }
        //将string转为long
        List<Long> ids = top5.stream().map(Long::valueOf).collect(Collectors.toList());
        String idStr = StrUtil.join(",", ids);
        //where id in(1,5) order by Field(id,5,1)
        List<User> users = userService.query().in("id",ids).last("order by Field(id,"+idStr+")").list();
        List<UserDTO> userDtos = users.stream().map(user ->
                BeanUtil.copyProperties(user, UserDTO.class)
        ).collect(Collectors.toList());
        //返回
        return Result.ok(userDtos);
    }
}

```

### 好友关注

#### 关注和取关

业务要实现的需求请求分析

![](assets/Snipaste_2025-10-17_14-49-40.jpg)

![](assets/Snipaste_2025-10-17_14-52-50.jpg)

主键怎么改为自增长？

![](assets/Snipaste_2025-10-17_14-52-16.jpg)

右键点击设计表

先写controller

```java
@RestController
@RequestMapping("/follow")
public class FollowController {
    @Autowired
    private IFollowService followService;
    @PutMapping("/{id}/{isFollow}")
    public Result follow(@PathVariable Long id, @PathVariable Boolean isFollow){
        return followService.follow(id,isFollow);
    }
    @GetMapping("/or/not/{id}")
    public Result isFollow(@PathVariable Long id){
        return followService.isFollow(id);
    }

}
```

为什么这里用的是包装数据类型？

**使用包装类型（Long/Boolean）而不是基本类型（long/boolean）的原因：**

1. **防崩溃**路径变量可能为空（如/follow//true）基本类型不能为null，会直接崩溃包装类型可安全接收null
2. **灵活处理错误**当参数格式错误时（如id=abc）包装类型可捕获null值在方法内自定义错误响应
3. **符合Spring设计**框架优先使用对象类型避免意外异常中断请求

**一句话：用包装类型更安全，防止空值和格式错误导致系统崩溃。**

服务类代码

```java
package com.hmdp.service.impl;

import cn.hutool.core.util.BooleanUtil;
import com.baomidou.mybatisplus.core.conditions.query.QueryWrapper;
import com.hmdp.dto.Result;
import com.hmdp.entity.Follow;
import com.hmdp.mapper.FollowMapper;
import com.hmdp.service.IFollowService;
import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.hmdp.utils.UserHolder;
import org.springframework.stereotype.Service;

/**
 * <p>
 *  服务实现类
 * </p>
 *
 * @author 虎哥
 * @since 2021-12-22
 */
@Service
public class FollowServiceImpl extends ServiceImpl<FollowMapper, Follow> implements IFollowService {

    @Override
    public Result isFollow(Long id) {
        //查询用户是否关注
        Integer count = query().eq("user_id", UserHolder.getUser().getId()).eq("follow_user_id", id).count();

        return Result.ok(count>1);
    }

    @Override
    public Result follow(Long id, Boolean isFollow) {
        Long userId = UserHolder.getUser().getId();
        //如果要关注，存进数据库
        if(BooleanUtil.isTrue(isFollow)){
            Follow follow = new Follow();
            follow.setUserId(userId);
            follow.setFollowUserId(id);
            save(follow);
        }else {
            //取消关注就从数据库中删除
            remove(new QueryWrapper<Follow>().eq("user_id",userId).eq("follow_user_id",id));
        }
        return Result.ok();
    }
}

```

#### 共同关注

分析业务需求请求

![](assets/Snipaste_2025-10-17_15-29-28.jpg)

先复制一下代码：

![](assets/Snipaste_2025-10-17_15-51-33.jpg)

修改原本关注或取关的逻辑，写进redis

```java
@Override
    public Result follow(Long id, Boolean isFollow) {
        Long userId = UserHolder.getUser().getId();
        String key="follows:"+userId;
        //如果要关注，存进数据库
        if(BooleanUtil.isTrue(isFollow)){
            Follow follow = new Follow();
            follow.setUserId(userId);
            follow.setFollowUserId(id);
            boolean success = save(follow);
            if(success){
                stringRedisTemplate.opsForSet().add(key,String.valueOf(id));
            }
        }else {
            //取消关注就从数据库中删除
            boolean remove = remove(new QueryWrapper<Follow>().eq("user_id", userId).eq("follow_user_id", id));
            if(remove){
                stringRedisTemplate.opsForSet().remove(key,id.toString());
            }
        }
        return Result.ok();
    }
```

分析业务逻辑需求

![](assets/Snipaste_2025-10-17_15-52-53.jpg)

先实现controller

![](assets/Snipaste_2025-10-17_15-55-58.jpg)

增加共同关注逻辑

```java

    @Override
    public Result followCommons(Long id) {
        //得到目标用户key
        String key="follows:"+id;
        //得到当前用户的key
        String key2="follows:"+UserHolder.getUser().getId();
        //求交集
        Set<String> ids = stringRedisTemplate.opsForSet().intersect(key, key2);
        //如果为空，返回为空
        if (ids == null||ids.isEmpty()) {
            return Result.ok(Collections.emptyList());
        }
        //根据id查询用户
        List<Long> idList = ids.stream().map(Long::valueOf).collect(Collectors.toList());
        List<UserDTO> userDtoList = userService.listByIds(idList).stream().map((user -> BeanUtil.copyProperties(user, UserDTO.class))).collect(Collectors.toList());
        return Result.ok(userDtoList);
    }
```

#### 关注推送

![](assets/Snipaste_2025-10-17_16-29-55.jpg)

拉模式：

![](assets/Snipaste_2025-10-17_16-33-16.jpg)

优点：复用信箱，节省内存

缺点，每次都得拉取别人的发信箱并且重排序，耗时比较久，延时比较高

![](assets/Snipaste_2025-10-17_16-37-25.jpg)

推模式

优点：张三对每个粉丝都发消息到信箱，粉丝每次不用临时拉取消息，延时比较低

缺点：因为每个粉丝信箱里都有一份，所以内存占用比较高

![](assets/Snipaste_2025-10-17_16-39-25.jpg)

推拉模式

将用户分成两类，活跃用户用推模式，发到自己的发信箱并且发到活跃粉丝的收件箱进行重排序

普通用户用拉模式，当查看的时候从发信箱拉取信息

![](assets/Snipaste_2025-10-17_16-43-42.jpg)

这里我们用推模式

#### 推送到粉丝收件箱

![](assets/Snipaste_2025-10-17_16-47-20.jpg)

list和zset好像都能实现，用什么？

![](assets/Snipaste_2025-10-17_16-49-48.jpg)

当t1时，读取没问题

t2时，插入了编号为11的数据

t3时再进行读取第二页，发现重复读了第6页

![](assets/Snipaste_2025-10-17_16-52-45.jpg)

解决方案：记住最后一次读的页

因为list的数据角标不断变化，所以list不支持滚动分页

但zset就可以轻松实现，因为只要让lastid=最小的时间戳，到第二页时找比lastid还小的时间戳就行了

修改代码

```java
@Override
    public Result saveBlog(Blog blog) {
        // 获取登录用户
        UserDTO user = UserHolder.getUser();
        blog.setUserId(user.getId());
        // 保存探店博文
        boolean success = blogService.save(blog);
        if(!success){
            return Result.fail("保存笔记失败");
        }
        //保存笔记成功后查询博主的粉丝id
        Long id = UserHolder.getUser().getId();
        List<Follow> followList = followService.query().eq("follow_user_id", id).list();
        //开始推送
        for (Follow follow:followList){
            Long followId = follow.getUserId();
            String key="feed:"+followId;
            stringRedisTemplate.opsForZSet().add(key,blog.getId().toString(),System.currentTimeMillis());
        }
        // 返回id
        return Result.ok(blog.getId());
    }
```



#### 滚动分页查询收件箱

![](assets/Snipaste_2025-10-17_19-49-50.jpg)

模拟根据角标分页，可以看到4重复查到了

![](assets/Snipaste_2025-10-17_20-02-00.jpg)

因为是模拟，一开始数据是1，6，所以最大值设置为1000就可以了，实际是现在的时间戳，最小就设置为0，实际时间也不可能是0,

这个0表示offset，就是小于等于最大值的第一个开始差，1就是小于等于最大值的第二个元素开始查

zrevrangewithscores是按**分数范围**反向查询，从分数从高到低的顺序中，取分数在指定区间内的元素

zrevrange是按**索引范围**反向查询，从分数从高到低的顺序中，取指定位置的元素。

为什么是limit1 3呢，因为上次最小是5，这次从5开始但不包含5，所以是1

![](assets/Snipaste_2025-10-17_20-05-31.jpg)

如果有连续相同的元素，假设是8，7，6，6，5，4，3，2，1，

第一次查是8，7，6

第二次查，由于有两个6，所以尽管limit一开始是1，但还会查到6

所以结论是

![](assets/Snipaste_2025-10-17_20-09-10.jpg)

![](assets/Snipaste_2025-10-17_20-11-21.jpg)

#### 实现滚动分页查询

![](assets/Snipaste_2025-10-17_20-26-56.jpg)

为什么list通配符是？不是T，这里还没解决我的困惑

- **?（无界通配符）**：相当于 “**任意类型的占位符**”，表示 “我不关心具体是什么类型，只要是个类型就行”。
- **T（泛型参数）**：相当于 “**需要被明确指定的类型变量**”，表示 “我是一个待确定的具体类型，使用时必须明确它是谁（比如String、User）”

![](assets/Snipaste_2025-10-17_20-26-39.jpg)

一开始前端访问是没有offset的，所以设置一个default，根据上节，我们知道我们实际只需要知道lastid（上一个最小时间戳）和offset（上一个最小时间戳相同的数量）

代码

```java
  @Override
    public Result queryBlogOfFollow(Long max, Integer offset) {
        //得到当前用户id
        Long userId = UserHolder.getUser().getId();
        //通过id得到redis中记录每个用户feed的key
        String key=RedisConstants.FEED_KEY+userId;
        //得到key对应的关注用户的文章id，时间戳集合，
        Set<ZSetOperations.TypedTuple<String>> typedTuples = stringRedisTemplate.opsForZSet().reverseRangeByScoreWithScores(key, 0, max, offset, 2);
        if(typedTuples==null||typedTuples.isEmpty()){
            return Result.ok("没有关注的");
        }
        //遍历,处理得到下次请求的max，offset
        Long min=0L;
        int minCount=1;
        List<Long> blogIds = new ArrayList<>();
        for (ZSetOperations.TypedTuple<String> typedTuple : typedTuples) {//5 4 4 2 2
            String id = typedTuple.getValue();
            blogIds.add(Long.valueOf(id));
            if (min.equals(typedTuple.getScore().longValue())){
                minCount++;
            }else{
                minCount=1;
                min=typedTuple.getScore().longValue();
            }
        }
        String idStr = StrUtil.join(",", blogIds);
        //where id in(1,5) order by Field(id,5,1)
        List<Blog> blogs = query().in("id",blogIds).last("order by Field(id,"+idStr+")").list();
        for (Blog blog : blogs) {
            //查询blog有关的用户
            queryBlogUser(blog);
            //查询blog是否被点赞
            isBlogLiked(blog);
        }
        ScrollResult scrollResult = new ScrollResult();
        scrollResult.setList(blogs);
        scrollResult.setOffset(minCount);
        scrollResult.setMinTime(min);
        return Result.ok(scrollResult);
    }
```

### 附近商户

#### geo基本命令

![](assets/Snipaste_2025-10-18_13-22-22.jpg)

这个值可以是任意类型，比如地名

GEOADD可以添加很多个点，形成一个点的集合

基本所有geo是将经纬度转成二进制再编码转成字符串存储

GEOSEARCHSTORE的这个key往往是举例，值就是这个member，形成一个key-value的结构

![](assets/Snipaste_2025-10-18_13-24-38.jpg)

![nipaste_2025-10-18_13-25-4](assets/Snipaste_2025-10-18_13-25-49.jpg)

![nipaste_2025-10-18_13-37-5](../../../../photo/edge/Snipaste_2025-10-18_13-37-51.jpg)

这里的help没法通过组，只能逐个help各个geo命令

![](assets/Snipaste_2025-10-18_13-39-05.jpg)

#### 附近商户搜索

![](assets/Snipaste_2025-10-18_13-45-52.jpg)

分析需求，首先先将数据库通过type过滤得到目标商家，然后按距离排序，但数据库无法按当前距离排序，所以得把数据导入到redis中，但redis的geo数据只有坐标和member，显然没法全部导入，所以只能选个段导入，

这里选择id，现在redis计算拿到id，再查数据库，这个时间上也可以接受

但是，redis中只有id和坐标，没有type，根本过滤不了，怎么办？

![](assets/Snipaste_2025-10-18_13-51-03.jpg)

解决方案：设计key的时候就区分开类型，将来查找的时候直接拼接key找到对应类型的数据

代码，测试类在redis中生成商户geo数据

```java
 @Test
    public void loadShopData(){
        //得到所有商户
        List<Shop> list = shopService.list();
        //将商户存进redis
        //先根据type分组
        Map<Long, List<Shop>> collect = list.stream().collect(Collectors.groupingBy(shop -> shop.getTypeId()));
        //遍历每个分组，得到key
        for(Map.Entry<Long, List<Shop>> entry:collect.entrySet()){
            List<Shop> shops = entry.getValue();
            String key="shop:geo:"+entry.getKey();
            List<RedisGeoCommands.GeoLocation<String>> shopByTypeList=new ArrayList<>(shops.size());
            //遍历每个组，将数据存进redis
            for(Shop shop:shops){
//                stringRedisTemplate.opsForGeo().add(key,new Point(shop.getX(),shop.getY()),shop.getId().toString());
                shopByTypeList.add(new RedisGeoCommands.GeoLocation<>(shop.getName(),new Point(shop.getX(),shop.getY())));
            }
            //逐个添加太耗性能了，观察到add方法参数有collection，可以批量添加，现在修改

            stringRedisTemplate.opsForGeo().add(key,shopByTypeList);
        }


    }
```

#### 实现附近商户功能

![](assets/Snipaste_2025-10-18_14-18-58.jpg)

先修改依赖

![nipaste_2025-10-18_14-19-1](../../../../photo/edge/Snipaste_2025-10-18_14-19-19.jpg)

这里有个插件加 maven hepler

![](assets/Snipaste_2025-10-18_14-23-56.jpg)

这样可以快点排除

![](assets/Snipaste_2025-10-18_14-35-27.jpg)

改造controller，这里有多种排序方式，所以前端不一定给x，y，这里加一个required

要点距离往下滚才会有

![](assets/Snipaste_2025-10-18_15-48-09.jpg)



![](assets/Snipaste_2025-10-18_15-49-55.jpg)

这里报了个异常，查不到为什么会报异常？我们不是返回空了吗，这是代码

```java
 @Override
    public Result queryShopByType(Integer typeId, Integer current, Double x, Double y) {
        //如果不是距离排序
        if (x==null || y==null){
            // 根据类型分页查询
            Page<Shop> page = shopService.query()
                    .eq("type_id", typeId)
                    .page(new Page<>(current, SystemConstants.DEFAULT_PAGE_SIZE));
            // 返回数据
            return Result.ok(page.getRecords());
        }
        //计算开始页数和结束页数
        int start=(current-1)*SystemConstants.DEFAULT_PAGE_SIZE;
        int end=current*SystemConstants.DEFAULT_PAGE_SIZE;
        //查询redis中相应的商户id
        //商户种类key
        String key=RedisConstants.SHOP_GEO_KEY+typeId;
        //GEOSEARCH key BYLONLAT X Y BYRADIUS 10 WITHDISTANCE
        GeoResults<RedisGeoCommands.GeoLocation<String>> result = stringRedisTemplate.opsForGeo().search(key, GeoReference.fromCoordinate(x, y),
                new Distance(5000), RedisGeoCommands.GeoSearchCommandArgs.newGeoSearchArgs().includeDistance().
                        limit(end));
        if (result == null) {
            return Result.ok(Collections.emptyList());
        }
        //筛选查询结果得到对应的商户id和距离
        Map<String,Double> map=new HashMap<>();
        List<Long> ids=new ArrayList<>();
        List<GeoResult<RedisGeoCommands.GeoLocation<String>>> list = result.getContent();

        //跳过开始，找到我们要的那一页
        list.stream().skip(start).forEach(geoResult->{
            String id = geoResult.getContent().getName();
            map.put(id,geoResult.getDistance().getValue());
            ids.add(Long.valueOf(id));
        });
        //根据排好序的id查询数据库
        String idStr = StrUtil.join(",", ids);
        List<Shop> shopList = shopService.query().in("id",ids).last("ORDER BY FIELD(id," + idStr + ")").list();
        for(Shop shop:shopList){
            shop.setDistance(map.get(shop.getId().toString()));
        }
        return Result.ok(shopList);
    }
```

因为一开始的跳过可能调到不存在的id所以还要加上

```java
if (start>=list.size()){
  return Result.ok("没有下一页了");
}
```

为什么不要判断end？

因为代码，这里的是list，会遍历到最后一个选项，没有end

```
//跳过开始，找到我们要的那一页
        list.stream().skip(start).forEach(geoResult->{
            String id = geoResult.getContent().getName();
            map.put(id,geoResult.getDistance().getValue());
            ids.add(Long.valueOf(id));
        });
```

一开始查redis为什么也不用检查end？

```
Redis 自动处理超限：
当 end> 实际商户数量时，Redis 只返回实际存在的商户
例如：实际有15家店，end=20→ Redis 返回15条
```

总结：这里难点主要是查询redis和分页

查询redis主要清楚geo命令

分页这里采用的是逻辑上的分页，查redis还是会全查，进行截取，截取之后再查数据库

#### 用户签到

![![img](file:///E:/java/%E9%9D%A2%E8%AF%95%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE/%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE/md/assets/Snipaste_2025-10-18_16-20-45.jpg?lastModify=1760775670)](assets/Snipaste_2025-10-18_16-20-45.jpg)

用数据库存签到太占内存

![](assets/Snipaste_2025-10-18_16-23-37.jpg)

![nipaste_2025-10-18_16-26-0](../../../../photo/edge/Snipaste_2025-10-18_16-26-06.jpg)

![](assets/Snipaste_2025-10-18_16-26-44.jpg)

这里是演示

![](assets/Snipaste_2025-10-18_16-27-27.jpg)

注意redis版本用2022或2020，2021不支持查看二进制数据，只能看到图片中的情况

![](assets/Snipaste_2025-10-18_16-32-29.jpg)

![nipaste_2025-10-18_16-33-0](../../../../photo/edge/Snipaste_2025-10-18_16-33-06.jpg)

以命令BITFIELD bm1 GET u2 0为例，参数含义：  

- bm1：要操作的Redis键名；  
- GET：子命令，用于读取指定的位片段；  
- u2：u表示无符号整数，2表示位长度（读取2个二进制位）；  
- 0：位偏移量（从第0位开始读取）。  

另一命令u3同理，3表示读取3个二进制位。

![](assets/Snipaste_2025-10-18_16-39-41.jpg)

BITPOS 是 Redis 用于查找二进制位序列中**指定值（0或1）首次出现位置**的命令，参数如下：

- key：要操作的 Redis 键；
- bit：要查找的位值，只能是 0 或 1；
- start（可选）：指定字节范围的起始索引（按字节，从 0 开始）；
- end（可选）：指定字节范围的结束索引（与 start 配合，限制查找区间）。

代码：

```java
@Override
    public Result sign() {
        //获取当前用户id
        Long id = UserHolder.getUser().getId();
        //获取当前时间月份
        LocalDateTime now = LocalDateTime.now();
        //DateTimeFormatter.ofPattern(":yyyyMM") 中，冒号 : 是普通字符（非模式占位符），会被直接保留在格式化结果中。
        String format = now.format(DateTimeFormatter.ofPattern(":yyyyMM"));
        //根据用户id和月份拼接key
        String key=RedisConstants.SIGN_USER_KEY+id+format+":";
        //设置offset
        int dayOfMonth = now.getDayOfMonth();
        //设置bitmap相应位置为1
        stringRedisTemplate.opsForValue().setBit(key,dayOfMonth-1,true);
        return Result.ok();
    }
```

#### 签到统计

![](assets/Snipaste_2025-10-18_17-32-10.jpg)

代码

```java
@Override
    public Result signCount() {
        //获取当前用户id
        Long id = UserHolder.getUser().getId();
        //获取当前时间月份
        LocalDateTime now = LocalDateTime.now();
        //DateTimeFormatter.ofPattern(":yyyyMM") 中，冒号 : 是普通字符（非模式占位符），会被直接保留在格式化结果中。
        String format = now.format(DateTimeFormatter.ofPattern(":yyyyMM"));
        //设置offset
        int dayOfMonth = now.getDayOfMonth();
        //根据用户id和月份拼接key
        String key=RedisConstants.SIGN_USER_KEY+id+format;
        //得到当前日期及以前的数据
        //valueAt(0) 用于指定 位操作的起始偏移量（即从第 0 位开始读取），对应 Redis BITFIELD 命令中 GET 子命令的偏移量参数（如 GET u5 0 中的 0）。
        List<Long> result = stringRedisTemplate.opsForValue().
                bitField(key, BitFieldSubCommands.create().get(BitFieldSubCommands.BitFieldType.unsigned(dayOfMonth)).
                        valueAt(0));
        if(result==null||result.isEmpty()){
            return Result.ok(0);
        }
        Long l = result.get(0);
        if(l==null||l==0){
            return Result.ok(0);
        }
        System.out.println(l);
        int count=0;
        while (true){
            //让这个数字与1做与运算，得到数字的最后1位判断是否是0
            if((l&1)==0){
                //没有签到
                break;
            }else {
                //签到了，计算器+1
                count++;
            }
            //数字后移一位
            l>>>=1;
        }
        return Result.ok(count);
    }
```

在代码中，变量 l 虽然以十进制形式呈现（比如 7），但计算机在内存中始终以二进制形式存储它（7 的二进制是 111）。  

当执行 l & 1 时，计算机直接对 l 的二进制位与 1 的二进制位（000...0001）进行“与运算”：  
- 若 l 的最后一位是 1（二进制），结果为 1（表示当天签到）；  
- 若最后一位是 0，结果为 0（表示当天未签到）。  

简单说：**十进制只是人类可读的形式，位运算直接作用于数字的二进制底层存储**，无需手动转换，计算机自动处理。

#### uv统计

![nipaste_2025-10-18_20-21-4](../../../../photo/edge/Snipaste_2025-10-18_20-21-45.jpg)

![](assets/Snipaste_2025-10-18_20-21-36.jpg)

#### 测试百万数据的统计

![](assets/Snipaste_2025-10-18_20-28-07.jpg)