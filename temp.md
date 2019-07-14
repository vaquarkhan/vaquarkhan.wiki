
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

import com.vk.edl.security.RequestQueryParamValidatorHandlerInterceptor;

/**
 * Configures handler interceptors and resource handlers.
 */
@Configuration
public class WebConfig implements WebMvcConfigurer {
	
	@Value("${vk.security.include-paths}")
	private String[] includeServicePaths;
	
	@Value("${vk.security.exclude-paths}")
	private String[] excludeServicePaths;
	
	@Value("${vk.security.resources}")
	private String[] resources;
	
	@Value("${vk.security.resource-locations}")
	private String[] resourceLocations;
	
	@Override
	public void addInterceptors(InterceptorRegistry registry) {
		registry.addInterceptor(this.requestQueryParamValidatorHandlerInterceptor())
				.addPathPatterns(this.includeServicePaths)
				.excludePathPatterns(this.excludeServicePaths);
	}
	
	@Override
	public void addResourceHandlers(ResourceHandlerRegistry registry) {
		if (this.resources.length != this.resourceLocations.length) {
			throw new IllegalArgumentException("Resources and resource locations must be one to one");
		}
		
		for (int i = 0; i < this.resources.length; i++) {	
			registry.addResourceHandler(this.resources[i]).addResourceLocations(this.resourceLocations[i]);
		}
	}
	
	/**
	 * Request query handler interceptor bean creator.
	 * 
	 * @return request query handler interceptor
	 */
	@Bean
	public RequestQueryParamValidatorHandlerInterceptor requestQueryParamValidatorHandlerInterceptor() {
	    return new RequestQueryParamValidatorHandlerInterceptor();
	}
	
}
