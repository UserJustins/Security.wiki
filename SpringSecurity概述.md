Welcome to the Security wiki!

 Security这个框架不管你的应用时怎么存储用户和权限信息的。开发者只需将信息包装成一个UserDetails对象交给SpringSecurity。而框架中有一个UserDetails接口默认的实现类就是User，将用户信息和权限信息封装成User对象这个过程，是需要在UserDetailsService的实现类中进行的，这个子类需要我们自己编写
1. UserDetails接口
2. User类
3. UserDetailsService接口

 在UserDetailsService的实现类中重写loadUserByUsername方法，在这个方法中根据用户名将用户的信息和权限信息查询出来封装成User对象，其实认证的操作，框架都已经帮你实现了，它所需要的只是，你给它提供获取信息的方式。所以它就定义一个UserDetailsService接口，然后让你去实现并注入给框架。
```Java
@Component
public class UserDetail implements UserDetailsService {

    Logger logger = LoggerFactory.getLogger(getClass());

    @Autowired
    public PasswordEncoder passwordEncoder;


    /**
     *   可以注入Spring管理的任何组件，查询出用户的详情封装到UserDetails对象中
     *
     *   用户的信息没有进行数据库的查询
     *
     * @param userName 用户账号
     * @return
     * @throws UsernameNotFoundException
     */
    @Override
    public UserDetails loadUserByUsername(String userName) throws UsernameNotFoundException {
        logger.info("前台用户登录账号{}",userName);
        //假设数据库用户名：name
        String name = userName;
        logger.info("数据库账号：{}",name);
        //假设数据库密码：pwd
        String pwd = passwordEncoder.encode("123456");
        logger.info("数据库密码：{}",pwd);
        //连权限也假装是查的

        return new User(name,pwd,
                true,true,true,true,
                AuthorityUtils.commaSeparatedStringToAuthorityList("admin"));
    }
}
```

那么这个UserDetailsService 的实现类注入到哪里去了呢？

1. AuthenticationManager（接口）：认证
2. ProviderManager实现类：认证实现类
3. AuthenticationProvider接口：根据认证方式使用不同的实现类来进行认证处理

 注入到认证处理类中的，框架利用AuthenticationManager（接口）来进行认证。而Security为了支持多种方式认证，它提供AuthenticationManager（接口）的实现类ProviderManager，它拥有多种认证方式，可以根据认证类型委托给对应的认证处理类进行处理，这个处理类AuthenticationProvider接口的实现类。
 所以，最终UserDetailsService是注入到AuthenticationProvider的实现类中。
 UserDetailService接口的实现类只单纯地负责存取用户信息，除了给框架内的其他组件提供数据外没有其他功能。而认证过程是由AuthenticationManager来完成的。








