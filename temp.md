
import java.util.Arrays;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.builders.WebSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.security.web.access.channel.RetryWithHttpsEntryPoint;
import org.springframework.security.web.access.channel.SecureChannelProcessor;

import com.vk.khan.security.TemporaryRedirectStrategy;
import com.vk.khan.security.PropertyDefinedUserDetailsService;
import com.vk.khan.security.ExceptionForwardingAccessDeniedHandler;
import com.khan.edl.security.ExceptionForwardingAuthenticationEntryPoint;

/**
 * Configures Spring Security authentication and authorization.
 */
@EnableWebSecurity
@Configuration
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
	
	@Value("${vk.security.include-paths}")
	private String[] includeServicePaths;
	
	@Value("${vk.security.exclude-paths}")
	private String[] excludeServicePaths;
	
	@Value("${vk.security.realm-name}")
	private String realmName;
	
	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http.requestMatchers().antMatchers(this.includeServicePaths);
		
		//Revisit this for services which don't use GET only
		http.csrf().disable();
		
		http.requiresChannel().anyRequest().requiresSecure()
			.channelProcessors(Arrays.asList(this.secureChannelProcessor()));
		
		http.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);	
		
		//Revisit this for services which don't use GET only
		http.authorizeRequests()
			//.antMatchers(HttpMethod.OPTIONS).permitAll()
			//.antMatchers(HttpMethod.HEAD).hasRole("USER")
			.antMatchers(HttpMethod.GET).hasRole("USER")
			.anyRequest().denyAll();
		
		//Revisit this for non-basic authentication scheme
		http.httpBasic().authenticationEntryPoint(this.authenticationEntryPoint());
		
		http.exceptionHandling().accessDeniedHandler(this.accessDeniedHandler());
	}
	
	@Override
	public void configure(WebSecurity web) throws Exception {
	    web.ignoring().antMatchers(this.excludeServicePaths);
	}
	
	/**
	 * Configures the user details service and password encoder to be used for Spring Security.
	 * 
	 * @param auth authentication manager builder
	 * @throws Exception
	 */
	@Autowired
	public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {		
		//Revisit this for other sources of authentication credentials
		auth.userDetailsService(this.userDetailsService()).passwordEncoder(this.passwordEncoder());
	}
	
	@Bean
	@Override
	public UserDetailsService userDetailsService() {
		return new PropertyDefinedUserDetailsService();
	}
	
	/**
	 * Password encoder bean creator.
	 * 
	 * @return bcrypt password encoder
	 */
	@Bean
	public BCryptPasswordEncoder passwordEncoder() {
		return new BCryptPasswordEncoder();
	}
	
	/**
	 * Authentication entry point bean creator.
	 * 
	 * @return rest authentication entry point
	 */
	@Bean
	public AuthenticationEntryPoint authenticationEntryPoint() {
		return new ExceptionForwardingAuthenticationEntryPoint();
	}
	
	/**
	 * Access denied handler bean creator.
	 * 
	 * @return rest access denied handler
	 */
	@Bean
	public AccessDeniedHandler accessDeniedHandler() {
	    return new ExceptionForwardingAccessDeniedHandler();
	}
	
	/**
	 * Secure channel processor bean creator.
	 * 
	 * @return rest configured secure channel processor
	 */
	@Bean
	public SecureChannelProcessor secureChannelProcessor() {
		TemporaryRedirectStrategy temporaryRedirectStrategy = new TemporaryRedirectStrategy();
		
		RetryWithHttpsEntryPoint retryWithHttpsEntryPoint = new RetryWithHttpsEntryPoint();
		retryWithHttpsEntryPoint.setRedirectStrategy(temporaryRedirectStrategy);
		
		SecureChannelProcessor secureChannelProcessor = new SecureChannelProcessor();
		secureChannelProcessor.setEntryPoint(retryWithHttpsEntryPoint);
		
		return secureChannelProcessor;
	}

}
