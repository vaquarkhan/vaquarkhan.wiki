
import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.authentication.www.BasicAuthenticationEntryPoint;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.JsonNodeFactory;
import com.fasterxml.jackson.databind.node.ObjectNode;

/**
 * Handles unauthorized requests made using basic authentication.
 */
public class ExceptionForwardingAuthenticationEntryPoint extends BasicAuthenticationEntryPoint {
	
	@Value("${syf.security.realm-name}")
	private String realmName;
	
	@Override
	public void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException e)
			throws IOException, ServletException {
		
		response.addHeader("WWW-Authenticate", "Basic realm=\"" + this.getRealmName() + "\"");
		ObjectNode er = JsonNodeFactory.instance.objectNode();
        er.set("exception", 
        		JsonNodeFactory.instance.objectNode().put("class", e.getClass().getSimpleName()).putPOJO("fields", e));
        response.sendError(HttpStatus.UNAUTHORIZED.value(), new ObjectMapper().writeValueAsString(er));
	}
	
	@Override
    public void afterPropertiesSet() throws Exception {
		this.setRealmName(this.realmName);
		super.afterPropertiesSet();
	}

}