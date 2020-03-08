**最主要的就是PersistentTokenRepository和相关的配置了**

```java
  /**
     * 持久化token
     *
     * Security中，默认是使用PersistentTokenRepository的子类InMemoryTokenRepositoryImpl，将token放在内存中
     * 如果使用JdbcTokenRepositoryImpl，会创建表persistent_logins，将token持久化到数据库
     */
    @Bean
    public PersistentTokenRepository persistentTokenRepository() {
        JdbcTokenRepositoryImpl tokenRepository = new JdbcTokenRepositoryImpl();
        tokenRepository.setDataSource(dataSource); // 设置数据源
//        tokenRepository.setCreateTableOnStartup(true); // 启动创建表，创建成功后注释掉
        return tokenRepository;
    }
```
```java
          .rememberMe()
                .userDetailsService(userDetailsServiceImpl) // 设置userDetailsService
                .tokenRepository(persistentTokenRepository()) // 设置数据访问层
                .tokenValiditySeconds(60 * 60)// 记住我的时间(秒)
```
当然不要忘记在表单中，“记住我”元素的name=“remember-me”
```html
<input type="checkbox" name="remember-me">
```
**下面是完整的代码片段，包括具体的配置**

```java
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter{

    @Autowired
    private DataSource dataSource;

    @Autowired
    private UserDetailsService userDetailsServiceImpl;
    @Autowired
    private SecurityProperties securityProperties;

    //自定义登录成功处理器
    @Autowired
    private AuthenticationSuccessHandler iduAuthenticationSuccessHandler; //自定义登录成功处理器
    //自定义登录失败处理器
    @Autowired
    private AuthenticationFailureHandler iduAuthenticationFailureHandler;
    /**
     * 密码的加密算法
     * @return
     */
    @Bean
    public PasswordEncoder passwordEncoder(){
        return new BCryptPasswordEncoder();
    }


    /**
     * 持久化token
     *
     * Security中，默认是使用PersistentTokenRepository的子类InMemoryTokenRepositoryImpl，将token放在内存中
     * 如果使用JdbcTokenRepositoryImpl，会创建表persistent_logins，将token持久化到数据库
     */
    @Bean
    public PersistentTokenRepository persistentTokenRepository() {
        JdbcTokenRepositoryImpl tokenRepository = new JdbcTokenRepositoryImpl();
        tokenRepository.setDataSource(dataSource); // 设置数据源
//        tokenRepository.setCreateTableOnStartup(true); // 启动创建表，创建成功后注释掉
        return tokenRepository;
    }
    /**
     * 1、指定登录认证方式 eg: formLogin()
     * 2、对所有的资源进行权限检查
     *      http.formLogin()
     *                 .and()
     *                 .authorizeRequests()
     *                 .anyRequest()
     *                 .authenticated();
     * 3、自定义登录页面 ,可以是Handler也可以是pageName;记得要要对资源放行
     *    否则login.html被拦截重新去到login.html,死循环;导致页面重定向次数
     *    过多而报错
     *      eg:  loginPage("/login.html")
     *           .antMatchers("/login.html").permitAll()
     * 4、登录请求处理
     *      UsernamePasswordAuthenticationFilter中默认处理的是"/login"
     *      和"post"的请求,自定义action怎么办？
     *        eg: .loginProcessingUrl("/authentication/form")
     * 5、暂时关闭CSRF
     *      eg:http.csrf().disable();
     *
     *
     *
     * @param http
     * @throws Exception
     */
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        ValidCodeImageFilter validCodeImageFilter = new ValidCodeImageFilter();
        validCodeImageFilter.setAuthenticationFailureHandler(iduAuthenticationFailureHandler);
        http.addFilterBefore(validCodeImageFilter,UsernamePasswordAuthenticationFilter.class)
            .formLogin()//指定使用表单的认证方式 UsernamePasswordAuthenticationFilter
                .loginPage("/authentication/require")//认证去Handler进行处理
                .loginProcessingUrl("/authentication/form")
                .successHandler(iduAuthenticationSuccessHandler)
                .failureHandler(iduAuthenticationFailureHandler)
                .and()
            .rememberMe()
                .userDetailsService(userDetailsServiceImpl) // 设置userDetailsService
                .tokenRepository(persistentTokenRepository()) // 设置数据访问层
                .tokenValiditySeconds(60 * 60)// 记住我的时间(秒)
                .and()
            .authorizeRequests()
                .antMatchers("/authentication/require",
                        securityProperties.getBrowser().getLoginPage(),
                        "/image/code").permitAll()//指定放行的资源
                .anyRequest()
                .authenticated()
                .and()
            .csrf().disable();

    }
}

```