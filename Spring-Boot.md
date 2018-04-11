http://docs.spring.io/docs/Spring-MVC-step-by-step/


Spring boot:

http://docs.spring.io/spring-boot/docs/current/reference/html/getting-started-first-application.html

Spring boot + Mybatis + multiple database

https://my.oschina.net/angerbaby/blog/715281

Spring boot + Micro service

http://www.infoq.com/cn/articles/microframeworks1-spring-boot/





    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-log4j2</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>

        <!-- Optional, for bootstrap -->
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>bootstrap</artifactId>
            <version>3.3.7</version>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis-spring</artifactId>
            <version>1.2.2</version>
        </dependency>
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.2.8</version>
        </dependency>
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.2.4</version>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.16.4</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>commons-io</groupId>
            <artifactId>commons-io</artifactId>
            <version>2.5</version>
        </dependency>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>19.0</version>
        </dependency>
        


        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>




        spring.jmx.enabled = false

        spring.datasource.url=jdbc:mysql://x.x.x.x:3306/xx?useUnicode=true&characterEncoding=gbk&autoReconnect=true&zeroDateTimeBehavior=convertToNull&\uFF1A&allowMultiQueries=true
        spring.datasource.username=xx
        spring.datasource.password=xxx
        spring.datasource.driver-class-name=com.mysql.jdbc.Driver
        spring.datasource.maxActive=50
        spring.datasource.minIdle=5
        spring.datasource.initialSize=5
        spring.datasource.maxWait=6000000
        spring.datasource.validationQuery=select 1
        spring.datasource.testWhileIdle=true
        spring.datasource.minEvictableIdleTimeMillis=60000
        spring.datasource.timeBetweenEvictionRunsMillis=30000
        spring.datasource.removeAbandoned=true
        spring.datasource.tomcat.removeAbandonedTimeout=60


        #to debug page
        spring.thymeleaf.cache=false
        #upload file
        spring.http.multipart.max-file-size=100MB
        spring.http.multipart.max-request-size=100MB
        #i18n
        spring.messages.basename=i18n/messages
        #add MD5 version for css & js
        spring.resources.chain.strategy.content.enabled=true
        spring.resources.chain.strategy.content.paths=/**

        #access log
        server.tomcat.accesslog.enabled=true
        server.tomcat.accesslog.pattern=common
        server.tomcat.accesslog.directory=/tmp/
        server.tomcat.accesslog.prefix=isup_ac_access_log
        server.tomcat.accesslog.suffix=.log

        # /tmp/ D://tmp//
        tmp_folder=/tmp/
        img_icon_folder=/tmp/


    <?xml version="1.0" encoding="UTF-8"?>
    <Configuration status="WARN">
        <properties>
            <!-- 默认tomcat logs目录下 ${sys:catalina.home}  -->
            <property name="LOG_HOME">logs</property>
            <!-- 日志备份目录 -->
            <property name="LOG_BAKPATH">xxx</property>
            <!-- 工程名 -->
            <property name="LOG_NAME">xxx</property>
        </properties>
        <Appenders>
            <!--输出控制台的配置 -->
            <Console name="Console" target="SYSTEM_OUT" follow="true">
                <ThresholdFilter level="DEBUG" onMatch="ACCEPT" onMismatch="DENY"/>  
                <PatternLayout pattern="[%-5p] %d %c.%M %L - %m%n" />
            </Console>
            <!--超过指定size、日期则会重命名并备份原日志文件、生成新文件 -->
            <RollingFile name="RollingFile" fileName="${LOG_HOME}/${LOG_NAME}.log"
                append="true" filePattern="${LOG_HOME}/${LOG_BAKPATH}/${LOG_NAME}_%d{yyyy-MM-dd}-%i.log">
                <PatternLayout pattern="[%-5p] %d %c.%M %L - %m%n" />
                <Policies>
                    <TimeBasedTriggeringPolicy interval="1" />
                    <SizeBasedTriggeringPolicy size="100 MB" />
                </Policies>
                <!-- DefaultRolloverStrategy属性不设置，则默认为最多同一文件夹下7个文件 -->
                <DefaultRolloverStrategy max="20" />
            </RollingFile>
        </Appenders>
        <!--定义logger，只有定义了logger并引入的appender才会生效 -->
        <Loggers>               
            <logger name="com.xxx" level="INFO" additivity="false">
                <AppenderRef ref="RollingFile" />
                <!-- 本地调试可以打开  -->
                <AppenderRef ref="Console" />
            </logger>
            <!-- 默认输出 -->
            <Root level="INFO">
                <AppenderRef ref="RollingFile" />
                <!-- 本地调试可以打开  -->
                <AppenderRef ref="Console" />
            </Root>
        </Loggers>
    </Configuration>    

src\main\resources\META-INF\spring.factories
        org.springframework.boot.env.PropertySourceLoader=com.xxx.EncPropertyLoader



    import java.io.IOException;
    import java.io.UnsupportedEncodingException;
    import java.security.InvalidAlgorithmParameterException;
    import java.security.InvalidKeyException;
    import java.security.NoSuchAlgorithmException;
    import java.util.Properties;

    import javax.crypto.BadPaddingException;
    import javax.crypto.Cipher;
    import javax.crypto.IllegalBlockSizeException;
    import javax.crypto.NoSuchPaddingException;
    import javax.crypto.spec.IvParameterSpec;
    import javax.crypto.spec.SecretKeySpec;

    import lombok.extern.log4j.Log4j2;

    import org.apache.tomcat.util.codec.binary.Base64;
    import org.springframework.boot.env.PropertySourceLoader;
    import org.springframework.core.PriorityOrdered;
    import org.springframework.core.env.PropertiesPropertySource;
    import org.springframework.core.env.PropertySource;
    import org.springframework.core.io.Resource;
    import org.springframework.core.io.support.PropertiesLoaderUtils;



    /**
     * This class is a replacement for the default Spring PropertySourceLoader. For Spring Boot integration the default
     * {@link PropertySourceLoader} configuration was overriden by META-INF/spring.factories file.
     * @see org.springframework.boot.env.PropertySourceLoader
     */

    @Log4j2
    public class EncPropertyLoader implements PropertySourceLoader, PriorityOrdered
    {
        
        private static final String SECRET_KEY_1 = "1234567890123456";// 128 bits
        
        private static final String SECRET_KEY_2 = "1234567890abcdef";// 128 bits
        
        private IvParameterSpec ivParameterSpec;
        
        private SecretKeySpec secretKeySpec;
        
        private Cipher cipher;
        
        public EncPropertyLoader() throws UnsupportedEncodingException, NoSuchPaddingException, NoSuchAlgorithmException
        {
            ivParameterSpec = new IvParameterSpec(SECRET_KEY_1.getBytes(Constants.UTF_8));
            secretKeySpec = new SecretKeySpec(SECRET_KEY_2.getBytes(Constants.UTF_8), "AES");
            cipher = Cipher.getInstance("AES/CBC/PKCS5PADDING");
        }
        
        /**
         * Encrypt the string with this internal algorithm.
         * @param toBeEncrypt string object to be encrypt.
         * @return returns encrypted string.
         */
        public String encrypt(String toBeEncrypt)
        {
            try
            {
                cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec, ivParameterSpec);
                byte[] encrypted = cipher.doFinal(toBeEncrypt.getBytes(Constants.UTF_8));
                return Base64.encodeBase64String(encrypted);
            }
            catch (InvalidAlgorithmParameterException e)
            {
                log.error(e);
            }
            catch (UnsupportedEncodingException e)
            {
                log.error(e);
            }
            catch (InvalidKeyException e)
            {
                log.error(e);
            }
            catch (IllegalBlockSizeException e)
            {
                log.error(e);
            }
            catch (BadPaddingException e)
            {
                log.error(e);
            }
            return null;
        }
        

        /**
         * Decrypt this string with the internal algorithm. The passed argument should be encrypted using
         * {@link #encrypt(String) encrypt} method of this class.
         * @param encrypted encrypted string that was encrypted using {@link #encrypt(String) encrypt} method.
         * @return decrypted string.
         */
        public String decrypt(String encrypted)
        {
            try
            {
                cipher.init(Cipher.DECRYPT_MODE, secretKeySpec, ivParameterSpec);
                byte[] decryptedBytes = cipher.doFinal(Base64.decodeBase64(new String(encrypted.getBytes(Constants.UTF_8),
                        Constants.UTF_8)));
                return new String(decryptedBytes, Constants.UTF_8);
            }
            catch (InvalidKeyException e)
            {
                log.error(e);
            }
            catch (InvalidAlgorithmParameterException e)
            {
                log.error(e);
            }
            catch (IllegalBlockSizeException e)
            {
                log.error(e);
            }
            catch (BadPaddingException e)
            {
                log.error(e);
            }
            catch (UnsupportedEncodingException e)
            {
                log.error(e);
            }
            return null;
        }
        
        // public static void main(String[] args) throws UnsupportedEncodingException, NoSuchPaddingException,
        // NoSuchAlgorithmException
        // {
        // String text = "password";
        // String ctext = new EncPropertyLoader().encrypt(text);
        // System.out.println(ctext);
        // System.out.println(new EncPropertyLoader().decrypt(ctext));
        //
        // }

        @Override
        public String[] getFileExtensions()
        {
            return new String[] {"properties"};
        }
        
        @SuppressWarnings({"rawtypes", "unchecked"})
        @Override
        public PropertySource load(final String name, final Resource resource, final String profile)
            throws IOException
        {
            if (profile == null)
            {
                // load the properties
                final Properties props = PropertiesLoaderUtils.loadProperties(resource);
                
                // decrypt value
                String value, decryValue;
                for (Object key : props.keySet())
                {
                    value = props.getProperty((String)key);
                    if (value.startsWith("ENC("))
                    {
                        decryValue = decrypt(value.substring(4, value.length() - 1));
                        props.setProperty((String)key, decryValue);
                    }
                }
                
                return new PropertiesPropertySource(name, props);
            }
            
            return null;
        }
        
        @Override
        public int getOrder()
        {
            return HIGHEST_PRECEDENCE;
        }
    }


    @Log4j2
    @Service
    public class CronJob
    {
        @Autowired
        private BaseDao baseDao;
        

        @Scheduled(fixedRate = 1000L * 60 * 10)
        public void heartbeat()
        {
            
            if (null == baseDao.keepAlive())
            {
                log.error("BI connect to category DB error!");
            }
            log.info(String.format("[heartbeat] at %s", Utils.formatDateFull(new Date())));
        } 

    }


    @Log4j2
    @SpringBootApplication
    @EnableScheduling
    public class Application extends SpringBootServletInitializer
    {

        protected SpringApplicationBuilder configure(SpringApplicationBuilder application)
        {
            return application.sources(Application.class);
        }
        
        @Bean
        public TaskScheduler taskScheduler()
        {
            ThreadPoolTaskScheduler taskScheduler = new ThreadPoolTaskScheduler();
            taskScheduler.setPoolSize(6);
            return taskScheduler;
        }
        
        /**
         * Tomcat large file upload connection reset
         * http://www.mkyong.com/spring/spring-file-upload-and-connection-reset-issue/
         * @return
         */
        @Bean
        public TomcatEmbeddedServletContainerFactory tomcatEmbedded()
        {
            
            TomcatEmbeddedServletContainerFactory tomcat = new TomcatEmbeddedServletContainerFactory();
            
            tomcat.addConnectorCustomizers(new TomcatConnectorCustomizer()
            {
                public void customize(Connector connector)
                {
                    if ((connector.getProtocolHandler() instanceof AbstractHttp11Protocol<?>))
                    {
                        // -1 means unlimited
                        ((AbstractHttp11Protocol<?>)connector.getProtocolHandler()).setMaxSwallowSize(-1);
                    }
                }
            });
            
            return tomcat;
        }
        
        @Bean
        public LocaleResolver localeResolver()
        {
            return new CookieLocaleResolver();
        }
        /**
         * Start
         */
        public static void main(String[] args)
        {
            SpringApplication.run(Application.class, args);
            log.info(" SpringBoot Start Success");
        }



https://blog.csdn.net/forezp/article/details/70148833


