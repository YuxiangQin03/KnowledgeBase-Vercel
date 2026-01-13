# 1.SpringDataRedis

redisTemplate中的API：

![image-20250317114748542](Redis笔记/image-20250317114748542.png)

1.配置redisTemplate模板类：

```java
@Configuration
@Slf4j
public class RedisConfiguration {

    @Bean
    public RedisTemplate redisTemplate(RedisConnectionFactory redisConnectionFactory) {
        log.info("开始创建RedisTemplate");
        RedisTemplate redisTemplate = new RedisTemplate();
        // 设置key的序列化器
        redisTemplate.setKeySerializer(new StringRedisSerializer());
        // 设置value的序列化器
        redisTemplate.setValueSerializer(new StringRedisSerializer());
        // 设置hash的key的序列化器
        redisTemplate.setHashKeySerializer(new StringRedisSerializer());
        // 设置hash的value的序列化器
        redisTemplate.setHashValueSerializer(new StringRedisSerializer());
        // 设置Redis连接工厂
        redisTemplate.setConnectionFactory(redisConnectionFactory);
        return redisTemplate;
    }
}
```

2.在yaml配置文件中添加：

```yaml
spring:
    redis:
      host: 
      port: 
      password: 
      database: 
```

**在 Spring Boot 3.x 中，某些 Redis 配置项可能已被弃用，取而代之的是新的配置项或方式。则Redis的yaml配置文件内容如下：**

```yaml
spring:
  data:
    redis:
      # Redis 服务器的主机地址
      host: 101.35.92.218
      # Redis 服务器的端口号，默认是 6379
      port: 6379
      # Redis 服务器的密码，如果没有密码则留空
      password:
      # Redis 数据库索引，默认是 0
      database: 0
      # Lettuce 客户端配置
      lettuce:
        # 连接池配置
        pool:
          # 连接池中最大活跃连接数，默认是 8
          max-active: 8
          # 连接池中最小空闲连接数，默认是 0
          min-idle: 0
          # 连接池中最大空闲连接数，默认是 8
          max-idle: 8
          # 获取连接的最大等待时间（单位：毫秒），默认是 -1（无限等待）
          max-wait: 1000
```

3.使用redistemplate对象来操作redis数据库

```java
void testRedisTemplate(){
    redisTemplate.opsForValue().set("hello", "world");
    String res = jedis.get("hello");
    System.out.println(res);
}
```



为了防止类的class类型写入json结果中，我们可以用手动序列化和反序列化的方式进行数据的存储和读取。

![image-20250317125922883](Redis笔记/image-20250317125922883.png)

```java
@SpringBootTest
public class StringRedisTemplatesTest {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    private final ObjectMapper mapper = new ObjectMapper();

    @Test
    void toObject() throws JsonProcessingException {
        // 创建对象
        User user = new User("qyx",18);
        // 手动序列化
        String json = mapper.writeValueAsString(user);
        // 存储
        stringRedisTemplate.opsForValue().set("user:3",json);
        // 取值
        String res = stringRedisTemplate.opsForValue().get("user:3");
        // 手动反序列化
        User user2 = mapper.readValue(res, User.class);
        System.out.println(user2);
    }
}
```

![image-20250317130013029](Redis笔记/image-20250317130013029.png)



# **2.SpringCache操作redis：**

常用注解：

- @EnableCaching：开启缓存功能。
- @Cacheable：在方法执行前先查询缓存。
- @CachePut：将方法的返回值放到缓存中。
- @CacheEvict：将一条或多条数据从缓存中删除。



